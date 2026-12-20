# BlockVault — Technical Feasibility, Blockchain Architecture and PDF Forensics

**Implementation status:** Planning and feasibility assessment phase only. No application features, frontend components, backend APIs, database schemas, smart contracts, or PDF forensic scanners have been implemented or tested. All BlockVault capabilities described in this document are **proposed**.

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
| **Assigned Module / Contribution Area** | Technical Feasibility, Blockchain Architecture and PDF Forensics |
| **Repository** | https://github.com/TanmayRongre/BlockVault.git |
| **Document Status** | Week 1 draft for group review prior to commit |
| **Implementation Status** | No application features implemented (planning and feasibility assessment phase) |

> **Terminology Note:** Throughout this document, **proposed functionality** describes planned capabilities for the capstone prototype, **mandatory requirements** reflect fixed constraints agreed in the project specification and `docs/week-01/problem-definition.md`, **preliminary design decisions** indicate architectural choices subject to review before implementation, **research-supported findings** reflect only verified metadata/abstracts and official technical documentation, and **unresolved technical decisions** mark open items requiring team or guide approval.

> **CPE Milestone Alignment:** Our project follows five milestones: **M1** — Project Selection and Problem Definition; **M2** — Literature Survey and Data Collection; **M3** — Design and Execution; **M4** — Progress; and **M5** — Report. Detailed full-text literature review belongs to **M2**; technical design confirmation, implementation, integration, and testing occur in subsequent stages (**M3–M4**).

---

## 2. Introduction

BlockVault is a proposed institutional web platform for generating, approving, storing, verifying, and inspecting event certificates issued for technical workshops, seminars, college competitions, sports events, training programs, institutional activities, and other authorized college events. In alignment with the problem statement in `docs/week-01/problem-definition.md` and the conventional workflow review in `docs/week-01/existing-system-analysis.md`, the proposed system aims to replace fragmented manual issuance and ad-hoc verification with a traceable workflow featuring mandatory two-stage HOD and Principal approvals, immutable submitted participant batches, automated landscape A4 PDF generation, SHA-256 integrity anchoring on a public EVM-compatible test network, MongoDB GridFS document storage, a private student certificate vault, narrow public verification routes, and a separate JWT-authenticated external PDF forensic scanner.

A **technical feasibility analysis** before implementation is essential for an MSBTE diploma final-year capstone project for four reasons:

1. **Architectural soundness:** Combining a full-stack web application, cryptographic hashing, smart contracts, binary file storage, and document forensics introduces distinct trust boundaries and failure modes (for example, non-atomic writes between MongoDB and a blockchain network).
2. **Resource realism:** The proposed prototype targets low-memory, constrained free-tier hosting environments (such as Render and MongoDB Atlas free tiers) and a public testnet (Polygon Amoy) rather than unlimited production infrastructure.
3. **Security and privacy alignment:** Public blockchains expose all stored data permanently; evaluating data placement and identifier design early prevents accidental disclosure of personally identifiable information (PII).
4. **Honest capability scoping:** Automated PDF tamper and AI-indicator analysis has well-known theoretical and empirical limitations. Grounding the design in verified IEEE research and official specifications prevents overclaiming definitive authenticity detection.

This document evaluates the feasibility of BlockVault's proposed technologies, blockchain architecture, cryptographic hashing model, PDF generation and storage pipelines, sealing recovery strategy, public verification protocol, external PDF forensic techniques, deployment constraints, economic and operational considerations, and preliminary technical risks.

---

## 3. Preliminary IEEE Research Review

Three candidate IEEE conference publications were assigned to inform BlockVault's preliminary PDF forensic perspective. Each publication record was independently verified against Crossref DOI metadata, Semantic Scholar, institutional repository records, and IEEE Xplore document identifiers. Because full-text PDFs are behind IEEE Xplore subscription barriers and no copyrighted PDFs were bypassed, downloaded, or uploaded to GitHub, **all three reviews below are explicitly labeled as abstract-based**. Detailed full-text literature review and critical appraisal are reserved for milestone M2.

### 3.1 Paper [1]: The Value of Metadata in Digital Forensics (2015)

- **Verified title:** *The Value of Metadata in Digital Forensics*
- **Authors:** Fahad Alanazi and Andrew Jones
- **Publication year and venue:** 2015, *2015 European Intelligence and Security Informatics Conference (EISIC)*, Manchester, United Kingdom, p. 182 (pp. 182–182; short/abstract-length proceedings entry)
- **DOI and URL:** `10.1109/EISIC.2015.26` — https://ieeexplore.ieee.org/document/7379751
- **Review status:** **Abstract-based** (metadata verified via Crossref; abstract retrieved via Edith Cowan University institutional repository record; full text not reviewed)
- **Research problem:** Metadata embedded within digital files is normally invisible to users viewing a document or image, yet it carries properties relevant to discovering information during digital forensic investigations and supporting legal arguments [1].
- **Proposed methodology:** The abstract describes examining different formats and types of metadata across files (such as word documents and images) and network activities to uncover file properties and demonstrate how metadata can validate legal arguments for relevant digital evidence [1].
- **Relevant documented findings:** The abstract emphasizes that metadata can provide collaborative evidence linking groups of people because users are often unaware of what information is stored within their files, giving investigators access to hidden document properties that assist verification and examination of evidence in legal contexts [1].
- **Limitations:** Because only the Crossref record and institutional repository abstract were accessible (and the proceedings entry itself spans a single page, p. 182), specific empirical evaluations, PDF-specific parsing techniques, metadata spoofing resistance, or error rates are **not reported in the reviewed material**. Crucially, the reviewed abstract does **not** specifically evaluate PDF certificate forgery or automated tampering detection.
- **Relevance to BlockVault:** Provides foundational conceptual support for examining hidden document metadata (such as PDF Info Dictionary and XMP properties) as a *supplementary forensic signal* during external PDF inspection, rather than relying solely on visible page content.
- **Potential implications for future implementation:** Motivates including metadata extraction inside BlockVault's proposed JWT-authenticated external PDF scanner while keeping in mind that metadata represents investigative context—not standalone proof of authenticity or forgery—and that reliability risks (missing, stripped, or altered metadata) must be evaluated carefully during M2 and subsequent implementation and testing stages.

### 3.2 Paper [2]: Doc-Patch — Unsupervised Document Forgery Detection (2024)

- **Verified title:** *Doc-Patch: An Unsupervised Approach for Documents Forgery Detection*
- **Authors:** Aboudramane Diarra, Tegawendé F. Bissyandé, and Pasteur Poda
- **Publication year and venue:** 2024, *2024 7th International Conference on Algorithms, Computing and Artificial Intelligence (ACAI)*, Guangzhou, China, pp. 1–7
- **DOI and URL:** `10.1109/ACAI63924.2024.10899704` — https://ieeexplore.ieee.org/document/10899704
- **Review status:** **Abstract-based** (metadata verified via Crossref; abstract verified via Semantic Scholar; full text not reviewed)
- **Research problem:** The rapid growth of digital documents has been accompanied by rising document forgery, while conventional authentication methods struggle to detect previously unseen falsification techniques and supervised models require labeled datasets [2].
- **Proposed methodology:** The authors introduce *Doc-Patch*, an unsupervised approach that operates without labeled training data by analyzing localized document patches (small segments of text or images). The abstract describes using feature extraction, self-attention layers, subtle hint capturing layers, and the FAISS K-Nearest Neighbors algorithm to pinpoint and localize local anomalies indicative of tampering [2].
- **Relevant documented findings:** In the accessible abstract, Diarra *et al.* report an average precision score of **96.51%** on a diverse dataset of documents and characterize their approach as outperforming traditional methods [2]. **Caveat:** This figure belongs strictly to the original authors' abstract; dataset composition, sample counts, forgery types, evaluation protocol, hardware requirements, and false-positive rates were **not accessible for independent verification** in Week 1, and **BlockVault does not claim or imply similar detection performance**.
- **Limitations:** Detailed limitations, computational/memory footprint, failure modes, and behavior on native digitally generated PDFs or legitimately re-saved documents are **not reported in the reviewed material**.
- **Relevance to BlockVault:** Illustrates the direction of anomaly-based, unsupervised document analysis—conceptually relevant when authentic institutional certificate layouts exist but labeled examples of every possible forgery technique are unavailable.
- **Potential implications for future implementation:** **BlockVault does not currently implement and is not proposed to implement Doc-Patch in the diploma prototype.** Because neural/patch-based pipelines are **potentially resource-intensive**, Doc-Patch would require independent benchmarking and further evaluation before any future integration (for example, as an optional external microservice) within a constrained deployment environment.

### 3.3 Paper [3]: FSD — Forged Scanned Document Dataset and Baseline (2023)

- **Verified title:** *FSD: A novel forged document dataset and baseline*
- **Authors:** Ankit Kumar Jaiswal, Shiksha Singh, and Santosh Kumar Tripathy
- **Publication year and venue:** 2023, *2023 14th International Conference on Computing Communication and Networking Technologies (ICCCNT)*, Delhi, India, pp. 1–6
- **DOI and URL:** `10.1109/ICCCNT56998.2023.10306408` — https://ieeexplore.ieee.org/document/10306408
- **Review status:** **Abstract-based** (metadata verified via Crossref; abstract verified via Semantic Scholar; full text not reviewed)
- **Research problem:** Although multimedia and natural-image forgery detection have received substantial research attention, comparatively few studies address *scanned document* forgery detection—largely because of the lack of suitable forged scanned document (FSD) datasets [3].
- **Proposed methodology:** The authors constructed the FSD dataset from publicly available scanned documents in the FUNSD dataset, standardized to `755 × 1000` pixel resolution. Simulated manipulations include region deletion and copy-paste operations (within the same document or across documents), combined with post-processing operations to mimic realistic forgeries. The resulting dataset contains **6,656 instances** of manipulated scanned documents paired with ground-truth masks. To establish baselines, the authors evaluated state-of-the-art object segmentation algorithms on FSD [3].
- **Relevant documented findings:** The abstract states that experiments demonstrate FSD represents forged scanned documents well and poses a challenging benchmark for segmentation-based detection [3]. Specific numerical accuracy, IoU, or F1 baseline scores are **not reported in the accessible abstract**.
- **Limitations:** Quantitative baseline scores, specific post-processing techniques used, cross-domain generalization, and applicability to vector/native PDF files are **not reported in the reviewed material**.
- **Relevance to BlockVault:** Clarifies the fundamental distinction between **pixel/image-based scanned document forensics** (where ML segmentation models inspect raster pixels such as `755 × 1000` images) and **native PDF structural/metadata analysis** (which inspects internal PDF objects, cross-reference tables, incremental updates, fonts, Info Dictionary, and XMP streams).
- **Potential implications for future implementation:** Informs how BlockVault could design future evaluation methodologies (e.g., constructing controlled synthetic test sets covering both native PDF edits and scanned/flattened certificate variants with ground-truth labels) during subsequent implementation, integration, and testing stages. **No experimental result from FSD is assumed to apply directly to BlockVault's institutional certificates.**

> **Research Scope Boundary:** Papers [1]–[3] inform **digital forensics and document manipulation analysis** only. They do **not** provide empirical justification for BlockVault's blockchain architecture, Solidity smart contract design, cryptographic hashing standards, MongoDB GridFS storage, or deployment stack; those decisions are grounded in official technical documentation [4]–[15].

---

## 4. Research Paper Comparison Matrix

The table below reflects **only** information verified from publication metadata and accessible abstracts of [1]–[3]. Entries marked *"Not reported in reviewed material."* reflect absence from the accessible abstract and do **not** imply that a detail is absent from the full paper.

| Ref. | Year | Research Objective | Analysis Methodology | Document Types Examined | Reported Findings | Reported Limitations | Relevance to BlockVault | Potential Future Application |
|---|---|---|---|---|---|---|---|---|
| **[1]** | 2015 | Examine the forensic value of hidden metadata in investigations and legal evidence validation | Examination of metadata formats across files and network activity | Digital files broadly (e.g., word documents, images) and network activity; PDF certificate forgery not specifically cited in abstract | Metadata exposes hidden properties and collaborative links useful in legal/forensic validation | Not reported in reviewed material. (Single-page abstract-based review; no PDF error metrics) | Moderate — conceptual rationale for inspecting PDF metadata as supplementary context | Designing metadata extraction checklists and evidentiary disclaimers for the scanner |
| **[2]** | 2024 | Detect unseen document forgeries without requiring labeled training datasets | Unsupervised patch analysis using feature extraction, self-attention, subtle hint capturing layers, and FAISS K-Nearest Neighbors | Diverse digital documents (specific formats not itemized in abstract) | Diarra *et al.* report 96.51% average precision in abstract (unverified full text; not claimed for BlockVault) | Not reported in reviewed material. (Compute/memory profile and failure modes unavailable) | Moderate-High — shows unsupervised anomaly detection paradigm for forgery localization | Optional future external ML microservice pending benchmarking and evaluation |
| **[3]** | 2023 | Address lack of benchmark data for scanned document forgery detection and establish baselines | Dataset creation (region deletion, intra-/inter-document copy-paste + post-processing) and object segmentation baselines | Scanned documents derived from FUNSD (`755 × 1000` px; 6,656 forged instances with masks) | Abstract characterizes FSD as representative and challenging; numeric baseline scores not reported in abstract | Not reported in reviewed material. (Covers raster scanned forms, not native vector PDFs) | High (methodological) — distinguishes raster-image forensics from native PDF structural analysis | Constructing controlled, labeled test datasets for evaluating BlockVault's scanner heuristics |

---

## 5. Proposed Technology Stack

BlockVault proposes a JavaScript/TypeScript-friendly monorepo architecture organized into separate `client/`, `server/`, and `contracts/` directories. **All items below are proposed selections pending detailed review and execution in M2–M3.**

| Layer | Technology Name | Proposed Purpose | Selection Justification | Advantages | Limitations | Relevant Alternative Technologies |
|---|---|---|---|---|---|---|
| **Frontend** | React 19 | Component-based single-page application (SPA) UI | Mature ecosystem; team familiarity; clean separation of public vs. role-based views | Reusable components, strong ecosystem, declarative state | Client-side routing requires host rewrite rules; bundle discipline needed | Vue 3, Angular, SvelteKit |
| **Frontend** | Vite | Build tool and local dev server | Fast HMR and optimized production builds for React | Rapid development startup, minimal config, ES modules | Requires explicit SPA rewrite rules on static hosts | Next.js, Parcel, Webpack |
| **Frontend** | Tailwind CSS v4 | Utility-first CSS styling | Enables consistent institutional UI without heavy component library bloat | Fast layout prototyping, small production CSS | Verbose class strings; requires design consistency conventions | Bootstrap 5, Material UI, CSS Modules |
| **Frontend** | React Router | Client-side routing (`/login`, `/verify`, `/verify/:certId`, protected dashboards) | Standard routing solution for React SPAs | Nested layouts, route guards, dynamic `:certId` params | Client-side guards are UX only; backend must enforce auth | TanStack Router, Wouter |
| **Frontend** | Axios | HTTP client for REST API calls | Clean interceptor support for JWT headers and error handling | Request/response interceptors, timeout config | Slightly larger than native `fetch` | Native Fetch API, TanStack Query |
| **Frontend** | GSAP | UI transitions and subtle motion choreography | Smooth micro-interactions for verification and dashboard feedback | High-performance animations, fine timeline control | Additional bundle weight if overused; accessibility (`prefers-reduced-motion`) must be respected | Framer Motion, CSS animations |
| **Frontend** | Lucide React | Vector icon set | Lightweight, consistent, tree-shakeable icons | Crisp SVG icons, MIT license, React-native API | Purely visual; no functional impact | Heroicons, React Icons |
| **Backend** | Node.js | Server JavaScript runtime | Shared language across `client/`, `server/`, and `contracts/` scripts; strong async I/O | Non-blocking I/O, streaming support, large npm ecosystem | Single-threaded CPU event loop (heavy parsing can block requests) | Python (FastAPI/Django), Go, Java (Spring Boot) |
| **Backend** | Express.js | REST API framework and middleware pipeline | Minimal overhead and mature middleware ecosystem for auth, uploads, and security | Simple routing, lightweight footprint for 512 MB RAM environments | Lacks built-in opinionated structure or schema validation | Fastify, NestJS, Koa |
| **Database** | MongoDB + Mongoose | Primary NoSQL database and ODM for users, batches, approvals, certs, audit logs | Flexible schema for nested approval records, batch metadata, and sealing states | Native Node.js driver, GridFS integration, Atlas free tier available | Not ideal for complex multi-table SQL joins; requires careful schema validation and indexing | PostgreSQL, MySQL |
| **File Storage** | MongoDB GridFS | Chunked storage for issued certificate PDFs | Eliminates separate object-storage vendor setup during prototype; handles files beyond 16 MB BSON cap [9], [10] | Native streaming API, unified backup/access control with MongoDB | Consumes database storage quota (512 MB on Atlas M0 [11]); centralized operator dependency | AWS S3 / Cloudflare R2, local disk, IPFS |
| **Security & Validation** | JWT (`jsonwebtoken`), `bcryptjs`, Zod, Helmet, `express-rate-limit` | Stateless auth tokens, password hashing, input validation, HTTP headers, rate limiting | Standard defense-in-depth stack for Express REST APIs | Clear validation errors, configurable rate limits, strong password hashing | Stateless JWT revocation needs extra strategy (short expiry/token versioning); in-memory rate limits reset on restart | Session cookies (Redis-backed), Argon2, Joi |
| **File Ingestion** | Multer + `csv-parse` | Multipart upload handling (CSV rosters, verify PDFs, forensic PDFs) and streaming CSV parsing | Widely used, configurable file-size limits and memory/disk guards | Streaming CSV parse avoids loading giant structures unnecessarily | Memory storage risks OOM if size limits are not tightly enforced | Busboy, Fast-CSV, PapaParse |
| **PDF & QR** | `pdf-lib` + `qrcode` | Programmatic landscape A4 PDF creation and embedded QR verification code generation | Pure JavaScript; runs without headless Chromium on low-memory hosts [12] | Predictable coordinates, image/font embedding, low RAM vs. browser engines | Manual layout positioning; no HTML/CSS-to-PDF rendering; visual signatures only (not PKCS#7) | PDFKit, Puppeteer/Playwright (headless browser) |
| **Blockchain** | Solidity `^0.8.20` | Smart contract language for on-chain proof & revocation registry (`contracts/contracts/Blockvault.sol`) | Built-in arithmetic overflow/underflow checks since 0.8.x; EVM industry standard [5] | Strong tooling, well-documented security patterns | Immutable once deployed; gas costs apply on mainnets | Vyper, Rust (Solana), Go/Node (Hyperledger Fabric) |
| **Blockchain** | Hardhat | Smart contract compilation, local dev blockchain, unit testing, and deployment scripts | Standard local EVM development workflow [7] | Deterministic local chain, console debugging, scriptable tests | Dev/testing tool only; does not substitute for testnet or mainnet audit | Foundry, Truffle (deprecated) |
| **Blockchain** | Ethers.js v6 | Backend RPC interaction, `ethers.id(certId)` Keccak-256 hashing, transaction signing | Clean TypeScript/ESM API and robust v6 contract abstraction [6] | Native BigInt support, `ethers.id()` helper, wide EVM compatibility | Requires careful nonce/retry logic in concurrent environments | viem, web3.js |
| **Blockchain Network** | Polygon Amoy Testnet | Ethereum-compatible testnet for prototype proof registration | Official successor to deprecated Mumbai; anchored to Sepolia; suitable for prototype development [8] | Real EVM tx lifecycle, public explorer (`amoy.polygonscan.com`) | Requires testnet `POL` tokens; faucet availability, RPC quotas, and network availability impose constraints; no unlimited free txs or production SLA | Local Hardhat (dev), Ethereum Sepolia, Polygon PoS Mainnet (prod) |
| **Deployment** | Vercel (client), Render (server), MongoDB Atlas (DB) | Free/low-cost cloud hosting for prototype demonstration | Simple Git-based deployment with HTTPS out of the box [11], [14], [15] | Fast CI/CD, generous student/hobby dev experience | Render free tier sleeps after 15 min & has 512 MB RAM [15]; Atlas M0 caps at 512 MB [11]; Vercel Hobby is non-commercial [14] | Netlify, Railway, Fly.io, VPS (self-hosted) |

---

## 6. Preliminary System Architecture

BlockVault is proposed as a **monorepo** separating presentation, application logic, and blockchain contracts:

```text
BlockVault/
├── client/      # Proposed React 19 + Vite + Tailwind CSS v4 frontend
├── server/      # Proposed Node.js + Express.js REST API, PDF, GridFS, forensics, Ethers.js
├── contracts/   # Proposed Hardhat workspace with contracts/contracts/Blockvault.sol
└── docs/        # Project documentation (Week 1 M1 deliverables currently here)
```

### Component Responsibilities

| Component | Proposed Responsibilities |
|---|---|
| **React Frontend (`client/`)** | Renders public routes (`/login`, `/verify`, `/verify/:certId`) and authenticated dashboards (Coordinator, HOD, Principal, Student, external PDF scanner). Enforces UI navigation guards only—never relied upon for real security. |
| **Express Backend API (`server/`)** | Central orchestrator enforcing request validation (Zod), security headers (Helmet), rate limiting, upload size caps, error normalization, and API boundary separation between public verification endpoints and JWT-protected institutional routes. |
| **Authentication & Authorization Services** | Verifies user credentials (`bcryptjs`), issues/validates signed JWTs, enforces RBAC (`Coordinator`, `HOD`, `Principal`, `Student`), checks departmental scope (e.g., HOD batch review) and student ownership of downloaded certificates, and records institutional audit events. |
| **MongoDB Database** | Stores structured metadata: user accounts, role assignments, immutable submitted certificate batch contents, HOD/Principal approval records and timestamps, certificate registry entries, blockchain transaction hashes/states, sealing status/retry metadata, and audit logs. |
| **GridFS Storage** | Stores the exact binary bytes of generated, sealed institutional certificate PDFs (split into chunked documents inside MongoDB) and serves authorized streaming downloads without writing permanent PDFs to ephemeral container disk. |
| **PDF Generation Service** | Uses `pdf-lib` and `qrcode` strictly *after* both HOD and Principal approvals to produce landscape A4 PDFs containing authorized participant/event data, visual signature blocks (not cryptographic signatures), authority timestamps, and QR verification URLs, then computes the SHA-256 hash over the final serialized bytes. |
| **Blockchain Integration Service** | Uses Ethers.js v6 with a protected backend issuer signer to compute `ethers.id(certId)`, submit issuance/revocation transactions to Polygon Amoy (or local Hardhat in dev), monitor confirmations, read on-chain verification state, and support sequential nonce handling and idempotent retries. |
| **External PDF Forensic Service** | Available **only** to JWT-authenticated institutional users. Parses third-party PDF uploads transiently under strict resource limits to inspect metadata, XMP streams, incremental revisions, EOF markers, font/image structure, and optional provenance indicators (e.g., C2PA/AI tags), returning heuristic risk assessments (`Low`, `Medium`, `High`) with explanations and uncertainty statements, then discards temporary data. |
| **Solidity Smart Contract (`contracts/contracts/Blockvault.sol`)** | Minimal on-chain registry storing `{ bytes32 fileHash, uint256 timestamp, bool revoked }` indexed by `bytes32` Keccak-256 hash of `certId`. Restricts issuance and revocation to the authorized issuer address, enforces input/duplicate validation, emits events, and exposes a public read-only verification view. **Not yet implemented.** |

---

## 7. Technical Architecture Diagram

The diagram below illustrates proposed trust boundaries and explicitly separates **unauthenticated public verification** (`/verify`, `/verify/:certId`) from **JWT-authenticated institutional operations and external PDF forensic analysis**.

```mermaid
flowchart LR
    subgraph Users["Users and Roles"]
        Public["Public Visitor"]
        InstUsers["Institutional Users<br/>(Coordinator, HOD, Principal)"]
        Student["Student"]
    end

    subgraph Client["Frontend (Vercel SPA)"]
        PubUI["Public Routes<br/>(/login, /verify, /verify/:certId)"]
        ProtUI["Protected Routes<br/>(Dashboards, Vault, Forensic Scanner)"]
    end

    subgraph Server["Backend API (Render — Node.js / Express.js)"]
        PubAPI["Public Verification API<br/>(GET /api/verify/:certId<br/>POST /api/verify/:certId/file)"]
        AuthMW["Auth & RBAC Middleware<br/>(JWT + Role + Ownership Checks)"]
        CoreAPI["Institutional Workflow API<br/>(CSV Batches, Approvals, Vault, Revoke)"]
        PDFSvc["PDF & QR Generation Service<br/>(pdf-lib, qrcode, SHA-256)"]
        ForensicSvc["External PDF Forensic Service<br/>(Metadata, Structure, Provenance)<br/>No Permanent Upload Storage"]
        ChainSvc["Blockchain Integration Service<br/>(Ethers.js v6, Nonce Queue, Retry)"]
    end

    subgraph OffChain["Off-Chain Institutional Storage (MongoDB Atlas)"]
        Mongo[("MongoDB Collections<br/>Users, Batches, Approvals,<br/>Cert Records, Audit Logs")]
        GridFS[("MongoDB GridFS<br/>Original Issued PDFs")]
    end

    subgraph OnChain["Blockchain Proof Layer (Polygon Amoy / Hardhat)"]
        Contract["Blockvault.sol Smart Contract<br/>(Zero PII: fileHash, timestamp, revoked)"]
    end

    Public --> PubUI
    InstUsers --> ProtUI
    Student --> ProtUI
    InstUsers -.->|Login| PubUI
    Student -.->|Login| PubUI

    PubUI --> PubAPI
    ProtUI -->|Bearer JWT| AuthMW
    AuthMW --> CoreAPI
    AuthMW --> ForensicSvc

    CoreAPI --> Mongo
    CoreAPI --> PDFSvc
    PDFSvc -->|Exact PDF Bytes| GridFS
    PDFSvc -->|SHA-256 Digest + Cert Meta| Mongo
    CoreAPI -->|Issue / Revoke| ChainSvc

    PubAPI -->|Lookup Cert Meta| Mongo
    PubAPI -->|Integrity Compare| GridFS
    PubAPI -->|Verify Proof & Revocation| ChainSvc

    ChainSvc -->|ethers.id + SHA-256 Tx / Read| Contract
    ForensicSvc -.->|Discard After Scan| TempMem["Ephemeral Parse Buffer<br/>(No Permanent Storage)"]
```

---

## 8. Blockchain Fundamentals

To clarify why a blockchain is proposed—and what it *cannot* accomplish—the following core concepts are evaluated in the context of academic certificate verification:

- **Blockchain records (append-only ledger):** Transactions grouped into blocks are cryptographically linked so altering historical data requires rewriting consensus-agreed blocks across participating nodes. BlockVault uses this property strictly as an **integrity anchor** for certificate hashes and revocation flags—not as general-purpose storage.
- **Distributed verification:** On a public EVM-compatible network, independent RPC nodes and block explorers (`amoy.polygonscan.com`) allow third parties to verify a contract's stored hash and transaction history without relying exclusively on the institution's web server or database administrator [8].
- **Smart contracts:** Deterministic programs deployed at a fixed ledger address that enforce predefined rules (e.g., rejecting zero hashes, preventing duplicate issuance, restricting writes to an authorized issuer address) whenever state-changing transactions execute [5].
- **Transaction confirmation and finality:** Submitting a transaction returns a transaction hash immediately, but the record is not finalized until included in a block and confirmed by subsequent blocks. Network congestion or reorganizations can temporarily delay or invalidate unconfirmed transactions.
- **Immutability and its limitations:** Once confirmed, a blockchain record cannot be silently erased. However, **immutability does not guarantee source-data truthfulness** ("garbage in, garbage out"). If an unauthorized actor obtains the issuer wallet's private key or if a coordinator uploads an incorrect roster that passes approval, the blockchain faithfully preserves the erroneous proof.
- **Public blockchain visibility:** Every transaction input, emitted event, timestamp, and contract storage slot on a public chain (including Polygon Amoy) is permanently readable by anyone worldwide. Consequently, zero personally identifiable information (PII) may be placed on-chain.
- **Transaction costs (gas):** Every state-changing write (`issue`, `revoke`) consumes computational gas paid in the network's native token (`ETH` on Ethereum, `POL` on Polygon PoS/Amoy). Read-only calls (`view` functions) generally incur no on-chain gas fee when invoked directly via RPC, though RPC providers apply rate limits.

---

## 9. Blockchain Platform Comparison

The table below compares four architectural options relevant to institutional certificate proof registration.

| Criterion | Ethereum Mainnet | Polygon PoS & Amoy Testnet | Hyperledger Fabric | Conventional Centralized Verification |
|---|---|---|---|---|
| **Network type** | Public, permissionless Layer-1 | Public EVM-compatible PoS chain (Mainnet) & Sepolia-anchored Amoy Testnet [8] | Permissioned consortium network | Single institution-managed server & DB |
| **Smart contract support** | Solidity / Vyper (EVM standard) | Solidity / Vyper (EVM-compatible) [5], [8] | Chaincode (Go, Node.js, Java) | None (application code & DB rules) |
| **Deployment complexity** | Moderate (standard tools, high financial risk on mainnet) | Low-to-Moderate (Hardhat/Ethers.js; faucet needed for Amoy [8]) | High (requires peers, orderers, CAs, channel configs) | Low (standard web hosting & DB) |
| **Transaction cost considerations** | Historically higher gas fees in real `ETH` (unsuitable for free student prototypes) | Mainnet `POL` fees generally lower than Ethereum L1 (market-dependent); Amoy testnet uses free faucet `POL` with rate limits | No public gas fees; carries ongoing multi-node infrastructure hosting costs | Zero gas fees; hosting & DB costs only |
| **Public independent verification** | High (anyone can inspect contracts/txs publicly) | High (public explorer & RPC endpoints) [8] | Low-to-Moderate (external verifiers rely on institution-exposed API/gateway) | None (trust depends solely on institution's DB admin) |
| **Privacy considerations** | Public visibility; requires strict zero-PII design | Public visibility; requires strict zero-PII design | Stronger built-in channel privacy & membership control | Full institutional privacy control via access policies |
| **Suitability for diploma-level prototype** | Poor (real-money cost barrier for testing/demo) | **Proposed** (realistic EVM workflow, zero real-money cost on Amoy, public verification demo) | Low (high DevOps/infrastructure complexity relative to capstone timeline) | Baseline fallback only (does not demonstrate decentralized proof anchoring) |

**Why Polygon Amoy is proposed for prototype development:** Polygon Amoy (Chain ID `80002`, replacing the deprecated Mumbai testnet) is an **Ethereum-compatible testnet suitable for prototype development** using the same Hardhat and Ethers.js v6 toolchain required for EVM-family networks, and it provides public block-explorer inspection (`amoy.polygonscan.com`) [8]. Transactions still require **testnet `POL` tokens** obtained from external faucets.

> **Important Testnet Caveat:** Faucet availability, public RPC quotas, and network availability may introduce development and demonstration constraints; Polygon Amoy does **not** provide unlimited free transactions, production-level uptime, institutional SLA, permanent archival guarantees, or economic security. Test networks can also be reset or deprecated over time. Any real institutional rollout would require evaluating production networks, ongoing transaction funding, governance, and legal compliance.

---

## 10. Cryptographic Hashing

Cryptographic hash functions map arbitrary-length byte sequences to fixed-length bit strings (digests) deterministically [4]. **Hashing is a one-way integrity mechanism—it is NOT encryption.** Unlike encryption, there is no secret decryption key that recovers the original PDF or text from a hash.

### Core Properties Used in BlockVault

- **Deterministic output:** Given the exact same input bytes, SHA-256 (or Keccak-256) always yields the identical 256-bit (32-byte) digest.
- **Avalanche sensitivity:** Changing even a single bit in the final PDF (e.g., one altered letter, one pixel, a metadata timestamp, or re-saving via a PDF viewer) produces an almost completely different, unrelated digest.
- **Preimage & collision resistance:** Computationally infeasible (under current knowledge) to reconstruct the original input from a hash or craft two different PDFs yielding the same SHA-256 digest [4].
- **Fixed size for on-chain storage:** Regardless of whether a certificate PDF is 80 KB or 4 MB, its SHA-256 digest occupies exactly `bytes32` (32 bytes) on-chain.

### Clear Distinction: Identifier Hashing vs. Document Integrity Hashing

BlockVault **strictly separates** two independent hashing operations:

| Operation | Input | Algorithm / Function | Output Type | Purpose in BlockVault |
|---|---|---|---|---|
| **Certificate Identifier Hashing** | UTF-8 string `certId` (e.g., high-entropy generated ID) | **Keccak-256** via `ethers.id(certId)` [6] | `bytes32` (32 bytes) | Deterministic fixed-length mapping key used to index/lookup a certificate record in the Solidity smart contract without storing variable-length strings on-chain |
| **Certificate Document Integrity Hashing** | Exact serialized raw bytes of the final landscape A4 PDF | **SHA-256** (NIST FIPS 180-4 [4], via Node.js `crypto`) | `bytes32` (64 hex chars / 32 bytes) | Cryptographic fingerprint of the final issued PDF (after text, images, signatures, and QR code are embedded) used to detect *any* post-issuance byte modification |

**Note on `ethers.id(certId)`:** Per Ethers.js v6 documentation, `ethers.id(value)` encodes the supplied UTF-8 string to bytes and computes its **Keccak-256** digest [6]. It must **never** be confused with SHA-256, and it must **never** be used as a substitute for hashing the PDF file bytes.

**Hash Comparison in Verification:** When a verifier uploads a PDF during `POST /api/verify/:certId/file`, the backend calculates the SHA-256 digest of the uploaded raw bytes and compares it byte-for-byte with both (a) the reference SHA-256 stored in MongoDB and (b) the `fileHash` recorded on-chain for `ethers.id(certId)`. A match indicates byte-level identity with the originally registered file; any mismatch indicates modification, re-saving, compression, or substitution.

---

## 11. Preliminary Smart Contract Design

> **Status:** Conceptual specification only. **No Solidity contract file (`contracts/contracts/Blockvault.sol`) has been created or deployed during Week 1.**

The proposed contract (`contracts/contracts/Blockvault.sol`, Solidity `^0.8.20` [5]) follows a minimal-state design to keep on-chain gas footprints predictable and enforce a zero-PII on-chain schema.

### 11.1 Proposed Certificate Proof Structure

Records are stored in a mapping keyed by `bytes32 certKey = ethers.id(certId)`:

| Field | Solidity Type | Meaning | Contains PII? |
|---|---|---|---|
| `fileHash` | `bytes32` | SHA-256 digest of the exact final issued certificate PDF bytes | No (digest only) |
| `timestamp` | `uint256` | Block timestamp (`block.timestamp`) when the proof was issued on-chain | No |
| `revoked` | `bool` | Flag indicating whether the authorized issuer has revoked this certificate proof | No |

*(Note: Existence of a record can be checked via `fileHash != bytes32(0)`—or `timestamp != 0`—because zero-value hashes are disallowed during issuance.)*

### 11.2 Proposed Operations and Access Control

| Operation | Access Level | Conceptual Behavior |
|---|---|---|
| **Certificate Proof Issuance** | Restricted (`onlyIssuer`) | Accepts `bytes32 certIdHash` and `bytes32 fileHash`; validates non-zero inputs and non-existence; records `{ fileHash, block.timestamp, false }`; emits issuance event. |
| **Certificate Proof Verification** | Public (`view`, read-only) | Accepts `bytes32 certIdHash`; returns `(bool exists, bytes32 fileHash, uint256 timestamp, bool revoked)` without altering state. |
| **Certificate Revocation** | Restricted (`onlyIssuer`) | Accepts `bytes32 certIdHash`; validates record exists and is not already revoked; sets `revoked = true`; emits revocation event. |
| **Authorized Issuer Management** | Restricted (optional / pending approval) | **Issuer rotation** (transferring the authorized issuer address—e.g., two-step `pendingIssuer` acceptance or OpenZeppelin `Ownable2Step` pattern) is flagged as an *optional administrative capability requiring final design approval in M3*. |

### 11.3 Validation Requirements

The proposed contract **shall prevent**:

1. **Zero-value certificate identifiers** (`certIdHash == bytes32(0)`).
2. **Zero-value document hashes** (`fileHash == bytes32(0)`).
3. **Duplicate certificate issuance** (re-issuing an already registered `certIdHash`).
4. **Unauthorized issuance** (caller is not the authorized issuer address).
5. **Unauthorized revocation** (caller is not the authorized issuer address).
6. **Revocation of nonexistent certificates** (target `certIdHash` has no recorded proof).
7. **Repeated revocation of already revoked certificates** (`revoked == true`).

### 11.4 Proposed Event Logging

| Event | Indexed / Emitted Fields | Purpose |
|---|---|---|
| `CertificateIssued` | `certIdHash` (indexed), `fileHash`, `timestamp` | Enables off-chain audit reconciliation, indexing, and verification of issuance history via logs |
| `CertificateRevoked` | `certIdHash` (indexed), `timestamp` | Records immutable revocation time without altering the original `fileHash` |
| *(Optional)* `IssuerUpdated` | `previousIssuer` (indexed), `newIssuer` (indexed) | Required only if issuer rotation is approved during M3 |

---

## 12. Smart Contract Security Considerations

> **Audit Status:** No smart contract has been written, tested, or audited. Security considerations below represent preliminary design requirements only.

- **Unauthorized issuance & revocation prevention:** Every state-changing function must enforce an issuer authorization modifier (`msg.sender == authorizedIssuer`). Missing modifiers represent a critical vulnerability.
- **Duplicate certificate & replay prevention:** Rejecting issuance if `records[certIdHash].fileHash != bytes32(0)` prevents overwriting a legitimate certificate's hash with a fraudulent one—even by a compromised application retry loop.
- **Zero-value validation:** Rejecting `bytes32(0)` prevents uninitialized records from colliding with valid lookups or creating ambiguous `exists` semantics.
- **Issuer wallet protection & private key management:** Because a single authorized issuer EOA controls issuance and revocation, compromise of its private key compromises trust in all subsequent on-chain actions. The key must **never** be committed to Git, embedded in frontend code, or logged. It must reside strictly in protected backend environment secrets for prototype testing (and ideally hardware/KMS/multisig custody in real institutional deployments).
- **Transaction confirmation handling:** Backend services should wait for a defined confirmation threshold (to be finalized during design in M3) rather than trusting mempool submission alone as finalized issuance.
- **Blockchain/database record consistency:** On-chain `fileHash` and MongoDB's stored `sha256Hash` must be periodically/on-demand cross-checked during verification; discrepancies must surface as `INTEGRITY_COMPROMISED` or `UNVERIFIED_ON_CHAIN` rather than silently succeeding.
- **Public blockchain privacy limitations:** Because anyone can read `CertificateIssued` events and query mappings, predictable `certId` formats (e.g., `CERT-2026-0001`) allow enumeration of total issuance counts, timing bursts, and cross-correlation with public events.

---

## 13. Zero-PII Blockchain Architecture

No personally identifiable information (PII), institutional documents, or private records may be stored on-chain. The data placement matrix below establishes strict storage boundaries:

| Data Element | On Blockchain | MongoDB | GridFS | Protected Server Config / Env | Institutional Audit Records |
|---|:---:|:---:|:---:|:---:|:---:|
| Hashed cert identifier (`ethers.id(certId)`) | Yes (`bytes32` key) | Yes (indexed reference) | No | No | Optional reference |
| Final PDF SHA-256 digest (`fileHash`) | Yes (`bytes32`) | Yes | Metadata ref | No | Optional reference |
| On-chain issuance timestamp | Yes (`uint256`) | Yes (mirrored) | No | No | Yes |
| Revocation status (`bool`) | Yes (`bool`) | Yes (reason + actor + time) | No | No | Yes (with actor/reason) |
| Student name, email, enrollment number | **Never** | Yes (access-controlled) | Inside PDF only | No | Restricted ref only |
| Event name, date, participant CSV roster | **Never** | Yes (immutable batch) | No | No | Summary/action log |
| Original issued certificate PDF bytes | **Never** | Metadata link only | Yes | No | No |
| HOD & Principal visual signature images | **Never** | Restricted ref / asset | Restricted / asset* | Or secure private store* | Approval event only |
| Approval records (HOD/Principal actor, time, decision) | **Never** | Yes | Inside PDF text | No | Yes |
| Blockchain tx hash, nonce, retry logs | N/A (chain native) | Yes | No | No | Yes |
| Issuer wallet private key, JWT secret, DB URI | **Never** | **Never** | **Never** | **Yes (env/secrets only)** | **Never** |

*\*Exact storage location for restricted institutional signature image assets remains a detailed M3 design decision.*

### Why Hash-Only Storage Does Not Eliminate Every Privacy Risk

Storing only hashes prevents direct human reading of names or emails on a block explorer, **but it does not guarantee absolute anonymity**:

1. **Dictionary/enumeration attacks on predictable IDs:** If `certId` follows a predictable pattern (like `BV-2026-01`), anyone can compute `ethers.id(certId)` offline and probe the contract to check existence, issuance timestamp, and revocation status.
2. **Correlation and linkability:** Combining known event dates with on-chain block timestamps allows observers to estimate batch sizes and link revoked transactions to public institutional announcements.
3. **Permanent availability:** Unlike a MongoDB record that can be purged under institutional retention policy, an on-chain hash persists permanently; if a low-entropy input were ever hashed onto the chain, it could be verified by guessing indefinitely.

**Mitigation:** BlockVault recommends generating **high-entropy, cryptographically random certificate identifiers** (e.g., UUID v4 or random base32/hex tokens from Node.js `crypto.randomBytes`, final format to be confirmed in M3) so identifiers cannot be feasibly guessed or enumerated.

---

## 14. PDF Generation Feasibility

BlockVault proposes generating uniform **landscape A4** (`841.89 × 595.28` pt) PDF certificates programmatically in Node.js using **`pdf-lib`** [12] and **`qrcode`**.

### Evaluation of `pdf-lib`

- **Landscape A4 & text placement:** Explicit page dimensions (`[841.89, 595.28]`) and coordinate-based `drawText()` provide exact layout reproducibility across environments without CSS rendering quirks.
- **Font embedding:** Standard PDF fonts (e.g., Helvetica, Times Roman) work out of the box with minimal file size; custom institutional TTF/OTF fonts can be embedded via `@pdf-lib/fontkit` if branding requires them (noting font subsetting/embedding increases output PDF size and Atlas storage usage).
- **Signature image & QR code embedding:** PNG/JPEG signature assets and QR code data buffers (generated in memory via `qrcode`) can be embedded directly with controlled dimensions and placement.
- **Final document serialization:** Calling `pdfDoc.save()` returns a deterministic `Uint8Array` of the completed PDF bytes, which is hashed with SHA-256 **after** all content, signatures, approval timestamps, and QR codes are embedded, and then streamed into GridFS.
- **Memory consumption:** Because `pdf-lib` runs in-process without launching an external browser binary, it **avoids the additional resource overhead of a headless browser** (such as Chromium). However, it **does not guarantee prevention of out-of-memory (OOM) errors**—especially during batch runs of up to 500 participants or when embedding large image assets. Batch generation should process sequentially (one PDF at a time), and **actual peak memory consumption requires implementation-stage testing** on the target hosting tier.
- **Limitations:** No HTML/CSS layout engine (complex borders, gradients, or multi-line wrapped typography require manual coordinate math); does not generate cryptographic PKCS#7/CMS PDF digital signatures natively; image assets must be pre-optimized (e.g., compressed PNGs) to keep generated PDFs compact.

### Comparison of PDF Generation Libraries

| Criterion | `pdf-lib` (Proposed) [12] | `PDFKit` | Headless Browser (Puppeteer / Playwright) |
|---|---|---|---|
| **Runtime footprint** | Low (pure JS, no native browser) | Low (pure JS, stream-oriented) | Very High (Chromium binary + hundreds of MB RAM) |
| **Layout authoring** | Coordinate-based API | Coordinate-based + simple text flow | HTML/CSS templates (easiest complex visual styling) |
| **Low-memory Render (512 MB) fit** | **High** | **High** | **Poor** (frequent OOM crashes/timeouts on free tiers) |
| **Modify existing PDF template** | Yes (strong native support) | No (creation only) | No (re-renders HTML only) |
| **Streaming output** | Returns `Uint8Array` (streamed afterward to GridFS) | Native Node.js stream | Buffer/stream via DevTools protocol |
| **Cryptographic PDF signing** | Not built-in | Not built-in | Not built-in |

Avoiding headless browsers directly addresses BlockVault's low-memory deployment requirement and keeps container startup times manageable during Render cold starts [15].

---

## 15. Institutional Signature Limitations

BlockVault certificates are required to display **visual signature images** in both the HOD and Principal signature blocks, alongside their names, designations, and recorded approval timestamps. It is essential to clearly distinguish five concepts:

| Concept | What It Actually Is | What It Proves (and Does Not Prove) |
|---|---|---|
| **Visual signature image** | Embedded PNG/JPEG scan of a handwritten signature | Provides conventional visual appearance only. **Does NOT cryptographically bind the signature to PDF bytes, prove signer identity, or prevent image copying.** |
| **Institutional approval record** | Authenticated database entry recording approver ID, role, decision, and timestamp | Documents internal authorization workflow *within the institution's database*. Trust depends on account security (JWT/RBAC) and database integrity. |
| **Cryptographic PDF digital signature** | Asymmetric PKCS#7/CMS signature computed with a signer's private key over the PDF byte range (e.g., X.509 certificate) | Mathematically verifies possession of the signing key and byte integrity inside PDF readers like Adobe Acrobat. **Not currently proposed in BlockVault v1.** |
| **Document integrity verification** | Comparing SHA-256 of presented PDF bytes against a registered on-chain digest | Proves exact byte-level identity with the file registered at sealing time. **Does NOT independently establish who clicked "approve" or whether event attendance was truthful.** |
| **Signer identity verification** | Verifying that the specific human authority personally authorized an action | Depends on secure institutional authentication, role assignment, account protection, and audit trails—**not** on a visual image or blockchain hash alone. |

In short, blockchain registration protects the **integrity of the registered document bytes**, while the **institutional approval workflow and secure account authorization** remain necessary to establish authority and intent.

---

## 16. QR Code Verification Feasibility

Each generated certificate embeds a QR code encoding a public verification URL pointing to `/verify/:certId` (using the institution's official frontend domain).

- **Feasibility:** Generating QR codes in memory as PNG buffers via the `qrcode` package and embedding them with `pdf-lib` is lightweight, deterministic, and mature.
- **Usability benefit:** Employers and third parties can scan a printed or displayed certificate with a smartphone camera to open the verification status page directly without mistyping a high-entropy `certId`.
- **Critical limitation:** **A QR code alone is NOT an authenticity mechanism.** It is simply a machine-readable string carrier. An attacker can:
  1. Copy a legitimate QR code from a genuine certificate and paste it onto an altered PDF, or
  2. Replace the QR code with a link to a deceptive look-alike website falsely displaying "VALID".
- **Required mitigation:** Verifiers must check that the opened URL matches BlockVault's genuine institutional domain **and** upload the presented PDF file at `/verify/:certId` so its SHA-256 digest is compared against the stored and blockchain-registered proof.

---

## 17. MongoDB GridFS Feasibility

MongoDB enforces a **16 MB hard limit** on any single BSON document [10]. **GridFS** is MongoDB's built-in specification for storing and retrieving binary files across two linked collections—`fs.files` (metadata) and `fs.chunks` (binary slices, defaulting to 255 KB each)—allowing files to be streamed without loading entire blobs into single BSON documents [9].

### Evaluation for BlockVault

- **File metadata & certificate association:** Custom metadata (such as `certId`, `batchId`, `sha256Hash`, `contentType`, and `uploadedAt`) can be stored alongside each GridFS file and referenced by `gridfsFileId` inside the certificate MongoDB document.
- **Streaming uploads/downloads vs. in-memory processing:** Node.js driver `GridFSBucket` streams stored PDFs in small chunks (default 255 KB) directly between MongoDB and HTTP responses, reducing buffering overhead during **storage and download transfer**. However, **GridFS does not automatically make all PDF generation or parsing operations memory-efficient**: creating a PDF via `pdfDoc.save()` or parsing an external PDF for structural inspection still allocates in-memory buffers separately from GridFS streaming and must be profiled during implementation.
- **Original PDF preservation & student ownership:** Exact sealed bytes are preserved intact. Every download request routes through the JWT-protected Express API, which verifies student ownership (`req.user.id === cert.studentId`) or institutional role permissions before streaming the file.
- **Scalability, storage limits, and backups:** On MongoDB Atlas's **M0 free tier**, total uncompressed data *plus indexes* is strictly capped at **512 MB** [11]. Assuming a realistic compressed landscape A4 PDF certificate of ~150–300 KB (*illustrative estimate only — actual size must be measured during implementation in M3*), 512 MB holds roughly 1,500–3,000 PDFs minus space reserved for user, batch, audit, and index records. Note also that Atlas M0 lacks automated scheduled backups (requiring manual `mongodump` or paid tier upgrades for production durability).

### Storage Approach Comparison

| Criterion | MongoDB GridFS (Proposed) [9] | Local Filesystem Storage | Direct MongoDB Document Storage | Cloud Object Storage (e.g., S3 / R2) | IPFS |
|---|---|---|---|---|---|
| **Persistence on free cloud PaaS** | Persistent in Atlas DB | **Poor** (Render free containers use ephemeral disks wiped on redeploy/sleep) | Persistent in Atlas DB | High (durable managed buckets) | Requires paid/managed pinning service to prevent garbage collection |
| **Max file / total capacity** | No 16 MB per-file cap; bounded by DB quota (512 MB on M0 [11]) | Limited by host disk | Hard 16 MB BSON doc limit [10]; bloats RAM/working set | Virtually unlimited (pay-per-GB) | Network-dependent; pinning quotas apply |
| **Cost considerations** | Included in Atlas M0 (512 MB free) [11] | Included in container (ephemeral) | Included in Atlas M0 | Free tiers exist; egress/storage fees scale with usage | Pinning services have free quotas then paid tiers |
| **Setup & operational complexity** | Low (same DB connection & driver) | Very low (local dev only) | Very low | Moderate (extra SDK, credentials, CORS, signed URLs) | Moderate-High (pinning API, gateways, CID management) |
| **Access control (private student vault)** | Strong (mediated by Express JWT/RBAC) | Mediated by API (single-server lock-in) | Mediated by API | Strong (IAM + private buckets + presigned URLs) | **Weak by default** (publicly fetchable by CID unless encrypted before upload) |
| **Resource / RAM footprint** | Low via chunked streaming | Low | High (loads entire PDF per document query) | Low via streaming / signed URLs | Moderate (HTTP gateway latency & retries) |

**Conclusion:** GridFS is **not universally superior**—for large-scale production archives, cloud object storage (such as S3 or Cloudflare R2) offers superior cost-per-GB, independent backups, and separation from database working memory. However, for BlockVault's **diploma-level prototype** (single-institution event certificates, zero extra vendor credentials, strict JWT-mediated downloads), GridFS is technically feasible and pragmatically well-suited provided PDF file sizes are kept compact and total Atlas M0 quota usage is monitored.

---

## 18. Certificate Sealing Workflow

Certificate generation and sealing **shall begin only after both HOD and Principal approvals are recorded**. Submitted batch contents remain strictly immutable; only authorized workflow status transitions (approval, rejection, sealing progress, retry status, revocation) may be updated.

### Controlled 13-Step Sequence

1. **Retrieve approved batch:** Fetch the target certificate batch record and immutable participant list from MongoDB.
2. **Validate both institutional approvals:** Verify recorded `HOD_APPROVED` and `PRINCIPAL_APPROVED` entries, timestamps, and authorized approver references before processing any row.
3. **Generate unique certificate identifier:** Assign a high-entropy unique `certId` (format finalized in M3) and persist an initial certificate record in a pending state.
4. **Generate landscape A4 PDF (`pdf-lib`):** Construct the PDF document in memory with controlled layout and margins.
5. **Embed authorized participant & event data:** Write participant name, enrollment/ID (off-chain only), event details, date, and category from the immutable batch record.
6. **Embed institutional signature blocks:** Insert authorized HOD and Principal visual signature images (not cryptographic digital signatures).
7. **Embed authority metadata & timestamps:** Print approver names, designations, and approval timestamps alongside `certId`.
8. **Embed verification QR code:** Generate and embed a QR code pointing to `/verify/:certId`.
9. **Calculate final SHA-256 hash:** Serialize the finalized PDF (`pdfDoc.save()`) and compute its SHA-256 digest over the exact output bytes.
10. **Store original PDF in GridFS:** Stream the exact final bytes into MongoDB GridFS and record the `gridfsFileId` and `sha256Hash` on the certificate document *before* calling the blockchain.
11. **Register proof on blockchain:** Submit a transaction calling the smart contract's issuance function with `ethers.id(certId)` and the `bytes32` SHA-256 `fileHash`.
12. **Record transaction details:** Once confirmed, store the transaction hash, block number, contract address, network chain ID, and status `ACTIVE` in MongoDB.
13. **Publish to student vault:** Make the successfully issued certificate available for authenticated retrieval by the corresponding student.

**Why this strict order matters:** Computing SHA-256 *after* every graphic/text/QR insertion is designed to ensure the digest covers the exact file the student downloads. Persisting the PDF in GridFS *before* blockchain submission ensures that if the blockchain RPC fails or times out, the exact document and hash are already available off-chain for safe retrying.

---

## 19. Certificate Sealing Sequence Diagram

The sequence diagram below shows both the **successful sealing workflow** and the **failed blockchain registration path**.

```mermaid
sequenceDiagram
    actor Principal
    participant API as Backend API
    participant DB as MongoDB
    participant PDF as PDF Gen Service
    participant GFS as GridFS Storage
    participant ChainSvc as Blockchain Service
    participant SC as Blockvault.sol (Amoy)
    actor Student

    Principal->>API: Approve HOD-approved batch
    API->>DB: Verify immutable batch + HOD approval
    API->>DB: Record Principal approval & timestamp
    API->>PDF: Generate certificate (per participant)
    PDF-->>API: Final PDF bytes (A4, QR, visual signatures) + SHA-256
    API->>GFS: Store exact final PDF bytes
    GFS-->>API: gridfsFileId
    API->>DB: Save certId, gridfsFileId, sha256Hash (status: SEAL_PENDING)
    API->>ChainSvc: Request proof registration (ethers.id(certId), sha256Hash)
    ChainSvc->>SC: Submit issue transaction

    alt Blockchain Transaction Confirmed
        SC-->>ChainSvc: Receipt + CertificateIssued event
        ChainSvc-->>API: Confirmed (txHash, blockNumber)
        API->>DB: Update status to ACTIVE + record txHash
        API-->>Student: Certificate visible in authenticated vault
        Student->>API: Download certificate PDF (JWT ownership check)
        API->>GFS: Stream original PDF bytes
        GFS-->>API: Exact sealed PDF
        API-->>Student: Certificate PDF download
    else Blockchain Registration Failed / Timeout
        SC-->>ChainSvc: Revert, RPC error, or timeout
        ChainSvc-->>API: Failure details (keep pending txHash if sent)
        API->>DB: Record SEAL_FAILED / PENDING_RECONCILIATION (preserve PDF & hash)
        API-->>Principal: Notify sealing failure (authorized retry available)
    end
```

---

## 20. Failed Sealing Recovery

**MongoDB updates and blockchain transactions cannot execute as a single atomic ACID transaction.** Network outages, RPC rate limits, gas spikes, or server crashes can leave a certificate stored in GridFS while its on-chain registration fails or remains uncertain.

### Recovery Requirements and Mechanisms

- **Preserve immutable artifacts on failure:** If blockchain registration fails, the system **must preserve** the already-generated PDF in GridFS, its original `sha256Hash`, and its `certId`.
- **No regeneration on retry:** Retrying sealing **must never regenerate the PDF** (which would alter timestamps/bytes/hashes) or mint a new certificate identifier for the same issuance attempt.
- **Persistent sealing status tracking:** Certificate records require explicit states (e.g., `GENERATED`, `SEAL_PENDING`, `SEAL_SUBMITTED`, `SEAL_FAILED`, `ACTIVE`, `REVOKED`) along with `txHash`, `nonce`, `attemptCount`, and `lastError`.
- **Idempotent retry behavior:** Before sending a new transaction during retry, the service queries the smart contract (`verify(ethers.id(certId))`) and any previously recorded `txHash` receipt. If the proof is already confirmed on-chain, the service **reconciles** MongoDB to `ACTIVE` without broadcasting a duplicate transaction.
- **Duplicate issuance prevention:** Smart contract validation rejects already-issued `certIdHash` values, providing an on-chain safety net against race conditions or double-clicks.
- **Pending transaction recovery:** If a prior transaction was broadcast (`SEAL_SUBMITTED`) but the backend timed out waiting for confirmation, retry logic checks that transaction hash on-chain first rather than immediately submitting a competing transaction with a new nonce.
- **Transaction reconciliation & authorized retries:** Periodic or admin-triggered reconciliation detects drift between `SEAL_SUBMITTED`/`SEAL_FAILED` database rows and actual chain state. Only explicitly authorized institutional roles (to be finalized in M3) may trigger manual retries; full audit logs capture every retry attempt.

---

## 21. Certificate Sealing Recovery Diagram

```mermaid
flowchart TD
    A["Validate HOD & Principal Approvals"] --> B{"Existing Sealed PDF<br/>for certId in GridFS?"}
    B -- No --> C["Generate Landscape A4 PDF<br/>(pdf-lib + QR + visual signatures)"]
    C --> D["Calculate SHA-256 of Final PDF Bytes"]
    D --> E["Store Original PDF in GridFS"]
    E --> F["Save certId, gridfsFileId & sha256Hash<br/>in MongoDB (SEAL_PENDING)"]
    B -- Yes (Retry Path) --> G["Retrieve Existing Original PDF &<br/>Saved sha256Hash (DO NOT Regenerate)"]
    G --> H{"Proof Already Confirmed<br/>On-Chain or Prior txHash?"}
    H -- Yes --> M["Reconcile MongoDB Status to ACTIVE<br/>(No Duplicate Tx Sent)"]
    H -- No --> I["Submit Blockchain Transaction<br/>(ethers.id(certId), original sha256Hash)"]
    F --> I
    I --> J{"Transaction Confirmed<br/>Within Policy?"}
    J -- Yes --> K["Record txHash & Block Number;<br/>Set Status to ACTIVE"]
    K --> L["Certificate Issued & Available<br/>in Student Vault"]
    J -- No --> N["Preserve Original PDF, certId & Hash;<br/>Record SEAL_FAILED / PENDING_RECONCILIATION"]
    N --> O["Authorized Operator Triggers Retry"]
    O --> B
```

---

## 22. Wallet Nonce Management

Every Ethereum/Polygon transaction sent from the backend's issuer wallet (EOA) carries a strictly sequential integer **nonce** starting at `0`.

- **Why concurrency causes conflicts:** If BlockVault seals a 500-participant batch by firing asynchronous transactions in parallel, two requests may read the same `pending` nonce from an RPC node (causing one to fail with `nonce too low` or replacement-underpriced errors), or if nonce `N` gets stuck waiting for confirmation, transactions `N+1, N+2, ...` cannot confirm until `N` resolves.
- **Sequential transaction processing:** The prototype should serialize on-chain writes through an **in-process FIFO queue** (or persistent job queue in MongoDB so queued items survive Render restarts/sleep) ensuring only one issuer transaction is assigned a nonce at a time. Sequential processing **reduces** nonce conflicts, **but does not eliminate every possible transaction consistency issue** (such as RPC drops, pending-transaction replacement, crashes between broadcast and database update, or chain reorganizations)—making persistent tracking, idempotency, and reconciliation mandatory.
- **Persistent transaction tracking:** Record the assigned `nonce` and `txHash` in MongoDB immediately upon broadcast so restarts do not blindly re-fetch stale RPC counts.
- **Pending transaction recovery:** If a transaction stalls indefinitely due to low gas price or RPC drop, recovery must support either waiting, replacing the exact same nonce with a higher fee (speed-up/cancel transaction), or querying the RPC node's confirmed vs. pending nonce counts carefully.
- **Implementation-stage testing note:** Nonce collision behavior, single-instance vs. multi-instance server scaling, and Render restart recovery represent **known technical challenges requiring dedicated Hardhat and Amoy testing during subsequent implementation, integration, and testing stages (M3–M4)**.

---

## 23. Public Certificate Verification

Unauthenticated public visitors may access only `/login`, `/verify`, and `/verify/:certId`. The proposed public backend API exposes two endpoints:

1. **`GET /api/verify/:certId`** — Looks up the certificate identifier and returns minimal status/integrity metadata.
2. **`POST /api/verify/:certId/file`** — Accepts an uploaded BlockVault certificate PDF (**maximum 5 MB**) to compare its SHA-256 hash against the stored and on-chain records.

### Separation of Identifier Lookup vs. Document Integrity Verification

A **valid certificate identifier alone** proves only that an identifier exists in the registry—it does **not** prove that a PDF in a verifier's hands is unmodified. Someone could present a forged PDF displaying a real student's valid `certId` and QR code. Byte-level integrity verification requires computing the SHA-256 digest of the *presented PDF* and matching it against the registered digest.

### Verification Evaluation Steps & Proposed Outcomes

The verification service checks: (1) MongoDB certificate record, (2) on-chain proof via `verify(ethers.id(certId))`, (3) on-chain revocation status, (4) stored GridFS PDF integrity (where applicable), and (5) presented PDF SHA-256 comparison (when uploaded).

| Proposed Outcome | Meaning / Condition |
|---|---|
| **`ACTIVE`** | Certificate record exists, on-chain proof exists and matches stored hash, not revoked, and (if a PDF was uploaded) the uploaded PDF's SHA-256 digest matches exactly. |
| **`REVOKED`** | Certificate proof exists, but revocation flag is `true` on-chain (and/or revoked in MongoDB). |
| **`INTEGRITY_COMPROMISED`** | Uploaded PDF's SHA-256 digest does **not** match the registered hash, or MongoDB/GridFS metadata disagrees with the on-chain `fileHash`. |
| **`UNVERIFIED_ON_CHAIN`** | Database record exists (e.g., `SEAL_PENDING`/`SEAL_FAILED`), or blockchain RPC is temporarily unreachable/proof missing on-chain, so independent blockchain confirmation cannot complete. |
| **`Certificate not found`** | No matching record exists for the supplied `certId` in MongoDB or on-chain. |

**Privacy & Data Minimization:** Public responses must **never** expose student email addresses, internal MongoDB `_id` values, enrollment numbers (unless explicitly approved by institutional policy), batch rosters, signature image assets, or audit logs. Public verification confirms *integrity and status* relative to a registered hash—not the underlying factual truth of event attendance.

---

## 24. External PDF Forensic Analysis Techniques

The proposed external PDF scanner is accessible **only** to authenticated institutional users (valid JWT enforced by the backend). It examines *third-party / external* PDFs that are not verified via BlockVault's blockchain proof registry. **All techniques below yield preliminary heuristic indicators—never definitive proof of authenticity or forgery.**

| Technique | Purpose | Proposed Analysis Method | Potential Useful Information | Limitations | Legitimate Explanations for Anomalies | Feasibility Within Proposed Stack |
|---|---|---|---|---|---|---|
| **PDF Metadata (Info Dict)** | Inspect embedded document summary properties [1] | Parse Info Dictionary keys (`Title`, `Author`, `Subject`, `Keywords`, `Producer`, `Creator`) via lightweight JS PDF parser | Document history clues, software names, authorship tags | Trivial to edit, strip, or fake; often blank | Privacy scrubbers, CMS exports, or automated generators leave blank/generic fields | High (pure JS, low RAM) |
| **XMP Metadata** | Inspect richer XML-based Extensible Metadata Platform streams | Extract XML packet from PDF catalog metadata stream and inspect namespaces (`dc`, `xmp`, `pdf`) | Tool history, document IDs, edit GUIDs, possible mismatch with Info Dict | Absent in many simple PDFs; easily modified or stripped | PDF compressors, converters, or browsers strip/fail to sync XMP with Info Dict | High (stream XML parse with strict size limits) |
| **Creation & Modification Timestamps** | Check temporal plausibility | Compare `CreationDate`, `ModDate`, and XMP dates (including timezone offsets) | Flags `ModDate` much later than `CreationDate` or future dates | Clocks may be wrong; timestamps easily spoofed | Re-saving, printing-to-PDF, signing, or timezone conversion updates `ModDate` | High |
| **Producer & Creator Fields** | Identify software pipeline | String inspection of `Producer` / `Creator` tags | Shows if created by office suite, PDF editor, design tool, or print driver | Arbitrary text; trivial to forge or omit | Institutions routinely design legitimate templates in Canva, Word, or Illustrator | High |
| **Incremental Revisions** | Detect appended edits after initial save | Inspect PDF structure for multiple `startxref` tables / revision chains | Indicates post-creation saves appended to original bytes | Presence ≠ forgery; edits can also rewrite the file cleanly to hide revisions | Digital signatures, form filling, annotations, accessibility tags, PDF viewers | Medium-High (raw byte scan; careful bounds for malformed files) |
| **EOF Markers (`%%EOF`)** | Quick indicator of multi-revision appends | Count byte-level occurrences of `%%EOF` (filtering embedded stream noise) | Correlates loosely with incremental updates | False triggers if `%%EOF` appears inside embedded streams/text; single `%%EOF` does not rule out forgery | Legitimate incremental saves, linearization, or browser downloads | High (streaming byte scan) |
| **Font Inconsistencies** | Spot potentially overlaid/substituted text | Parse page font dictionaries for mixed font subsets, duplicate fonts, or unexpected non-embedded fonts | Different font family/subset appearing only in name/date region | Complex parsing; native layout rules vary widely | Templates legitimately use display fonts for names, headers, and dates | Medium (requires robust object/font parser; evaluate limits during implementation and testing) |
| **Image-Only Document Structures** | Identify flattened/rasterized PDFs lacking selectable text | Compare count/size of embedded image XObjects vs. text operator/content stream length | Flags rasterized files that could hide edited text overlays | Cannot inspect semantics inside pixels without heavy OCR/ML | Physical scans of genuine printed certificates; exported graphic posters | High (lightweight structural inspection) |
| **AI-Related Metadata** | Check explicit generator/tool tags | Regex/key scan in Info Dict/XMP for known AI tool markers | Flags files explicitly self-declaring generative software | Easily stripped or never written; **zero** detection of unlabeled synthetic files | Legitimate AI-assisted design backgrounds or brochure graphics | High (string matching only; very low recall) |
| **C2PA Provenance Indicators** | Detect Content Credentials manifest metadata [13] | Inspect PDF embedded files/metadata containers per C2PA spec concepts [13] | Presence of cryptographically signed creation/edit provenance chain (if present) | Full cryptographic C2PA manifest validation is complex; most legacy/college PDFs lack C2PA | Absence is the norm today—**must never imply AI generation or forgery** | Low-to-Medium (basic presence check feasible; full trust-list validation deferred) |

*Note: No validated accuracy percentages or false-positive rates are claimed for any technique above.*

---

## 25. Proposed PDF Forensic Workflow

```mermaid
flowchart TD
    A["Authenticated Institutional User<br/>(Valid JWT Required)"] --> B["Upload External PDF"]
    B --> C{"Upload Validation<br/>(MIME/Magic Bytes, Size Limit*)"}
    C -- Invalid / Exceeds Limit --> X1["Reject Upload (400 / 413)<br/>& Log Event Without Storing File"]
    C -- Valid --> D["Transient Parse / Resource Guard<br/>(No Permanent Disk Storage, No Headless Browser)"]
    D --> E{"Malformed or<br/>Encrypted/Unsupported PDF?"}
    E -- Yes --> X2["Safe Failure Response:<br/>Report Unparseable / Limited Inspection"]
    E -- No --> F["Metadata & XMP Extraction<br/>(Info Dict, Timestamps, Producer/Creator)"]
    E -- No --> G["Structural Inspection<br/>(Incremental Updates, EOF Markers, Fonts, Text vs Images)"]
    E -- No --> H["Provenance & AI-Tag Check<br/>(Explicit AI Markers, C2PA Presence)"]
    F --> I["Heuristic Assessment Aggregation<br/>(Preliminary: Low / Medium / High Risk)"]
    G --> I
    H --> I
    I --> J["Attach Supporting Explanations,<br/>Legitimate Alternatives, Limitations & Uncertainty"]
    J --> K["Cleanup Temporary Buffers / Files<br/>(No Permanent Upload Storage)"]
    X2 --> K
    K --> L["Return Advisory Report<br/>for Human Reviewer Judgment"]
```

*\*The maximum upload size for the external PDF forensic scanner is an **unresolved requirement** (distinct from the 5 MB public verification comparison limit) and must be approved before implementation.*

> **Temporary Data Cleanup Caveat:** BlockVault specifies **no permanent storage** of external PDF uploads and appropriate temporary buffer/file cleanup on both success and failure paths. However, **this planning document does not guarantee absolute zero data retention** across underlying hosting infrastructure (such as runtime swap, CDN/proxy logs, or provider diagnostics) without a verified implementation and infrastructure retention policy.

### Proposed Preliminary Risk Categories (Unvalidated Heuristics)

The scanner may classify findings into **Low Risk**, **Medium Risk**, or **High Risk** purely as **preliminary heuristic labels**—not statistically validated probabilities or calibrated scoring thresholds. Every output must display: (1) observed indicators, (2) plain-language explanations, (3) known limitations and benign explanations, (4) explicit uncertainty notice, and (5) recommendation for independent human verification with the issuing authority.

---

## 26. Limitations of AI and Tamper Detection

Both verified IEEE research [1]–[3] and practical PDF engineering establish strict limits on automated document forensics:

- **False positives:** Genuine certificates routinely trigger indicators—scanning a paper certificate creates an image-only PDF; browser re-saving updates `ModDate` or strips XMP; digital signing adds an incremental update and extra `%%EOF` marker; graphic designers use decorative fonts and tools like Canva or Photoshop.
- **False negatives:** A skilled attacker can modify a PDF cleanly and save a single linearized output with wiped or spoofed metadata, leaving no obvious `%%EOF`, timestamp, or software-tag anomaly.
- **Missing or unreliable metadata:** As contextually highlighted in metadata forensics [1], metadata is invisible during normal viewing; conversely, in adversarial settings it is easily stripped, rewritten, or forged. Absence of metadata is neither suspicious nor reassuring.
- **Absence of provenance information:** Standards like C2PA [13] are not yet universally embedded by institutional software. Missing C2PA credentials **must never** be interpreted as evidence of forgery or AI generation.
- **Dataset-to-reality gap:** Research datasets such as FSD [3] focus on raster scanned forms (`755 × 1000` px) with synthetic copy-paste/deletion masks, and unsupervised models like Doc-Patch [2] require evaluation across diverse domains. Results reported in literature cannot be generalized to arbitrary native institutional PDF certificates without independent testing.
- **AI-detection unreliability:** Automated detection of AI-generated text, logos, or layouts cannot guarantee accuracy and evolves in an ongoing arms race. Optional third-party AI detection APIs introduce cost, privacy (uploading confidential documents externally), vendor lock-in, and reliability risks.
- **No definitive judgment:** BlockVault's scanner **cannot definitively establish forgery, authenticity, or AI authorship**. Final decisions require human review and direct confirmation with the issuing organization.

---

## 27. Technical Feasibility

Evaluating the proposed architecture **prior to implementation** yields the following feasibility assessment:

| Area | Feasibility Rating | Rationale |
|---|---|---|
| **Library availability & ecosystem compatibility** | High | All proposed npm packages (`react`, `express`, `mongoose`, `pdf-lib`, `qrcode`, `ethers`, `hardhat`, `zod`, `multer`, `csv-parse`) are mature, actively maintained, and interoperable under Node.js. |
| **Blockchain integration (Polygon Amoy)** | Moderate-High | Straightforward via Hardhat + Ethers.js v6; requires careful engineering around RPC rate limits, faucet limits, confirmation waiting, failed-seal retries, and sequential nonce management. |
| **PDF generation & QR embedding** | High | `pdf-lib` + `qrcode` operate cleanly in pure JS without headless Chromium; team must manage coordinate positioning and optimize embedded signature/logo image sizes. |
| **MongoDB GridFS storage** | High (prototype scale) | Native driver support simplifies streaming and access control; constrained by Atlas M0's 512 MB cap [11], making compact PDFs essential. |
| **Public verification flow** | High | Narrow read/compare API with SHA-256 hashing is straightforward; requires disciplined privacy filtering on responses and strict 5 MB upload guards. |
| **External PDF forensic analysis (heuristics)** | Moderate | Basic metadata, XMP, `%%EOF`, image-vs-text ratio, and tag checks are feasible in low-memory JS. Deep font analysis, robust malformed-PDF defense, full C2PA cryptographic validation, and ML-based visual detection [2], [3] exceed free-tier single-service capacity. |
| **Team skill requirements** | Moderate | Requires JavaScript/React/Node competence plus learning Solidity security basics, Ethers.js transaction lifecycles, and PDF binary structure fundamentals. Learning curve is realistic across the design, execution, and progress stages (M3–M4). |

> **Clear Distinction:** Technical feasibility confirms that the proposed system is *buildable and realistic* as a diploma capstone prototype—it does **not** indicate that any module has been implemented or tested.

---

## 28. Economic Feasibility

The table below reflects official free-tier and starter limits verified on **20 December 2026 (`2026-12-20`)** from vendor documentation [8], [11], [14], [15]. **Hosting plans, pricing, storage limits, and service policies may change over time** and must be re-confirmed prior to deployment. Unverified production costs and third-party vendor pricing are marked **Requires confirmation**.

| Cost Component | Prototype / Development Option | Verified Free-Tier / Baseline Limits | Production Consideration |
|---|---|---|---|
| **Frontend hosting (Vercel)** | Vercel Hobby Plan [14] | $0/month; **non-commercial use only**; 100 GB Fast Data Transfer, 10 GB Fast Origin Transfer, 1M edge requests/function invocations, 2,048 routes/deployment [14] | Institutional/commercial production may require Vercel Pro or self-hosting (pricing requires confirmation) |
| **Backend hosting (Render)** | Render Free Web Service [15] | $0/month; **512 MB RAM**, <1 CPU (~0.1), 750 free instance hours/month; **spins down after 15 min idle** (~1 min wake-up) [15] | Always-on Starter plan (`0.5c-512mb`) listed at $7/month [15]; higher RAM needed for heavy parsing (requires confirmation) |
| **Database & PDF storage (MongoDB Atlas)** | Atlas M0 Free Cluster [11] | $0/month; **512 MB** total storage (uncompressed data + indexes), 1 free cluster/project; no automated backups [11] | Production requires paid Atlas tier with automated backups or offloading PDFs to object storage (requires confirmation) |
| **Blockchain testnet (Polygon Amoy)** | Public Amoy Testnet [8] | Testnet `POL` obtained from external faucets (subject to faucet limits and RPC quotas) [8] | Suitable for prototype development; no unlimited free transactions or production suitability |
| **Production blockchain network** | Polygon PoS Mainnet / Ethereum L2 | Not applicable to prototype | Variable gas fees in `POL`/`ETH` depending on network demand; requires confirmation and institutional budget |
| **Optional RPC provider tier** | Public RPCs or free node tier | Public Amoy RPCs may rate-limit under load [8] | Paid dedicated RPC plans (Alchemy, QuickNode, Infura) require confirmation if volume grows |
| **Optional custom domain** | Default `.vercel.app` / `.onrender.com` for demo | $0 with platform subdomains | Institutional subdomain (`.edu.in`/`.ac.in`) or custom domain registration (pricing requires confirmation) |
| **Optional external AI detection API** | **Not required** in proposed prototype | N/A | Usage-based pricing, privacy review, and reliability evaluation (requires confirmation) |
| **Development & maintenance** | Group G02 capstone effort | Academic project work (no software licensing cost for open-source stack) | Ongoing institutional maintenance, wallet custody, software updates, and support costs require confirmation |

**Economic Conclusion:** BlockVault's prototype can be developed and demonstrated using free tiers and open-source software, **but free tiers carry hard storage, memory, idle-sleep, rate-limit, and non-commercial constraints** [11], [14], [15]. An actual institutional production system **cannot** be assumed to operate indefinitely at zero cost.

---

## 29. Operational Feasibility

- **Institutional user training:** Coordinators need short guidance on CSV formatting rules and immutability (errors require traceable resubmission). HODs and Principals need clear dashboard views showing diff summaries/participant counts before clicking approve or reject.
- **Role workflow fit:** The sequential Coordinator → HOD → Principal flow mirrors familiar college approval hierarchies (as examined in `docs/week-01/existing-system-analysis.md`), improving institutional acceptance while introducing potential delay if an approver is unavailable (escalation/delegation policy remains open).
- **Student accessibility:** A web-based authenticated vault lets students retrieve official certificates anytime without relying on lost emails or damaged paper copies.
- **Public verification usability:** Scanning a QR code opens `/verify/:certId` on mobile or desktop browsers without forcing account creation for employers; clear visual guidance must explain how to also upload the PDF for byte-level hash verification.
- **Administrative maintenance:** Requires role provisioning, template updates, MongoDB Atlas quota monitoring (especially under the 512 MB M0 cap [11]), dependency patching, and audit log review.
- **Issuer wallet management & incident recovery:** An authorized administrator must safely back up and protect the issuer wallet key, fund testnet/production gas tokens, monitor failed sealing retries, and follow documented incident procedures if a key is suspected compromised or an erroneous batch needs revocation.
- **Institutional adoption requirements:** Formal adoption would require college approval of certificate templates, official signatory policy, privacy consent, data retention schedules, and written acceptance that visual signature images are not PKCS#7 digital signatures.

---

## 30. Deployment and Resource Constraints

BlockVault's backend must be engineered explicitly for constrained, low-memory hosting (Render Free: **512 MB RAM**, **~0.1 CPU**, **15-minute idle spin-down** [15]; Atlas M0: **512 MB storage** [11]):

- **Vercel SPA rewrites:** Because React Router handles `/verify/:certId` and dashboard routes client-side, `vercel.json` must include catch-all rewrites pointing non-file routes to `/index.html` [14] (with API calls routed to the separate Render backend origin via CORS-configured environment variables).
- **Backend cold starts:** After 15 minutes of inactivity, Render's free web service spins down and takes approximately 1 minute to wake [15]. Frontend UX must display clear loading states and avoid falsely declaring verification failures during initial wakeup timeouts.
- **MongoDB connection management:** Reuse a single pooled Mongoose connection across requests and set conservative pool sizes to avoid exhausting Atlas M0 connection limits.
- **Upload & batch limits:**
  - Maximum participant CSV upload size: **2 MB** (mandatory requirement).
  - Maximum participants per batch: **500** (mandatory requirement).
  - Maximum public certificate PDF comparison upload size: **5 MB** (mandatory requirement).
  - **External PDF forensic scanner upload limit:** **Unresolved requirement** — not yet defined in approved documentation; must be capped strictly (e.g., evaluated in M3) to avoid exhausting 512 MB RAM during parsing.
- **Temporary file processing & cleanup:** Avoid permanent storage of third-party forensic uploads; use bounded memory buffers or ephemeral temp files cleaned up inside `finally` blocks on both success and error paths. Avoid headless browsers entirely.
- **GridFS streaming:** Pipe GridFS download streams directly to HTTP responses rather than buffering entire PDFs in RAM.
- **Blockchain RPC dependency:** Set explicit RPC timeouts, handle transient errors gracefully, and return `UNVERIFIED_ON_CHAIN` instead of hanging requests when Amoy RPCs throttle or fail.
- **Rate limiting:** Apply `express-rate-limit` carefully across login, public verification endpoints (especially 5 MB file upload hashing), and forensic uploads to mitigate denial-of-service and RAM exhaustion.

---

## 31. Security and Privacy Considerations

- **JWT authentication & RBAC:** All institutional routes, student vault downloads, batch actions, revocations, and external PDF forensic scans require a valid backend-verified JWT. Role checks (`Coordinator`, `HOD`, `Principal`, `Student`) must execute server-side on every endpoint.
- **Department-level & ownership restrictions:** HOD review actions must be scoped to their authorized department (exact rule finalized in M3); students must only download certificates bound to their own authenticated account ID.
- **Password hashing:** Store user passwords exclusively as salted `bcryptjs` hashes—never plaintext or reversible encryption.
- **Private key & environment variable protection:** Store JWT signing secrets, MongoDB connection URIs, and the issuer wallet private key strictly in protected environment variables (e.g., Render dashboard secrets). Never commit `.env` files, real keys, passwords, or tokens to Git.
- **File upload validation:** Validate both declared MIME types *and* magic-byte signatures (e.g., `%PDF-` header), enforce strict file-size caps via Multer, reject unexpected file extensions, and sanitize CSV cells against formula injection when exporting/viewing.
- **Temporary data cleanup & sensitive info protection:** Avoid permanent storage of external PDF uploads, discard forensic PDF buffers/temp files promptly in cleanup handlers after analysis, and avoid logging extracted PII or raw document text into server console logs. Absolute zero retention across underlying cloud infrastructure is not guaranteed without verified implementation and provider policies.
- **API rate limiting & security headers:** Use `helmet` and `express-rate-limit` across auth, upload, and public lookup endpoints.
- **Audit logging:** Maintain append-only institutional audit logs recording actor, role, action, timestamp, batch/certificate reference, and outcome (login events, submissions, approvals/rejections, sealing attempts, revocations, forensic scan requests).
- **Zero-PII blockchain storage:** Enforce strict payload sanitization before every contract call so only `bytes32` Keccak-256 `certIdHash`, `bytes32` SHA-256 `fileHash`, and revocation booleans reach the public chain.

---

## 32. Technical Risk Assessment

> **Status:** Preliminary planning matrix. **No mitigation listed below has been implemented or tested yet.**

| Risk | Risk Description | Potential Impact | Proposed Mitigation | Preliminary Priority | Validation Required During Implementation |
|---|---|---|---|---|---|
| **Blockchain network failure** | Polygon Amoy outages, reorgs, or deprecation disrupt sealing/verification | Sealing stalls; public verification degrades to `UNVERIFIED_ON_CHAIN` | Persistent retry state, fallback status messaging, periodic reconciliation | High | Simulate unreachable RPC & timeout flows during implementation and testing |
| **RPC provider limitations** | Public RPC rate limits or latency throttle queries and txs | Slow API responses, failed batch sealing | Use dedicated provider key, timeouts, caching read-only results carefully, backoff retries | Medium-High | Load-test batch sealing & verify endpoints on Amoy |
| **Wallet nonce conflicts** | Concurrent issuance triggers duplicate/stuck nonces | Failed or permanently stalled tx queue | Sequential FIFO queue + persistent nonce/tx tracking in DB | High | Test rapid/concurrent issuance & server restart recovery |
| **Failed certificate sealing** | PDF saved in GridFS but chain tx reverts/times out | Inconsistent DB vs. chain state | Preserve original PDF/hash; idempotent retry without PDF regeneration | High | Fault-injection test killing network between GridFS & tx |
| **Duplicate issuance** | Double-clicks or retries attempt re-issuing same `certId` | Wasted gas, conflicting records | On-chain uniqueness check + DB unique index + pre-submit chain check | High | Unit/integration tests for duplicate `certId` calls |
| **Off-chain DB unavailability** | MongoDB Atlas downtime or connection drop | Login, approvals, vault, and metadata verification fail | Pooled connections, graceful HTTP 503 responses, future backup plan | High | Verify error handling & reconnect behavior |
| **PDF generation failures** | Bad font, oversized image, or missing asset crashes `pdf-lib` | Batch stalls partway through generation | Pre-validate templates/assets; per-participant error isolation & status tracking | Medium | Generate max 500-participant batch with varied names |
| **Storage exhaustion** | Atlas M0 512 MB limit [11] filled by PDFs and indexes | All DB writes blocked (total app outage) | Compress signature/logo assets, monitor DB usage, document S3 migration path | Medium-High | Measure actual PDF bytes & project storage growth |
| **Unauthorized access** | Broken RBAC, missing JWT check, or IDOR on student downloads | Data breach, unauthorized approvals/revocations | Backend-enforced JWT + RBAC + ownership checks; security test suite | Critical | Negative auth/IDOR tests for every endpoint |
| **Private key compromise** | Exposure of issuer wallet key via Git leak or breach | Attacker issues/revokes arbitrary on-chain proofs | Strict `.gitignore`/env secrets; optional issuer rotation; key rotation playbook | Critical | Secret scanning & deployment config review |
| **Malformed PDF uploads** | Corrupted, deeply nested, or zip-bomb-like PDFs sent to scanner/verify | API crash, event-loop freeze, or OOM on 512 MB host | Magic-byte check, size cap, parse timeouts, defensive `try/catch`, cleanup | High | Fuzz test with truncated, encrypted, & corrupt PDFs |
| **Forensic false positives** | Legitimate certificates flagged Medium/High Risk | Unfair accusation or distrust of genuine credentials | Clear advisory disclaimers, benign explanations, human review requirement | High | Test scanner on genuine scans & browser-resaved PDFs |
| **Forensic false negatives** | Carefully forged PDF shows Low Risk | Reviewer falsely assumes unverified file is authentic | Emphasize non-definitive limits; separate from cryptographic verification | High | Test on cleanly edited PDFs with stripped metadata |
| **Deployment memory limits** | 512 MB RAM exceeded by concurrent 500-row batch or PDF parses [15] | Render OOM restarts and dropped requests | Sequential PDF generation, streaming GridFS, upload limits, rate limiting | High | Monitor peak RSS memory during batch & upload tests |

---

## 33. Open Technical Decisions

The following decisions remain **unresolved** and require Group G02 and project-guide review prior to or during M3 (Design and Execution):

1. **Final certificate identifier format:** Exact entropy length, character set, and prefix scheme (balancing human readability with non-enumerability).
2. **Smart contract issuer rotation:** Whether `Blockvault.sol` should include a single immutable issuer address for simplicity or a two-step transferable issuer role (`Ownable2Step`-style).
3. **Transaction confirmation policy:** Number of block confirmations required before transitioning a certificate from `SEAL_SUBMITTED` to `ACTIVE`.
4. **Sealing retry authorization:** Which exact institutional roles (e.g., Principal only, or dedicated admin role) may trigger retries for `SEAL_FAILED` certificates.
5. **Blockchain transaction reconciliation:** Whether reconciliation runs manually on demand, on backend startup, or via scheduled background checks (considering Render idle sleep).
6. **External PDF forensic upload limit:** Maximum permitted file size, page count, and parser timeout (separate from the agreed 5 MB public verification limit).
7. **Forensic assessment methodology:** Exact heuristic indicators included in v1, transparency rules for explanations, and whether `Low`/`Medium`/`High` labels are qualitative summaries rather than numeric scores.
8. **Optional external AI detection integration:** Whether to exclude external AI APIs completely from the capstone prototype due to cost, privacy, and unverified accuracy.
9. **Production deployment requirements:** Target cloud tiers, custom institutional domain, paid RPC provider, and mainnet vs. testnet expectations beyond capstone demonstration.
10. **Backup and recovery strategy:** How Atlas M0's lack of automated backups [11] will be mitigated during testing/demo (e.g., scheduled manual `mongodump` exports) and what production policy requires.
11. **Audit record retention:** Retention duration, archival format, and access policies for batch submissions, approval histories, revocation reasons, and forensic scan metadata logs.

---

## 34. Conclusion

This preliminary technical feasibility study evaluates BlockVault's proposed architecture, blockchain proof model, cryptographic hashing design, PDF generation and storage stack, sealing recovery mechanisms, external PDF forensic techniques, deployment constraints, and associated risks.

- **Research foundation:** Abstract-based verification of three assigned IEEE papers [1]–[3] provides conceptual grounding for metadata examination as hidden forensic evidence [1], illustrates emerging unsupervised patch-based anomaly detection [2], and highlights the crucial gap between pixel-based scanned-document benchmarks [3] and structural analysis of native PDFs. Detailed full-text review remains scheduled for milestone M2.
- **Technology & blockchain feasibility:** The proposed monorepo stack (React 19, Vite, Tailwind CSS v4, Node.js, Express.js, MongoDB/GridFS, `pdf-lib`, `qrcode`, Solidity `^0.8.20`, Hardhat, Ethers.js v6, Polygon Amoy) is technically compatible, well-documented [4]–[12], and achievable within a diploma capstone timeframe. Polygon Amoy is an Ethereum-compatible testnet suitable for prototype development [8], subject to faucet availability, RPC quotas, and network constraints, with no production-level guarantees.
- **Cryptographic integrity & zero-PII design:** Separating Keccak-256 identifier hashing (`ethers.id(certId)`) from SHA-256 exact-PDF-byte hashing [4], [6] allows minimal on-chain records (`fileHash`, `timestamp`, `revoked`) with zero PII on-chain. However, hash-only storage does not eliminate enumeration or correlation risks, making high-entropy certificate identifiers essential.
- **PDF generation & GridFS feasibility:** Pure-JavaScript `pdf-lib` avoids the extra resource overhead of a headless browser [12] (though it does not guarantee OOM prevention; memory requires implementation-stage testing). MongoDB GridFS provides persistent, chunked streaming storage within Atlas M0's 512 MB ceiling [9]–[11], distinct from in-memory PDF generation and parsing. Visual signature images embedded in certificates remain distinct from cryptographic digital signatures.
- **PDF forensics limitations:** Metadata, structural, and provenance checks (including C2PA presence [13]) yield *advisory heuristic indicators only*—subject to false positives, false negatives, and benign explanations—and must remain strictly separated from BlockVault's cryptographic verification flow.
- **Key technical challenges & economics:** Free-tier hosting constraints (512 MB RAM, 15-minute idle spin-down, 512 MB DB quota, non-commercial Vercel Hobby terms) [11], [14], [15], non-atomic DB/blockchain writes, failed sealing recovery without PDF regeneration, and sequential wallet nonce management must be engineered and tested carefully during implementation.

**Project Status Statement:** BlockVault remains strictly in the **planning and feasibility assessment phase (Milestone M1)**. No application features, smart contracts, backend APIs, database schemas, or forensic scanners have been implemented, deployed, or tested.

---

## 35. References

### Verified IEEE Research Papers (Abstract-Based Review)

[1] F. Alanazi and A. Jones, "The Value of Metadata in Digital Forensics," in *Proc. 2015 European Intelligence and Security Informatics Conf. (EISIC)*, Manchester, United Kingdom, Sep. 2015, p. 182, doi: 10.1109/EISIC.2015.26. [Online]. Available: https://ieeexplore.ieee.org/document/7379751

[2] A. Diarra, T. F. Bissyandé, and P. Poda, "Doc-Patch: An Unsupervised Approach for Documents Forgery Detection," in *Proc. 2024 7th Int. Conf. Algorithms, Computing and Artificial Intelligence (ACAI)*, Guangzhou, China, Dec. 2024, pp. 1–7, doi: 10.1109/ACAI63924.2024.10899704. [Online]. Available: https://ieeexplore.ieee.org/document/10899704

[3] A. K. Jaiswal, S. Singh, and S. K. Tripathy, "FSD: A novel forged document dataset and baseline," in *Proc. 2023 14th Int. Conf. Computing Communication and Networking Technologies (ICCCNT)*, Delhi, India, Jul. 2023, pp. 1–6, doi: 10.1109/ICCCNT56998.2023.10306408. [Online]. Available: https://ieeexplore.ieee.org/document/10306408

### Authoritative Technical Documentation and Standards

[4] National Institute of Standards and Technology (NIST), *Secure Hash Standard (SHS)*, Federal Information Processing Standards Publication (FIPS PUB) 180-4, Aug. 2015, doi: 10.6028/NIST.FIPS.180-4.

[5] Ethereum Foundation, "Solidity Documentation." [Online]. Available: https://docs.soliditylang.org/

[6] Ethers.js, "Ethers v6 Documentation — Hashing (`id` and `keccak256`)." [Online]. Available: https://docs.ethers.org/v6/

[7] Nomic Foundation, "Hardhat Documentation." [Online]. Available: https://hardhat.org/docs

[8] Polygon Technology, "Polygon Developer Documentation (Amoy Testnet)." [Online]. Available: https://docs.polygon.technology/ (accessed Dec. 20, 2026).

[9] MongoDB, Inc., "GridFS — MongoDB Manual." [Online]. Available: https://www.mongodb.com/docs/manual/core/gridfs/

[10] MongoDB, Inc., "MongoDB Limits and Thresholds (BSON Document Size)." [Online]. Available: https://www.mongodb.com/docs/manual/reference/limits/

[11] MongoDB, Inc., "Atlas Free Cluster Limits." [Online]. Available: https://www.mongodb.com/docs/atlas/reference/free-cluster-limits/ (accessed Dec. 20, 2026).

[12] `pdf-lib`, "Create and Modify PDF Documents in Any JavaScript Environment." [Online]. Available: https://pdf-lib.js.org/

[13] Coalition for Content Provenance and Authenticity (C2PA), "C2PA Technical Specifications." [Online]. Available: https://spec.c2pa.org/

[14] Vercel, Inc., "Vercel Documentation — Limits and Project Configuration." [Online]. Available: https://vercel.com/docs (accessed Dec. 20, 2026).

[15] Render Services, Inc., "Render Documentation — Free Tier and Pricing." [Online]. Available: https://render.com/docs/free (Pricing: https://render.com/pricing; accessed Dec. 20, 2026).
