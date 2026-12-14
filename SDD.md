# Smart Campus Event Management & Attendance Tracking System (e-Hadir)
## Software Design Document (SDD) – BIK20303 / BIE20203 Group 1 (Function-Oriented Design)

**Status:** Living document. This Markdown file is the working copy of the SDD. The submitted report draft is kept in [`archive/`](archive/).

| Member | Matric No. |
|---|---|
| Khishen Rao Subramaniam | AI240024 |
| Tuan Mohamad Irfan bin Tuan Mohamad Rahim | AI240052 |
| Shafiu Abdul-Alim Muhammad | AI230216 |

---

## Chapter 9: Software Design Documentation

### 9.1 Process Design Language (PDL)
_Structured pseudocode for the key e-Hadir functions (e.g. F4.1 ValidateQRCheckIn, F4.2 ValidateBLEPresence, F6.2 ComputeVerificationHash), using capitalised keywords (IF, THEN, WHILE, DO)._

### Module: User Login – F1.1 AuthenticateUser (PDL)
**Author:** Tuan Mohamad Irfan (AI240052)  
**Traces to:** FR-01, screen SCR-01 (Login), F1.2 AuthoriseAccess

```text
PROCEDURE AuthenticateUser(identityNo, password)
    INPUT:  identityNo (String: UTHM matric or staff number), password (String)
    OUTPUT: Session (userId, role, expiry) OR ErrorMessage

    CONSTANT MAX_FAILED_ATTEMPTS <- 3
    CONSTANT MAX_SSO_RETRIES     <- 3
    CONSTANT SESSION_HOURS       <- 8

    IF identityNo IS EMPTY OR password IS EMPTY THEN
        RETURN "Error: ID and password are required"
    END IF

    userRecord <- QueryUserAccount(identityNo)
    IF userRecord EXISTS AND userRecord.status = LOCKED THEN
        RETURN "Error: Account locked. Contact the faculty admin"
    END IF

    // Verify the password with UTHM SSO; retry only if SSO does not respond
    retries <- 0
    result  <- NO_RESPONSE
    WHILE result = NO_RESPONSE AND retries < MAX_SSO_RETRIES DO
        result  <- SSO.VerifyCredentials(identityNo, password)
        retries <- retries + 1
    END WHILE

    IF result = NO_RESPONSE THEN
        RETURN "Error: Login service unavailable. Try again later"
    END IF

    IF result.success = FALSE THEN
        IF userRecord EXISTS THEN
            userRecord.failedAttempts <- userRecord.failedAttempts + 1
            IF userRecord.failedAttempts >= MAX_FAILED_ATTEMPTS THEN
                userRecord.status <- LOCKED
            END IF
            SaveUserAccount(userRecord)
        END IF
        RETURN "Error: Invalid ID or password"
    END IF

    IF userRecord NOT FOUND THEN
        userRecord <- CreateUserAccount(result.profile)   // first login: role from SSO profile
    END IF

    IF userRecord.status = INACTIVE THEN
        RETURN "Error: Account is inactive"
    END IF

    userRecord.failedAttempts <- 0
    SaveUserAccount(userRecord)
    session <- CreateSession(userRecord.userId, userRecord.role, NOW + SESSION_HOURS)
    RETURN session
END PROCEDURE
```

### 9.2 Design Document Structure (Multi-View Architecture)
_Organising the e-Hadir architecture with the 4+1 View Model (and C4 where useful)._

#### 9.2.1 Logical View
_To be written._

#### 9.2.2 Process View
_To be written._

#### 9.2.3 Development View
_To be written._

#### 9.2.4 Physical View
_To be written._

#### 9.2.5 Scenarios (+1)
_To be written._

### 9.3 Design Document Process
_How this SDD is maintained as living documentation: walkthroughs, SQA audits and the Git workflow (branches, pull requests, peer review)._

_To be written._
