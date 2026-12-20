# BlockVault — System Requirements and Institutional Workflow Design

## 1. Project Information

| Parameter | Details |
|---|---|
| Project Name | BlockVault |
| Project Title | Blockchain-Based Institutional Certificate Generation, Verification and PDF Forensics System |
| Institute | Dr. Panjabrao Deshmukh Polytechnic, Amravati |
| Group | G02 |
| Project Guide | Shri R. H. Rathod |
| Week | 01 |
| Milestone | M1 — Project Selection and Problem Definition |
| Contribution | Requirements Engineering and Institutional Workflow Design |
| Project Status | Planning and Requirements Analysis |

## 2. Introduction

BlockVault is a proposed blockchain-based institutional certificate management system designed to streamline event certificate generation, institutional approval, distribution, verification and document integrity analysis.

The system aims to address limitations associated with manually generated certificates, fragmented approval processes, unauthorized document modifications and unreliable certificate verification mechanisms.

This document defines the preliminary functional requirements, non-functional requirements, institutional roles, access permissions, business rules and proposed system workflows.

All requirements represent planned functionality rather than implemented or tested features.

## 3. Objectives of Requirements Engineering

- Identify institutional stakeholders and their responsibilities.
- Define functional and non-functional system requirements.
- Establish role-based access control.
- Design a structured institutional approval workflow.
- Define certificate generation and blockchain registration requirements.
- Establish public certificate verification requirements.
- Identify privacy, security and performance constraints.
- Prepare preliminary acceptance criteria.
- Establish a foundation for subsequent system design and implementation.

## 4. System Scope

### 4.1 In Scope

- Institutional user authentication.
- Role-based access control.
- Event certificate batch creation.
- CSV-based student data submission.
- Department-level certificate approval.
- Principal-level certificate approval.
- Automated PDF certificate generation.
- Institutional visual signature placement.
- QR-based certificate verification.
- SHA-256 document integrity hashing.
- Blockchain-based certificate registration.
- Persistent off-chain certificate storage.
- Student certificate dashboard.
- Certificate downloading and revocation.
- Public certificate verification.
- Uploaded certificate integrity verification.
- Authenticated external PDF forensic analysis.
- Institutional audit logging.

### 4.2 Out of Scope

- Academic degree issuance across multiple universities.
- Cryptocurrency trading or financial transactions.
- Production blockchain deployment during preliminary development.
- Definitive AI-generated document classification.
- Guaranteed identification of all document forgery techniques.
- Replacement of legally recognized cryptographic digital signatures.
- Public access to institutional management dashboards.

## 5. Stakeholder Identification

| Stakeholder | Responsibility |
|---|---|
| Event Coordinator | Creates and submits certificate batches |
| Head of Department | Reviews department-level certificate batches |
| Principal | Performs final institutional approval |
| Student | Accesses and downloads issued certificates |
| Public Verifier | Verifies certificate authenticity and integrity |
| System Administrator | Maintains system infrastructure and user configuration |
| Project Development Team | Designs, implements and tests the application |
| Project Guide | Reviews academic and technical progress |

System administration is considered an operational responsibility and does not introduce an additional application role unless approved during subsequent system design.

## 6. Preliminary Research Context

Role-based access control, blockchain-backed data integrity and privacy-preserving information management are relevant research areas for BlockVault.

The following publications are proposed for preliminary literature review:

### 6.1 Blockchain-Based Access Control Systems

Candidate reference [1] examines blockchain-based access control systems and associated research challenges.

Research relevance to BlockVault:

- Authorization architecture.
- Access policy management.
- Accountability.
- Security and scalability considerations.

BlockVault proposes server-side role-based authorization rather than storing every institutional access policy on the blockchain.

### 6.2 Role-Based Access Control

Candidate reference [2] concerns a lightweight role-based access control approach using private blockchain infrastructure.

Research relevance to BlockVault:

- Role-based permission assignment.
- Separation of responsibilities.
- Authorization efficiency.
- Controlled access to institutional resources.

BlockVault proposes four application roles enforced through authenticated backend authorization.

### 6.3 Privacy-Preserving Data Sharing

Candidate reference [3] concerns permissioned blockchain-based secure and privacy-preserving data sharing.

Research relevance to BlockVault:

- Separation of sensitive information from public records.
- Controlled information disclosure.
- Data confidentiality.
- Secure information sharing.

BlockVault proposes storing institutional records in MongoDB while registering certificate identifiers and document integrity proofs on the blockchain.

### 6.4 Research Verification Status

The references in this section are preliminary research candidates.

Their bibliographic metadata, abstracts, methodology, findings and limitations must be independently verified before making publication-specific research claims.

Detailed literature analysis will be conducted during M2 — Literature Survey and Data Collection.

## 7. Proposed User Roles

### 7.1 Event Coordinator

The Event Coordinator shall:

- Authenticate using institutional credentials.
- Create event certificate batches.
- Upload student records through CSV files.
- Review batch details before submission.
- Submit certificate batches for HOD approval.
- View the status of submitted batches.
- View rejection reasons.
- Prepare a separate corrected submission when required.

The coordinator shall not modify submitted batch contents or bypass institutional approval.

### 7.2 Head of Department

The HOD shall:

- Access batches belonging to the authorized department.
- Review event information and student records.
- Approve eligible submitted batches.
- Reject batches with a documented reason.
- Apply the authorized institutional signature representation.
- Review relevant certificate records.
- Revoke eligible certificates within the authorized scope.

### 7.3 Principal

The Principal shall:

- Review eligible batches across departments.
- Access batches approved by the respective HOD.
- Approve or reject eligible batches.
- Apply the final institutional signature representation.
- Authorize certificate sealing through final approval.
- Review finalized certificate records.
- Revoke eligible certificates.

### 7.4 Student

The Student shall:

- Authenticate using institutional credentials.
- View certificates associated with their own account.
- Download authorized issued certificates.
- View certificate status.
- Access the authenticated external PDF forensic scanner.

Students shall not access other students' private certificate records.

### 7.5 Public Verifier

The public verifier shall:

- Access the public verification interface.
- Enter a certificate identifier.
- Scan a certificate verification QR code.
- View permitted certificate verification information.
- Upload a presented certificate PDF for integrity comparison.

Public verifiers shall not access institutional dashboards, private records or the external PDF forensic scanner.

## 8. Role-Based Permission Matrix

| Operation | Coordinator | HOD | Principal | Student | Public |
|---|---|---|---|---|---|
| Institutional login | Yes | Yes | Yes | Yes | Login page |
| Create certificate batch | Yes | No | No | No | No |
| Submit certificate batch | Yes | No | No | No | No |
| View own submitted batches | Yes | No | No | No | No |
| Review department batches | No | Yes | Yes | No | No |
| HOD approval | No | Yes | No | No | No |
| Principal approval | No | No | Yes | No | No |
| Reject eligible batch | No | Yes | Yes | No | No |
| View own certificates | No | No | No | Yes | No |
| Download own certificates | No | No | No | Yes | No |
| Revoke authorized certificate | No | Yes | Yes | No | No |
| Public certificate verification | Yes | Yes | Yes | Yes | Yes |
| Presented PDF integrity verification | Yes | Yes | Yes | Yes | Yes |
| External PDF forensic scanner | Yes | Yes | Yes | Yes | No |
| Access authorized audit information | Limited | Scoped | Scoped | No | No |

Permissions shall be enforced by the backend rather than relying exclusively on frontend route protection.

Final audit visibility and failed-sealing retry permissions require institutional approval.

## 9. Functional Requirements

Priority classification:

- Must: Essential prototype functionality.
- Should: Important supporting functionality.
- Could: Optional enhancement.

### 9.1 Authentication and Authorization

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Authenticate institutional users using valid credentials | Must |
| FR-02 | Issue JWT authentication tokens after successful login | Must |
| FR-03 | Enforce backend role-based authorization | Must |
| FR-04 | Restrict HOD access according to department | Must |
| FR-05 | Restrict students to their own private certificate records | Must |
| FR-06 | Reject invalid or expired authentication tokens | Must |

### 9.2 Certificate Batch Management

| ID | Requirement | Priority |
|---|---|---|
| FR-07 | Allow coordinators to create event certificate batches | Must |
| FR-08 | Accept student information through CSV upload | Must |
| FR-09 | Validate required CSV fields | Must |
| FR-10 | Enforce a maximum of 500 student records per batch | Must |
| FR-11 | Enforce a maximum CSV upload size of 2 MB | Must |
| FR-12 | Prevent modification of submitted batch contents | Must |
| FR-13 | Allow coordinators to view batch progress | Must |
| FR-14 | Maintain traceability for corrected submissions | Should |

### 9.3 Institutional Approval

| ID | Requirement | Priority |
|---|---|---|
| FR-15 | Allow authorized HOD users to review submitted batches | Must |
| FR-16 | Record HOD approval with identity and timestamp | Must |
| FR-17 | Allow HOD rejection with a mandatory reason | Must |
| FR-18 | Allow Principal approval only after HOD approval | Must |
| FR-19 | Record Principal approval with identity and timestamp | Must |
| FR-20 | Allow Principal rejection with a mandatory reason | Must |
| FR-21 | Prevent unauthorized or invalid approval transitions | Must |

### 9.4 Certificate Generation and Sealing

| ID | Requirement | Priority |
|---|---|---|
| FR-22 | Generate certificates only after both institutional approvals | Must |
| FR-23 | Assign a unique high-entropy certificate identifier | Must |
| FR-24 | Generate landscape A4 PDF certificates | Must |
| FR-25 | Include event and student information | Must |
| FR-26 | Include authorized HOD and Principal visual signature blocks | Must |
| FR-27 | Embed a certificate verification QR code | Must |
| FR-28 | Calculate SHA-256 over the final PDF bytes | Must |
| FR-29 | Store the final PDF in MongoDB GridFS | Must |
| FR-30 | Register the certificate integrity proof on the blockchain | Must |
| FR-31 | Preserve transaction and sealing status information | Must |
| FR-32 | Retry failed sealing using the original stored PDF and hash | Must |
| FR-33 | Prevent duplicate certificate registration | Must |

### 9.5 Certificate Access and Revocation

| ID | Requirement | Priority |
|---|---|---|
| FR-34 | Display issued certificates in the student dashboard | Must |
| FR-35 | Allow students to download their own certificates | Must |
| FR-36 | Allow authorized institutional certificate revocation | Must |
| FR-37 | Record revocation identity, reason and timestamp | Must |
| FR-38 | Reflect blockchain revocation status during verification | Must |

### 9.6 Public Verification

| ID | Requirement | Priority |
|---|---|---|
| FR-39 | Allow public verification using a certificate identifier | Must |
| FR-40 | Retrieve the corresponding blockchain integrity proof | Must |
| FR-41 | Verify the integrity of the institutionally stored PDF | Must |
| FR-42 | Display the applicable certificate verification status | Must |
| FR-43 | Accept a presented PDF up to 5 MB | Must |
| FR-44 | Compare the presented PDF hash with registered integrity proofs | Must |
| FR-45 | Exclude private institutional identifiers and student email addresses from public responses | Must |

### 9.7 External PDF Forensics

| ID | Requirement | Priority |
|---|---|---|
| FR-46 | Restrict external PDF forensic analysis to authenticated users | Must |
| FR-47 | Extract available PDF metadata | Must |
| FR-48 | Analyze document structure and incremental revision indicators | Should |
| FR-49 | Identify image-only and unusual font characteristics | Should |
| FR-50 | Inspect available document provenance information | Could |
| FR-51 | Generate an explanatory heuristic risk assessment | Must |
| FR-52 | Display limitations and uncertainty of forensic results | Must |
| FR-53 | Avoid permanent storage of external forensic uploads | Must |

### 9.8 Audit Logging

| ID | Requirement | Priority |
|---|---|---|
| FR-54 | Record certificate batch submissions | Must |
| FR-55 | Record institutional approvals and rejections | Must |
| FR-56 | Record certificate sealing attempts and failures | Must |
| FR-57 | Record authorized certificate revocations | Must |
| FR-58 | Restrict access to audit information | Must |

## 10. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Security | Passwords shall be stored using secure password hashing |
| NFR-02 | Authorization | Protected APIs shall validate authentication and permissions |
| NFR-03 | Privacy | Student personal information shall not be directly stored on-chain |
| NFR-04 | Integrity | Final PDF bytes shall be protected through SHA-256 verification |
| NFR-05 | Reliability | Failed blockchain operations shall support controlled recovery |
| NFR-06 | Availability | The application shall handle temporary infrastructure failures gracefully |
| NFR-07 | Performance | PDF generation and analysis shall operate within defined resource limits |
| NFR-08 | Scalability | Certificate batches shall support controlled processing |
| NFR-09 | Usability | Dashboards shall provide clear navigation and status indicators |
| NFR-10 | Maintainability | The application shall use modular frontend and backend architecture |
| NFR-11 | Auditability | Important institutional actions shall be traceable |
| NFR-12 | Compatibility | The application shall support modern desktop and mobile browsers |
| NFR-13 | Accessibility | Interfaces shall provide readable contrast and accessible controls |
| NFR-14 | Deployment | The prototype shall support resource-constrained hosting |
| NFR-15 | Recoverability | Failed sealing shall not require regeneration of finalized PDFs |
| NFR-16 | Data Protection | Uploaded documents shall be processed using defined retention policies |
| NFR-17 | Error Handling | User-facing errors shall not expose credentials or internal stack traces |
| NFR-18 | Transparency | Forensic assessments shall communicate uncertainty and limitations |

Quantitative performance targets shall be finalized and tested during M3 and M4.

## 11. Institutional Business Rules

- Every institutional user must have an authorized role.
- Every coordinator must operate within the permitted institutional scope.
- A submitted batch's certificate data must remain immutable.
- Authorized status transitions do not violate batch content immutability.
- Rejected submissions cannot directly proceed to certificate sealing.
- Corrected submissions must be traceable as separate submissions.
- HOD approval must precede Principal approval.
- Both approvals are mandatory before certificate generation and sealing.
- Visual signature images are not equivalent to cryptographic digital signatures.
- The final PDF must be hashed after all certificate content has been embedded.
- Student personal information must not be directly registered on the blockchain.
- Failed blockchain registration must not regenerate the original PDF.
- Revocation must be restricted to authorized institutional users.
- Public verification must expose only permitted information.
- QR codes must not be treated as standalone proof of document authenticity.
- External forensic results must remain advisory rather than definitive.

## 12. Proposed Institutional Workflow

1. Coordinator authenticates.
2. Coordinator enters event information.
3. Coordinator uploads the student CSV file.
4. Backend validates the submission.
5. Valid certificate batch is submitted.
6. Submitted batch contents become immutable.
7. HOD reviews the batch.
8. HOD approves or rejects the batch.
9. HOD-approved batches become available for Principal review.
10. Principal approves or rejects the batch.
11. Approved certificates enter the sealing workflow.
12. Final PDF certificates are generated.
13. PDFs and integrity hashes are stored.
14. Certificate integrity proofs are registered on-chain.
15. Confirmed certificates become available to students.
16. Public verifiers can verify issued certificates.

## 13. Institutional Workflow Diagram

```mermaid
flowchart TD
    A["Coordinator Login"] --> B["Enter Event Details"]
    B --> C["Upload Student CSV"]
    C --> D{"Valid Submission?"}
    D -->|No| E["Display Validation Errors"]
    E --> C
    D -->|Yes| F["Submit Immutable Batch"]
    F --> G["HOD Review"]
    G --> H{"HOD Decision"}
    H -->|Reject| I["Rejected with Reason"]
    H -->|Approve| J["HOD_SIGNED"]
    J --> K["Principal Review"]
    K --> L{"Principal Decision"}
    L -->|Reject| I
    L -->|Approve| M["APPROVED"]
    M --> N["Certificate Sealing"]
    N --> O{"Blockchain Confirmed?"}
    O -->|No| P["Record Failed Sealing"]
    P --> Q["Authorized Retry"]
    Q --> N
    O -->|Yes| R["Certificate Available"]
    R --> S["Student Dashboard"]
    R --> T["Public Verification"]
```

The retry operation shall reuse existing finalized PDF bytes and the corresponding stored hash.

## 14. Batch State Model

The institutional approval state shall remain separate from certificate sealing status.

| State | Description |
|---|---|
| SUBMITTED | Batch submitted for HOD review |
| HOD_SIGNED | HOD approval completed |
| APPROVED | Both institutional approvals completed |
| REJECTED | Batch rejected by an authorized reviewer |

### Valid State Transitions

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED
    SUBMITTED --> HOD_SIGNED: HOD approves
    SUBMITTED --> REJECTED: HOD rejects
    HOD_SIGNED --> APPROVED: Principal approves
    HOD_SIGNED --> REJECTED: Principal rejects
    APPROVED --> [*]
    REJECTED --> [*]
```

A corrected submission shall create a separate traceable batch rather than modifying the rejected batch contents.

## 15. Certificate Sealing State Model

Proposed sealing states:

| State | Description |
|---|---|
| PENDING | Certificate awaits sealing |
| PROCESSING | Certificate sealing is in progress |
| SUCCESS | Blockchain registration has been confirmed |
| FAILED | Sealing encountered an error |

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PROCESSING
    PROCESSING --> SUCCESS: Registration confirmed
    PROCESSING --> FAILED: Processing failure
    FAILED --> PROCESSING: Authorized retry
    SUCCESS --> [*]
```

Revocation shall be represented separately from the certificate sealing state.

Exact persistence and transaction reconciliation rules shall be finalized during system design.

## 16. Proposed Use Cases

| ID | Use Case | Primary Actor |
|---|---|---|
| UC-01 | Authenticate institutional user | Institutional user |
| UC-02 | Submit certificate batch | Coordinator |
| UC-03 | Review and approve department batch | HOD |
| UC-04 | Reject certificate batch | HOD or Principal |
| UC-05 | Perform final approval | Principal |
| UC-06 | Generate and seal certificate | System |
| UC-07 | Retry failed certificate sealing | Authorized institutional user |
| UC-08 | View issued certificates | Student |
| UC-09 | Download issued certificate | Student |
| UC-10 | Revoke certificate | Authorized HOD or Principal |
| UC-11 | Verify certificate identifier | Public verifier |
| UC-12 | Verify presented PDF integrity | Public verifier |
| UC-13 | Analyze external PDF | Authenticated institutional user |

## 17. Use Case Specifications

### UC-01: Institutional Authentication

Actor: Institutional user.

Preconditions:

- User account exists.
- User possesses valid credentials.

Main flow:

1. User enters credentials.
2. Backend validates credentials.
3. Backend issues authentication token.
4. User accesses the authorized dashboard.

Alternative flow:

- Invalid credentials result in an authentication error.
- Expired tokens require renewed authentication.

Postcondition:

- Authorized session established.

### UC-02: Submit Certificate Batch

Actor: Coordinator.

Preconditions:

- Coordinator is authenticated.
- Required event information is available.

Main flow:

1. Coordinator enters event details.
2. Coordinator uploads student CSV.
3. Backend validates file size, fields and records.
4. Valid submission is stored.
5. Batch receives SUBMITTED status.

Alternative flow:

- Invalid CSV data produces validation errors.
- Invalid submissions are not accepted.

Postcondition:

- Immutable submitted batch is available for HOD review.

### UC-03: HOD Approval

Actor: HOD.

Preconditions:

- Batch belongs to the authorized department.
- Batch status is SUBMITTED.

Main flow:

1. HOD opens batch details.
2. HOD reviews event and student information.
3. HOD confirms approval.
4. System records approval identity and timestamp.
5. Batch becomes HOD_SIGNED.

Alternative flow:

- HOD rejects the batch with a mandatory reason.

Postcondition:

- Approved batch becomes eligible for Principal review.

### UC-04: Batch Rejection

Actor: HOD or Principal.

Preconditions:

- Actor possesses the required permission.
- Batch is eligible for rejection.

Main flow:

1. Actor reviews batch information.
2. Actor enters a rejection reason.
3. System records the rejection.
4. Batch becomes REJECTED.

Postcondition:

- Rejected batch cannot proceed to sealing.

### UC-05: Principal Approval

Actor: Principal.

Preconditions:

- Principal is authenticated.
- Batch status is HOD_SIGNED.

Main flow:

1. Principal reviews batch details.
2. Principal confirms approval.
3. System records approval identity and timestamp.
4. Batch becomes APPROVED.
5. Certificate sealing is initiated.

Alternative flow:

- Principal rejects the batch with a mandatory reason.

Postcondition:

- Approved certificates become eligible for generation and sealing.

### UC-06: Certificate Sealing

Actor: System.

Preconditions:

- Both institutional approvals exist.
- Batch status is APPROVED.

Main flow:

1. Generate a unique certificate identifier.
2. Generate final PDF with event details and signature blocks.
3. Embed verification QR code.
4. Calculate SHA-256 over the final PDF bytes.
5. Store PDF and hash.
6. Register certificate integrity proof on-chain.
7. Confirm blockchain registration.
8. Update sealing status.

Alternative flow:

- Record failed sealing and preserve existing finalized PDF data.

Postcondition:

- Successfully sealed certificate becomes available for authorized access.

### UC-07: Failed Sealing Retry

Actor: Authorized institutional user.

Preconditions:

- Certificate sealing status is FAILED.
- Required stored certificate information exists.

Main flow:

1. Retrieve original certificate identifier.
2. Retrieve original stored PDF and SHA-256 hash.
3. Reconcile existing blockchain transaction state.
4. Retry registration only when required.
5. Record transaction result.

Postcondition:

- Certificate is successfully registered or remains recoverable.

### UC-08: View Issued Certificates

Actor: Student.

Preconditions:

- Student is authenticated.

Main flow:

1. Student opens certificate dashboard.
2. Backend retrieves certificates belonging to the student.
3. Dashboard displays permitted certificate details.

Postcondition:

- Student can access their own issued certificate records.

### UC-09: Download Certificate

Actor: Student.

Preconditions:

- Student owns the requested certificate.
- Certificate is eligible for download.

Main flow:

1. Student selects a certificate.
2. Backend validates ownership.
3. Backend retrieves stored PDF.
4. PDF is returned to the student.

Alternative flow:

- Unauthorized requests are rejected.

### UC-10: Certificate Revocation

Actor: Authorized HOD or Principal.

Preconditions:

- Certificate exists.
- Actor has the required institutional permission.
- Certificate has not already been revoked.

Main flow:

1. Actor selects certificate.
2. Actor provides revocation reason.
3. Backend validates authorization.
4. Revocation is submitted to the blockchain.
5. Confirmed revocation is recorded.
6. Audit information is stored.

Postcondition:

- Public verification reflects the confirmed revocation status.

### UC-11: Public Certificate Verification

Actor: Public verifier.

Main flow:

1. Verifier enters certificate identifier or scans QR code.
2. Backend retrieves permitted certificate metadata.
3. Backend checks blockchain registration.
4. Backend evaluates stored PDF integrity.
5. System displays verification status.

Alternative flow:

- Unknown certificate identifier returns a not-found response.

### UC-12: Presented PDF Verification

Actor: Public verifier.

Main flow:

1. Verifier opens the certificate verification page.
2. Verifier uploads a PDF within the permitted 5 MB limit.
3. Backend validates the file.
4. Backend calculates SHA-256 over the uploaded bytes.
5. Backend compares the hash with stored and blockchain integrity proofs.
6. System displays the comparison result.

Postcondition:

- Verifier receives a document integrity assessment.

### UC-13: External PDF Forensics

Actor: Authenticated institutional user.

Main flow:

1. User opens the forensic scanner.
2. User uploads an external PDF.
3. Backend validates the file.
4. Backend extracts available metadata.
5. Backend examines supported structural indicators.
6. Backend generates a heuristic assessment.
7. System displays findings and limitations.
8. Temporary document data is cleaned up.

Postcondition:

- User receives an advisory forensic report.

The assessment does not establish definitive forgery or AI authorship.

## 18. Approval and Sealing Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant API as Express API
    participant DB as MongoDB
    participant H as HOD
    participant P as Principal
    participant PDF as PDF Service
    participant BC as Blockchain

    C->>API: Submit event and student CSV
    API->>API: Validate submission
    API->>DB: Store SUBMITTED batch
    H->>API: Review department batch
    API->>DB: Retrieve authorized batch
    H->>API: Approve batch
    API->>DB: Record HOD_SIGNED
    P->>API: Review HOD-approved batch
    P->>API: Approve batch
    API->>DB: Record APPROVED
    API->>PDF: Generate finalized certificates
    PDF->>PDF: Embed QR and visual signatures
    PDF->>PDF: Calculate SHA-256
    PDF->>DB: Store PDF and integrity hash
    API->>BC: Register certificate proof

    alt Blockchain registration confirmed
        BC-->>API: Confirm registration
        API->>DB: Record SUCCESS
    else Registration fails
        BC-->>API: Failure or uncertain result
        API->>DB: Record recoverable sealing state
    end
```

## 19. Preliminary Frontend Route Requirements

### Public Routes

| Route | Purpose |
|---|---|
| /login | Institutional authentication |
| /verify | Certificate identifier entry |
| /verify/:certId | Certificate verification |

### Proposed Protected Routes

| Route | Authorized Users |
|---|---|
| /coordinator | Coordinator |
| /hod | HOD |
| /principal | Principal |
| /student | Student |
| /forensics | All authenticated institutional roles |

Final nested route structure shall be established during frontend design.

## 20. Preliminary API Requirements

The following endpoints are proposed and may be refined during implementation.

| Method | Endpoint | Authorization |
|---|---|---|
| POST | /api/auth/login | Public |
| GET | /api/auth/me | Authenticated |
| POST | /api/batches | Coordinator |
| GET | /api/batches | Role-scoped |
| POST | /api/batches/:id/hod-approve | HOD |
| POST | /api/batches/:id/hod-reject | HOD |
| POST | /api/batches/:id/principal-approve | Principal |
| POST | /api/batches/:id/principal-reject | Principal |
| POST | /api/batches/:id/retry-seal | Authorized role, pending final decision |
| GET | /api/certificates/me | Student |
| GET | /api/certificates/:certId/download | Authorized student |
| POST | /api/certificates/:certId/revoke | Authorized HOD or Principal |
| GET | /api/verify/:certId | Public |
| POST | /api/verify/:certId/file | Public |
| POST | /api/forensics | Authenticated |

The public API surface shall be restricted to login and certificate verification functionality.

Submitted batch contents shall not expose unrestricted update or delete operations.

## 21. Preliminary Data Requirements

### 21.1 User Entity

- User identifier.
- Full name.
- Email address.
- Password hash.
- Institutional role.
- Department identifier.
- Student identifier, where applicable.
- Account status.
- Creation timestamp.

### 21.2 Certificate Batch Entity

- Batch identifier.
- Event name.
- Event description.
- Event date.
- Department identifier.
- Coordinator identifier.
- Submitted student records.
- Institutional approval status.
- HOD approval information.
- Principal approval information.
- Rejection reason.
- Submission timestamp.
- Previous batch reference, where applicable.

### 21.3 Certificate Entity

- Certificate identifier.
- Batch identifier.
- Student identifier.
- Student name.
- Student email address.
- Event information.
- GridFS file identifier.
- SHA-256 document hash.
- Blockchain transaction information.
- Sealing status.
- Revocation status.
- Issue timestamp.

### 21.4 Institutional Signature Information

- Authorized user identifier.
- Signatory name.
- Designation.
- Signature asset reference.
- Approval timestamp.

Signature assets shall be protected against unauthorized modification and access.

### 21.5 Audit Log Entity

- Audit identifier.
- Actor identifier.
- Actor role.
- Action type.
- Resource identifier.
- Action timestamp.
- Previous status.
- Updated status.
- Reason or relevant non-sensitive context.

## 22. Blockchain Data Requirements

The blockchain shall store only the information required for certificate integrity verification and revocation.

Proposed smart contract record:

| Attribute | Solidity Type | Purpose |
|---|---|---|
| Certificate key | bytes32 | Hashed certificate identifier |
| File hash | bytes32 | SHA-256 integrity proof |
| Timestamp | uint256 | Registration timestamp |
| Revoked | bool | Revocation status |

The certificate lookup key shall be derived using Keccak-256 through ethers.id(certId).

The document integrity hash shall be calculated using SHA-256 over the exact finalized PDF bytes.

These hashes serve different purposes and are not encryption mechanisms.

The following information shall not be directly stored on-chain:

- Student name.
- Student email address.
- Enrollment number.
- Institutional credentials.
- Certificate PDF.
- Signature images.
- Private institutional records.

Public blockchain records and hashes may still have privacy implications. Certificate identifiers shall therefore use an appropriate high-entropy format.

## 23. Authentication and Security Requirements

- Use secure password hashing through bcryptjs.
- Validate JWT authentication on protected endpoints.
- Enforce backend role-based access control.
- Enforce department-level authorization.
- Validate certificate ownership before private downloads.
- Validate institutional approval state transitions.
- Validate request bodies using appropriate schemas.
- Restrict upload size and supported file types.
- Apply rate limiting to public verification endpoints.
- Apply security-related HTTP headers.
- Store credentials and blockchain private keys securely.
- Avoid exposing sensitive configuration in source control.
- Restrict unauthorized access to signature assets.
- Prevent duplicate blockchain registration.
- Record security-relevant institutional actions.
- Return controlled error responses.

## 24. Input Validation Requirements

### CSV Upload

Required fields:

- studentId
- studentName
- studentEmail

Validation rules:

- Maximum file size: 2 MB.
- Maximum student records: 500.
- Required fields must be present.
- Empty required values must be rejected.
- Email addresses must follow the accepted format.
- Duplicate student records must be identified.
- Malformed CSV submissions must be rejected.
- Submitted data must be validated by the backend.

### Public PDF Verification

- Maximum upload size: 5 MB.
- Uploaded content must be validated as a supported PDF.
- Malformed documents must produce controlled errors.
- SHA-256 must be calculated over the actual uploaded bytes.
- Temporary upload data must be appropriately cleaned up.

### External PDF Forensics

- Authentication is mandatory.
- Supported PDF format must be validated.
- Resource limits and processing timeouts must be enforced.
- Maximum file size and page count require final design decisions.
- External documents must not be permanently stored.

## 25. Public Verification Status Requirements

| Status | Meaning |
|---|---|
| ACTIVE | Certificate registration is confirmed, certificate is not revoked and stored document integrity is consistent |
| REVOKED | Certificate revocation is confirmed |
| INTEGRITY_COMPROMISED | Stored document integrity does not match the expected proof |
| UNVERIFIED_ON_CHAIN | Required blockchain registration cannot currently be established |
| NOT_FOUND | Certificate identifier does not correspond to a known certificate |

NOT_FOUND is expected to produce an appropriate HTTP 404 response.

The precedence of simultaneous integrity, revocation and infrastructure failure conditions shall be finalized during system design.

A presented PDF mismatch shall be reported separately from the institutionally stored certificate status.

## 26. PDF Forensic Analysis Requirements

The external PDF forensic scanner shall examine supported indicators including:

- Document producer and creator metadata.
- Creation and modification timestamps.
- Available PDF Info and XMP metadata.
- Incremental document revisions.
- Multiple end-of-file markers.
- Unusual document structure.
- Font inconsistencies.
- Image-only document characteristics.
- Available provenance or content credential information.

Proposed assessment categories:

| Category | Interpretation |
|---|---|
| Low | Limited suspicious indicators detected |
| Medium | Indicators requiring additional review |
| High | Multiple or significant indicators requiring investigation |

These categories represent heuristic observations rather than definitive findings.

A legitimate PDF may contain incremental updates, unusual metadata or image-only content.

Missing provenance information does not prove AI generation or document forgery.

The scanner shall communicate limitations and recommend additional review where appropriate.

## 27. Preliminary Acceptance Criteria

| ID | Requirement | Expected Acceptance Condition |
|---|---|---|
| AC-01 | Authentication | Valid credentials establish an authorized session |
| AC-02 | Authorization | Unauthorized roles cannot access protected operations |
| AC-03 | Department scope | HOD cannot approve another department's batch |
| AC-04 | CSV validation | Invalid CSV submissions are rejected |
| AC-05 | Batch size | More than 500 records are rejected |
| AC-06 | Batch immutability | Submitted certificate contents cannot be edited |
| AC-07 | HOD approval | Eligible HOD approval records identity and timestamp |
| AC-08 | Principal approval | Principal cannot approve before HOD approval |
| AC-09 | Rejection | Rejected batches cannot proceed to sealing |
| AC-10 | Certificate generation | Both institutional approvals are required |
| AC-11 | PDF integrity | Identical PDF bytes produce matching SHA-256 hashes |
| AC-12 | Modified PDF | Modified PDF bytes produce a different integrity hash |
| AC-13 | Blockchain privacy | Student personal information is not directly stored on-chain |
| AC-14 | Failed sealing | Retry preserves the original PDF and hash |
| AC-15 | Student ownership | Students cannot download another student's private certificate |
| AC-16 | Revocation | Confirmed revocation is reflected in public verification |
| AC-17 | Public verification | Verification is accessible without institutional login |
| AC-18 | Forensic authorization | Unauthenticated forensic requests are rejected |
| AC-19 | Forensic limitations | Reports explicitly communicate uncertainty |
| AC-20 | Auditability | Approval and revocation actions are traceable |
| AC-21 | Upload limits | Oversized uploads are rejected |
| AC-22 | Error handling | Internal credentials and stack traces are not exposed |

These criteria represent proposed future tests. No acceptance testing has been completed during M1.

## 28. Requirements Traceability Matrix

| Objective | Functional Requirements | Acceptance Criteria |
|---|---|---|
| Secure authentication | FR-01 to FR-06 | AC-01, AC-02 |
| Department authorization | FR-04, FR-15 | AC-03 |
| Controlled batch submission | FR-07 to FR-14 | AC-04 to AC-06 |
| Institutional approval | FR-15 to FR-21 | AC-07 to AC-10 |
| Certificate generation | FR-22 to FR-29 | AC-10, AC-11 |
| Blockchain registration | FR-30 to FR-33 | AC-13, AC-14 |
| Student certificate access | FR-34, FR-35 | AC-15 |
| Certificate revocation | FR-36 to FR-38 | AC-16 |
| Public verification | FR-39 to FR-45 | AC-11, AC-12, AC-17 |
| PDF forensic analysis | FR-46 to FR-53 | AC-18, AC-19 |
| Institutional accountability | FR-54 to FR-58 | AC-20 |
| Upload validation | FR-10, FR-11, FR-43 | AC-05, AC-21 |

## 29. Constraints and Unresolved Requirements

The following decisions require further discussion during subsequent project milestones:

1. Final certificate identifier format.
2. Institutional account provisioning procedure.
3. Exact department authorization model.
4. Duplicate student record handling policy.
5. Corrected submission traceability mechanism.
6. Institutional signature asset storage policy.
7. Blockchain issuer account management.
8. Required blockchain confirmation threshold.
9. Failed sealing retry authorization.
10. Transaction reconciliation strategy.
11. Revoked certificate download policy.
12. External PDF scanner upload and page limits.
13. Forensic processing timeout.
14. Forensic risk classification methodology.
15. Audit log retention policy.
16. Public verification metadata disclosure policy.
17. Database backup and recovery strategy.
18. Quantitative performance requirements.
19. Production deployment and infrastructure budget.
20. Final verification status precedence.

Detailed literature review shall be conducted during M2.

Technical decisions shall be finalized during M3, with implementation validation and progress assessment continuing during M3 and M4.

## 30. Conclusion

This preliminary requirements analysis establishes a structured foundation for BlockVault's proposed institutional certificate management system.

The defined functional requirements, non-functional requirements, role-based permissions, institutional approval workflows, data requirements and acceptance criteria provide direction for subsequent system design.

The proposed architecture separates institutional authorization, certificate generation, blockchain integrity registration and external PDF forensic analysis into distinct responsibilities.

Mandatory two-stage institutional approval, immutable submitted batch contents, controlled certificate access, blockchain-backed integrity verification and privacy-conscious data management are central requirements.

Further literature review, stakeholder consultation and technical evaluation are necessary before finalizing the system design.

This document represents planning and requirements engineering work completed during the project selection and problem definition phase. It does not claim completed implementation or successful system testing.

## 31. Preliminary Research References

The following are candidate IEEE references pending independent bibliographic and abstract verification.

[1] "Blockchain based access control systems: State of the art and challenges," IEEE/WIC/ACM International Conference on Web Intelligence, 2019.

Available: https://ieeexplore.ieee.org/document/8909675

[2] "SmartChain RBAC: A Lightweight Role based Access Control Protocol using Private Blockchain for Smart Cities," IEEE International Conference, 2025.

Available: https://ieeexplore.ieee.org/document/11085754

[3] "Permissioned Blockchain-Based Secure and Privacy-Preserving Data Sharing Protocol," IEEE Internet of Things Journal, 2023.

Available: https://ieeexplore.ieee.org/document/10039047

Author names, DOI identifiers, publication details and research findings shall be added after independent verification.

---

**Project:** BlockVault

**Group:** G02

**Milestone:** M1 — Project Selection and Problem Definition

**Document:** Preliminary System Requirements Specification

**Status:** Draft for individual review and institutional approval
