# Smart Campus Event Management & Attendance Tracking System (e-Hadir)
## Software Design Document (SDD): BIK20303 / BIE20203 Group 1 (Function-Oriented Design)

**Status:** working copy of the submitted SDD (v1.0, 14 Dec 2026). The submitted .docx/.pdf are kept unchanged in [`../archive/`](../archive/). Diagrams are in [`../diagrams/`](../diagrams/) and the Visual Paradigm models in [`../diagrams/projectfiles/`](../diagrams/projectfiles/).

| Member | Matric No. |
|---|---|
| Khishen Rao Subramaniam | AI240024 |
| Tuan Mohamad Irfan bin Tuan Mohamad Rahim | AI240052 |
| Shafiu Abdul-Alim Muhammad | AI230216 |

---

## INTRODUCTION

## Purpose

> This Software Design Document (SDD) describes the design of the **Smart Campus Event Management & Attendance Tracking System (e-Hadir)**, Project \#7 (Section B) of BIK20303 / BIE20203 Software Design, Semester I 2026/2027. It follows the course SWDD template, which is adapted from IEEE Std 1016-2009.
>
> The SDD is written for three readers: the lecturer who assesses the design, the project team who will build the prototype from it, and any later maintainer who needs to know why the system is built this way. The design uses the **Function-Oriented Design** approach (Group 1): the system is described by data flow diagrams, a structure chart and pseudocode (PDL).

## Scope

> e-Hadir helps a university faculty run campus events without paper. Students find and register for events and receive a ticket with a QR code. Organizers check students in, watch attendance live and track the budget. The system then awards UTHM Co-Curricular Merit Points, collects feedback and produces reports.
>
> **Goals and benefits:** (1) stop proxy attendance with a QR code that changes every 30 seconds; (2) remove manual merit-point calculation; (3) give organizers real-time attendance and budget figures; (4) give students a single e-Portfolio of merit points and certificates.
>
> **Mandatory upgrades.** The two upgrades from the project proposal are designed into every layer, as shown in Table 1.
>
> **Table 1: Where each mandatory upgrade appears in the design**

| **Layer**             | **U1 – BLE Beacon Auto-Attendance**                                                                                       | **U2 – E-Certificate with Blockchain Hash**        |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|
| Data (Section 4)      | BEACON table; ATTENDANCE gets status DWELLING, method BLE, beaconId, dwellSeconds, lastSeenTime; EVENT gets dwellMinutes. | CERTIFICATE and LEDGER_BLOCK tables (hash chain).  |
| Behaviour (3.2)       | SD-2, statechart SC-2 (DWELLING state).                                                                                   | SD-3, statechart SC-3 (PENDING, ISSUED, CHECKING). |
| Components (3.1, 5.0) | F4.2 ValidateBLEPresence, F4.4 RegisterEventBeacon (inside SS4).                                                          | New subsystem SS6 (F6.1–F6.4).                     |
| User interface (6.0)  | SCR-04 BLE status, SCR-08 beacon setup.                                                                                   | SCR-07 My Certificates, SCR-14 Verify Certificate. |

> **Out of scope:** payment handling, a public blockchain network, mobile-native apps (a responsive web app is assumed) and integration with systems other than UTHM SSO/LDAP.

## Overview

> Sections follow the course template:
>
> • **1.0 Introduction** – purpose, scope, references, definitions.
>
> • **2.0 System Overview** – what the system does and the design assumptions.
>
> • **3.0 System Architecture** – layered architecture, package diagram, DFDs, structure chart, sequence diagrams, statecharts, and design rationale.
>
> • **4.0 Data Design** – ERD, class diagram and data dictionary.
>
> • **5.0 Component Design** – pseudocode (PDL) for all 30 functions.
>
> • **6.0 Human Interface Design** – screens, objects and actions.
>
> • **7.0 Requirements Matrix** – traces requirements to functions, data and screens.
>
> • **8.0 Appendices** – worked examples and test scenarios.
>
> Items that belong to an upgrade are marked **\[U1\]** or **\[U2\]** and shown in amber in the diagrams.

## Reference Material

> Sources used for this design:
>
> 1\. Project Proposal Form (IPO Specification) – e-Hadir, Group 1, BIE20203 / BIK20303, 2026.
>
> 2\. Section B, Project \#7 baseline case study and IPO specification, Software Design project instructions (revised).
>
> 3\. SWDD template 2026 (adapted from IEEE Std 1016-2009).
>
> 4\. IEEE Std 1016-2009, IEEE Standard for Information Technology – Systems Design – Software Design Descriptions.
>
> 5\. Lecture notes: Chapter 2 Software Design Process and Chapter 3 Software Design Methods and Strategies, BIK20303, October 2026.
>
> 6\. Budgen, D. (2003). Software Design (2nd ed.). Addison-Wesley.
>
> 7\. Stevens, W., Myers, G. and Constantine, L. (1974). Structured design. IBM Systems Journal, 13(2).
>
> 8\. Parnas, D. L. (1972). On the criteria to be used in decomposing systems into modules. CACM, 15(12).
>
> 9\. Shaw, M. and Garlan, D. (1996). Software Architecture: Perspectives on an Emerging Discipline. Prentice Hall.
>
> 10\. M'Raihi, D. et al. (2011). RFC 6238 – TOTP: Time-Based One-Time Password Algorithm.
>
> 11\. Krawczyk, H. et al. (1997). RFC 2104 – HMAC: Keyed-Hashing for Message Authentication.
>
> 12\. NIST (2015). FIPS 180-4 – Secure Hash Standard (SHA-256).

## Definitions and Acronyms

| **Term**      | **Meaning**                                                                                                                            |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------|
| BLE           | Bluetooth Low Energy – short-range radio used by the venue beacons \[U1\].                                                             |
| Beacon        | Small BLE transmitter fixed in a venue; it broadcasts UUID, major and minor numbers.                                                   |
| RSSI          | Received signal strength (dBm); used to decide whether a student is inside the venue.                                                  |
| Dwell time    | Time a student stays in beacon range before attendance is confirmed \[U1\].                                                            |
| DFD           | Data Flow Diagram: processes, data stores, external entities and the data flowing between them.                                        |
| PDL           | Program Design Language: structured pseudocode used in Section 5.                                                                      |
| ERD           | Entity-Relationship Diagram.                                                                                                           |
| FR            | Functional Requirement (FR-01 to FR-20, Section 7).                                                                                    |
| HMAC          | Keyed hash (RFC 2104). Here HMAC-SHA256 builds the rolling QR token.                                                                   |
| Rolling token | Short code derived from a ticket secret and a 30-second time step; it changes every window.                                            |
| Hash chain    | Append-only list of blocks in which each block stores the hash of the previous one; changing one block breaks all later hashes \[U2\]. |
| Merit points  | UTHM Co-Curricular Merit Points awarded for attending an event.                                                                        |
| SSO / LDAP    | UTHM single sign-on and directory service used for login.                                                                              |
| SS, F, D, SCR | Subsystem, Function, Data store, and Screen identifiers used throughout this document.                                                 |
| U1, U2        | The two mandatory upgrades (BLE auto-attendance; e-certificate with hash verification).                                                |
| VP            | Visual Paradigm, the modelling tool required for the official diagrams.                                                                |

## SYSTEM OVERVIEW

> e-Hadir is a web application used by three kinds of user: **students**, **event organizers** and **faculty administrators**. A fourth, anonymous user (the **public verifier**) can check a certificate. The system talks to two outside parties: UTHM SSO/LDAP for login, and BLE beacons (through the student's phone) for auto-attendance.

### **Event lifecycle**

> 1\. The organizer creates an event (title, venue, time, capacity, merit points, dwell time) and registers its beacons. The faculty admin approves it.
>
> 2\. Students browse the catalogue and register. Each registration gets a ticket with a rolling QR code.
>
> 3\. At the event, attendance is recorded by QR scan (organizer scans the student's phone) **or** automatically by BLE beacon \[U1\].
>
> 4\. Valid attendance triggers merit points. The organizer follows a live dashboard.
>
> 5\. When the organizer closes the event, unfinished attendance is finalised, certificates are issued with a hash block \[U2\], and students can give feedback.
>
> 6\. Organizers record budget and vendor claims; reports summarise attendance, feedback and budget balance.

### **Design approach**

> The system is designed as a set of **functions** (30 in total) that are grouped into **9 subsystems**. Data is kept in one shared repository (9 logical stores, 13 tables). Subsystems call each other in a call-and-return style, and a function that changes a data store is the only writer of that store. These choices are explained in 3.3.

### **Design targets**

> • **Security:** a screenshot of a QR code must be useless after about a minute (30 s window, ±1 window tolerance).
>
> • **Integrity:** a certificate must be checkable by anyone, and any change to it must be detectable.
>
> • **Privacy:** only the data needed is stored; BLE location is kept only as 'seen by beacon X' (no tracking history).
>
> • **Maintainability:** high cohesion inside a subsystem, low coupling between subsystems, secrets hidden inside one subsystem.

### **Design assumptions**

> The project documents do not give every detail, so the team made the following assumptions. They must be confirmed with the lecturer or stakeholders; the last column says how.
>
> **Table 2: Design assumptions**

| **ID** | **Assumption**                                                                                                                                                                                                                                                                                       | **How to verify**                                                                     |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| A1     | Merit points are a fixed number set per event by the organizer (not calculated from event level or role).                                                                                                                                                                                            | Ask lecturer for the UTHM merit rule.                                                 |
| A2     | Login uses UTHM SSO/LDAP; no separate passwords are stored in e-Hadir.                                                                                                                                                                                                                               | Confirm SSO access for the prototype; otherwise mock it.                              |
| A3     | Every event must be approved by a faculty admin before it opens for registration.                                                                                                                                                                                                                    | Confirm approval process.                                                             |
| A4     | Venues have BLE beacons; students use e-Hadir as a responsive web app in the phone browser (no native app), with Bluetooth permission where the browser allows it.                                                                                                                                   | Check hardware availability for the demo.                                             |
| A5     | BLE rule: signal at least -85 dBm, beacon matches the event, continuous presence for the event's dwell time (default 5 min); gaps over 120 s restart the count.                                                                                                                                      | Tune with a field test.                                                               |
| A6     | QR token is valid for 30 s, with ±1 window accepted for clock difference.                                                                                                                                                                                                                            | Test on real phones.                                                                  |
| A7     | Check-in needs the scanner to be online (no offline mode).                                                                                                                                                                                                                                           | Confirm venue Wi-Fi.                                                                  |
| A8     | The 'blockchain' is a permissioned, append-only SHA-256 hash chain kept in the e-Hadir database, not a public cryptocurrency network.                                                                                                                                                                | Lecturer to accept as meeting U2.                                                     |
| A9     | Currency is Malaysian Ringgit (MYR).                                                                                                                                                                                                                                                                 | \-                                                                                    |
| A10    | Vendor claims are recorded and totalled; no separate claim-approval workflow.                                                                                                                                                                                                                        | Confirm with lecturer.                                                                |
| A11    | Feedback sentiment uses a simple word-list (lexicon) score, not a machine-learning model.                                                                                                                                                                                                            | Confirm acceptable for 'sentiment analysis'.                                          |
| A12    | No formal URS exists, so the 20 functional requirements were derived from the baseline IPO specification.                                                                                                                                                                                            | Review FR list with lecturer.                                                         |
| A13    | Personal data follows PDPA principles: collect only what is needed, access by role.                                                                                                                                                                                                                  | Check university policy.                                                              |
| A14    | A student can register once per event and gets one attendance record and at most one certificate per event.                                                                                                                                                                                          | Confirm business rule.                                                                |
| A15    | Browsers cannot reliably scan BLE beacons on every phone (for example Safari on iPhone). The design therefore only needs the phone to send a beacon sighting (ProximityReport) to F4.2. A real rollout may add a small companion app or PWA wrapper for this one function; the rest stays a web app. | Test on the demo phones; confirm with lecturer that the simulator is accepted for U1. |

## SYSTEM ARCHITECTURE

## Architectural Design

> **Architectural style.** e-Hadir uses a **three-layer architecture**. Inside the application layer the system follows a **function-oriented, call-and-return** structure over a **data-centred repository**.
>
> • **Presentation layer:** 14 web screens (Section 6) for students, organizers, admins and the public.
>
> • **Application layer:** 9 subsystems that hold the 30 functions.
>
> • **Data layer:** one shared database with 9 logical data stores (D1–D9).
>
> Figure 1 shows the layers and the main «uses» dependencies between subsystems. Table 3 lists each subsystem.
>
> ![Fig 01 Package diagram](../diagrams/Fig%2001%20Package%20diagram.png)
>
> **Figure 1: Package diagram: layers and subsystems**
>
> **Table 3: Subsystems**

| **ID** | **Subsystem**              | **Responsibility**                                                                      | **Owns data** | **Uses**                                            |
|--------|----------------------------|-----------------------------------------------------------------------------------------|---------------|-----------------------------------------------------|
| SS1    | Access Management          | Logs users in through UTHM SSO/LDAP and checks the role of every request.               | D1            | UTHM SSO/LDAP (external)                            |
| SS2    | Event Management           | Creates events, handles approval, shows the event catalogue and closes events.          | D2            | SS4 (finalise attendance), SS6 (issue certificates) |
| SS3    | Registration & Ticketing   | Registers students, issues digital tickets and creates / checks the rolling QR token.   | D3            | \-                                                  |
| SS4    | Attendance Tracking        | Validates QR scans and BLE beacon presence, then records attendance. \[U1\]             | D4, D5        | SS3 (verify token), SS5 (merit points)              |
| SS5    | Merit & e-Portfolio        | Calculates and awards merit points and builds the student transcript.                   | D6            | \-                                                  |
| SS6    | Certificate & Verification | Issues e-certificates, seals each one in a hash chain and verifies certificates. \[U2\] | D9            | \-                                                  |
| SS7    | Feedback & Evaluation      | Collects feedback, analyses sentiment and summarises event evaluation.                  | D7            | \-                                                  |
| SS8    | Budget & Claims            | Records the event budget and vendor claims and calculates the balance.                  | D8            | \-                                                  |
| SS9    | Reporting & Dashboard      | Shows the live attendance counter and produces event reports (read-only).               | none          | SS7 (evaluation), SS8 (balance)                     |

> **Collaboration between subsystems.** SS4 Attendance Tracking asks SS3 to verify a rolling token and asks SS5 to award merit points. SS2 Event Management calls SS4 (finalise attendance) and SS6 (issue certificates) when an event is closed. SS9 Reporting only reads results from SS7 and SS8 and the attendance store. All screens call subsystems through their functions; no screen touches the database directly.

## Decomposition Description

> The decomposition is shown top-down: the context DFD (level 0), four level-1 DFDs, the structure chart, then the behaviour of the most important functions as sequence diagrams and statecharts.

### **3.2.1 Context DFD (level 0)**

> ![Fig 02 Context DFD](../diagrams/Fig%2002%20Context%20DFD.png)
>
> **Figure 2: Context DFD of e-Hadir**

### **3.2.2 Level-1 DFDs**

> Process numbers 1.0–9.0 match subsystems SS1–SS9. Processes that belong to another part are repeated only for context. The four diagrams are on the landscape pages that follow.

![Fig 3 Level-1 DFD part 1 Access, Event and Registration](../diagrams/Fig%203%20Level-1%20DFD%20part%201%20Access%2C%20Event%20and%20Registration.png)

**Figure 3: Level-1 DFD, part 1: Access, Event and Registration (processes 1.0–3.0)**

![Fig 4 Level-1 DFD part 2 Attendance and Merit](../diagrams/Fig%204%20Level-1%20DFD%20part%202%20Attendance%20and%20Merit.png)

**Figure 4: Level-1 DFD, part 2: Attendance and Merit (processes 4.0–5.0) \[U1\]**

![Fig 5 Level-1 DFD part 3 Certificate and Verification](../diagrams/Fig%205%20Level-1%20DFD%20part%203%20Certificate%20and%20Verification.png)

**Figure 5: Level-1 DFD, part 3: Event closing, Certificate and Verification (processes 2.0, 6.0) \[U2\]**

![Fig 6 Level-1 DFD part 4 Feedback, Budget and Reporting](../diagrams/Fig%206%20Level-1%20DFD%20part%204%20Feedback%2C%20Budget%20and%20Reporting.png)

**Figure 6: Level-1 DFD, part 4: Feedback, Budget and Reporting (processes 7.0–9.0)**

### **3.2.3 Structure chart**

> The structure chart shows which functions each subsystem contains (the 30 functions are described in Table 4). Calls between functions are given in the PDL in Section 5.
>
> ![Fig 7 Structure chart part 1](../diagrams/Fig%207%20Structure%20chart%20part%201.png)
>
> **Figure 7: Structure chart, part 1: SS1–SS4**
>
> ![Fig 8 Structure chart part 2](../diagrams/Fig%208%20Structure%20chart%20part%202.jpg)
>
> **Figure 8: Structure chart, part 2: SS5–SS9**
>
> **Table 4: Function list (inputs and outputs are in 4.2)**

| **ID** | **Function**                   | **Subsystem** | **What it does**                                                                             |
|--------|--------------------------------|---------------|----------------------------------------------------------------------------------------------|
| F1.1   | AuthenticateUser               | SS1           | Checks the ID and password with UTHM SSO/LDAP and opens a session.                           |
| F1.2   | AuthoriseAccess                | SS1           | Checks that the session is valid and its role may use the requested function.                |
| F2.1   | CreateEvent                    | SS2           | Saves a new event as a draft or submits it for approval.                                     |
| F2.2   | ReviewEvent                    | SS2           | Admin approves (event opens for registration) or rejects a submitted event.                  |
| F2.3   | BrowseEventCatalogue           | SS2           | Lists open events with seats left, filtered by keyword and date.                             |
| F2.4   | CloseEvent                     | SS2           | Closes the event, finalises attendance and triggers certificate issuing.                     |
| F3.1   | RegisterStudent                | SS3           | Registers a student when the event is open, not full and not already booked.                 |
| F3.2   | IssueTicket                    | SS3           | Builds the digital registration ticket shown to the student.                                 |
| F3.3   | GenerateRollingToken           | SS3           | Creates the QR payload with a time-based HMAC token that changes every 30 seconds.           |
| F3.4   | VerifyRollingToken             | SS3           | Re-computes the token and checks it is correct and still inside the time window.             |
| F4.1   | ValidateQRCheckIn              | SS4           | Validates a scanned QR payload against the registered list and records attendance.           |
| F4.2   | ValidateBLEPresence \[U1\]     | SS4           | Validates a beacon proximity report and tracks dwell time until attendance is confirmed.     |
| F4.3   | RecordAttendance               | SS4           | Writes the PRESENT attendance record and starts merit point awarding.                        |
| F4.4   | RegisterEventBeacon \[U1\]     | SS4           | Links a physical beacon (UUID, major, minor) to an event.                                    |
| F4.5   | FinaliseAttendance             | SS4           | At event close, marks unfinished beacon sessions ABSENT and counts present / absent.         |
| F5.1   | CalculateMeritPoints           | SS5           | Works out the merit points earned for a valid attendance (no double award).                  |
| F5.2   | AwardMeritPoints               | SS5           | Saves the merit record and updates the student's e-Portfolio totals.                         |
| F5.3   | CompileTranscript              | SS5           | Builds the student's merit transcript for the e-Portfolio screen.                            |
| F6.1   | GenerateCertificate \[U2\]     | SS6           | Creates one e-certificate for a valid attendance and seals it in the ledger.                 |
| F6.2   | ComputeVerificationHash \[U2\] | SS6           | Computes the SHA-256 block hash (linked to the previous block) and appends it to the ledger. |
| F6.3   | VerifyCertificate \[U2\]       | SS6           | Public check: re-computes the hash and the chain link for a certificate code.                |
| F6.4   | RenderCertificate \[U2\]       | SS6           | Produces the downloadable certificate document with a verification QR code.                  |
| F7.1   | SubmitFeedback                 | SS7           | Saves feedback from a student who attended the event.                                        |
| F7.2   | AnalyseSentiment               | SS7           | Scores a feedback comment and rating as positive, neutral or negative.                       |
| F7.3   | SummariseEvaluation            | SS7           | Aggregates response rate, average rating and sentiment shares for an event.                  |
| F8.1   | RecordBudget                   | SS8           | Saves or updates the allocated budget of an event.                                           |
| F8.2   | SubmitVendorClaim              | SS8           | Records a vendor claim and returns the updated balance.                                      |
| F8.3   | CalculateBudgetBalance         | SS8           | Calculates allocated amount, total claims and balance.                                       |
| F9.1   | DisplayLiveAttendance          | SS9           | Returns the live check-in counter and latest check-ins for the dashboard.                    |
| F9.2   | GenerateEventReport            | SS9           | Builds the event evaluation summary or the budget balance report.                            |

### **3.2.4 Sequence diagrams**

> Three scenarios show how functions collaborate. SD-2 \[U1\] and SD-3 \[U2\] cover the upgrades.
>
> ![Fig 9 SD-1 QR check-in and merit award](../diagrams/Fig%209%20SD-1%20QR%20check-in%20and%20merit%20award.png)
>
> **Figure 9: SD-1: QR check-in and merit award**
>
> ![Fig 10 SD-2 BLE auto-attendance (U1)](../diagrams/Fig%2010%20SD-2%20BLE%20auto-attendance%20%28U1%29.png)
>
> **Figure 10: SD-2: BLE auto-attendance \[U1\]**
>
> ![Fig 11 SD-3 Certificate issuance and verification](../diagrams/Fig%2011%20SD-3%20Certificate%20issuance%20and%20verification.png)
>
> **Figure 11: SD-3: Certificate issuance and verification \[U2\]**

### **3.2.5 Statecharts**

> The three objects with the most interesting life cycles are the event, the attendance record and the certificate.
>
> ![Fig 12 SC-1 Event lifecycle](../diagrams/Fig%2012%20SC-1%20Event%20lifecycle.png)
>
> **Figure 12: SC-1: Event lifecycle**
>
> ![Fig 13 SC-2 Attendance record lifecycle](../diagrams/Fig%2013%20SC-2%20Attendance%20record%20lifecycle.png)
>
> **Figure 13: SC-2: Attendance record lifecycle, including DWELLING \[U1\]**
>
> ![Fig 14 SC-3 Certificate lifecycle](../diagrams/Fig%2014%20SC-3%20Certificate%20lifecycle.png)
>
> **Figure 14: SC-3: Certificate lifecycle, including verification states \[U2\]**

## Design Rationale

> **Why this architecture?** The project is described as inputs → processing → outputs, with clear data stores. That fits Function-Oriented Design well, so the team chose layers with call-and-return control over a shared repository. Table 5 compares the choice with the alternatives considered.
>
> **Table 5: Architecture options**

| **Option**                                          | **Good**                                                                                                          | **Problem for e-Hadir**                                                                     | **Decision**                                          |
|-----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|-------------------------------------------------------|
| Layered + call-and-return over shared data (chosen) | Matches the DFDs and structure chart; easy to trace requirement → function → data; simple to build in a semester. | Shared database is a single point of failure; a table change can affect several subsystems. | Chosen. Risk reduced by the single-writer rule below. |
| Pipe-and-filter                                     | Good for one-way data transformation.                                                                             | Check-in, login and dashboard need interactive request/response, not a batch pipeline.      | Rejected.                                             |
| Object-oriented / microservices                     | Independent deployment and scaling.                                                                               | Too much infrastructure for a student prototype; belongs to other design groups.            | Rejected.                                             |
| Public blockchain for certificates                  | Strong public trust.                                                                                              | Cost, complexity, and not needed to show tamper-evidence.                                   | Replaced by a permissioned hash chain (A8).           |

> **Design principles applied** (Budgen 2003; Stevens et al. 1974; Parnas 1972):
>
> • **Cohesion:** each subsystem has one purpose (for example SS6 only deals with certificates). Functions inside it work on the same data.
>
> • **Coupling:** subsystems exchange simple data (IDs, results), not internal structures. SS4 never reads the ticket secret; it only asks SS3 whether a token is valid.
>
> • **Information hiding:** the token secret and the HMAC algorithm are hidden in SS3 (F3.3, F3.4); the hash-chain format is hidden in SS6 (F6.2). Changing either does not change other subsystems.
>
> • **Single writer per store:** each data store is written by one subsystem only (D1 by SS1, D2 by SS2, D3 by SS3, D4/D5 by SS4, D6 by SS5, D7 by SS7, D8 by SS8, D9 by SS6). Others read it.
>
> **Trade-offs.** The layered structure adds a call between layers, which costs a little speed, but check-in needs only one database read and one HMAC calculation, so this is acceptable. Using a lexicon for sentiment (A11) is less accurate than a trained model but keeps the design small and testable.
>
> **Risks tied to assumptions:** if hardware beacons or browser BLE support are not available (A4, A15), U1 can be demonstrated with a simulator that sends proximity reports to F4.2; if SSO is not available (A2), F1.1 can use a stub user list.

## DATA DESIGN

## Data Description

> The information the system must remember was found from the IPO inputs and the data stores of the DFDs. It is kept in **13 entities** that are stored in **9 logical data stores** (D1–D9), as listed in Table 6. The ERD (Figure 16) shows tables, keys and relationships; the class diagram (Figure 15) shows the same data as classes. Both are on the landscape pages that follow.
>
> **Table 6: Data stores and the subsystem that writes them**

| **Store** | **Name**              | **Tables / classes**            | **Written by** |
|-----------|-----------------------|---------------------------------|----------------|
| D1        | User Accounts         | USER_ACCOUNT                    | SS1            |
| D2        | Events                | EVENT                           | SS2            |
| D3        | Registrations         | REGISTRATION                    | SS3            |
| D4        | Attendance            | ATTENDANCE, CHECKIN_ATTEMPT     | SS4            |
| D5        | Beacons               | BEACON                          | SS4            |
| D6        | Merit & Portfolio     | MERIT_RECORD, STUDENT_PORTFOLIO | SS5            |
| D7        | Feedback              | FEEDBACK                        | SS7            |
| D8        | Budget & Claims       | BUDGET, VENDOR_CLAIM            | SS8            |
| D9        | Certificates & Ledger | CERTIFICATE, LEDGER_BLOCK       | SS6            |

### **Design decisions**

> • One **REGISTRATION** row links a student to an event. It owns the ticket secret that feeds the rolling QR token, so the secret is never shown to other subsystems.
>
> • One **ATTENDANCE** row per registration (unique), with status DWELLING / PRESENT / ABSENT and method QR / BLE. This keeps U1 inside the same table instead of a second attendance table.
>
> • **CHECKIN_ATTEMPT** logs every accepted or rejected scan or BLE report, so misuse can be traced.
>
> • **CERTIFICATE** has one row per valid attendance; **LEDGER_BLOCK** holds its block in the hash chain (previousHash, blockHash). Rows are only appended, never updated \[U2\].
>
> • **VENDOR_CLAIM** has no status column (A10). **BUDGET** balance is calculated, not stored, to avoid it going out of date.
>
> • **STUDENT_PORTFOLIO** stores the running total of merit points for fast display; it can be recomputed from MERIT_RECORD.

![Fig 15 Class diagram of persistent data](../diagrams/Fig%2015%20Class%20diagram%20of%20persistent%20data.jpg)

**Figure 15: Class diagram of persistent data**

![Fig 16 ERD](../diagrams/Fig%2016%20ERD.png)

**Figure 16: Entity-relationship diagram, key columns shown (full columns in 4.2)**

### **Class-to-table mapping and constraints**

> Each class maps to the table of the same name in capitals (for example Attendance → ATTENDANCE). Foreign keys follow the relationships in Figure 16. Important integrity rules:
>
> • UNIQUE(eventId, studentId) on REGISTRATION – one registration per student per event (A14).
>
> • UNIQUE(registrationId) on ATTENDANCE and UNIQUE(attendanceId) on CERTIFICATE.
>
> • Event status moves only along DRAFT → PENDING_APPROVAL → OPEN → ONGOING → CLOSED (REJECTED returns to DRAFT).
>
> • LEDGER_BLOCK.blockIndex is unique and increases by 1; previousHash of block n equals blockHash of block n−1.
>
> • Capacity: confirmed registrations of an event may not exceed EVENT.capacity.
>
> **Persistence.** A relational database (for example MySQL) is assumed. Multi-step changes (issue certificate, award merit points, record attendance) run inside one transaction so the stores never disagree.

## Data Dictionary

> The dictionary lists entities alphabetically, with their attributes. **PK** = primary key, **FK** = foreign key. Items marked \[U1\] or \[U2\] come from the upgrades.
>
> **ATTENDANCE \[U1\] – One attendance record per registration (QR or BLE).**

| **Attribute**  | **Type**                            | **Constraint** | **Description**                                                                                                      |
|----------------|-------------------------------------|----------------|----------------------------------------------------------------------------------------------------------------------|
| attendanceId   | INT                                 | PK             | Unique ID of the attendance record.                                                                                  |
| registrationId | INT                                 | FK, UNIQUE     | Registration that was checked in (one record per registration).                                                      |
| method         | ENUM('QR','BLE')                    | NOT NULL       | How attendance was captured. BLE is added by upgrade U1.                                                             |
| status         | ENUM('DWELLING','PRESENT','ABSENT') | NOT NULL       | DWELLING = beacon seen, waiting for dwell time (U1); PRESENT = confirmed; ABSENT = event closed before confirmation. |
| checkInTime    | DATETIME                            | NULL           | Time attendance was confirmed (empty while DWELLING).                                                                |
| beaconId       | INT                                 | FK, NULL       | Beacon that detected the student (BLE only). \[U1\]                                                                  |
| dwellSeconds   | INT                                 | DEFAULT 0      | Seconds the student has stayed in beacon range. \[U1\]                                                               |
| lastSeenTime   | DATETIME                            | NULL           | Time of the latest beacon sighting. \[U1\]                                                                           |
| scannedBy      | INT                                 | FK, NULL       | Organizer who scanned the QR code (QR only).                                                                         |

> **BEACON \[U1\] – A BLE beacon placed at the event venue.**

| **Attribute** | **Type**                  | **Constraint** | **Description**                                   |
|---------------|---------------------------|----------------|---------------------------------------------------|
| beaconId      | INT                       | PK             | Unique ID of the beacon record.                   |
| eventId       | INT                       | FK             | Event that uses this beacon.                      |
| uuid          | CHAR(36)                  | NOT NULL       | UUID broadcast by the beacon.                     |
| major         | SMALLINT                  | NOT NULL       | Major value broadcast by the beacon.              |
| minor         | SMALLINT                  | NOT NULL       | Minor value broadcast by the beacon.              |
| zoneLabel     | VARCHAR(50)               | NOT NULL       | Where the beacon is placed, e.g. 'Main entrance'. |
| status        | ENUM('ACTIVE','INACTIVE') | NOT NULL       | Only ACTIVE beacons are accepted.                 |

> **BUDGET – Allocated budget of one event.**

| **Attribute**   | **Type**      | **Constraint** | **Description**              |
|-----------------|---------------|----------------|------------------------------|
| budgetId        | INT           | PK             | Unique ID of the budget.     |
| eventId         | INT           | FK, UNIQUE     | Event the budget belongs to. |
| allocatedAmount | DECIMAL(10,2) | NOT NULL       | Allocated amount in MYR.     |
| updatedAt       | DATETIME      | NOT NULL       | Last update time.            |

> **CERTIFICATE \[U2\] – E-certificate issued for one valid attendance.**

| **Attribute**   | **Type**                 | **Constraint** | **Description**                                              |
|-----------------|--------------------------|----------------|--------------------------------------------------------------|
| certificateId   | INT                      | PK             | Unique ID of the certificate.                                |
| certificateCode | VARCHAR(20)              | UNIQUE         | Public code printed on the certificate, e.g. EH-2026-000123. |
| attendanceId    | INT                      | FK, UNIQUE     | Attendance that earned the certificate.                      |
| issuedAt        | DATETIME                 | NOT NULL       | Issue time.                                                  |
| status          | ENUM('PENDING','ISSUED') | NOT NULL       | PENDING until the hash block is appended, then ISSUED.       |

> **CHECKIN_ATTEMPT – Audit log of every check-in attempt, valid or rejected.**

| **Attribute**  | **Type**                                                                                                       | **Constraint** | **Description**                                              |
|----------------|----------------------------------------------------------------------------------------------------------------|----------------|--------------------------------------------------------------|
| attemptId      | INT                                                                                                            | PK             | Unique ID of the attempt.                                    |
| eventId        | INT                                                                                                            | FK             | Event the attempt was made for.                              |
| registrationId | INT                                                                                                            | FK, NULL       | Registration involved (empty if the payload was unreadable). |
| method         | ENUM('QR','BLE')                                                                                               | NOT NULL       | Check-in method used.                                        |
| result         | ENUM('VALID','INVALID_TOKEN','EXPIRED_TOKEN','NOT_REGISTERED','DUPLICATE','EVENT_NOT_ACTIVE','BEACON_INVALID') | NOT NULL       | Outcome of the attempt.                                      |
| attemptedAt    | DATETIME                                                                                                       | NOT NULL       | Time of the attempt.                                         |

> **EVENT \[U1\] – A campus event.**

| **Attribute** | **Type**                                                              | **Constraint** | **Description**                                                          |
|---------------|-----------------------------------------------------------------------|----------------|--------------------------------------------------------------------------|
| eventId       | INT                                                                   | PK             | Unique ID of the event.                                                  |
| organizerId   | INT                                                                   | FK             | Organizer who created the event.                                         |
| title         | VARCHAR(150)                                                          | NOT NULL       | Event title.                                                             |
| description   | TEXT                                                                  | NULL           | Event description.                                                       |
| venue         | VARCHAR(100)                                                          | NOT NULL       | Event venue.                                                             |
| startTime     | DATETIME                                                              | NOT NULL       | Start date and time.                                                     |
| endTime       | DATETIME                                                              | NOT NULL       | End date and time.                                                       |
| capacity      | INT                                                                   | NOT NULL       | Maximum number of registered participants.                               |
| meritPoints   | INT                                                                   | NOT NULL       | Merit points awarded for valid attendance.                               |
| dwellMinutes  | INT                                                                   | DEFAULT 5      | Minutes a student must stay in beacon range to be marked present. \[U1\] |
| status        | ENUM('DRAFT','PENDING_APPROVAL','REJECTED','OPEN','ONGOING','CLOSED') | NOT NULL       | Event lifecycle state.                                                   |
| approvedBy    | INT                                                                   | FK, NULL       | Admin who approved the event.                                            |

> **FEEDBACK – Feedback given by one attendee.**

| **Attribute**  | **Type**                              | **Constraint** | **Description**                                             |
|----------------|---------------------------------------|----------------|-------------------------------------------------------------|
| feedbackId     | INT                                   | PK             | Unique ID of the feedback.                                  |
| registrationId | INT                                   | FK, UNIQUE     | Registration that gave the feedback (one per registration). |
| rating         | TINYINT                               | 1 to 5         | Star rating.                                                |
| comment        | TEXT                                  | NULL           | Free-text comment.                                          |
| sentimentScore | DECIMAL(4,2)                          | NULL           | Combined sentiment score from -1.00 to +1.00.               |
| sentimentLabel | ENUM('POSITIVE','NEUTRAL','NEGATIVE') | NULL           | Sentiment class.                                            |
| submittedAt    | DATETIME                              | NOT NULL       | Submission time.                                            |

> **LEDGER_BLOCK \[U2\] – One block of the append-only hash chain that protects certificates.**

| **Attribute** | **Type** | **Constraint** | **Description**                                          |
|---------------|----------|----------------|----------------------------------------------------------|
| blockIndex    | INT      | PK             | Position in the chain, starting at 1.                    |
| certificateId | INT      | FK, UNIQUE     | Certificate sealed in this block.                        |
| previousHash  | CHAR(64) | NOT NULL       | Block hash of the previous block (64 zeros for block 1). |
| blockHash     | CHAR(64) | UNIQUE         | SHA-256 verification hash of this block.                 |
| createdAt     | DATETIME | NOT NULL       | Time the block was appended.                             |

> **MERIT_RECORD – Merit points awarded for one attendance.**

| **Attribute** | **Type** | **Constraint** | **Description**                                            |
|---------------|----------|----------------|------------------------------------------------------------|
| meritId       | INT      | PK             | Unique ID of the merit record.                             |
| attendanceId  | INT      | FK, UNIQUE     | Attendance that earned the points (prevents double award). |
| points        | INT      | NOT NULL       | Merit points awarded.                                      |
| awardedAt     | DATETIME | NOT NULL       | Time the points were awarded.                              |

> **REGISTRATION – A student's booking for an event, with the secret used for the QR token.**

| **Attribute**  | **Type**                      | **Constraint** | **Description**                                                               |
|----------------|-------------------------------|----------------|-------------------------------------------------------------------------------|
| registrationId | INT                           | PK             | Unique ID of the registration.                                                |
| eventId        | INT                           | FK             | Event booked.                                                                 |
| studentId      | INT                           | FK             | Student who booked (unique together with eventId).                            |
| registeredAt   | DATETIME                      | NOT NULL       | Booking time.                                                                 |
| status         | ENUM('CONFIRMED','CANCELLED') | NOT NULL       | Booking state.                                                                |
| ticketSecret   | VARBINARY(32)                 | NOT NULL       | Random secret key used to compute the rolling QR token. Never shown to users. |

> **STUDENT_PORTFOLIO – Cached merit totals shown in the student e-Portfolio.**

| **Attribute**    | **Type** | **Constraint** | **Description**                 |
|------------------|----------|----------------|---------------------------------|
| portfolioId      | INT      | PK             | Unique ID of the portfolio.     |
| studentId        | INT      | FK, UNIQUE     | Student who owns the portfolio. |
| totalMeritPoints | INT      | DEFAULT 0      | Sum of all merit points earned. |
| eventsAttended   | INT      | DEFAULT 0      | Number of events attended.      |
| updatedAt        | DATETIME | NOT NULL       | Last update time.               |

> **USER_ACCOUNT – A student, organizer or admin account.**

| **Attribute** | **Type**                            | **Constraint** | **Description**                             |
|---------------|-------------------------------------|----------------|---------------------------------------------|
| userId        | INT                                 | PK             | Unique ID of the account.                   |
| identityNo    | VARCHAR(20)                         | UNIQUE         | Matric number (student) or staff number.    |
| fullName      | VARCHAR(100)                        | NOT NULL       | Full name.                                  |
| email         | VARCHAR(100)                        | NOT NULL       | Email address.                              |
| role          | ENUM('STUDENT','ORGANIZER','ADMIN') | NOT NULL       | Role of the account (one role per account). |
| faculty       | VARCHAR(100)                        | NULL           | Faculty or department.                      |
| status        | ENUM('ACTIVE','INACTIVE')           | NOT NULL       | Account state.                              |

> **VENDOR_CLAIM – A vendor claim charged against an event budget.**

| **Attribute** | **Type**      | **Constraint** | **Description**                 |
|---------------|---------------|----------------|---------------------------------|
| claimId       | INT           | PK             | Unique ID of the claim.         |
| budgetId      | INT           | FK             | Budget the claim is charged to. |
| vendorName    | VARCHAR(100)  | NOT NULL       | Vendor name.                    |
| description   | VARCHAR(255)  | NULL           | What was bought or hired.       |
| amount        | DECIMAL(10,2) | \> 0           | Claim amount in MYR.            |
| claimDate     | DATE          | NOT NULL       | Date of the claim.              |
| receiptRef    | VARCHAR(50)   | NULL           | Receipt or invoice reference.   |

### **Transient data items (passed between functions, not stored)**

> **Table 7: Transient data items**

| **Name**           | **Structure**                                                                                                          | **Purpose**                                                |
|--------------------|------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|
| AttendanceSummary  | Record {presentCount: INT, absentCount: INT}                                                                           | Counts returned when attendance is finalised.              |
| BudgetSummary      | Record {allocated: DECIMAL, totalClaims: DECIMAL, balance: DECIMAL, status: WITHIN_BUDGET \| OVER_BUDGET \| NO_BUDGET} | Budget figures shown to the organizer.                     |
| CheckinResult      | Record {outcome: ACCEPTED \| REJECTED \| PENDING, reason: VARCHAR, studentName: VARCHAR, remainingSeconds: INT}        | Answer sent back to the scanner or the student's web page. |
| EvaluationSummary  | Record {responseRate: DECIMAL, avgRating: DECIMAL, positivePct: DECIMAL, neutralPct: DECIMAL, negativePct: DECIMAL}    | Aggregated feedback result for an event.                   |
| LiveStats          | Record {registered: INT, checkedIn: INT, percent: DECIMAL, latest: List}                                               | Live counter data for the dashboard.                       |
| ProximityReport    | Record {registrationId: INT, uuid: CHAR(36), major: SMALLINT, minor: SMALLINT, rssi: INT, reportedAt: DATETIME}        | Beacon sighting sent by the student's web page. \[U1\]     |
| QRPayload          | Record {registrationId: INT, timeStep: BIGINT, token: CHAR(8)}                                                         | Content encoded in the rolling QR code.                    |
| Session            | Record {userId: INT, role: VARCHAR, expiry: DATETIME}                                                                  | Login session created by SS1.                              |
| SentimentResult    | Record {score: DECIMAL(4,2), label: POSITIVE \| NEUTRAL \| NEGATIVE}                                                   | Output of the sentiment analysis.                          |
| Transcript         | Record {totalMeritPoints: INT, eventsAttended: INT, entries: List of {title, date, points}}                            | Data of the e-Portfolio screen.                            |
| VerificationResult | Record {valid: BOOLEAN, reason: VALID \| NOT_FOUND \| TAMPERED \| CHAIN_BROKEN, studentName, eventTitle, issuedAt}     | Answer of the public verification page. \[U2\]             |

### **Functions in alphabetical order**

> **Table 8: Function interfaces**

| **Function**            | **ID** | **Parameters**                                                                                          | **Returns**                             |
|-------------------------|--------|---------------------------------------------------------------------------------------------------------|-----------------------------------------|
| AnalyseSentiment        | F7.2   | feedbackId                                                                                              | SentimentResult                         |
| AuthenticateUser        | F1.1   | identityNo, password                                                                                    | Session \| AuthError                    |
| AuthoriseAccess         | F1.2   | session, allowedRoles                                                                                   | ALLOW \| DENY                           |
| AwardMeritPoints        | F5.2   | attendanceId, points                                                                                    | meritId \| NULL                         |
| BrowseEventCatalogue    | F2.3   | keyword, fromDate, toDate                                                                               | List of EventSummary                    |
| CalculateBudgetBalance  | F8.3   | eventId                                                                                                 | BudgetSummary                           |
| CalculateMeritPoints    | F5.1   | attendanceId                                                                                            | points                                  |
| CloseEvent              | F2.4   | organizerId, eventId                                                                                    | AttendanceSummary \| StateError         |
| CompileTranscript       | F5.3   | studentId                                                                                               | Transcript                              |
| ComputeVerificationHash | F6.2   | certificateId                                                                                           | blockHash                               |
| CreateEvent             | F2.1   | organizerId, title, description, venue, startTime, endTime, capacity, meritPoints, dwellMinutes, submit | eventId \| ValidationError              |
| DisplayLiveAttendance   | F9.1   | eventId                                                                                                 | LiveStats                               |
| FinaliseAttendance      | F4.5   | eventId                                                                                                 | AttendanceSummary                       |
| GenerateCertificate     | F6.1   | attendanceId                                                                                            | certificateCode \| CertificateError     |
| GenerateEventReport     | F9.2   | eventId, reportType                                                                                     | ReportDocument \| ReportError           |
| GenerateRollingToken    | F3.3   | registrationId, now                                                                                     | QRPayload \| TokenError                 |
| IssueTicket             | F3.2   | registrationId                                                                                          | Ticket \| TicketError                   |
| RecordAttendance        | F4.3   | registrationId, method, beaconId, scannerId                                                             | attendanceId                            |
| RecordBudget            | F8.1   | organizerId, eventId, allocatedAmount                                                                   | budgetId \| AccessDenied                |
| RegisterEventBeacon     | F4.4   | organizerId, eventId, uuid, major, minor, zoneLabel                                                     | beaconId \| StateError                  |
| RegisterStudent         | F3.1   | studentId, eventId                                                                                      | registrationId \| RegistrationError     |
| RenderCertificate       | F6.4   | certificateCode, session                                                                                | CertificateDocument \| CertificateError |
| ReviewEvent             | F2.2   | adminId, eventId, decision, remark                                                                      | EventStatus \| StateError               |
| SubmitFeedback          | F7.1   | registrationId, rating, comment                                                                         | feedbackId \| FeedbackError             |
| SubmitVendorClaim       | F8.2   | organizerId, budgetId, vendorName, description, amount, claimDate, receiptRef                           | ClaimResult \| ValidationError          |
| SummariseEvaluation     | F7.3   | eventId                                                                                                 | EvaluationSummary                       |
| ValidateBLEPresence     | F4.2   | report (ProximityReport)                                                                                | CheckinResult                           |
| ValidateQRCheckIn       | F4.1   | payload, eventId, scannerId                                                                             | CheckinResult                           |
| VerifyCertificate       | F6.3   | certificateCode                                                                                         | VerificationResult                      |
| VerifyRollingToken      | F3.4   | registrationId, timeStep, token, now                                                                    | VALID \| EXPIRED \| INVALID             |

## COMPONENT DESIGN

The PDL (process design language / structured pseudocode) for every function, with the constants table, is in [Procedural-Design-PDL.md](Procedural-Design-PDL.md).

## HUMAN INTERFACE DESIGN

## Overview of User Interface

> e-Hadir has **14 screens** in a responsive web interface (Table 10). Students mostly use phones; organizers use a phone at the door (QR scanner) and a laptop for management; admins use a laptop.
>
> **Table 10: Screens by role**

| **Role**      | **Screens** | **Main tasks**                                                                                                                                             |
|---------------|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Student       | SCR-01–07   | Log in, find and register for events, show ticket QR, see BLE check-in status \[U1\], view merit e-Portfolio, give feedback, download certificates \[U2\]. |
| Organizer     | SCR-08–11   | Create event and beacons \[U1\], scan QR, watch live attendance and close the event, manage budget and claims.                                             |
| Faculty admin | SCR-12–13   | Approve events and view reports.                                                                                                                           |
| Public        | SCR-14      | Verify a certificate by code \[U2\].                                                                                                                       |

> **Navigation.** After login (SCR-01) each role sees a home page with its own menu. A student moves SCR-02 → register → SCR-03 (ticket). An organizer moves SCR-08 → wait for approval → SCR-09/SCR-10 on event day → SCR-11. The verify page SCR-14 needs no login.
>
> **What is real and what is simulated in the prototype.** The prototype runs the real rules from Section 5.0: the rolling QR token (HMAC-SHA256, 30 s step), the BLE dwell rule, the SHA-256 certificate hash chain and the role access check. The QR code on SCR-03 is real and the QR scanner (SCR-09) can read it with the phone camera. The following are simulated because they need a server or hardware that a design prototype does not have: Bluetooth beacons (a button on SCR-04 stands in for the phone and beacon; see A15), the UTHM SSO login (a demo account list, A2), the server and database (data is kept in the page and resets on reload, so live data is not shared between two devices), and e-mail or push notification. For the two-phone demo, both phones use fixed demo secrets so that a ticket shown on one phone is accepted by the scanner on the other; in the real system each ticket secret is random and stays on the server.
>
> **Feedback to the user.** Every action shows a clear message: ACCEPTED or REJECTED with a reason after a scan; DWELLING with minutes left for BLE; VALID, TAMPERED or NOT FOUND for certificate checks.

## Screen Images

> The screens below are screenshots of the clickable prototype (link and demo accounts in Appendix D). Each screen shows the same objects that are listed in 6.3. Amber marks U1 and U2 screens.
>
> ![](media/image18.png)
>
> **Figure 17: SCR-01 Login**
>
> ![](media/image19.png)
>
> **Figure 18: SCR-02 Event Catalogue & Details**
>
> ![](media/image20.png)
>
> **Figure 19: SCR-03 My Ticket (rolling QR)**
>
> ![](media/image21.png)
>
> **Figure 20: SCR-04 BLE Auto Check-in Status \[U1\]**
>
> ![](media/image22.png)
>
> **Figure 21: SCR-05 e-Portfolio & Merit Points**
>
> ![](media/image23.png)
>
> **Figure 22: SCR-06 Feedback Form**
>
> ![](media/image24.png)
>
> **Figure 23: SCR-07 My Certificates \[U2\]**
>
> ![](media/image25.png)
>
> **Figure 24: SCR-08 Create Event & Beacons \[U1\]**
>
> ![](media/image26.png)
>
> **Figure 25: SCR-09 QR Scanner**
>
> ![](media/image27.png)
>
> **Figure 26: SCR-10 Live Attendance Dashboard**
>
> ![](media/image28.png)
>
> **Figure 27: SCR-11 Budget & Claims**
>
> ![](media/image29.png)
>
> **Figure 28: SCR-12 Event Approval Queue**
>
> ![](media/image30.png)
>
> **Figure 29: SCR-13 Event Reports**
>
> ![](media/image31.png)
>
> **Figure 30: SCR-14 Verify Certificate \[U2\]**

## Screen Objects and Actions

> **Screen objects and the actions linked to them**

| **Screen**                             | **Object**    | **Content**                                               | **Action / function**                               |
|----------------------------------------|---------------|-----------------------------------------------------------|-----------------------------------------------------|
| SCR-01 Login                           | Text box      | UTHM ID                                                   | Type matric / staff no.                             |
|                                        | Password box  | Password                                                  | Type password                                       |
|                                        | Button        | Log in                                                    | F1.1 AuthenticateUser; opens home page for the role |
|                                        | Message       | Error text                                                | Shown when login fails                              |
| SCR-02 Event Catalogue & Details       | Search box    | Keyword                                                   | F2.3 BrowseEventCatalogue                           |
|                                        | List          | Open events                                               | Select an event                                     |
|                                        | Detail panel  | Title, venue, time, seats, merit points                   | Read only                                           |
|                                        | Button        | Register                                                  | F3.1 RegisterStudent; disabled when full            |
| SCR-03 My Ticket (rolling QR)          | Panel         | Event name and student name                               | Read only                                           |
|                                        | QR image      | Rolling QR (refresh every 30 s)                           | F3.3 GenerateRollingToken                           |
|                                        | Label         | Seconds left                                              | Counts down                                         |
| SCR-04 BLE Auto Check-in Status \[U1\] | Status badge  | Not detected / DWELLING / PRESENT                         | F4.2 ValidateBLEPresence                            |
|                                        | Progress bar  | Dwell minutes done / needed                               | Updates on each report                              |
|                                        | Label         | Beacon zone                                               | Read only                                           |
| SCR-05 e-Portfolio & Merit Points      | Counter       | Total merit points                                        | F5.3 CompileTranscript                              |
|                                        | Table         | Event, date, points                                       | Sort by date                                        |
|                                        | Button        | Download transcript                                       | Export list                                         |
| SCR-06 Feedback Form                   | Stars         | Rating 1-5                                                | Choose rating                                       |
|                                        | Text area     | Comment                                                   | Type comment                                        |
|                                        | Button        | Submit                                                    | F7.1 SubmitFeedback; one per event                  |
| SCR-07 My Certificates \[U2\]          | List          | My certificates                                           | Select one                                          |
|                                        | Preview       | Certificate with verification QR                          | F6.4 RenderCertificate                              |
|                                        | Button        | Download PDF                                              | Save file                                           |
| SCR-08 Create Event & Beacons \[U1\]   | Form          | Title, venue, time, capacity, merit points, dwell minutes | F2.1 CreateEvent                                    |
|                                        | Table         | Beacons (UUID, major, minor, zone)                        | F4.4 RegisterEventBeacon                            |
|                                        | Button        | Submit for approval                                       | Status becomes PENDING_APPROVAL                     |
| SCR-09 QR Scanner                      | Camera view   | QR scanner                                                | Scan student QR                                     |
|                                        | Result banner | ACCEPTED / REJECTED                                       | F4.1 ValidateQRCheckIn                              |
|                                        | Counter       | Checked in so far                                         | Updates after each scan                             |
| SCR-10 Live Attendance Dashboard       | Counter       | Present / registered                                      | F9.1 DisplayLiveAttendance                          |
|                                        | Chart         | Check-ins over time                                       | Auto refresh                                        |
|                                        | Button        | Close event                                               | F2.4 CloseEvent, F4.5 FinaliseAttendance            |
| SCR-11 Budget & Claims                 | Form          | Allocated budget                                          | F8.1 RecordBudget                                   |
|                                        | Form          | Vendor, amount, date                                      | F8.2 SubmitVendorClaim                              |
|                                        | Label         | Balance                                                   | F8.3 CalculateBudgetBalance                         |
| SCR-12 Event Approval Queue            | Table         | Pending events                                            | Select an event                                     |
|                                        | Detail panel  | Event details                                             | Read only                                           |
|                                        | Buttons       | Approve / Reject                                          | F2.2 ReviewEvent                                    |
| SCR-13 Event Reports                   | Dropdown      | Event                                                     | Choose event                                        |
|                                        | Panel         | Attendance, feedback, budget summary                      | F9.2 GenerateEventReport; F7.3 SummariseEvaluation  |
|                                        | Button        | Export report                                             | Save file                                           |
| SCR-14 Verify Certificate \[U2\]       | Text box      | Certificate code                                          | Type or scan code                                   |
|                                        | Button        | Verify                                                    | F6.3 VerifyCertificate                              |
|                                        | Result panel  | VALID / TAMPERED / NOT FOUND                              | Shows owner, event, date when valid                 |

## REQUIREMENTS MATRIX

> There is no separate user requirements document, so the 20 functional requirements were derived from the IPO specification and the baseline case (A12). Table 11 traces each requirement to functions, data entities and screens. Every function, entity and screen appears at least once.
>
> **Table 11: Requirements traceability matrix**

<table style="width:100%;">
<colgroup>
<col style="width: 7%" />
<col style="width: 34%" />
<col style="width: 18%" />
<col style="width: 22%" />
<col style="width: 16%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>FR</strong></th>
<th><strong>Requirement</strong></th>
<th><strong>Functions</strong></th>
<th><strong>Data</strong></th>
<th><strong>Screens</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>FR-01</td>
<td>Users log in with their UTHM account and can only use functions allowed for their role.</td>
<td>F1.1, F1.2</td>
<td>USER_ACCOUNT</td>
<td>SCR-01</td>
</tr>
<tr class="even">
<td>FR-02</td>
<td>Organizer creates an event (title, venue, time, capacity, merit points) and submits it for approval.</td>
<td>F2.1</td>
<td><p>EVENT</p>
<p>USER_ACCOUNT</p></td>
<td>SCR-08</td>
</tr>
<tr class="odd">
<td>FR-03</td>
<td>Admin approves or rejects a submitted event.</td>
<td>F2.2</td>
<td>EVENT</td>
<td>SCR-12</td>
</tr>
<tr class="even">
<td>FR-04</td>
<td>Student discovers open events in a searchable catalogue.</td>
<td>F2.3</td>
<td>EVENT</td>
<td>SCR-02</td>
</tr>
<tr class="odd">
<td>FR-05</td>
<td>Student registers for an event; the system enforces capacity and one booking per student.</td>
<td>F3.1</td>
<td><p>REGISTRATION</p>
<p>EVENT</p></td>
<td>SCR-02</td>
</tr>
<tr class="even">
<td>FR-06</td>
<td>System issues an instant digital registration ticket.</td>
<td>F3.2</td>
<td><p>REGISTRATION</p>
<p>EVENT</p>
<p>USER_ACCOUNT</p></td>
<td>SCR-03</td>
</tr>
<tr class="odd">
<td>FR-07</td>
<td>System generates a dynamic QR code with a rolling, time-based security hash.</td>
<td>F3.3, F3.4</td>
<td>REGISTRATION</td>
<td>SCR-03</td>
</tr>
<tr class="even">
<td>FR-08</td>
<td>Organizer scans the QR code; the system validates it in real time against the registered list and rejects invalid, expired or duplicate scans.</td>
<td>F4.1, F4.3</td>
<td><p>REGISTRATION</p>
<p>ATTENDANCE</p>
<p>CHECKIN_ATTEMPT</p></td>
<td>SCR-09</td>
</tr>
<tr class="odd">
<td><p>FR-09</p>
<p>[U1]</p></td>
<td>Beacons detect students' phones inside an indoor venue and mark attendance automatically after the dwell time.</td>
<td>F4.2, F4.3, F4.4</td>
<td><p>BEACON</p>
<p>ATTENDANCE</p>
<p>CHECKIN_ATTEMPT</p>
<p>REGISTRATION</p>
<p>EVENT</p></td>
<td>SCR-04, SCR-08</td>
</tr>
<tr class="even">
<td>FR-10</td>
<td>Organizer sees a live check-in counter and attendance dashboard.</td>
<td>F9.1</td>
<td><p>ATTENDANCE</p>
<p>REGISTRATION</p></td>
<td>SCR-10</td>
</tr>
<tr class="odd">
<td>FR-11</td>
<td>System automatically calculates and awards merit points after valid attendance (once per attendance).</td>
<td>F5.1, F5.2</td>
<td><p>MERIT_RECORD</p>
<p>STUDENT_PORTFOLIO</p>
<p>ATTENDANCE</p>
<p>EVENT</p></td>
<td>SCR-05</td>
</tr>
<tr class="even">
<td>FR-12</td>
<td>Student views an e-Portfolio / transcript updated with earned merit points.</td>
<td>F5.3</td>
<td><p>STUDENT_PORTFOLIO</p>
<p>MERIT_RECORD</p></td>
<td>SCR-05</td>
</tr>
<tr class="odd">
<td>FR-13</td>
<td>Participant submits an event feedback survey after attending.</td>
<td>F7.1</td>
<td><p>FEEDBACK</p>
<p>REGISTRATION</p>
<p>ATTENDANCE</p></td>
<td>SCR-06</td>
</tr>
<tr class="even">
<td>FR-14</td>
<td>System analyses feedback sentiment and summarises the event evaluation.</td>
<td>F7.2, F7.3</td>
<td>FEEDBACK</td>
<td>SCR-13</td>
</tr>
<tr class="odd">
<td>FR-15</td>
<td>Organizer records the event budget and vendor claims.</td>
<td>F8.1, F8.2</td>
<td><p>BUDGET</p>
<p>VENDOR_CLAIM</p></td>
<td>SCR-11</td>
</tr>
<tr class="even">
<td>FR-16</td>
<td>System tracks claims against the allocated budget and calculates the balance.</td>
<td>F8.3</td>
<td><p>BUDGET</p>
<p>VENDOR_CLAIM</p></td>
<td>SCR-11</td>
</tr>
<tr class="odd">
<td>FR-17</td>
<td>Organizer closes the event; the system finalises attendance and triggers certificate issuing.</td>
<td>F2.4, F4.5</td>
<td><p>EVENT</p>
<p>ATTENDANCE</p></td>
<td>SCR-10</td>
</tr>
<tr class="even">
<td><p>FR-18</p>
<p>[U2]</p></td>
<td>System automatically generates an e-certificate with a unique verification hash for each valid attendance.</td>
<td>F6.1, F6.2, F6.4</td>
<td><p>CERTIFICATE</p>
<p>LEDGER_BLOCK</p>
<p>ATTENDANCE</p></td>
<td>SCR-07</td>
</tr>
<tr class="odd">
<td><p>FR-19</p>
<p>[U2]</p></td>
<td>Anyone can verify a certificate is authentic using its certificate code.</td>
<td>F6.3</td>
<td><p>CERTIFICATE</p>
<p>LEDGER_BLOCK</p></td>
<td>SCR-14</td>
</tr>
<tr class="even">
<td>FR-20</td>
<td>Organizer and admin export the event evaluation summary and the budget balance report.</td>
<td>F9.2</td>
<td><p>FEEDBACK</p>
<p>BUDGET</p>
<p>VENDOR_CLAIM</p>
<p>ATTENDANCE</p></td>
<td>SCR-13</td>
</tr>
</tbody>
</table>

## APPENDICES

### **Appendix A – Worked example of the rolling QR token**

> Example only (values computed with Python hashlib/hmac). Ticket secret = a3f1c9e07b2d4a58; registrationId = 1042; time = 1763190000; timeStep = floor(1763190000 / 30) = 58773000.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p>mac = HMAC_SHA256("a3f1c9e07b2d4a58", "1042:58773000")</p>
<p>= cae34566a50872b01578e992090e74ba1b529e4b7fea60351c25756a74215345</p>
<p>token = first 8 hex characters = cae34566</p>
<p>QR = {registrationId: 1042, timeStep: 58773000, token: cae34566}</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

> The next 30-second window gives timeStep 58773001 and a different token, so a copied QR image stops working after at most about 60 seconds (current window ± 1).

### **Appendix B – Worked example of the certificate hash chain \[U2\]**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Block 1 content = EH-2026-000017|AI230001|12|2026-11-14T10:00:00Z|0000000000000000000000000000000000000000000000000000000000000000</p>
<p>blockHash = 79157b725dcaa7256eeeedc3d624c850dcfdab124fd736ecc48cf2809f917fd5</p>
<p>Block 2 content = EH-2026-000018|AI230002|12|2026-11-14T10:00:01Z|&lt;hash of block 1&gt;</p>
<p>blockHash = 1567859e12d600db7a52d62657f045c2fce4829842a9a65dd32ee1ab49d4d86a</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

> If someone edits block 1 (for example changes the student number), its hash changes, so block 2's stored previousHash no longer matches and VerifyCertificate (F6.3) reports TAMPERED. The matric numbers above are examples only.

### **Appendix C – Test scenarios derived from the design**

> **Table 12: Test scenarios**

| **ID** | **Scenario**                                        | **Expected result**                                    |
|--------|-----------------------------------------------------|--------------------------------------------------------|
| T1     | Scan a valid QR within its 30 s window.             | ACCEPTED; attendance PRESENT; merit points added once. |
| T2     | Scan the same student's QR again.                   | REJECTED (already checked in); no second merit record. |
| T3     | Scan a screenshot after 2 minutes.                  | REJECTED (expired).                                    |
| T4     | Register when the event is full.                    | Registration refused.                                  |
| T5     | BLE report with RSSI -90 dBm.                       | Ignored; no dwell time added.                          |
| T6     | BLE reports for 5 min with gaps under 120 s \[U1\]. | Status DWELLING then PRESENT; merit awarded.           |
| T7     | BLE gap over 120 s \[U1\].                          | Dwell count restarts.                                  |
| T8     | Event closed while a student is DWELLING.           | Status becomes ABSENT; no merit points.                |
| T9     | Close event with 3 PRESENT students \[U2\].         | 3 certificates ISSUED, 3 blocks appended in order.     |
| T10    | Verify a genuine certificate code.                  | VALID with owner and event.                            |
| T11    | Edit a stored block and verify \[U2\].              | TAMPERED.                                              |
| T12    | Student opens an organizer screen.                  | Access denied (F1.2).                                  |

### **Appendix D – Model files**

> Prototype link: https://prismatic-cat-7bfd60.netlify.app. The interactive prototype is a single web page (HTML) that can also be installed on a phone home screen (PWA) and uses the phone camera for scanning; it has demo accounts AI240024 (student), ORG001 (organizer) and ADM001 (admin); the password is demo. The diagrams in this document were drawn in Visual Paradigm and are submitted together with the .vpp model file; the figure numbers here match the diagram names in the model.

---

## Chapter 9: Software Design Documentation (to be written)

### 9.1 Process Design Language (PDL)
See [Procedural-Design-PDL.md](Procedural-Design-PDL.md).

### 9.2 Design Document Structure (Multi-View Architecture)
Logical view, process view, development view, physical view and scenarios (+1): _to be written._

### 9.3 Design Document Process
How this SDD is maintained (walkthroughs, SQA audits, Git workflow): _to be written._
