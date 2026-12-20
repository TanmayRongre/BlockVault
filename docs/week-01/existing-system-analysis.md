# BlockVault — Existing System Analysis and Preliminary Research

**Implementation status:** Planning and research phase only. No application features, smart contracts, APIs, or forensic scanners have been implemented. All BlockVault capabilities described in this document are **proposed**.

---

## 1. Project Information

| Field | Details |
|---|---|
| **Project Name** | BlockVault |
| **Project Title** | Blockchain-Based Institutional Certificate Generation, Verification and PDF Forensics System |
| **Institute** | Dr. Panjabrao Deshmukh Polytechnic, Amravati |
| **Group** | G02 |
| **Group Leader** | Tanmay Rongre |
| **Project Guide** | Shri R.H. Rathod |
| **Week** | 01 |
| **Milestone** | M1 — Project Selection and Problem Definition |
| **Assigned Contribution Area** | Existing System Analysis and Preliminary Research |
| **Repository** | https://github.com/TanmayRongre/BlockVault.git |
| **Document Status** | Week 1 draft for review prior to commit |
| **Implementation Status** | No application features implemented (planning and research phase) |

---

## 2. Introduction

Educational and technical institutions routinely issue certificates to recognize student participation and achievement in technical workshops, seminars, college competitions, sports events, training programs, and other authorized institutional activities. These credentials serve as supporting evidence for academic portfolios, internship applications, scholarship evaluations, and employment screening. Because recipients present them to external parties who did not witness the underlying event, the trustworthiness of a certificate depends on three interconnected properties: authorized institutional approval prior to issuance, reliable preservation of the issued record, and a dependable mechanism by which third parties can verify both origin and document integrity.

Across academic institutions, certificate issuance and verification practices vary considerably. Some activities rely on manual document preparation and physical distribution, whereas others use desktop publishing templates, spreadsheets, email delivery, or centralized web portals. Independently of the specific toolset, fragmented workflows can introduce administrative bottlenecks, version inconsistencies, weak auditability, and vulnerability to unauthorized alteration. At the same time, emerging blockchain-based credential systems seek to reduce forgery and verification delays by anchoring cryptographic proofs on distributed ledgers [1]–[3], while recent work has begun exploring automated or AI-assisted document inspection alongside ledger-backed records [3].

Before designing and implementing BlockVault, it is essential to systematically examine how institutional certificates are commonly managed today, how existing verification mechanisms operate, where their potential technical and procedural weaknesses lie, and what current IEEE research establishes—and leaves open—for further investigation. Consistent with the project scope defined in `docs/week-01/problem-definition.md`, this document presents a preliminary analysis of existing systems, forgery and document-integrity challenges, AI-related PDF forensic considerations, and three verified IEEE publications to inform BlockVault's requirements and architecture during milestone M2.

---

## 3. Existing Institutional Certificate Management

Institutions do not follow a single universal workflow for issuing event certificates; processes differ by department, event scale, available software, and administrative policy. The subsections below summarize commonly used conventional approaches together with their general advantages and potential limitations.

### 3.1 Manual Certificate Preparation

In small-scale workshops or departmental events, staff or student volunteers often prepare certificates individually using word processors or graphic design tools, typing each participant's name, roll number, department, and event title directly into a layout file.

- **General advantages:** Requires minimal technical setup, no specialized server infrastructure, and allows flexible visual customization for one-off events.
- **Potential limitations:** Time-consuming for large participant counts, prone to typographical and formatting inconsistencies, difficult to scale across recurring events, and lacks a structured record linking generated files to approved participant rosters.

### 3.2 Spreadsheet-Based Participant Management

Event coordinators frequently collect and organize participant data in spreadsheets (such as Microsoft Excel or Google Sheets), often combining registration forms, attendance logs, and award categories in a single workbook.

- **General advantages:** Widely familiar to faculty and coordinators, easy to sort and filter, and inexpensive to adopt.
- **Potential limitations:** Weak schema enforcement increases the risk of duplicate entries, missing fields, or inconsistent spelling; shared spreadsheets can be edited after approval without an immutable audit trail; and access control relies on manual file sharing settings.

### 3.3 Microsoft Word Mail Merge

To reduce repetitive typing, coordinators commonly pair a spreadsheet roster with Microsoft Word mail merge to batch-generate certificates from a single document template.

- **General advantages:** Automates repetitive text substitution, supports moderately large participant lists, and operates offline using standard office software.
- **Potential limitations:** Sensitive to spreadsheet formatting issues (such as trailing spaces or unexpected encodings), typically generates local files without centralized versioning or unique verification identifiers, and does not inherently bind the output to an institutional approval workflow or cryptographic hash registry.

### 3.4 Template-Based Certificate Generation

Some event teams use desktop or browser-based graphic templates (for example, presentation slides or online design platforms) to produce visually polished PDF or image certificates.

- **General advantages:** Produces consistent typography and attractive layouts quickly; reusable templates help preserve visual branding across events.
- **Potential limitations:** Reusable template files stored on shared drives may be accessed or repurposed by unauthorized individuals; visual appearance alone does not distinguish a legitimately issued certificate from an unofficially generated copy; and template platforms generally do not maintain institution-controlled verification registries or revocation records.

### 3.5 Manual Signature Placement

Authorizing signatures are often applied either by physically signing printed sheets with ink or by inserting scanned signature images into digital templates before exporting to PDF.

- **General advantages:** Familiar to institutional staff, straightforward to integrate with conventional print or desktop-export workflows, and visually recognizable to human readers.
- **Potential limitations:** Wet-ink signing creates delays for large batches; stored image files of signatures can be copied or misplaced if not tightly restricted; and placing a visual image into a PDF does not cryptographically bind the signature to the document contents or prove who authorized the specific export.

### 3.6 Email-Based Certificate Distribution

Digital certificates are frequently emailed individually or through bulk-mail scripts to participants as PDF attachments or shared-drive links.

- **General advantages:** Eliminates printing and postage costs, enables rapid delivery, and allows recipients to retrieve copies from email archives.
- **Potential limitations:** Attachments can be misrouted to incorrect addresses, lost when student email accounts change or expire, or accidentally sent as unapproved drafts; email does not provide a unified institutional student vault, nor does it give external verifiers an authoritative lookup endpoint.

### 3.7 Physical Certificate Distribution

Traditional printed certificates are signed, stamped with an institutional seal, and handed out during event closing ceremonies or collected later from departmental offices.

- **General advantages:** Tangible record valued in formal ceremonies, straightforward to present in person, and can incorporate physical deterrents (such as embossed seals or specialized paper).
- **Potential limitations:** Susceptible to physical loss, wear, and damage; costly to reprint; slow to verify remotely because employers or external institutions must contact the issuer; and vulnerable to high-resolution scanning and digital editing when photocopies or scans are requested.

---

## 4. Existing Certificate Approval and Signing Procedures

Before an event certificate is released, institutions generally expect internal oversight to confirm that the event occurred, that listed participants actually attended or won, and that institutional branding is used appropriately. Common procedural stages include:

1. **Coordinator preparation:** An event coordinator compiles participant lists from attendance sheets or registration exports and drafts certificate details (event name, date, category, and role).
2. **Administrative approval:** Depending on institutional policy, administrative staff check formatting, naming conventions, event approval letters, and budget or attendance records.
3. **Department-level authorization:** The Head of Department (HOD) or equivalent faculty authority reviews departmental participation lists before forwarding them for higher-level endorsement.
4. **Institutional signatures:** Final authorization often involves senior leadership (such as the Principal or Director) signing printed batches or authorizing insertion of official signature assets.
5. **Manual record maintenance:** Signed copies, dispatch registers, or scanned PDFs may be filed in physical binders, local computers, or shared cloud folders.
6. **Approval tracking:** Status updates frequently move informally through printed routing slips, messaging apps, or email threads rather than a single traceable state machine.
7. **Accountability challenges:** When rosters are revised across multiple email attachments or spreadsheets, it can become difficult after the fact to confirm exactly which version of a participant list received approval, when each approval occurred, or whether an unapproved row was added prior to PDF export.

### 4.1 Visual Signature Images vs. Cryptographic Digital Signatures

It is technically important to distinguish between **visual signature images** and **cryptographic digital signatures**:

- A **visual signature image** (such as a scanned PNG or JPEG inserted into a certificate template) is merely graphical content embedded inside a document. It conveys human-readable appearance but provides no mathematical proof of signer identity, signing time, or document integrity. Anyone who obtains the image file can place it onto another document, and altering text elsewhere in a PDF does not invalidate the image.
- A **cryptographic digital signature** (based on public-key cryptography, such as PKCS#7/CMS signatures in PDF standards) applies a signer's private key to a cryptographic hash of the document bytes. Verifiers holding the corresponding public key or trusted certificate can detect even a single-bit alteration made after signing and verify possession of the signing key.

For accuracy and transparency, BlockVault's proposed certificate PDFs include **visual signature images** in both institutional authority signature blocks (HOD and Principal) for conventional visual presentation; those images are **not** cryptographic digital signatures. Instead, integrity verification in BlockVault is proposed to rely on SHA-256 hashing of the exact PDF bytes combined with blockchain-backed proof registration after both institutional approvals are recorded.

---

## 5. Existing Certificate Verification Methods

External stakeholders (such as employers, recruiters, scholarship committees, or receiving institutions) encounter a range of verification mechanisms depending on how a credential was issued.

### 5.1 Manual Verification Through Issuing Institutions

A verifier contacts the issuing college by email, phone, or postal letter and requests confirmation of a candidate's name, event, and certificate details against institutional archives.

- **Strengths:** Relies directly on the authoritative issuer.
- **Limitations:** Often slow and labor-intensive, depends on staff availability and record retention quality, and scales poorly during peak recruitment or admissions cycles [1]–[3].

### 5.2 Certificate Serial Number Verification

Printed or digital certificates may carry a sequential or structured serial number that staff or an online form cross-references against an internal register.

- **Strengths:** Helps distinguish individual certificates and organize issuance logs.
- **Limitations:** Predictable serial formats can be guessed or reused in forged copies unless paired with independent content checks; a valid serial number alone does not prove that the recipient name or event title displayed on a presented PDF matches the issued record.

### 5.3 Centralized Database Verification

Some institutions host web portals where verifiers enter a certificate identifier to query a centralized SQL or NoSQL database maintained by the institution.

- **Strengths:** Substantially faster than manual correspondence and enables immediate status lookup (e.g., valid or revoked).
- **Limitations:** Creates a single point of failure and trust; availability depends on continuous server maintenance; database administrators or compromised accounts could theoretically alter records unless independent audit logs or external proofs exist; and institutions may discontinue portals for older events.

### 5.4 QR-Code-Based Verification

Modern digital and printed certificates often include a Quick Response (QR) code encoding a verification URL or certificate identifier.

- **Strengths:** Convenient, mobile-friendly, reduces typing errors during lookup, and bridges physical and digital verification workflows.
- **Limitations:** **A QR code alone does not guarantee document authenticity.** A QR code is simply a machine-readable data carrier. An attacker can copy a genuine QR code from a valid certificate onto a forged PDF, or print a QR code that redirects to a deceptive look-alike website controlled by the attacker. Reliable verification requires checking that the target domain is genuinely controlled by the institution **and** confirming that the presented document's cryptographic hash matches the authoritative record for that identifier.

### 5.5 Cryptographic Document Verification

Cryptographic hashing (such as SHA-256) maps the exact byte sequence of a digital file (e.g., a PDF) to a fixed-length 256-bit digest. Changing even one character, pixel, or metadata field changes the resulting digest unpredictably.

- **Strengths:** Enables exact byte-level integrity checking independent of visual appearance.
- **Limitations:** A hash alone must be retrieved from a trusted, tamper-evident source; if an attacker controls the database storing the reference hash, the hash itself can be substituted. Furthermore, hashing detects modification *after* digest computation—it cannot determine whether the source data was accurate prior to hashing, and re-saving or compressing a legitimately issued PDF alters its bytes and invalidates an exact-byte hash match.

### 5.6 Blockchain-Based Verification

Blockchain-based approaches store cryptographic hashes, verification metadata, or issuance/revocation states on a distributed, append-only ledger via smart contracts or chaincode [1]–[3].

- **Strengths:** Offers tamper-evident proof storage, reduces sole reliance on a single centralized verification database, enables independent integrity checks, and supports automated verification workflows [1]–[3].
- **Limitations:** Introduces network dependency, transaction latency, fee or infrastructure governance considerations, privacy risks if personally identifiable information (PII) is placed on public ledgers, and operational complexity for key management and smart contract maintenance. Furthermore, blockchain immutability does not validate the truthfulness of data before it is written on-chain.

---

## 6. Limitations of Existing Systems

When evaluating limitations of existing approaches, it is important to distinguish between **(a) potential limitations inherent to general workflow patterns** and **(b) specific problems reported in verified peer-reviewed literature**.

### 6.1 Potential Limitations of Conventional Workflows

The following risks apply broadly to manual, spreadsheet-based, or fragmented institutional workflows, though their actual severity varies by institution and internal controls:

- **Certificate duplication:** Without enforced unique identifiers and batch-level deduplication, accidental duplicate issuance or deliberate cloning of legitimate records can occur.
- **Unauthorized PDF modification:** Unprotected PDFs lacking cryptographic hash anchoring or digital signatures can be edited using common PDF editors.
- **Forged institutional signatures:** Stored signature image assets copied from legitimate certificates or shared drives can be placed onto unauthorized layouts.
- **Manual verification delays:** Email- or paper-based verification requests require human lookup in physical binders or local folders.
- **Centralized database dependency:** Verification portals tied to a single database are vulnerable to server downtime, loss of hosting continuity, or privileged insider modification.
- **Lack of transparent approval records:** Informal approvals over email or messaging platforms make it difficult to audit who authorized a roster and whether contents changed afterward.
- **Inconsistent certificate issuance procedures:** Different departments or student committees may adopt disparate templates, naming conventions, and archiving habits.
- **Difficulty managing certificate revocation:** Correcting an erroneously issued certificate or revoking one due to misconduct is difficult when distributed PDFs contain no live status check.
- **Lack of independent document-integrity verification:** Third-party verifiers who lack a registered cryptographic digest cannot independently verify whether a presented PDF matches the exact file issued.

### 6.2 Limitations Documented in Reviewed IEEE Literature

In the abstracts of the three verified IEEE publications reviewed for this milestone:

- Ahmed *et al.* [1] characterize traditional certificate verification methods as flawed due to inefficiencies, susceptibility to fraud, and reliance on manual processes that compromise security and expedience.
- Said *et al.* [2] highlight the prevalence of fake educational credentials as a threat to education and job markets, note weaknesses in conventional verification methods, and observe that existing blockchain initiatives often focus narrowly on a single institution or education level while lacking comprehensive features.
- Mala K *et al.* [3] note that as institutions issue growing volumes of academic, workshop, and competition certificates, manual verification processes remain time-intensive and error-prone.

These citations reflect the framing stated in the accessible abstracts of [1]–[3]; broader empirical measurements of specific institutions are outside the scope of this preliminary analysis.

---

## 7. Certificate Forgery and Document Integrity Challenges

Certificate forgery generally targets the gap between what a document *looks like* to a human reviewer and what can be *cryptographically proven* about its origin and bytes. From a defensive and institutional-security perspective, key threat patterns include:

- **Unauthorized changes to certificate information:** Altering recipient names, roll numbers, event dates, award rankings (e.g., changing participation to first place), or issuing department names on an otherwise legitimate layout.
- **Modification of existing PDF documents:** Using PDF editing software to replace text layers, overlay white boxes with new text, or append incremental updates to an originally issued PDF.
- **Reuse of certificate templates:** Obtaining an institutional template file (or recreating one visually from publicly shared photos of certificates) to issue unofficial credentials without authorization.
- **Unauthorized signature image placement:** Extracting or reusing scanned signatures of faculty or leadership to give fabricated documents an appearance of official endorsement.
- **Certificate identifier duplication:** Reusing a real certificate's serial number or QR code on a modified copy belonging to a different individual.

### 7.1 Visual Authenticity vs. Cryptographic Integrity

A core principle of document security is that **visual authenticity is distinct from cryptographic integrity**:

- **Visual authenticity** refers to whether a certificate *appears* genuine—correct logo, fonts, border, seal, and signature layout. Modern design tools and generative software make visual imitation increasingly accessible, so human inspection alone is unreliable against careful forgery.
- **Cryptographic integrity** verifies mathematically whether a specific digital file's byte sequence matches a registered digest (such as SHA-256) produced by an authorized process. Even subtle, visually imperceptible edits alter the digest and trigger a mismatch.

Detection and prevention therefore require combining controlled institutional issuance, immutable approval and batch records, authoritative unique identifiers, and cryptographic byte-level verification rather than relying on visual appearance alone.

---

## 8. AI-Generated Documents and PDF Forensics

As generative tools and sophisticated PDF editors become widely available, institutions and reviewers face growing uncertainty when inspecting **external PDFs**—documents issued outside a given institution's own blockchain registry or presented without a verifiable on-chain proof.

### 8.1 Preliminary Forensic Challenges and Signals

Preliminary research and standard PDF structure analysis highlight several categories of indicators that forensic tools may inspect:

- **AI-generated certificate-like documents:** Synthetic layouts, logos, stamps, or signature-like graphics can resemble legitimate certificates visually, making automated detection challenging as generation quality improves.
- **PDF metadata inconsistencies:** Mismatches between creation timestamps, modification timestamps, author fields, producer strings, or expected issuance periods.
- **Editing software metadata:** Producer or creator tags referencing general-purpose PDF editors, image-editing applications, or browser print-to-PDF tools rather than an expected document-generation pipeline.
- **Incremental PDF revisions:** PDFs support appending updates after the original `%%EOF` marker, allowing later modifications to be stored as revision layers without fully rewriting the earlier object stream.
- **Font inconsistencies:** Mixed font subsets, mismatched kerning, or newly embedded fonts appearing only inside specific fields (such as a recipient's name or award title).
- **Image-only PDF documents:** PDFs containing rasterized page images rather than selectable text streams, which can originate either from legitimate physical scanning or from attempts to flatten edited graphics and obscure text layers.
- **Document provenance:** Absence of traceable origin information (such as issuing pipeline metadata, cryptographic signatures, or externally anchored hashes).

### 8.2 Important Interpretive Limitations

**Unusual metadata, editing software tags, incremental PDF revisions, font differences, image-only structures, and AI-related indicators do not independently establish document forgery.** Legitimate documents routinely exhibit these characteristics for benign reasons—for example, a student scanning a genuine printed certificate into an image-only PDF, a recipient re-saving a certificate from a browser, accessibility tools rewriting PDF objects, or an institution using desktop graphic software to export an official event template.

Accordingly, **BlockVault's proposed external PDF scanner will provide heuristic risk assessments and advisory indicators—not definitive proof of tampering or AI authorship.** Its results must be interpreted by authenticated reviewers alongside conventional verification methods and must never be used alone to accuse a holder of fraud or certify an unknown document as authentic. Because false positives and false negatives are inherent to heuristic and AI-indicator techniques, external PDF scanning in BlockVault is strictly separated from BlockVault's cryptographic verification of institutionally issued certificates.

---

## 9. Preliminary IEEE Research Review

This section reviews the three assigned IEEE candidate publications. All three publication records were independently verified using Crossref, OpenAlex, Semantic Scholar, and official IEEE Xplore/DOI identifiers. Because full-text PDFs were either behind publisher subscription barriers ([1], [3]) or not retrieved locally during this preliminary Week 1 pass ([2], which is published under Gold Open Access, CC BY-NC-ND 4.0), **all three analyses below are explicitly labeled as abstract-based**. Detailed full-text evaluation—particularly of [2]—is deferred to milestone M2. No copyrighted PDFs were downloaded or stored in this repository.

### 9.1 Paper [1]: CredChain (2024)

- **Verified title:** *CredChain: Academic and Professional Certificate Verification System using Blockchain*
- **Authors:** Saniyat Al Ahmed, Rifat Al Mamun Rudro, Afrina Jannat Prity, Suman Saha, Nafees Mansoor, and Kamruddin Nur
- **Publication year and venue:** 2024, *2024 International Conference on Advances in Computing, Communication, Electrical, and Smart Systems (iCACCESS)*, Dhaka, Bangladesh, pp. 1–6
- **DOI and URL:** `10.1109/iCACCESS61735.2024.10499520` — https://ieeexplore.ieee.org/document/10499520/
- **Review status:** Abstract-based (closed access; full text not reviewed)
- **Research problem:** Traditional academic and professional certificate verification methods suffer from inefficiencies, fraud susceptibility, and manual processes that weaken both security and verification speed [1].
- **Proposed methodology:** CredChain uses Ethereum-based decentralized applications (DApps) and smart contracts integrated with the InterPlanetary File System (IPFS) for decentralized document storage, along with algorithms for certificate uploading, verification, and retrieval [1].
- **Relevant documented findings:** The abstract reports that CredChain was tested and validated, demonstrating effectiveness in mitigating fraudulent-certificate risk and streamlining verification accurately. Quantitative metrics (such as latency, gas cost, or test-set size) are not reported in the accessible abstract [1].
- **Limitations:** No explicit system limitations are detailed in the accessible abstract. Because the review is abstract-based, evaluation of gas fees, scalability, revocation handling, and access-control granularity requires full-text consultation during M2.
- **Relevance to BlockVault:** Directly relevant as an Ethereum-compatible smart-contract architecture separating off-chain document storage from on-chain verification records.
- **Differences from proposed BlockVault:** CredChain pairs Ethereum with decentralized IPFS storage [1]. BlockVault instead proposes Polygon Amoy (an EVM-compatible testnet) with institution-controlled MongoDB GridFS storage, mandatory two-stage HOD and Principal approvals over immutable CSV batches, zero-PII on-chain proofs, and a separate JWT-protected external PDF forensic scanner.

### 9.2 Paper [2]: ElimuChain — Educational Qualifications Management (2025)

- **Verified title:** *A Comprehensive Blockchain-Based System for Educational Qualifications Management and Verification to Counter Forgery*
- **Authors:** Said H. Said, Ramadhani S. Sinde, Efraim M. Kosia, and Mussa A. Dida
- **Publication year and venue:** 2025, *IEEE Access*, vol. 13, pp. 31562–31589
- **DOI and URL:** `10.1109/ACCESS.2025.3542545` — https://doi.org/10.1109/ACCESS.2025.3542545 (IEEE Xplore: https://ieeexplore.ieee.org/document/10890967/)
- **Review status:** Abstract-based (Gold Open Access under CC BY-NC-ND 4.0; full text not yet reviewed in Week 1, planned for M2)
- **Research problem:** Forged educational credentials undermine meritocracy in education and employment, while conventional verification methods remain weak. Existing blockchain initiatives are described as fragmented because they often target only a single institution or education level and omit features needed for comprehensive management [2].
- **Proposed methodology:** The authors propose a multi-level, multi-institution system providing a unified verification center for employers and other verifiers. As a proof of concept, they implement **ElimuChain**, a DApp built with smart contracts and IPFS, deployed on Binance Smart Chain (BSC) in the Tanzanian educational context [2].
- **Relevant documented findings:** The abstract states that ElimuChain effectively manages certification and verification while appearing cost-effective, scalable, and efficient. It further notes that transactional latency and throughput comparisons favored the proposed solution over prior counterparts evaluated in the study; exact numerical benchmarks are not included in the abstract [2].
- **Limitations:** Specific limitations and edge cases (such as governance overhead across institutions, privacy controls, or failure recovery) are not stated in the accessible abstract and require full-text review during M2.
- **Relevance to BlockVault:** Reinforces the value of EVM-compatible smart contracts for cost-conscious credential verification and highlights the need to evaluate latency, throughput, and lifecycle management beyond proof storage alone.
- **Differences from proposed BlockVault:** ElimuChain targets national, multi-level educational qualification verification on BSC with IPFS [2]. BlockVault is scoped to a single institution's event certificates, using MongoDB GridFS, Polygon Amoy testnet proofs, sequential HOD and Principal approvals, and strictly separated public versus authenticated routes.

### 9.3 Paper [3]: AI-Assisted Hyperledger Fabric Verification (2025)

- **Verified title:** *Blockchain-based Certificate Verification System with AI-Assisted Content Validation using Hyperledger Fabric*
- **Authors:** Mala K, Varun Yadav S T, C P Shankara, Lokesh H T, Manoj K V, and Darshan B T
- **Publication year and venue:** 2025, *2025 International Conference on Sustainable Communication Networks and Application (ICSCN)*, Theni, India, pp. 406–412
- **DOI and URL:** `10.1109/ICSCN67106.2025.11308214` — https://ieeexplore.ieee.org/document/11308214/
- **Review status:** Abstract-based (closed access; full text not reviewed)
- **Research problem:** Educational institutions issue increasing volumes of academic, workshop, and competition certificates, while manual verification remains slow, error-prone, and challenging to authenticate reliably [3].
- **Proposed methodology:** The system combines a permissioned **Hyperledger Fabric** blockchain with a Python-based AI content validation module. The AI module analyzes uploaded certificates to identify key identifiers (institution names, departments, and program details). Only validated certificates generate **SHA-256 hashes** stored immutably on Hyperledger Fabric. Verified certificates embed **QR codes** linking to blockchain verification endpoints [3].
- **Relevant documented findings:** The accessible abstract reports that testing on a dataset of ten samples yielded perfect classification accuracy across all evaluated metrics [3]. These results are abstract-reported only; no underlying confusion matrix, sample composition, or statistical confidence bounds were accessible for independent verification in Week 1.
- **Limitations:** While formal limitations are not explicitly stated in the accessible abstract, the abstract-reported validation dataset consists of only **ten samples**, which is far too small to generalize performance across diverse templates, scan qualities, or adversarial forgeries. Detailed AI model architecture, false-positive rates, storage design, and revocation handling are not reported in the abstract.
- **Relevance to BlockVault:** Directly relevant because it targets the same institutional event-certificate domain (academic achievements, workshops, competitions), uses SHA-256 hashing with QR-linked verification, and pairs blockchain records with AI-assisted document inspection—enabling architectural comparison between Hyperledger Fabric and EVM-compatible chains.
- **Differences from proposed BlockVault:** Mala K *et al.* use permissioned Hyperledger Fabric and run AI content validation *before* hashing uploaded certificates [3]. BlockVault proposes generating PDFs internally *only after* human HOD and Principal approval, anchoring SHA-256 digests on Polygon Amoy with zero on-chain PII, and reserving non-definitive heuristic tamper/AI-indicator analysis for *external PDFs* behind JWT authentication.

### 9.4 Architectural Trade-Offs: Ledger Platforms and Off-Chain Storage

Comparing [1]–[3] against BlockVault's proposal highlights two foundational architectural comparisons:

- **Public EVM-compatible networks vs. permissioned Hyperledger Fabric:**
  - *Permissioned Hyperledger Fabric [3]:* Restricts ledger membership to authorized organizations, avoids public transaction gas fees, and suits consortium governance. However, it requires deploying and operating dedicated peers, orderers, and certificate authorities, and public third-party verifiers generally rely on institution-operated APIs rather than independently inspecting a public network.
  - *Public EVM-compatible networks (Ethereum [1], BSC [2], proposed Polygon Amoy):* Allow independent on-chain proof lookup without joining a private consortium and benefit from standardized Solidity tooling (Hardhat, Ethers.js). Trade-offs include transaction fees (mitigated on testnets or Layer-2/sidechain networks), confirmation latency, and public visibility of on-chain data—requiring strict zero-PII design.
- **IPFS vs. MongoDB GridFS off-chain storage:**
  - *IPFS [1], [2]:* Content-addressed, peer-to-peer storage that links files via cryptographic content identifiers (CIDs). It distributes storage across nodes and resists single-server failure, but requires persistent pinning to keep files available, introduces external gateway dependencies, and exposes uploaded files to anyone holding the CID unless encrypted prior to upload.
  - *MongoDB GridFS (proposed for BlockVault):* Stores large binary PDFs as chunked documents inside an institution-managed MongoDB deployment. It simplifies JWT-protected role-based access control (such as a private student vault), retention management, and backups under institutional policy, but introduces a centralized storage operator dependency and requires reliable backup/recovery procedures to preserve original PDF bytes for future hash verification.

---

## 10. Comparative Analysis of Existing Systems

The table below compares representative categories of certificate management and verification approaches. Because specific institutional deployments vary widely, terms such as *implementation-dependent*, *not applicable*, and *not reported* are used where no universal property can be claimed. All entries in the **Proposed BlockVault System** column represent **proposed** features, not implemented functionality.

| Criterion | Manual Certificate Management | Centralized Certificate Verification | QR-Based Certificate Verification | Existing Blockchain-Based Systems [1]–[3] | Proposed BlockVault System (Proposed) |
|---|---|---|---|---|---|
| **Certificate generation** | Manual typing, mail merge, or graphic templates | Template-based or automated portal generation (implementation-dependent) | Automated or template-generated with embedded QR code | Automated or uploaded PDF/certificate ingestion (varies; e.g., upload validated in [3]) | Automated landscape A4 PDF generation (`pdf-lib`, `qrcode`) after approvals |
| **Approval workflow** | Informal paper, email, or in-person sign-off | Portal-based workflow (implementation-dependent) | Implementation-dependent | Not reported in reviewed abstracts of [1]–[3] | Mandatory two-stage HOD then Principal approval on immutable submitted batch contents |
| **Document integrity** | Physical appearance/stamp only; weak against digital edits | Database record match; exact-file hash check implementation-dependent | QR alone does not guarantee PDF integrity; hash check implementation-dependent | Cryptographic hashing and immutable ledger anchoring (SHA-256 explicitly reported in [3]) | SHA-256 digest of exact PDF bytes compared against registered proof; Keccak-256 (`ethers.id(certId)`) used separately for contract lookup |
| **Verification method** | Manual inquiry via email, phone, or letter | Online lookup by serial number/ID against central DB | QR scan redirecting to web endpoint (trusted only if domain and hash verified) | Smart contract / chaincode verification via DApp or QR endpoint [1]–[3] | Public `/verify` and `/verify/:certId` lookup plus SHA-256 comparison of uploaded BlockVault PDF |
| **Certificate revocation** | Manual recall or memo; hard to propagate | Central database status flag (implementation-dependent) | Redirect endpoint can report revoked status if supported | Not explicitly detailed in reviewed abstracts of [1]–[3] | Authorized institutional revocation reflected in MongoDB and smart contract verification status |
| **Storage architecture** | Physical binders, local drives, or shared folders | Centralized relational/document database and file storage | Centralized storage (implementation-dependent) | IPFS off-chain storage [1], [2]; not reported in reviewed abstract of [3] | Off-chain MongoDB + GridFS for PDFs; non-identifying hashes/status only on Polygon Amoy |
| **Access control** | Physical office locks or manual file sharing | Application login and RBAC (implementation-dependent) | Public lookup URL; admin controls implementation-dependent | Permissioned membership in Fabric [3]; DApp roles not detailed in abstracts of [1], [2] | JWT authentication with RBAC (Coordinator, HOD, Principal, Student); narrow public routes only |
| **Privacy** | Physical/email exposure; depends on staff handling | Controlled by institutional server policies | Depends on fields exposed at QR target URL | Depends on on-chain/off-chain schema (not detailed in reviewed abstracts of [1]–[3]) | Proposed zero-PII on-chain schema; minimal public verification response |
| **Auditability** | Paper registers or informal email trails | Application logs (vulnerable to insider alteration without external proof) | Implementation-dependent | Immutable ledger transaction history [1]–[3] | Immutable submitted batch inputs plus recorded approval transitions and on-chain proof timestamps |
| **External PDF forensic analysis** | Not applicable (human visual inspection only) | Not typically integrated (implementation-dependent) | Not applicable | Pre-issuance AI content validation reported in [3]; external PDF forensics not reported in reviewed abstracts of [1]–[3] | Proposed JWT-authenticated external PDF tamper and AI-indicator heuristic scanner (advisory only) |
| **Operational complexity** | Low technical setup; high manual labor at scale | Moderate (web server, DB, backups) | Moderate (QR generation + hosted endpoint) | High (blockchain nodes/smart contracts, IPFS [1], [2], or Fabric + AI [3]) | Moderate-to-high (React/Node/MongoDB/GridFS + Solidity/Polygon Amoy + heuristic scanner) |

---

## 11. Research Paper Comparison Matrix

The table below synthesizes only information confirmed in the verified publication metadata and abstracts of [1]–[3]. Entries marked *Not reported in reviewed material* indicate absence from the accessible abstract—they do **not** imply that a capability is absent from the full paper.

| Ref. | Year | Research Objective | Blockchain Platform | Verification Approach | Document Storage Approach | AI or Forensic Capabilities | Reported Limitations | Relevance to BlockVault |
|---|---|---|---|---|---|---|---|---|
| **[1]** | 2024 | Build a decentralized system for academic and professional certificate verification addressing fraud and manual inefficiency | Ethereum (DApp and smart contracts) | Smart-contract verification and retrieval algorithms | IPFS (off-chain decentralized storage) | Not reported in reviewed material | Not reported in reviewed material (abstract-based) | High — EVM-compatible smart-contract proof and off-chain document separation |
| **[2]** | 2025 | Provide a comprehensive multi-level, multi-institution educational qualification management and verification system to counter forgery | Binance Smart Chain (BSC) | Unified employer/verifier DApp portal backed by smart contracts | IPFS (off-chain decentralized storage) | Not reported in reviewed material | Not reported in reviewed material (abstract-based) | High — demonstrates EVM scalability/cost framing and full-lifecycle focus |
| **[3]** | 2025 | Automate certificate verification for academic, workshop, and competition credentials using AI-assisted content validation | Hyperledger Fabric (permissioned) | SHA-256 hash stored on-chain; QR code linking to blockchain endpoint | Not reported in reviewed material | Python-based AI module extracting institution, department, and program details prior to hashing | Not explicitly stated in abstract; abstract reports perfect accuracy on a 10-sample dataset (not generalizable) | Very High — closest event-certificate scope, SHA-256 + QR pattern, and AI comparison |

---

## 12. Identified Preliminary Research Gaps

Based strictly on the reviewed conventional workflows and the accessible abstracts of [1]–[3], the following areas represent **preliminary design opportunities** for BlockVault and open questions for full-text review during milestone M2. Absence of a detail in an accessible abstract does **not** prove that the capability is absent from the complete published system, and this document does not claim proven research novelty or that BlockVault is the first system to investigate any of these topics.

1. **Institutional two-stage approval workflows:** The reviewed abstracts emphasize certificate storage, hashing, and verification [1]–[3], without detailing mandatory multi-stage internal approvals (such as sequential HOD and Principal review) prior to issuance.
2. **Immutable participant batch submissions:** Preserving coordinator-submitted CSV rosters as immutable inputs—where corrections require traceable resubmission rather than silent overwrites—is not addressed in the reviewed abstracts [1]–[3].
3. **Certificate issuance audit trails:** Recording *who* submitted a batch, *who* approved or rejected it at each stage, and *when* sealing occurred bridges the governance gap before any blockchain transaction occurs.
4. **Blockchain-backed PDF integrity verification:** Ensuring verifiers distinguish between a mere identifier/status lookup and cryptographic comparison of a presented PDF's SHA-256 digest against the registered hash.
5. **Certificate revocation management:** Clear, authorized mechanisms for revoking issued credentials while maintaining immutable historical records need concrete specification and full-text comparison in M2.
6. **Separation of public verification and authenticated external PDF analysis:** Defining strict route and role boundaries so unauthenticated visitors can verify issued BlockVault credentials without exposing internal dashboards or unrestricted forensic scanning services.
7. **Zero-PII blockchain architecture:** Keeping names, student identifiers, emails, and full certificate PDFs off public ledgers—and assessing residual linkability risks of certificate IDs and hashes.
8. **Reliable recovery from failed blockchain transactions:** Defining idempotent retry procedures so that if on-chain sealing fails after PDF generation, sealing can be retried using the *original stored PDF and existing SHA-256 digest* without regenerating the document.
9. **Integration of institutional certificate management with heuristic PDF forensic analysis:** Exploring how an institution can combine controlled, cryptographically anchored issuance for its own certificates with non-definitive, advisory forensic screening for external PDFs.

---

## 13. Proposed Improvements Through BlockVault

BlockVault proposes to address the challenges and design opportunities identified above through an integrated, proposed architecture. All items below are **planned design proposals** rather than completed features.

- **Centralized institutional workflow management:** Replaces fragmented spreadsheets, email threads, and ad-hoc desktop files with a single role-controlled web platform (React 19, Vite, Tailwind CSS v4, Node.js, Express.js).
- **Mandatory HOD and Principal approval:** Requires sequential authorization from both the HOD and the Principal before any certificate PDF is generated for issuance or sealed on-chain.
- **Immutable submitted batch contents:** Locks coordinator-submitted CSV participant rosters after submission so batch contents cannot be edited or deleted; only authorized approval and sealing status transitions are recorded.
- **Automated certificate PDF generation:** Produces consistent landscape A4 PDFs using `pdf-lib` with visual signature images in both authority signature blocks (distinct from cryptographic digital signatures).
- **Unique certificate identifiers:** Assigns a unique identifier (`certId`) to every generated certificate to avoid manual serial-number collisions.
- **QR-based verification:** Embeds a QR code generated with `qrcode` pointing to `/verify/:certId` as a convenient lookup locator (not as standalone proof of authenticity).
- **SHA-256 PDF integrity hashing vs. Keccak-256 identifier hashing:** BlockVault separates document-integrity hashing from smart-contract identifier lookup. **SHA-256** is computed over the exact raw bytes of each generated PDF to detect any post-issuance modification. Separately, **Keccak-256** (computed via Ethers.js v6 `ethers.id(certId)`, i.e., `keccak256(toUtf8Bytes(certId))`) converts the human-readable `certId` string into a deterministic 32-byte (`bytes32`) key for smart-contract lookup; it is **not** a PDF integrity digest. **Certificate identifier and status lookup alone does not establish the integrity of a presented PDF; the presented PDF's SHA-256 hash must be computed and compared against the registered certificate hash.**
- **Blockchain-based certificate proofs:** Registers non-identifying proof records via a Solidity smart contract (Hardhat, Ethers.js v6) on the Polygon Amoy testnet with zero PII stored on-chain. Failed blockchain sealing is proposed to be retryable using the original stored PDF bytes and its existing SHA-256 hash without regenerating the PDF.
- **Secure off-chain PDF storage:** Retains issued certificate PDFs in MongoDB GridFS with metadata in MongoDB, keeping large files and personal data off the public ledger.
- **Student certificate vault:** Gives authenticated students ownership-restricted access to view and download their own issued certificates.
- **Authorized revocation:** Allows authorized institutional roles to revoke certificates with recorded justification and update verification status accordingly.
- **Authenticated external PDF forensics:** Offers a separate, JWT-protected scanner for external PDFs that surfaces heuristic tampering and AI-indicator risk assessments clearly labeled as advisory and non-definitive.
- **Role-based access control and narrow public surface:** Protects all institutional workflows and external forensics behind JWT authentication and RBAC, exposing only `/login`, `/verify`, and `/verify/:certId` to unauthenticated visitors.

---

## 14. Preliminary Existing System Workflow Diagram

The flowchart below illustrates a **representative conventional institutional certificate issuance and verification workflow**. It is provided for analytical comparison and is **not** a verified description of any specific department or institution's exact internal procedure.

```mermaid
flowchart TD
    A["Event Coordinator collects attendance and participant list"] --> B["Participant data entered in spreadsheet"]
    B --> C["Manual review or email exchange for corrections"]
    C --> D["Draft certificates created via Mail Merge or template"]
    D --> E["Routing to HOD and Principal for paper or image signature"]
    E --> F{"Approved?"}
    F -- "No" --> C
    F -- "Yes" --> G["Physical signing or manual signature image placement"]
    G --> H["Distribution via print pickup or email attachment"]
    H --> I["Local folders, cloud drive, or physical binder filing"]
    H --> J["Student receives certificate copy"]
    J --> K["Third party requests verification"]
    K --> L["Manual email or phone check against stored files"]
    L --> M["Delayed confirmation or unverifiable if records missing"]
```

---

## 15. Proposed BlockVault Workflow Comparison

The flowchart below illustrates the **proposed BlockVault certificate lifecycle** (planning stage; not yet implemented). Both HOD and Principal approvals are mandatory before PDF generation for issuance and blockchain sealing. Failed sealing retries reuse the original stored PDF bytes and existing SHA-256 digest without regenerating the document.

```mermaid
flowchart TD
    A["Coordinator uploads participant CSV batch"] --> B["CSV validation and immutable batch creation"]
    B --> C["HOD reviews departmental batch"]
    C --> D{"HOD Approved?"}
    D -- "No (Rejected)" --> X1["Rejection recorded; batch contents remain immutable"]
    D -- "Yes" --> E["Principal reviews HOD-approved batch"]
    E --> F{"Principal Approved?"}
    F -- "No (Rejected)" --> X2["Rejection recorded; batch contents remain immutable"]
    F -- "Yes" --> G["Automated landscape A4 PDF generation with ID and QR"]
    G --> H["Compute SHA-256 digest of exact PDF bytes"]
    H --> I["Store original PDF in MongoDB GridFS and metadata in MongoDB"]
    I --> J["Register non-identifying proof on Polygon Amoy"]
    J --> K{"Sealing Succeeded?"}
    K -- "No" --> R["Retry sealing using original GridFS PDF and existing SHA-256 hash"]
    R --> J
    K -- "Yes" --> L["Certificate available in authenticated Student Vault"]
    L --> M["Public visitor checks /verify or /verify/:certId"]
    M --> N["Status lookup plus optional PDF SHA-256 hash comparison"]
    L -. "If authorized later" .-> V["Authorized revocation updates proof status"]
    V -. "Reflected in" .-> M
```

---

## 16. Limitations of the Proposed Approach

Even if fully implemented as proposed, BlockVault carries technical, operational, and evidentiary limitations that must be documented and mitigated:

- **Blockchain transaction costs:** On public EVM-compatible networks, every issuance and revocation write incurs gas fees. Polygon Amoy is proposed for zero-cost academic testnet evaluation, but production deployment would require budget and fee-volatility planning.
- **Blockchain network dependency:** Public RPC endpoints and testnets can experience outages, deprecations, rate limiting, or congestion outside the institution's control.
- **Transaction confirmation delays:** Proof registration depends on block confirmation finality, which can temporarily delay batch sealing relative to purely centralized writes.
- **Off-chain storage availability:** Because PDFs reside in MongoDB GridFS rather than on-chain, backups, retention rules, and recovery procedures remain essential; losing a stored PDF prevents original-byte retrieval and exact-hash re-verification.
- **Institutional account security:** Compromised coordinator, HOD, or Principal credentials could allow unauthorized submissions, approvals, or revocations.
- **Issuer wallet security:** Private-key loss or compromise for the smart contract's authorized issuer wallet would jeopardize sealing authority or enable unauthorized on-chain proof writes.
- **PDF forensic false positives and false negatives:** Heuristic metadata, font, and revision checks can flag benignly re-saved legitimate PDFs or miss carefully crafted edits.
- **Limitations of AI-generation detection:** Automated indicators for AI-generated content are probabilistic, sensitive to post-processing (such as compression or scanning), and cannot serve as conclusive proof of authorship.
- **Dependence on authorized institutional approval:** **Blockchain registration does not independently prove the accuracy or truthfulness of the original information submitted by an institution.** If an inaccurate participant name or unauthorized event roster passes both approvals and is sealed, the ledger faithfully preserves the hash of that inaccurate certificate until formally revoked.

---

## 17. Conclusion

This Week 1 analysis examined conventional institutional certificate management practices, approval and signing procedures, verification mechanisms, forgery and document-integrity risks, AI-related PDF forensic challenges, and three independently verified IEEE research publications [1]–[3]. Conventional fragmented workflows offer simplicity and familiarity for small events but face potential weaknesses in auditability, revocation management, verification speed, and resistance to digital modification. Meanwhile, recent IEEE studies demonstrate the promise of pairing off-chain storage or QR-linked SHA-256 hashes with blockchain platforms such as Ethereum [1], Binance Smart Chain [2], and Hyperledger Fabric [3], including early exploration of AI-assisted content validation [3].

From this preliminary review, BlockVault identifies concrete design opportunities: enforcing immutable submitted batches, mandatory two-stage HOD and Principal approvals, exact-byte SHA-256 PDF verification separate from identifier lookup, zero-PII Polygon Amoy proof registration with idempotent sealing retries, strict public versus JWT-authenticated access boundaries, and clearly advisory external PDF forensic analysis.

The BlockVault project is **currently in the planning and research phase**; no application features have been implemented. During milestone **M2**, the team should conduct full-text reviews of relevant literature—including the open-access article by Said *et al.* [2]—finalize smart contract revocation and retry designs, evaluate privacy/linkability risks of certificate identifiers and hashes, define institutional approval and exception-handling policies, and establish measurable evaluation criteria for both the core platform and the heuristic PDF scanner.

---

## 18. References

[1] S. Al Ahmed, R. A. Mamun Rudro, A. J. Prity, S. Saha, N. Mansoor, and K. Nur, "CredChain: Academic and Professional Certificate Verification System using Blockchain," in *Proc. 2024 Int. Conf. Advances in Computing, Communication, Electrical, and Smart Systems (iCACCESS)*, Dhaka, Bangladesh, Mar. 2024, pp. 1–6, doi: 10.1109/iCACCESS61735.2024.10499520. [Online]. Available: https://ieeexplore.ieee.org/document/10499520/

[2] S. H. Said, R. S. Sinde, E. M. Kosia, and M. A. Dida, "A Comprehensive Blockchain-Based System for Educational Qualifications Management and Verification to Counter Forgery," *IEEE Access*, vol. 13, pp. 31562–31589, 2025, doi: 10.1109/ACCESS.2025.3542545. [Online]. Available: https://ieeexplore.ieee.org/document/10890967/

[3] Mala K, Varun Yadav S T, C P Shankara, Lokesh H T, Manoj K V, and Darshan B T, "Blockchain-based Certificate Verification System with AI-Assisted Content Validation using Hyperledger Fabric," in *Proc. 2025 Int. Conf. Sustainable Communication Networks and Application (ICSCN)*, Theni, India, Oct. 2025, pp. 406–412, doi: 10.1109/ICSCN67106.2025.11308214. [Online]. Available: https://ieeexplore.ieee.org/document/11308214/
