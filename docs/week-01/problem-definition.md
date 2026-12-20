# BlockVault: Project Scope and Problem Definition

**Group:** G02
**Milestone:** M1 — Project Selection and Problem Definition
**Project lead and individual contributor:** Tanmay Rongre
**Document status:** Week 1 planning draft for group review
**Implementation status:** No application functionality has been implemented. All capabilities and architecture described below are proposed.

## Introduction

BlockVault is a proposed institutional platform for generating, approving, storing, and verifying event participation certificates. It is intended to replace fragmented manual workflows with a controlled digital process that starts with a coordinator-submitted participant roster and ends with a certificate that can be checked by its holder, an institution, or a public verifier.

The system combines role-based institutional approval, automated PDF generation, document integrity checks, and a blockchain-backed proof. Certificates and participant information remain in institutional storage; the proposed blockchain record contains only a cryptographic digest and non-identifying proof metadata. The blockchain component is intended to make later alteration of a registered proof detectable, not to establish that the underlying event or approval was truthful.

## Background and motivation

Institutions issue certificates for events, workshops, competitions, and other academic activities. When participant lists, approvals, PDF production, and distribution are handled through separate spreadsheets, email, and desktop tools, it can be difficult to maintain one authoritative record. Manual preparation can also lead to inconsistent layouts, duplicate or mistyped certificate details, delays, and repeated verification work.

Recipients may need to share certificates with an employer or another institution. A recipient or verifier needs a dependable way to establish that a certificate was issued by the institution and that the presented document matches the issued version. A PDF that looks genuine does not, by appearance alone, prove its origin or integrity. Institutions also need a defined process for correcting or revoking an issued certificate while retaining an auditable record of the decision.

BlockVault is motivated by the need to bring these tasks into a single, reviewable workflow while limiting public disclosure of student information. It is an academic capstone proposal; actual institutional policies, operational requirements, and deployment constraints must be confirmed during project development.

## Detailed problem statement

The project addresses the following problem:

> An institution needs a controlled and traceable way to turn an event participant roster into correctly approved certificates, retain the issued documents, and let recipients and third parties verify their authenticity and integrity. A disconnected or predominantly manual workflow can make approvals, version control, certificate delivery, and later verification difficult to manage consistently. The solution must preserve institutional authority over issuance and revocation while avoiding the publication of personally identifiable information on a public blockchain.

This problem framing is consistent with the review’s account of an evolving academic-certificate blockchain research area [1] and with the certificate fraud, manipulation, inefficiency, and cumbersome validation problems described in the abstracts of [2] and [3]. Those papers motivate investigation; they do not validate BlockVault or establish its proposed workflow’s effectiveness.

The problem has several related aspects:

1. **Roster handling:** Event coordinators need to submit participant data in a structured batch. Invalid, incomplete, or duplicate rows need to be identified before certificates are issued.
2. **Authority and accountability:** Certificate issuance requires defined institutional review. The proposed workflow needs separate HOD and Principal approval stages and a record of who acted at each stage.
3. **Consistent production:** Approved participant records need to produce uniform landscape A4 PDFs with unique identifiers, verification QR codes, and visual signature images in both institutional authority signature blocks. These images are not cryptographic digital signatures.
4. **Integrity and verification:** A verifier needs to compare a presented PDF or certificate identifier with a trusted issuance record and determine whether the document has changed or has been revoked.
5. **Storage and access:** Issued PDFs need durable institutional storage and controlled access for authenticated users. Public verification must reveal only what is needed to establish certificate status.
6. **External-document inspection:** Users may need to submit an external PDF for a tampering and AI-indicator scan. Such a scan can report signals for review, but it cannot conclusively prove authorship, intent, or the use of AI.
7. **Privacy:** Student details and document contents must not be placed on-chain. The design must consider what information is returned by public verification and what belongs only in authenticated institutional views.

## Preliminary research background

The assigned literature provides a preliminary basis for exploring blockchain-backed academic certificate verification. The following notes are intentionally concise; detailed comparison and critical appraisal are reserved for milestone M2. Full text for [1] is available through an institutional repository and was consulted. For [2] and [3], the accessible material reviewed for this draft was the IEEE Xplore abstract and publication metadata; the full texts were not reviewed. Reported findings below are therefore limited to what those sources state.

### Paper [1]: Systematic review of academic certificate verification

- **Research problem:** The authors examine how blockchain has been applied to academic certificate verification and note that this research area was still developing.
- **Approach:** Rustemi *et al.* conducted a systematic literature review using PRISMA, selecting 34 studies from 1,744 publications dated 2018–2022 and organizing them into six themes.
- **Relevant findings:** The review maps existing contributions and identifies research gaps, with recommendations for further research and practical applications. It does not provide a single system implementation or claim that blockchain alone resolves credential trust.
- **Relevance to BlockVault:** It supports treating blockchain certificate verification as an active research area and motivates evaluating the design against existing approaches rather than assuming that a ledger is sufficient.
- **Limitations/differences:** This is a review, not a direct evaluation of BlockVault’s workflow. Its literature search period ends in 2022 and does not establish the effectiveness of this project’s proposed Polygon Amoy, GridFS, approval, revocation, or PDF-forensics choices. This preliminary note draws on the accessible full text and publication abstract [1].

### Paper [2]: Ethereum framework for academic certificate authentication

- **Research problem:** The abstract identifies fraud, manipulation, and inefficiency in academic certificate verification.
- **Approach:** Narvekar *et al.* describe an Ethereum-based framework using cryptographic hashes and smart contracts for certificate issuance and validation.
- **Relevant findings:** The abstract reports improved security, processing speed, and stakeholder confidence compared with conventional techniques. No numerical results are included in the accessible abstract, so this draft does not state quantitative gains.
- **Relevance to BlockVault:** The described use of hashes and smart contracts is relevant to BlockVault’s planned certificate proof and verification flow.
- **Limitations/differences:** The accessible review was limited to the IEEE Xplore abstract and metadata; the full paper was not reviewed. The abstract does not establish support for BlockVault’s two mandatory institutional approvals, off-chain privacy design, Polygon Amoy deployment, GridFS storage, batch immutability, or PDF-forensics scanner [2].

### Paper [3]: E-certification sharing and verification framework

- **Research problem:** The abstract describes academic certificate validation as cumbersome and time-consuming in the Palestinian context.
- **Approach:** Obaid *et al.* propose automating certificate creation and verification, with university-uploaded certificate data hashed on a blockchain and QR codes supporting verification.
- **Relevant findings:** The abstract states that the framework targets reduced manual effort and processing time, ownership control, transparency, and reduced paper use; it characterizes its evaluation as more efficient than conventional evaluation. Detailed methods and measurements were not available in the abstract reviewed here.
- **Relevance to BlockVault:** Its stated use of QR-based verification and cryptographic hashing directly relates to BlockVault’s proposed QR route and PDF-integrity checking. A QR code can provide a convenient locator for a verification record; the cryptographic hash comparison is what supports byte-level integrity checking.
- **Limitations/differences:** The accessible review was limited to the IEEE Xplore abstract and publication metadata; the full paper was not reviewed. The abstract does not establish BlockVault’s two-stage approvals, JWT route boundaries, privacy-preserving chain schema, retry behavior, or external PDF-forensics requirements [3].

Across these papers, blockchain, hashing, and QR-assisted verification are relevant design patterns, but they do not by themselves establish that BlockVault’s full institutional workflow is secure or suitable. The planned architecture therefore separates the certificate ID from the PDF digest: `ethers.id(certId)` is proposed for deterministic 32-byte hashing of the certificate identifier for contract lookup, while SHA-256 is proposed for hashing the exact PDF bytes. Verification of a presented PDF must compare its SHA-256 digest with the registered digest. A QR code is a convenient route to the certificate-ID lookup; it is not itself proof of PDF integrity. These are design choices for BlockVault and are not attributed to papers unless explicitly described in their abstracts.

Preliminary research gaps for M2 include a deeper comparison of on-chain versus off-chain data models; privacy and linkability risks of certificate identifiers and hashes; contract access control and revocation design; transaction failure and retry consistency; institutional approval and audit requirements; evaluation methods for performance and usability; and the reliability and limits of PDF-forensics indicators. The reviewed sources do not resolve these project-specific questions.

## Need for the proposed system

The proposed system is needed to provide a single workflow and source of truth for immutable submitted certificate batches, mandatory approvals, document generation, storage, and status checks. Prior work describes blockchain-backed hashes and QR-assisted verification as approaches to credential integrity and faster checking [1]–[3]; BlockVault will evaluate these ideas within its institutional approval and privacy requirements. It aims to reduce repetitive manual preparation and make issuance decisions easier to audit. A cryptographic digest can support document integrity checks, while a blockchain proof can provide an independently checkable record that a digest was registered. Neither mechanism replaces institutional approval or secure management of the source data.

The system also needs clear access boundaries: public users should be able to reach only the public verification routes and login, while certificate operations, roster data, approval actions, student vault access, and PDF scanning require authentication and authorization. This separation supports privacy and gives the institution control over sensitive records.

## Proposed solution

BlockVault is proposed as a web application with a React client and a Node.js/Express API. Authenticated coordinators submit CSV rosters as certificate batches. The API validates and records a batch whose submitted contents are immutable. Authorized approval and sealing status transitions may be recorded without changing those contents. The batch must receive both HOD and Principal approval before any certificate is sealed. After both approvals, the system generates landscape A4 PDFs with visual signature images in both institutional authority signature blocks (not cryptographic digital signatures), assigns each a unique certificate ID and verification QR code, calculates a SHA-256 digest over the exact PDF bytes, stores the PDF in MongoDB GridFS, and registers a privacy-preserving proof through a Solidity smart contract on Polygon Amoy. Certificate ID hashing with `ethers.id(certId)` is a separate operation used for deterministic identifier lookup; it is not the PDF integrity hash.

Students are proposed to receive an authenticated certificate vault. Public visitors may access only `/login` and BlockVault certificate verification at `/verify` and `/verify/:certId`. These verification routes check a certificate ID and its status without providing unrestricted access to the stored PDF or student records. Authorized institutional roles may revoke a certificate; the verification result should then reflect the revocation. Authenticated users with a valid JWT may also submit an external PDF to a scanner that reports heuristic tampering indicators and AI-related signals. These results are not definitive evidence of tampering or AI authorship.

The initial technology proposal is React 19, Vite, Tailwind CSS v4, Node.js, Express, MongoDB with GridFS, Solidity, Hardhat, Ethers.js, and Polygon Amoy. These are proposed choices and may change after feasibility review. In particular, the team should confirm the smart-contract model, cost and availability assumptions for the test network, file retention rules, and the scanner’s technical limits before implementation.

## Project objectives

The project objectives are to:

1. Define and implement a role-controlled workflow for coordinator roster submission and two-stage HOD and Principal approval.
2. Validate CSV participant data and preserve submitted batch contents as immutable issuance input while recording authorized workflow status transitions.
3. Generate consistent landscape A4 certificates containing visual signature images in both institutional authority signature blocks, unique certificate IDs, and verification QR codes. These images are not cryptographic digital signatures.
4. Store generated PDF files in MongoDB GridFS and retain metadata needed for authorized retrieval and verification.
5. Calculate SHA-256 hashes of exact PDF bytes for document integrity checks, use `ethers.id(certId)` separately for certificate identifier hashing/lookup, and register a blockchain proof without putting personally identifiable information on-chain.
6. Provide an authenticated student certificate vault and a public certificate verification flow.
7. Provide an authorized revocation process and make revoked status visible to verifiers.
8. Provide an external PDF scanner that requires JWT authentication and presents heuristic tampering and AI-indicator findings as non-definitive assessments.
9. Enforce JWT-based authentication and role-based authorization across protected API operations.
10. Document and evaluate the system’s security, privacy, usability, and operational limitations as part of the capstone.

## Project scope

### In scope

- Web-based coordinator, approver, student, and administrative workflows appropriate to the agreed roles.
- CSV roster upload, validation feedback, and batch tracking. Submitted batch contents are immutable; authorized approval and sealing status transitions may be recorded without changing those contents. Corrections require a separate traceable submission and cannot overwrite the original batch.
- Mandatory HOD approval followed by mandatory Principal approval before certificate sealing. Rejection or return handling will be specified during detailed requirements work.
- Automated landscape A4 PDF generation with both institutional authority signature blocks represented by visual signature images; these images are distinct from cryptographic digital signatures.
- Unique certificate identifiers and QR codes that point to public verification routes.
- SHA-256 hashing of the exact PDF bytes and comparison against the registered PDF digest during document-integrity verification. `ethers.id(certId)` separately hashes the certificate ID for deterministic contract lookup; it is not a PDF digest.
- Blockchain-based proof registration (“sealing”) on Polygon Amoy, subject to test-network feasibility and contract review. If sealing fails after PDF generation, retry the seal using the stored original PDF bytes and the same SHA-256 digest; do not regenerate or alter the PDF.
- MongoDB metadata and GridFS storage for issued certificate PDFs.
- Authenticated student access to the student’s own certificate vault.
- Authorized certificate revocation and public status checking.
- Public access limited to BlockVault certificate verification at `/verify` and `/verify/:certId`, plus `/login`.
- An external PDF scanner requiring JWT authentication that reports heuristic tampering and AI-related indicators; results are advisory and not definitive evidence.
- JWT authentication and role-based access control for protected functions.
- Technical documentation and capstone evaluation of the implemented prototype.

### Out-of-scope features

- Public browsing of student profiles, participant rosters, or certificate collections.
- Storing names, student numbers, email addresses, PDF contents, or any other personally identifiable information on a blockchain.
- Replacing institutional judgment, signatures, or approval responsibility with smart contracts or automated scoring.
- A guarantee that a document is genuine solely because a scanner reports no indicators, or a guarantee that AI authorship can be conclusively detected.
- Issuing qualifications or certificates on behalf of institutions without their authorization.
- Production deployment, legal or regulatory certification, and integration with unspecified institutional ERP, student information, identity, or payment systems unless separately approved as future work.
- A public blockchain record that contains the certificate PDF itself.

## Project stakeholders

| Stakeholder | Interest and proposed responsibility |
|---|---|
| Students / certificate recipients | Access their own issued certificates and share a certificate ID or document for verification. |
| Event coordinators | Submit participant rosters, review validation feedback, and track certificate batches. |
| Head of Department (HOD) | Review and approve or reject a submitted batch at the first institutional approval stage. |
| Principal | Review and approve or reject a batch at the final institutional approval stage. |
| Institution / college administration | Own issuance policy, authorized templates, role assignment, records, and revocation decisions. |
| Public verifiers | Check a certificate ID and its current validity status through public verification routes. |
| Project team (G02) | Analyse, design, implement, document, and evaluate the proposed capstone prototype. |
| Project guide / evaluator | Review requirements, design decisions, progress, and evidence against academic expectations. |
| System administrator (proposed) | Manage authorized accounts, configuration, and operational support, subject to agreed role policy. |

## Public and authenticated access boundaries

The public surface is intentionally narrow. Unauthenticated visitors may access only:

- `/verify` — the public verification entry point.
- `/verify/:certId` — the result for a specific certificate identifier.
- `/login` — the authentication entry point.

Public verification should return only the minimum information needed to communicate whether a certificate identifier is recognized, valid, revoked, or otherwise unverifiable. The exact fields shown must be confirmed with the institution. Public access must not provide roster downloads, student vault browsing, approval actions, unrestricted PDF retrieval, or scanner access.

Authenticated routes and API operations should require a valid JWT and an authorization check for the user’s role and, where relevant, record ownership. Coordinators may manage their permitted batches; HODs and Principals may act only at their assigned approval stages; students may access only their own vault; and revocation and administrative actions must be limited to explicitly authorized roles. A valid JWT alone must not grant every role’s permissions. The token lifecycle, revocation strategy, storage approach, and session protections remain detailed design work.

## Preliminary system architecture

The diagram shows proposed components and trust boundaries. It is not a record of implemented software. The web client and API form the application boundary; MongoDB/GridFS stores institutional records and documents; the blockchain stores only non-identifying proof/status data and hashes, never personally identifiable information or PDF contents. A concrete contract schema and public response format remain to be designed.

```mermaid
flowchart LR
    subgraph Actors[People and access]
        Public[Public verifier]
        Student[Student]
        Coordinator[Event coordinator]
        HOD[HOD approver]
        Principal[Principal approver]
    end

    subgraph App[Proposed BlockVault application]
        Web[React 19 + Vite client]
        API[Express API<br/>JWT authentication + role authorization]
        Workflow[Batch and approval workflow]
        Generator[Certificate PDF and QR generator]
        Integrity[SHA-256 PDF integrity service]
        Scanner[External PDF analysis service]
    end

    subgraph Data[Institutional data boundary]
        Mongo[(MongoDB metadata)]
        GridFS[(MongoDB GridFS PDFs)]
    end

    subgraph Chain[Blockchain proof boundary]
        Contract[Solidity proof contract<br/>Polygon Amoy]
    end

    Public -->|/verify, /verify/:certId, /login| Web
    Student --> Web
    Coordinator --> Web
    HOD --> Web
    Principal --> Web
    Web --> API
    API --> Workflow
    Workflow --> Mongo
    Workflow --> Generator
    Generator --> Integrity
    Generator --> GridFS
    Integrity -->|SHA-256 of exact PDF bytes + non-identifying proof metadata| Contract
    API -->|authorized document retrieval| GridFS
    API --> Scanner
    API -->|minimal verification response| Contract
    API --> Mongo
```

### Preliminary architectural decisions and rationale

- **Keep identity and documents off-chain.** MongoDB/GridFS is proposed for certificate files and institutional metadata; the chain is limited to a digest and non-identifying proof data. This reduces privacy exposure and avoids treating a public ledger as document storage. Hashes can still be linkable in some contexts, so the final schema and verification API require a privacy review.
- **Use the blockchain as an integrity anchor, not an approval engine.** The institution’s authorized users make issuance and revocation decisions. A contract can provide a timestamped proof/status mechanism, but it cannot confirm that a roster is correct or that an approver acted appropriately.
- **Separate public verification from protected operations.** Narrow public routes reduce exposure. Authorization must be enforced by the API as well as reflected in the client interface.
- **Retain PDFs in GridFS.** This is the proposed document store for the prototype; the team still needs to define backups, retention, access logging, size limits, and recovery behavior.
- **Treat scanning as advisory.** PDF tampering checks and AI-indicator methods have false positives and false negatives. Their output should inform human review and must not automatically decide certificate validity.
- **Use two sequential institutional approvals.** The proposed HOD-then-Principal workflow preserves the stated authority boundary. Rejection, resubmission, delegation, and approval audit details need requirements confirmation.

## Proposed certificate lifecycle

1. An authenticated coordinator uploads a CSV roster and identifies the event and relevant certificate template.
2. The application validates the file and rows, reports errors or duplicates, and records the submitted batch. After submission, the original batch is retained as an immutable input; any correction is captured through a defined resubmission or versioned action.
3. The HOD reviews the batch and approves it or rejects/returns it with a recorded reason. The batch contents remain unchanged during this authorized workflow transition.
4. If the HOD approves, the Principal reviews the batch and approves it or rejects/returns it with a recorded reason. Both approvals are mandatory before sealing; neither PDF generation for issuance nor blockchain sealing may bypass either approval.
5. Following both approvals, the application generates a landscape A4 PDF per eligible participant. Each PDF includes visual signature images in both institutional authority signature blocks (not cryptographic digital signatures), a unique certificate ID, and a QR code for public verification.
6. The application computes the PDF’s SHA-256 digest over its exact bytes, stores those bytes in GridFS, and records certificate metadata in MongoDB. A certificate ID is separately hashed using `ethers.id(certId)` for the proposed contract lookup.
7. The application seals a proof for the SHA-256 digest of the exact PDF bytes and non-identifying metadata in the proposed Polygon Amoy smart contract. No personally identifiable information is stored on-chain; the document and personal details remain off-chain. Certificate ID hashing with `ethers.id(certId)` is distinct and used only for deterministic identifier lookup.
8. The student accesses their own certificate through an authenticated vault. A third party can check the identifier via `/verify` or `/verify/:certId` and receive a minimal result.
9. An authorized institutional role may revoke a certificate according to institutional policy. The application records the action and updates the on-chain proof/status design as supported by the finalized contract; public verification reports the revoked state.
10. A user with a valid JWT may submit an external PDF to the scanner. The system returns heuristic indicators and limitations separately from certificate issuance and verification status; scanner output is not definitive evidence.

Submitted batch contents remain immutable. Approval and sealing status transitions may be updated by authorized actors without changing those contents. For a failed blockchain seal, the system should retry using the original stored PDF bytes and the already-computed SHA-256 digest; it must not regenerate the PDF during a retry. M2 must define replacement-certificate representation, on-chain status-change authorization, retry limits/idempotency, and behavior when the blockchain network is unavailable.

## Expected outcomes

If implemented and evaluated successfully, the capstone prototype is expected to provide:

- A documented and demonstrable end-to-end certificate batch workflow.
- Traceable HOD and Principal approval steps.
- Consistent generated PDFs with visual signature images in both authority blocks, identifiers, and verification QR codes.
- A student vault with ownership-based access control.
- A public verification flow that reports proof and revocation status without exposing unnecessary personal data.
- A demonstrable SHA-256 integrity check and a test-network blockchain proof flow.
- An authorized revocation path and auditable institutional actions.
- An external PDF scanner prototype that reports indicators with clear uncertainty.
- Project documentation covering architecture, security/privacy decisions, testing, and known limitations.

These are expected outcomes, not completed features or measured results.

## Preliminary development roadmap

| Phase | Planned work | Indicative deliverable |
|---|---|---|
| M1 — Project selection and problem definition | Confirm problem, stakeholders, scope, access boundaries, assumptions, and initial architecture. | Reviewed problem definition and scope. |
| M2 — Requirements and design | Refine functional/non-functional requirements; define roles, data model, API, approval state machine, threat/privacy considerations, and UI flows. | Requirements and design specification. |
| M3 — Foundation | Establish repository conventions, client/API skeleton, environment configuration, database connection, and authentication/authorization approach. | Runnable project foundation. |
| M4 — Batch and approvals | Implement CSV validation, batch records, coordinator workflow, and HOD/Principal approval path. | Demonstrable batch approval workflow. |
| M5 — Certificate production and storage | Implement PDF template, identifiers, QR codes, metadata, GridFS storage, and student vault access. | Stored and retrievable generated certificates. |
| M6 — Verification, integrity, and blockchain | Implement digest calculation, contract proof flow on Polygon Amoy, public verification, and revocation behavior. | Demonstrable verification lifecycle. |
| M7 — External PDF scanner | Implement authenticated upload and indicator reporting; document evaluation limits and safe handling. | Scanner prototype and findings format. |
| M8 — Integration and evaluation | Integrate modules; evaluate functional flows, access controls, error cases, privacy boundaries, and usability; prepare capstone submission. | Evaluated prototype and final report/demo. |

The phases are preliminary and should be aligned with the institute’s actual milestone calendar and the group’s division of work.

## Project limitations

- A SHA-256 comparison can show whether presented PDF bytes match the registered PDF digest, but does not prove the truth of certificate content, event attendance, or institutional authorization. `ethers.id(certId)` hashes the certificate identifier for lookup and must not be confused with the PDF’s SHA-256 integrity digest.
- Blockchain network availability, transaction delay, fees, test-network changes, and contract defects may affect proof registration and verification. Polygon Amoy is proposed for development and evaluation; production suitability is not established by this proposal.
- Hashes and certificate identifiers may be linkable or guessable. Public responses and contract fields need careful design to avoid leaking personal information or enabling enumeration.
- JWT access control depends on secure token issuance, storage, expiry, role management, and API enforcement. These controls remain to be designed and tested.
- CSV input can contain formatting errors, duplicates, unexpected values, or malicious content; validation and upload security are required.
- PDF generation and storage need operational safeguards, including backup, access logging, retention, and recovery policies that are not yet specified.
- PDF forensic techniques cannot reliably identify every edit or AI-assisted document and may incorrectly flag legitimate files. Results must not be represented as definitive proof.
- Two-stage approvals add accountability but can create delays or bottlenecks when approvers are unavailable. Delegation and escalation policy are not yet defined.
- The prototype’s legal, accessibility, scalability, and institutional integration requirements have not yet been assessed.
- The proposed system depends on the institution defining certificate templates, signing authority, account provisioning, records retention, and revocation policy.

## References

[1] A. Rustemi, F. Dalipi, V. Atanasovski, and A. Risteski, “A systematic literature review on blockchain-based systems for academic certificate verification,” *IEEE Access*, vol. 11, pp. 64679–64696, 2023, doi: 10.1109/ACCESS.2023.3289598.

[2] S. Narvekar, S. Patil, P. Motghare, T. Panaskar, and R. Pawar, “A secure framework for academic certificate authentication on Ethereum blockchain,” in *Proc. 2025 IEEE Int. Conf. Blockchain and Distributed Systems Security (ICBDS)*, Kolhapur, India, Oct. 2025, pp. 1–6, doi: 10.1109/ICBDS67396.2025.11377304.

[3] M. Obaid, A. Abumwais, R. Hodrob, and S. Odeh, “A blockchain-based framework for efficient and secure e-certification sharing and verification,” in *Proc. 25th Int. Arab Conf. Information Technology (ACIT)*, Zarqa, Jordan, Dec. 2024, pp. 1–6, doi: 10.1109/ACIT62805.2024.10876869.

## Conclusion

BlockVault proposes a controlled certificate lifecycle that links roster submission, institutional approval, consistent PDF production, secure document storage, and public verification. Its key architectural boundary is that personal data and PDFs remain in institutional storage while a blockchain proof is used only to support integrity checks. Public access is limited to verification and login, with protected operations behind JWT authentication and role authorization.

This Week 1 document establishes a preliminary problem definition, scope, and architecture for G02’s M1 work. The project remains at the planning stage: no application feature described here is implemented. The group should review the remaining assumptions, especially public verification responses, on-chain proof and revocation design, role policy, and scanner claims, before treating them as final requirements.
