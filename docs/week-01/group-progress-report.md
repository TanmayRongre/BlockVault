# BlockVault — Week 1 Group Progress Report

## 1. Project information

| Field | Details |
|---|---|
| Project | BlockVault — Blockchain-Based Institutional Certificate Generation, Verification and PDF Forensics System |
| Group | G02 |
| Group leader | Tanmay Rongre |
| Institute | Dr. Panjabrao Deshmukh Polytechnic, Amravati |
| Project guide | Shri R.H. Rathod |
| Reporting week | Week 01, 15–21 December 2026 |
| Milestone | M1 — Project Selection and Problem Definition |
| Status | Planning and preliminary research; no application implementation evidenced in the repository |

All requirements, workflows, architecture, and acceptance criteria in this report are proposed or planned. No application component or acceptance test is reported as implemented or executed.

## 2. Week 1 objectives

- Establish the certificate-management problem, project motivation, and institutional context.
- Review representative existing workflows and verification approaches.
- Define preliminary project scope, roles, access boundaries, and two-stage approval workflow.
- Prepare a preliminary requirements specification and identify acceptance criteria for later testing.
- Assess the feasibility, privacy implications, and risks of the proposed blockchain, storage, PDF generation, and forensic-analysis components.
- Record individual contributions and research sources in reviewable Week 1 documentation.

## 3. Executive summary

Four individual Week 1 Markdown contributions are present in the repository and each is associated with a Git commit under a contributor identity. Together they define the proposed BlockVault scope, analyze conventional certificate workflows, specify preliminary roles and requirements, and assess technical, economic, operational, security, and PDF-forensics feasibility. The four files contain 2,772 lines, 11 Mermaid diagrams, and 46 Markdown tables, including six explicitly identified comparative tables.

The consolidated requirements file enumerates 58 functional requirements, 18 non-functional requirements, 13 use cases, and 22 acceptance criteria. These are draft planning artifacts, not completed or tested application functionality. M1 progress is documented but should not be declared complete until the project guide and group confirm the requirements, unresolved choices, and milestone acceptance.

The research contribution set contains 12 distinct paper records: 11 verified IEEE publication records and one IEEE Xplore-indexed record that is not classified as an IEEE publication because its DOI is issued by ACM. Most reviews are explicitly abstract-based. One source file says a full text was consulted for paper [1], while other contribution text describes reviews as abstract-based; this report conservatively treats [1] as preliminary/abstract-based research until that reading can be confirmed. A consolidated bibliography and status record is in [references.md](references.md).

## 4. Consolidated problem statement and project scope

Institutions need a controlled way to convert event participant rosters into correctly approved certificates, preserve an auditable issuance record, and let recipients and third parties verify certificate status and document integrity. Manual spreadsheets, document templates, email approvals, and file archives can fragment roster handling, approval evidence, PDF versions, delivery, and later checks. A visual certificate or QR code alone does not prove that the presented PDF is the issued document.

BlockVault is proposed as an institutional event-certificate platform. Coordinators submit CSV participant batches whose contents become immutable after submission. HOD approval followed by Principal approval is mandatory before certificates are generated for issuance and sealed. The proposed application generates landscape A4 PDFs with both authority signature blocks represented by visual signature images, unique IDs, and QR verification links; stores PDFs off-chain in MongoDB GridFS; computes SHA-256 over final PDF bytes; and registers a non-identifying proof on Polygon Amoy. Public users can access login and BlockVault certificate-verification pages. Protected operations, including the external PDF forensic scanner, require JWT authentication and server-side role checks.

### Project objectives and scope

The proposed prototype aims to support coordinator CSV submission and validation, immutable batch contents, HOD and Principal approvals, consistent PDF generation, certificate ID and QR assignment, SHA-256 integrity checking, blockchain proof registration, GridFS storage, a student vault, authorized revocation, public verification, role-based access, and heuristic external-PDF indicators. Signature images are visual representations and are not cryptographic digital signatures.

Personally identifiable information and PDF contents are not to be stored on-chain. The scanner is an advisory analysis tool, not a definitive forgery or AI-authorship detector. Production deployment, legal certification, unspecified ERP/identity integrations, and conclusive AI detection are outside the current proposed scope.

## 5. Existing system analysis

The existing-system contribution compares representative manual and digital practices: spreadsheet rosters, Word mail merge and templates, manual signature placement, email or physical distribution, institution-by-institution inquiries, serial-number checks, centralized databases, QR lookups, cryptographic file checks, and blockchain-backed proofs. It correctly treats the conventional process as representative rather than a verified description of one particular college’s internal procedure.

The analysis identifies operational risks that depend on implementation: duplicate or mistyped data, inconsistent layouts, slow manual confirmation, incomplete records, weak audit trails, and limited visibility into revocation. It distinguishes visual signature images from cryptographic digital signatures and notes that QR navigation does not itself establish PDF byte integrity. Blockchain can anchor a digest, but it cannot prove that the submitted roster or institutional decision was truthful.

The contribution includes two Mermaid workflows: a representative conventional workflow and the proposed BlockVault lifecycle. Its research comparison uses three paper abstracts: CredChain (Ethereum, DApps, smart contracts, IPFS); ElimuChain (BSC and IPFS for multi-institution qualification management); and an AI-assisted Hyperledger Fabric certificate-validation paper. Research gaps are framed as design opportunities requiring full-text review, rather than claims of novelty.

## 6. Consolidated literature research findings

The four files identify 12 distinct papers across certificate verification, blockchain access control/privacy, and document forensics. The consolidated list avoids repeating full citations and tracks metadata/review limits in [references.md](references.md). At a high level:

- Certificate papers describe Ethereum/IPFS, BSC/IPFS, Hyperledger Fabric, QR-assisted lookup, hashes, smart contracts, and institutional certificate workflows. Abstracts support relevance to the proposed design, but do not validate BlockVault’s exact approval, role, storage, or retry choices.
- Access-control/privacy papers address blockchain-based authorization, role policy, delegation/revocation, or privacy-preserving data sharing. They concern other domains and cannot directly validate BlockVault’s JWT/RBAC design.
- Forensics papers discuss hidden metadata as contextual evidence, unsupervised patch anomaly detection, and a benchmark for scanned-document manipulation. Their reported datasets or metrics do not establish performance on BlockVault’s native PDF certificates.
- One certificate paper’s abstract reports perfect classification on a 10-sample dataset; that small abstract-reported sample is not a basis for general performance claims.

The available Week 1 documents mainly use abstracts. No full-text review is claimed by this report. The problem-definition file says one full text was consulted, which conflicts with abstract-based descriptions elsewhere; this needs contributor confirmation.

## 7. Preliminary research gaps

Based on the cited abstracts and the individual documents, the following questions remain for M2 and subsequent design work:

1. How should immutable source batches, corrections, approval transitions, and audit evidence be represented without silently changing submitted contents?
2. How should the API and contract enforce HOD-then-Principal approval and restrict issuance, revocation, and retries?
3. What data-minimization strategy reduces linkability of certificate IDs and hashes while still allowing public verification?
4. How should database state and blockchain state be reconciled after timeouts, reorgs, duplicate submissions, or failed seals?
5. How should a presented PDF’s SHA-256 be compared with the registered digest while keeping the PDF and PII off-chain?
6. What is the appropriate relationship between the public certificate verification flow and authenticated external-PDF forensics?
7. Which forensic indicators can be implemented safely within resource limits, and how will false positives, false negatives, and benign explanations be communicated?
8. What evaluation datasets and measurable performance/usability targets are suitable for the capstone prototype?
9. Which research-paper full texts can be lawfully accessed and reviewed in M2, including correction of incomplete citation metadata?

These are open questions, not claims that existing research has failed to address them.

## 8. System requirements and institutional workflow

The requirements contribution defines priority-labelled functional and non-functional requirements, business rules, user roles, proposed use cases, preliminary acceptance criteria, and traceability. Its unique counts are 58 functional requirements (FR-01–FR-58), 18 non-functional requirements (NFR-01–NFR-18), 13 use cases (UC-01–UC-13), and 22 acceptance criteria (AC-01–AC-22). Acceptance criteria are proposed future checks; no tests or acceptance execution are reported.

Functional coverage includes JWT login and role authorization, department-scoped HOD access, student ownership checks, CSV validation and immutable submitted contents, mandatory sequential approvals, PDF generation, IDs and QR codes, SHA-256 PDF integrity, GridFS storage, chain sealing and retry, student access, revocation, public verification, authenticated external PDF forensics, and audit logging. NFRs cover security, privacy, integrity, reliability, availability, performance/resource bounds, usability, maintainability, compatibility, accessibility, recoverability, and transparent forensic uncertainty.

The requirements file also records these proposed project constraints, subject to project-guide approval: a maximum 2 MB CSV upload, a maximum of 500 participants per batch, and a maximum 5 MB presented-PDF upload for public verification. They are not reported as implemented or tested limits.

Proposed workflow: Coordinator submits a roster; HOD reviews and approves or rejects with a reason; only after HOD approval can the Principal approve or reject; after both approvals, PDFs are generated and stored, their exact bytes are SHA-256 hashed, and proof sealing is attempted. A failed seal must retry using the original stored PDF and same hash. Students access only their own vault records. Public verifiers can check an identifier and optionally compare a presented PDF. Authorized institutional users may revoke. External PDF forensics is JWT-protected and returns heuristic findings.

## 9. Proposed system architecture

```mermaid
flowchart LR
    Coord[Coordinator] --> Web[React client]
    HOD[HOD] --> Web
    Principal[Principal] --> Web
    Student[Student] --> Web
    Public[Public verifier] -->|login or certificate verification| Web
    Web --> API[Express API: JWT and RBAC]
    API --> Workflow[Batch and approval workflow]
    Workflow --> DB[(MongoDB metadata, users and audit records)]
    Workflow --> PDF[PDF and QR generation after both approvals]
    PDF --> Hash[SHA-256 of finalized PDF bytes]
    PDF --> GridFS[(MongoDB GridFS: off-chain PDF)]
    Hash --> Contract[Solidity proof and revocation contract]
    Contract --> Chain[Polygon Amoy]
    API -->|JWT required| Forensics[External PDF heuristic scanner]
```

This is a proposed architecture only. It separates the React UI, Express trust boundary, institutional database and GridFS document storage, PDF/QR generation, PDF hashing, blockchain integration, and authenticated forensic analysis. It does not imply any of these components exist in the repository.

## 10. Technology stack and technical feasibility

The preliminary stack is React 19, Vite, Tailwind CSS v4 and React Router for the frontend; Node.js and Express for the API; MongoDB/Mongoose and GridFS for metadata and PDF bytes; Solidity, Hardhat and Ethers.js v6 for contract work; and Polygon Amoy as a test network. The feasibility document also proposes `pdf-lib`, `qrcode`, JWT, bcryptjs, Zod, Helmet, express-rate-limit, Multer and CSV parsing, with possible Vercel, Render and MongoDB Atlas development hosting.

The document assesses the JavaScript/EVM stack as compatible for a capstone prototype, with moderate-to-high feasibility for blockchain integration and moderate feasibility for heuristic PDF analysis. It identifies constrained hosting memory/storage, RPC availability, wallet nonce sequencing, GridFS quota, non-atomic database/chain writes, and forensic parser resource use as engineering risks. These are preliminary assessments, not implementation or benchmark results; vendor limits and pricing must be rechecked before deployment.

## 11. Security, privacy and PDF forensic considerations

- Store no PII or PDF contents on-chain. Even hashes can be linkable; certificate identifiers should resist enumeration and public responses should be minimal.
- Compute SHA-256 over final serialized PDF bytes for document integrity. `ethers.id(certId)` is a separate Keccak-256 identifier lookup key, not a PDF hash.
- Keep PDFs in GridFS and preserve finalized bytes and the same hash through failed-seal retries; do not regenerate on retry.
- Enforce JWT and server-side RBAC for protected coordinator, approver, student, revocation, and scanner operations. UI guards alone are insufficient.
- Keep public access limited to login and BlockVault certificate-verification routes; separate identifier/status lookup from optional PDF hash comparison.
- Treat external PDF metadata, structure, revision, font/image, provenance, and AI-related indicators as heuristic signals. Explain uncertainty and benign causes; do not claim definitive forgery or authorship detection.
- Use upload validation, size/time/resource controls, temporary-data cleanup, safe error responses, rate limiting, and audit logs as proposed security requirements that still require implementation and testing.

## 12. Individual member contribution matrix

| Member | Assigned module | Actual work evidenced | Documentation file | Research papers listed | Deliverable / commit |
|---|---|---|---|---:|---|
| Tanmay Rongre | Project planning, problem definition and preliminary architecture | Defined problem, objectives, scope, stakeholders, access boundaries, architecture, lifecycle and roadmap; added three certificate-verification papers. | [problem-definition.md](problem-definition.md) | 3 | Commit `8d575fef9a05b9bd277b937e5235509a0cc05639` |
| Atharav Kalore | Existing system analysis and preliminary research | Analyzed manual/centralized/QR/blockchain workflows, limitations, comparative approaches and preliminary research gaps; documented two workflows. | [existing-system-analysis.md](existing-system-analysis.md) | 3 | Commit `ee6a248ffaacbedbe84596f7e216cd938acd70b8` |
| Shreyash Bhawne | Requirements engineering and institutional workflow design | Defined roles/permissions, 58 FRs, 18 NFRs, 13 use cases, 22 acceptance criteria, workflow/state models and open requirements. | [system-requirements.md](system-requirements.md) | 3 candidate papers; metadata was initially incomplete and is reconciled in [references.md](references.md) | Commit `8663d12c3c63b7edc844d8e210ae441c07aeb751` |
| Atharv Bhil | Technical feasibility, blockchain architecture and PDF forensics | Assessed stack, hashing, proof/sealing lifecycle and recovery, GridFS/PDF generation, forensic heuristics, deployment, economics, risks and open decisions. | [technical-feasibility.md](technical-feasibility.md) | 3 | Commit `f87c7c0199d2638d1731b21d7b7a390c534fa2e5` |

This matrix records repository evidence and documented assignments; it does not estimate hours or independently establish the depth of each member’s reading.

## 13. Verified Git commit history and change analysis

The current branch is `main`, aligned with `origin/main`; the working tree was clean during inspection. Each Week 1 contribution is a separate addition-only commit.

| Member / author identity | Full commit SHA | Commit date (local offset in Git) | Commit message | Files changed | Insertions / deletions | Contribution summary |
|---|---|---|---|---|---:|---|
| Tanmay Rongre (`TanmayRongre`, tanmayrongre2008@gmail.com) | `8d575fef9a05b9bd277b937e5235509a0cc05639` | 2026-12-20 17:15:53 +05:30 | docs: define BlockVault project scope and problem statement | `docs/week-01/problem-definition.md` | +287 / 0 | Problem definition, scope, preliminary architecture and research background. |
| Atharav Kalore (`atharav`, atharavkalore10@gmail.com) | `ee6a248ffaacbedbe84596f7e216cd938acd70b8` | 2026-12-20 20:28:45 +05:30 | docs: analyze existing institutional certificate management systems | `docs/week-01/existing-system-analysis.md` | +448 / 0 | Existing workflow analysis and preliminary literature review. |
| Atharv Bhil (`AtharvBhil`, atharvbhil08@gmail.com) | `f87c7c0199d2638d1731b21d7b7a390c534fa2e5` | 2026-12-20 22:06:35 +05:30 | docs: evaluate blockchain PDF generation and forensic analysis feasibility | `docs/week-01/technical-feasibility.md` | +851 / 0 | Technical feasibility, blockchain/PDF architecture and forensic analysis. |
| Shreyash Bhawne (`Shreyash Bhawne`, shreyashbhawne45@gmail.com) | `8663d12c3c63b7edc844d8e210ae441c07aeb751` | 2026-12-20 22:52:52 +05:30 | docs: define institutional roles approval workflow and system requirements | `docs/week-01/system-requirements.md` | +1186 / 0 | Requirements, roles, workflow, use cases and preliminary acceptance criteria. |

Git identity notes: Tanmay’s initial repository commit uses `Tanmay Rongre` while the Week 1 commit uses `TanmayRongre`, with the same email address. Atharav’s author display name is `atharav`, while the contribution assignment names Atharav Kalore; the author email is consistent with that attribution but the group should confirm preferred display identity. No authorship was changed.

## 14. Consolidated documentation statistics

Counts below cover the four Week 1 individual Markdown files present in `docs/week-01` at review time, not this report or the new references file.

| Measure | Actual count | Counting note |
|---|---:|---|
| Individual Week 1 documentation files | 4 | The four requested contribution files are present. |
| Total lines | 2,772 | Sum of file line counts: 287 + 448 + 1,186 + 851. |
| Distinct research-paper records | 12 | Three listed in each contribution file; no exact DOI/title duplicate found. |
| IEEE publication records | 11 verified IEEE publications; 1 additional non-IEEE-classified indexed record | Paper [7] is indexed by IEEE Xplore but has an ACM DOI and is not counted as an IEEE publication. |
| Additional technical references | 12 | NIST/standards and vendor/library documentation in the feasibility file. |
| Mermaid diagrams | 11 | 1 + 2 + 4 + 4 across the four files. |
| Markdown tables | 46 | Counts pipe-table separator rows; includes matrices, requirement tables and comparison tables. |
| Explicit comparison tables | 6 | Two in existing-system analysis and four in technical feasibility, identified by comparison purpose/title. |
| Functional requirements | 58 | Unique FR-01–FR-58 in system-requirements.md. |
| Non-functional requirements | 18 | Unique NFR-01–NFR-18. |
| Use cases | 13 | Unique UC-01–UC-13. |
| Acceptance criteria | 22 | Unique AC-01–AC-22; proposed, not executed. |

The system-requirements file contributes the formal FR/NFR/use-case/acceptance counts. The other files do not define additional uniquely numbered requirements or test cases.

## 15. Milestone M1 progress

Repository evidence shows substantial M1 planning documentation: problem and scope definition, existing-system analysis, preliminary research, requirements, workflow design, architecture, and feasibility assessment. M1 completion is **not asserted** here. The documents remain drafts and include open institutional, technical, bibliographic, and evaluation decisions that require review by the project guide and group.

No frontend, backend, API, database schema, smart contract, deployment, scanner, or application test is evidenced in the repository. The documented acceptance criteria are planned future checks, not test results.

## 16. Risks and unresolved decisions

- Obtain guide approval for the proposed limits: 2 MB CSV upload, 500 participants per batch, and 5 MB public verification PDF upload. The initial project specification did not specify these values.
- Define certificate ID entropy/format and review linkability or enumeration risks from on-chain hashes.
- Finalize on-chain contract fields, issuer controls, revocation semantics, confirmation policy, transaction reconciliation, and retry authorization/idempotency.
- Define external forensic file/page/time limits, heuristic methodology, safe error handling, and evidence-retention policy.
- Decide public verification status precedence when MongoDB, GridFS, and chain state disagree or RPC is unavailable.
- Confirm institutional account provisioning, department authorization, signature image governance, data retention, backups and recovery.
- Set measurable performance, usability, accessibility, security and forensic-evaluation targets before implementation/testing.
- Reconcile the claimed full-text review status for Tanmay’s paper [1]; complete full-text literature work in M2 where access permits.
- Confirm the bibliographic publisher/DOI treatment for reference [7] and retain provenance for all research claims.
- Recheck version-sensitive hosting, storage quotas, pricing and network limits before deployment decisions.

## 17. Week 2 action plan

1. Ask the project guide and all members to review the consolidated problem, scope, roles and requirements; record decisions and owners.
2. Seek project-guide approval for the proposed 2 MB CSV, 500-participant batch, and 5 MB public verification PDF limits.
3. Verify the candidate references’ publisher metadata and document which papers each member can review in full text.
4. Conduct the planned M2 literature survey with consistent extraction fields: problem, method, results, limitations and relevance.
5. Resolve system boundaries and state transitions for immutable batch contents, approvals, certificate generation, sealing, retries and revocation.
6. Define data-flow, privacy/linkability assumptions, public response fields, JWT/RBAC rules and forensic-upload constraints.
7. Agree measurable acceptance/performance criteria and an implementation-stage validation plan without presenting them as already tested.
8. Record guide-approved decisions and update the appropriate requirements/design artifacts through separately attributed contributions.

## 18. Conclusion

Week 1 produced four individually attributed planning documents covering BlockVault’s problem definition, existing approaches, institutional requirements and technical feasibility. The materials provide a coherent proposed direction: immutable submitted batch contents; mandatory HOD and Principal approval; PDF generation and GridFS storage; SHA-256 integrity checks; privacy-preserving Polygon Amoy proofs; public certificate verification; authorized revocation; and JWT-protected, advisory PDF forensics.

The documentation represents planning and preliminary research, not implemented features or completed tests. The next step is group and guide review, resolution of the listed inconsistencies and open decisions, and a more detailed M2 literature survey. Bibliographic metadata and review-status notes are consolidated in [references.md](references.md).
