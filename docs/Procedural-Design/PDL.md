# Procedural Design: PDL (Process Design Language)

PDL is structured pseudocode: it describes *how* each function works in plain, capitalised keywords before any code is written. Here it specifies every function of the structure chart ([Fig 7](../../diagrams/Fig%207%20Structure%20chart%20part%201.png), [Fig 8](../../diagrams/Fig%208%20Structure%20chart%20part%202.jpg)). Taken from section 5.0 of the submitted SDD.

> Each function of the structure chart is specified in Program Design Language (PDL). Words in CAPITALS are keywords. A line starting with // is a comment. Reading a store is written READ, changing it is INSERT / UPDATE. Constants in Table 9 are fixed system settings.

## Table 9: System constants used by the PDL

| Constant | Value | Meaning |
|---|---|---|
| QR_STEP_SECONDS | 30 | Length of one QR time window. |
| QR_TOLERANCE_STEPS | 1 | Extra windows accepted before / after the current one (clock difference). |
| TOKEN_HEX_LENGTH | 8 | Number of hexadecimal characters kept from the HMAC value. |
| MIN_RSSI | -85 dBm | Weakest beacon signal accepted as 'in the venue'. |
| MAX_GAP_SECONDS | 120 | Longest gap between beacon reports that still counts as continuous presence. |
| DEFAULT_DWELL_MINUTES | 5 | Default minutes in beacon range before attendance is confirmed (set per event). |
| SESSION_HOURS | 2 | Login session length. |
| SENTIMENT_THRESHOLD | 0.20 | Combined score above +0.20 is POSITIVE and below -0.20 is NEGATIVE. |

## SS1 Access Management

### F1.1  AuthenticateUser – Checks the ID and password with UTHM SSO/LDAP and opens a session.

```
FUNCTION AuthenticateUser(identityNo, password) RETURNS Session
  result := SSO.VerifyCredentials(identityNo, password)
  IF result.success = FALSE THEN
      RETURN AuthError("Invalid ID or password")
  user := READ USER_ACCOUNT WHERE identityNo = identityNo
  IF user NOT FOUND THEN
      user := INSERT USER_ACCOUNT FROM result.profile      // first login, role = STUDENT or ADMIN
  IF user.status = INACTIVE THEN
      RETURN AuthError("Account is inactive")
  RETURN NEW Session(user.userId, user.role, NOW + SESSION_HOURS)
END
```

### F1.2  AuthoriseAccess – Checks that the session is valid and its role may use the requested function.

```
FUNCTION AuthoriseAccess(session, allowedRoles) RETURNS ALLOW | DENY
  IF session IS NULL OR session.expiry < NOW THEN
      RETURN DENY
  IF session.role IN allowedRoles THEN
      RETURN ALLOW
  RETURN DENY
END
```

## SS2 Event Management

### F2.1  CreateEvent – Saves a new event as a draft or submits it for approval.

```
FUNCTION CreateEvent(organizerId, title, description, venue, startTime, endTime,
                    capacity, meritPoints, dwellMinutes, submit) RETURNS eventId
  IF title IS EMPTY OR venue IS EMPTY THEN RETURN ValidationError("Title and venue required")
  IF startTime <= NOW OR endTime <= startTime THEN RETURN ValidationError("Invalid date/time")
  IF capacity < 1 OR meritPoints < 0 THEN RETURN ValidationError("Invalid capacity or points")
  IF dwellMinutes IS EMPTY THEN dwellMinutes := DEFAULT_DWELL_MINUTES
  IF submit = TRUE THEN status := PENDING_APPROVAL ELSE status := DRAFT
  eventId := INSERT EVENT(organizerId, title, description, venue, startTime, endTime,
                          capacity, meritPoints, dwellMinutes, status)
  RETURN eventId
END
```

### F2.2  ReviewEvent – Admin approves (event opens for registration) or rejects a submitted event.

```
FUNCTION ReviewEvent(adminId, eventId, decision, remark) RETURNS EventStatus
  event := READ EVENT WHERE eventId = eventId
  IF event NOT FOUND OR event.status <> PENDING_APPROVAL THEN
      RETURN StateError("Event is not waiting for approval")
  IF decision = APPROVE THEN
      UPDATE EVENT SET status = OPEN, approvedBy = adminId      // registration opens now
  ELSE
      UPDATE EVENT SET status = REJECTED                        // remark is sent to the organizer
  RETURN event.status
END
```

### F2.3  BrowseEventCatalogue – Lists open events with seats left, filtered by keyword and date.

```
FUNCTION BrowseEventCatalogue(keyword, fromDate, toDate) RETURNS List of EventSummary
  events := SELECT EVENT WHERE status = OPEN
            AND startTime BETWEEN fromDate AND toDate
            AND (keyword IS EMPTY OR title CONTAINS keyword OR description CONTAINS keyword)
  FOR EACH e IN events
      booked := COUNT(REGISTRATION WHERE eventId = e.eventId AND status = CONFIRMED)
      ADD EventSummary(e.eventId, e.title, e.venue, e.startTime, e.meritPoints,
                       e.capacity - booked) TO result
  RETURN result SORTED BY startTime ASCENDING
END
```

### F2.4  CloseEvent – Closes the event, finalises attendance and triggers certificate issuing.

```
FUNCTION CloseEvent(organizerId, eventId) RETURNS AttendanceSummary
  event := READ EVENT WHERE eventId = eventId
  IF event.organizerId <> organizerId OR event.status NOT IN (OPEN, ONGOING) THEN
      RETURN StateError("Event cannot be closed")
  UPDATE EVENT SET status = CLOSED
  summary := FinaliseAttendance(eventId)                         // F4.5
  FOR EACH a IN SELECT ATTENDANCE WHERE status = PRESENT AND registration belongs to eventId
      GenerateCertificate(a.attendanceId)                        // F6.1 (upgrade U2)
  RETURN summary
END
```

## SS3 Registration & Ticketing

### F3.1  RegisterStudent – Registers a student when the event is open, not full and not already booked.

```
FUNCTION RegisterStudent(studentId, eventId) RETURNS registrationId
  BEGIN TRANSACTION (lock the EVENT row so two students cannot take the last seat)
    event := READ EVENT WHERE eventId = eventId
    IF event.status <> OPEN THEN RETURN RegistrationError(EVENT_NOT_OPEN)
    IF EXISTS REGISTRATION WHERE eventId = eventId AND studentId = studentId
                           AND status = CONFIRMED THEN
        RETURN RegistrationError(DUPLICATE)
    booked := COUNT(REGISTRATION WHERE eventId = eventId AND status = CONFIRMED)
    IF booked >= event.capacity THEN RETURN RegistrationError(FULL)
    secret := RANDOM_BYTES(32)
    registrationId := INSERT REGISTRATION(eventId, studentId, NOW, CONFIRMED, secret)
  COMMIT
  RETURN registrationId
END
```

### F3.2  IssueTicket – Builds the digital registration ticket shown to the student.

```
FUNCTION IssueTicket(registrationId) RETURNS Ticket
  reg := READ REGISTRATION WHERE registrationId = registrationId
  IF reg NOT FOUND OR reg.status <> CONFIRMED THEN RETURN TicketError
  event := READ EVENT WHERE eventId = reg.eventId
  student := READ USER_ACCOUNT WHERE userId = reg.studentId
  RETURN Ticket(registrationId, student.fullName, student.identityNo,
                event.title, event.venue, event.startTime)
END
```

### F3.3  GenerateRollingToken – Creates the QR payload with a time-based HMAC token that changes every 30 seconds.

```
FUNCTION GenerateRollingToken(registrationId, now) RETURNS QRPayload
  reg := READ REGISTRATION WHERE registrationId = registrationId
  IF reg NOT FOUND OR reg.status <> CONFIRMED THEN RETURN TokenError
  timeStep := FLOOR(UNIX_TIME(now) / QR_STEP_SECONDS)
  mac := HMAC_SHA256(reg.ticketSecret, registrationId + ":" + timeStep)
  token := FIRST TOKEN_HEX_LENGTH HEX CHARACTERS OF mac
  RETURN QRPayload(registrationId, timeStep, token)      // the app draws this as a QR code
END                                                      // and asks for a new one every 30 s
```

### F3.4  VerifyRollingToken – Re-computes the token and checks it is correct and still inside the time window.

```
FUNCTION VerifyRollingToken(registrationId, timeStep, token, now) RETURNS VALID | EXPIRED | INVALID
  reg := READ REGISTRATION WHERE registrationId = registrationId
  IF reg NOT FOUND THEN RETURN INVALID
  currentStep := FLOOR(UNIX_TIME(now) / QR_STEP_SECONDS)
  IF ABS(currentStep - timeStep) > QR_TOLERANCE_STEPS THEN RETURN EXPIRED
  mac := HMAC_SHA256(reg.ticketSecret, registrationId + ":" + timeStep)
  expected := FIRST TOKEN_HEX_LENGTH HEX CHARACTERS OF mac
  IF CONSTANT_TIME_EQUALS(expected, token) THEN RETURN VALID
  RETURN INVALID
END
```

## SS4 Attendance Tracking

### F4.1  ValidateQRCheckIn – Validates a scanned QR payload against the registered list and records attendance.

```
FUNCTION ValidateQRCheckIn(payload, eventId, scannerId) RETURNS CheckinResult
  IF payload CANNOT BE PARSED THEN
      LOG(NULL, eventId, QR, INVALID_TOKEN); RETURN REJECTED("Unreadable QR code")
  event := READ EVENT WHERE eventId = eventId
  IF event.status <> ONGOING THEN
      LOG(payload.registrationId, eventId, QR, EVENT_NOT_ACTIVE); RETURN REJECTED("Event not active")
  reg := READ REGISTRATION WHERE registrationId = payload.registrationId
  IF reg NOT FOUND OR reg.eventId <> eventId OR reg.status <> CONFIRMED THEN
      LOG(payload.registrationId, eventId, QR, NOT_REGISTERED); RETURN REJECTED("Not registered")
  check := VerifyRollingToken(reg.registrationId, payload.timeStep, payload.token, NOW)   // F3.4
  IF check = EXPIRED THEN LOG(reg.registrationId, eventId, QR, EXPIRED_TOKEN); RETURN REJECTED("QR expired")
  IF check = INVALID THEN LOG(reg.registrationId, eventId, QR, INVALID_TOKEN); RETURN REJECTED("Invalid QR")
  IF EXISTS ATTENDANCE WHERE registrationId = reg.registrationId AND status = PRESENT THEN
      LOG(reg.registrationId, eventId, QR, DUPLICATE); RETURN REJECTED("Already checked in")
  RecordAttendance(reg.registrationId, QR, NULL, scannerId)       // F4.3
  LOG(reg.registrationId, eventId, QR, VALID)
  RETURN ACCEPTED(student name)
END
```

F4.2  ValidateBLEPresence [U1] – Validates a beacon proximity report and tracks dwell time until attendance is confirmed.

```
FUNCTION ValidateBLEPresence(report) RETURNS CheckinResult                  // upgrade U1
  reg := READ REGISTRATION WHERE registrationId = report.registrationId
  IF reg NOT FOUND OR reg.status <> CONFIRMED THEN
      LOG(report.registrationId, NULL, BLE, NOT_REGISTERED); RETURN REJECTED("Not registered")
  event := READ EVENT WHERE eventId = reg.eventId
  IF event.status <> ONGOING THEN LOG(reg.registrationId, event.eventId, BLE, EVENT_NOT_ACTIVE); RETURN REJECTED
  beacon := READ BEACON WHERE uuid = report.uuid AND major = report.major AND minor = report.minor
            AND eventId = event.eventId AND status = ACTIVE
  IF beacon NOT FOUND THEN LOG(reg.registrationId, event.eventId, BLE, BEACON_INVALID); RETURN REJECTED
  IF report.rssi < MIN_RSSI THEN RETURN PENDING("Move closer to the entrance beacon")
  att := READ ATTENDANCE WHERE registrationId = reg.registrationId
  IF att FOUND AND att.status = PRESENT THEN RETURN ACCEPTED("Already checked in")
  IF att NOT FOUND THEN
      att := INSERT ATTENDANCE(reg.registrationId, BLE, DWELLING, beacon.beaconId, 0, report.reportedAt)
  ELSE
      gap := SECONDS(report.reportedAt - att.lastSeenTime)
      IF gap <= MAX_GAP_SECONDS THEN att.dwellSeconds := att.dwellSeconds + gap
      att.lastSeenTime := report.reportedAt
      UPDATE ATTENDANCE FROM att
  IF att.dwellSeconds >= event.dwellMinutes * 60 THEN
      RecordAttendance(reg.registrationId, BLE, beacon.beaconId, NULL)     // F4.3 sets PRESENT
      LOG(reg.registrationId, event.eventId, BLE, VALID)
      RETURN ACCEPTED("Checked in automatically")
  RETURN PENDING(remainingSeconds := event.dwellMinutes * 60 - att.dwellSeconds)
END
```

### F4.3  RecordAttendance – Writes the PRESENT attendance record and starts merit point awarding.

```
FUNCTION RecordAttendance(registrationId, method, beaconId, scannerId) RETURNS attendanceId
  att := READ ATTENDANCE WHERE registrationId = registrationId
  IF att NOT FOUND THEN
      att := INSERT ATTENDANCE(registrationId, method, PRESENT, NOW, beaconId, scannerId)
  ELSE IF att.status = DWELLING THEN
      UPDATE ATTENDANCE SET status = PRESENT, checkInTime = NOW WHERE attendanceId = att.attendanceId
  ELSE
      RETURN att.attendanceId                                   // already recorded, do nothing more
  points := CalculateMeritPoints(att.attendanceId)              // F5.1
  AwardMeritPoints(att.attendanceId, points)                    // F5.2
  RETURN att.attendanceId
END
```

### F4.4  RegisterEventBeacon [U1] – Links a physical beacon (UUID, major, minor) to an event.

```
FUNCTION RegisterEventBeacon(organizerId, eventId, uuid, major, minor, zoneLabel) RETURNS beaconId
  event := READ EVENT WHERE eventId = eventId                                  // upgrade U1
  IF event.organizerId <> organizerId OR event.status NOT IN (DRAFT, PENDING_APPROVAL, OPEN) THEN
      RETURN StateError("Beacons can only be changed before the event starts")
  IF EXISTS BEACON WHERE eventId = eventId AND uuid = uuid AND major = major AND minor = minor THEN
      RETURN DuplicateError
  RETURN INSERT BEACON(eventId, uuid, major, minor, zoneLabel, ACTIVE)
END
```

### F4.5  FinaliseAttendance – At event close, marks unfinished beacon sessions ABSENT and counts present / absent.

```
FUNCTION FinaliseAttendance(eventId) RETURNS AttendanceSummary
  UPDATE ATTENDANCE SET status = ABSENT
      WHERE status = DWELLING AND registrationId IN (REGISTRATION of eventId)   // dwell time never reached
  presentCount := COUNT(ATTENDANCE WHERE status = PRESENT AND registration belongs to eventId)
  confirmed := COUNT(REGISTRATION WHERE eventId = eventId AND status = CONFIRMED)
  RETURN AttendanceSummary(presentCount, confirmed - presentCount)
END
```

## SS5 Merit & e-Portfolio

### F5.1  CalculateMeritPoints – Works out the merit points earned for a valid attendance (no double award).

```
FUNCTION CalculateMeritPoints(attendanceId) RETURNS points
  att := READ ATTENDANCE WHERE attendanceId = attendanceId
  IF att.status <> PRESENT THEN RETURN 0
  IF EXISTS MERIT_RECORD WHERE attendanceId = attendanceId THEN RETURN 0      // never award twice
  event := EVENT of the registration of att
  RETURN event.meritPoints
END
```

### F5.2  AwardMeritPoints – Saves the merit record and updates the student's e-Portfolio totals.

```
FUNCTION AwardMeritPoints(attendanceId, points) RETURNS meritId
  IF points <= 0 THEN RETURN NULL
  BEGIN TRANSACTION
    meritId := INSERT MERIT_RECORD(attendanceId, points, NOW)
    studentId := student of the registration of attendanceId
    portfolio := READ STUDENT_PORTFOLIO WHERE studentId = studentId
    IF portfolio NOT FOUND THEN INSERT STUDENT_PORTFOLIO(studentId, 0, 0, NOW)
    UPDATE STUDENT_PORTFOLIO SET totalMeritPoints = totalMeritPoints + points,
           eventsAttended = eventsAttended + 1, updatedAt = NOW WHERE studentId = studentId
  COMMIT
  RETURN meritId
END
```

### F5.3  CompileTranscript – Builds the student's merit transcript for the e-Portfolio screen.

```
FUNCTION CompileTranscript(studentId) RETURNS Transcript
  portfolio := READ STUDENT_PORTFOLIO WHERE studentId = studentId       // totals are 0 if no record
  entries := SELECT event.title, event.startTime, merit.points
             FROM MERIT_RECORD merit, ATTENDANCE, REGISTRATION, EVENT event
             WHERE REGISTRATION.studentId = studentId
             ORDER BY merit.awardedAt DESCENDING
  RETURN Transcript(portfolio.totalMeritPoints, portfolio.eventsAttended, entries)
END
```

## SS6 Certificate & Verification

### F6.1  GenerateCertificate [U2] – Creates one e-certificate for a valid attendance and seals it in the ledger.

```
FUNCTION GenerateCertificate(attendanceId) RETURNS certificateCode           // upgrade U2
  att := READ ATTENDANCE WHERE attendanceId = attendanceId
  IF att NOT FOUND OR att.status <> PRESENT THEN RETURN CertificateError("No valid attendance")
  cert := READ CERTIFICATE WHERE attendanceId = attendanceId
  IF cert FOUND THEN
      IF cert.status = PENDING THEN ComputeVerificationHash(cert.certificateId)   // retry a failed seal
      RETURN cert.certificateCode                                                 // issue only once
  BEGIN TRANSACTION
    certificateId := INSERT CERTIFICATE(attendanceId, NOW, PENDING)
    code := "EH-" + YEAR(NOW) + "-" + ZERO_PAD(certificateId, 6)
    UPDATE CERTIFICATE SET certificateCode = code WHERE certificateId = certificateId
    ComputeVerificationHash(certificateId)                                        // F6.2
    UPDATE CERTIFICATE SET status = ISSUED WHERE certificateId = certificateId
  COMMIT
  RETURN code
END
```

F6.2  ComputeVerificationHash [U2] – Computes the SHA-256 block hash (linked to the previous block) and appends it to the ledger.

```
FUNCTION ComputeVerificationHash(certificateId) RETURNS blockHash            // upgrade U2
  BEGIN TRANSACTION (lock the end of the chain so blocks are added one at a time)
    cert := READ CERTIFICATE WHERE certificateId = certificateId
    student, event := student and event of the attendance of cert
    last := READ LEDGER_BLOCK WITH HIGHEST blockIndex
    IF last NOT FOUND THEN
        previousHash := 64 x "0"; index := 1
    ELSE
        previousHash := last.blockHash; index := last.blockIndex + 1
    content := cert.certificateCode + "|" + student.identityNo + "|" + event.eventId
               + "|" + ISO8601(cert.issuedAt) + "|" + previousHash
    blockHash := SHA256_HEX(content)
    INSERT LEDGER_BLOCK(index, certificateId, previousHash, blockHash, NOW)
  COMMIT
  RETURN blockHash
END
```

### F6.3  VerifyCertificate [U2] – Public check: re-computes the hash and the chain link for a certificate code.

```
FUNCTION VerifyCertificate(certificateCode) RETURNS VerificationResult       // upgrade U2
  cert := READ CERTIFICATE WHERE certificateCode = certificateCode
  IF cert NOT FOUND OR cert.status <> ISSUED THEN RETURN VerificationResult(FALSE, NOT_FOUND)
  block := READ LEDGER_BLOCK WHERE certificateId = cert.certificateId
  student, event := student and event of the attendance of cert
  content := cert.certificateCode + "|" + student.identityNo + "|" + event.eventId
             + "|" + ISO8601(cert.issuedAt) + "|" + block.previousHash
  IF SHA256_HEX(content) <> block.blockHash THEN RETURN VerificationResult(FALSE, TAMPERED)
  IF block.blockIndex > 1 THEN
      prev := READ LEDGER_BLOCK WHERE blockIndex = block.blockIndex - 1
      IF prev NOT FOUND OR prev.blockHash <> block.previousHash THEN
          RETURN VerificationResult(FALSE, CHAIN_BROKEN)
  RETURN VerificationResult(TRUE, VALID, student.fullName, event.title, cert.issuedAt)
END
```

### F6.4  RenderCertificate [U2] – Produces the downloadable certificate document with a verification QR code.

```
FUNCTION RenderCertificate(certificateCode, session) RETURNS CertificateDocument   // upgrade U2
  cert := READ CERTIFICATE WHERE certificateCode = certificateCode
  IF cert NOT FOUND OR cert.status <> ISSUED THEN RETURN CertificateError
  student, event := student and event of the attendance of cert
  IF session.userId <> student.userId AND session.role NOT IN (ORGANIZER, ADMIN) THEN
      RETURN AccessDenied
  block := READ LEDGER_BLOCK WHERE certificateId = cert.certificateId
  verifyUrl := VERIFY_BASE_URL + "?code=" + cert.certificateCode
  RETURN DOCUMENT(student.fullName, student.identityNo, event.title, event.startTime,
                  cert.issuedAt, cert.certificateCode, FIRST 16 CHARACTERS OF block.blockHash,
                  QR_IMAGE(verifyUrl))
END
```

## SS7 Feedback & Evaluation

### F7.1  SubmitFeedback – Saves feedback from a student who attended the event.

```
FUNCTION SubmitFeedback(registrationId, rating, comment) RETURNS feedbackId
  att := READ ATTENDANCE WHERE registrationId = registrationId
  IF att NOT FOUND OR att.status <> PRESENT THEN RETURN FeedbackError("Only attendees can give feedback")
  IF EXISTS FEEDBACK WHERE registrationId = registrationId THEN RETURN FeedbackError("Already submitted")
  IF rating < 1 OR rating > 5 THEN RETURN FeedbackError("Rating must be 1 to 5")
  feedbackId := INSERT FEEDBACK(registrationId, rating, comment, NOW)
  AnalyseSentiment(feedbackId)                                   // F7.2
  RETURN feedbackId
END
```

### F7.2  AnalyseSentiment – Scores a feedback comment and rating as positive, neutral or negative.

```
FUNCTION AnalyseSentiment(feedbackId) RETURNS SentimentResult
  fb := READ FEEDBACK WHERE feedbackId = feedbackId
  ratingScore := (fb.rating - 3) / 2                             // -1.0 to +1.0
  IF fb.comment IS EMPTY THEN
      combined := ratingScore
  ELSE
      words := TOKENISE(LOWERCASE(fb.comment)); score := 0
      FOR i := 1 TO COUNT(words)
          sign := 0
          IF words[i] IN POSITIVE_LEXICON THEN sign := +1
          IF words[i] IN NEGATIVE_LEXICON THEN sign := -1
          IF i > 1 AND words[i-1] IN NEGATION_WORDS THEN sign := -sign    // "not good"
          score := score + sign
      textScore := CLAMP(score / 5, -1, +1)
      combined := 0.5 * textScore + 0.5 * ratingScore
  IF combined > SENTIMENT_THRESHOLD THEN label := POSITIVE
  ELSE IF combined < -SENTIMENT_THRESHOLD THEN label := NEGATIVE
  ELSE label := NEUTRAL
  UPDATE FEEDBACK SET sentimentScore = combined, sentimentLabel = label WHERE feedbackId = feedbackId
  RETURN SentimentResult(combined, label)
END
```

### F7.3  SummariseEvaluation – Aggregates response rate, average rating and sentiment shares for an event.

```
FUNCTION SummariseEvaluation(eventId) RETURNS EvaluationSummary
  responses := SELECT FEEDBACK WHERE registration belongs to eventId
  attended := COUNT(ATTENDANCE WHERE status = PRESENT AND registration belongs to eventId)
  n := COUNT(responses)
  IF n = 0 THEN RETURN EvaluationSummary(0, 0, 0, 0, 0)
  responseRate := IF attended = 0 THEN 0 ELSE n / attended * 100
  avgRating := AVERAGE(responses.rating)
  positivePct := COUNT(responses WHERE sentimentLabel = POSITIVE) / n * 100
  neutralPct := COUNT(responses WHERE sentimentLabel = NEUTRAL) / n * 100
  negativePct := COUNT(responses WHERE sentimentLabel = NEGATIVE) / n * 100
  RETURN EvaluationSummary(responseRate, avgRating, positivePct, neutralPct, negativePct)
END
```

## SS8 Budget & Claims

### F8.1  RecordBudget – Saves or updates the allocated budget of an event.

```
FUNCTION RecordBudget(organizerId, eventId, allocatedAmount) RETURNS budgetId
  event := READ EVENT WHERE eventId = eventId
  IF event.organizerId <> organizerId THEN RETURN AccessDenied
  IF allocatedAmount < 0 THEN RETURN ValidationError("Amount cannot be negative")
  budget := READ BUDGET WHERE eventId = eventId
  IF budget NOT FOUND THEN
      budgetId := INSERT BUDGET(eventId, allocatedAmount, NOW)
  ELSE
      UPDATE BUDGET SET allocatedAmount = allocatedAmount, updatedAt = NOW WHERE eventId = eventId
      budgetId := budget.budgetId
  RETURN budgetId
END
```

### F8.2  SubmitVendorClaim – Records a vendor claim and returns the updated balance.

```
FUNCTION SubmitVendorClaim(organizerId, budgetId, vendorName, description, amount,
                           claimDate, receiptRef) RETURNS ClaimResult
  budget := READ BUDGET WHERE budgetId = budgetId
  event := EVENT of budget
  IF event.organizerId <> organizerId THEN RETURN AccessDenied
  IF amount <= 0 OR vendorName IS EMPTY THEN RETURN ValidationError("Vendor and positive amount required")
  claimId := INSERT VENDOR_CLAIM(budgetId, vendorName, description, amount, claimDate, receiptRef)
  summary := CalculateBudgetBalance(event.eventId)               // F8.3
  RETURN ClaimResult(claimId, summary.balance, summary.status)
END
```

### F8.3  CalculateBudgetBalance – Calculates allocated amount, total claims and balance.

```
FUNCTION CalculateBudgetBalance(eventId) RETURNS BudgetSummary
  budget := READ BUDGET WHERE eventId = eventId
  IF budget NOT FOUND THEN RETURN BudgetSummary(0, 0, 0, NO_BUDGET)
  totalClaims := SUM(amount) OF VENDOR_CLAIM WHERE budgetId = budget.budgetId     // 0 if none
  balance := budget.allocatedAmount - totalClaims
  IF balance < 0 THEN status := OVER_BUDGET ELSE status := WITHIN_BUDGET
  RETURN BudgetSummary(budget.allocatedAmount, totalClaims, balance, status)
END
```

## SS9 Reporting & Dashboard

### F9.1  DisplayLiveAttendance – Returns the live check-in counter and latest check-ins for the dashboard.

```
FUNCTION DisplayLiveAttendance(eventId) RETURNS LiveStats
  registered := COUNT(REGISTRATION WHERE eventId = eventId AND status = CONFIRMED)
  checkedIn := COUNT(ATTENDANCE WHERE status = PRESENT AND registration belongs to eventId)
  percent := IF registered = 0 THEN 0 ELSE checkedIn / registered * 100
  latest := TOP 10 OF ATTENDANCE WHERE status = PRESENT AND registration belongs to eventId
            ORDER BY checkInTime DESCENDING                       // name, time, method
  RETURN LiveStats(registered, checkedIn, percent, latest)        // dashboard refreshes every 5 seconds
END
```

### F9.2  GenerateEventReport – Builds the event evaluation summary or the budget balance report.

```
FUNCTION GenerateEventReport(eventId, reportType) RETURNS ReportDocument
  IF reportType = EVALUATION THEN
      attendance := AttendanceSummary of eventId                  // present and absent counts
      evaluation := SummariseEvaluation(eventId)                  // F7.3
      RETURN ReportDocument("Event Evaluation Summary", attendance, evaluation)
  ELSE IF reportType = BUDGET THEN
      summary := CalculateBudgetBalance(eventId)                  // F8.3
      claims := SELECT VENDOR_CLAIM WHERE budget belongs to eventId ORDER BY claimDate
      RETURN ReportDocument("Budget Balance Report", summary, claims)
  RETURN ReportError("Unknown report type")
END
```
