# CiviLedger

> [!NOTE]
> **Achievements**
> - Merit Award Winner, Bangladesh ICT Innovation Award 2026
> - Finalist, Blockchain Olympiad Bangladesh 2026


CiviLedger is a prototype for cross-institutional verification of citizen credentials. Identity, education, and transport authorities issue credentials; citizens choose what to share; and verifiers check authenticity and current status without contacting the issuing office.

The design keeps full credential payloads and personally identifiable information (PII) off-chain in PostgreSQL. The blockchain stores anchors and trust metadata, including payload hashes, issuer and credential-type information, lifecycle status, consent records, verifier receipts, and governance events. The repository is a competition prototype, not a production identity system.

## How It Works

1. An issuer submits a credential payload through the application. The backend canonicalizes and hashes the payload, anchors its hash on-chain, and stores the full payload in PostgreSQL.
2. The citizen views credentials in their wallet and selects which ones to share. The application creates a time-limited link or QR presentation.
3. A verifier opens the presentation and checks the payload hash, issuer registration, credential status, and expiry against the blockchain.
4. The verifier's official check is recorded in the database and, when available, as an on-chain receipt. Issuers can suspend, reactivate, or revoke credentials; oversight users can manage consortium membership and view audit records.

```mermaid
flowchart LR
	Issuer[Issuer staff] -->|Issue payload| API[Express API]
	API -->|Store payload and records| DB[(PostgreSQL)]
	API -->|Anchor hash and status| Chain[Smart contracts]
	Citizen[Citizen wallet] -->|Select and share| API
	Citizen -->|Link or QR| Verifier[Verifier]
	Verifier -->|Check presentation| API
	API -->|Load payload| DB
	API -->|Read live trust state| Chain
	API -->|Record verification| DB
	Oversight[Oversight] -->|Governance and audit views| API
```

## Roles

| Role | Main tasks |
| --- | --- |
| Citizen | View credentials, create a selective share presentation, review sharing history |
| Issuer staff | Issue credentials and manage their status |
| Verifier staff | Scan or enter a presentation and record a verification |
| Oversight | Review organizations, manage membership, inspect audit history |

The frontend is a single React application with role-based routes and English/Bangla localization.

## Architecture

| Workspace | Responsibility | Main technologies |
| --- | --- | --- |
| `contracts/` | Membership governance, issuer registry, credential anchors, credential status, consent and verifier receipts | Solidity 0.8.24, OpenZeppelin, Hardhat, ethers.js |
| `backend/` | Authentication, role-gated REST API, off-chain records, hashing, and blockchain integration | Node.js, Express, Sequelize, PostgreSQL, ethers.js |
| `frontend/` | Public site and citizen, issuer, verifier, and oversight workflows | React 18, TypeScript, Vite, ethers.js |
| `docs/` | Product, design, data model, workflow, and deployment documentation | Markdown and JSON |

The five contracts are `Governance`, `IssuerRegistry`, `CredentialRegistry`, `CredentialStatus`, and `ConsentAudit`. Contract deployment writes addresses to `contracts/deployments/<network>.json` and copies contract ABIs into `backend/src/contracts-abi/`.

## Current Prototype And Research Target

The [research paper draft](CiviLedger_%20Draft%20(1).docx) describes a target four-layer system using Hyperledger Besu with IBFT 2.0, institution adapters, and purpose-specific minimal claims. The current codebase is a smaller implementation: one local Hardhat chain simulates the consortium, the backend holds demo authority keys, and zero-knowledge proofs and Besu validator infrastructure are not implemented. Performance, regulatory-compliance, and fault-tolerance claims in the draft should be treated as goals for evaluation, not results established by this prototype.

Before using real institutions or citizen data, address the current prototype limitations:

- The production Compose template defaults to demo seeding and deterministic Hardhat keys. Disable these defaults and replace all demo credentials and keys before any public deployment.
- Consent signatures are stored but are not verified by the backend; the consent transaction is relayed with an admin signer rather than the citizen's address.
- The local Hardhat chain is ephemeral. Restarting it removes anchors while database records remain.
- Governance membership and issuer-registry status are separate; the current approval/suspension paths do not fully synchronize them.
- The verifier does not currently reject superseded anchors in its full verification logic, and the public preview endpoint can return credential data after link expiry.
- PostgreSQL is required. Some current migration/model column types differ, so validate migrations and seeders against a clean database before relying on those flows.
- This prototype does not implement Besu/IBFT, legacy database adapters, or zero-knowledge proofs.

Do not use the bundled demo accounts, local keys, or current deployment defaults for real credentials. See [deployment guidance](docs/06_DEPLOYMENT.md) for the documented deployment topology and its limitations.

## Project Documentation

- [Product goals and audience](PRODUCT.md)
- [Visual and interaction design](DESIGN.md)
- [System overview and prototype decisions](docs/01_PROJECT_OVERVIEW.md)
- [Database schema](docs/02_database_schema.json)
- [Repository structure](docs/03_PROJECT_STRUCTURE.md)
- [End-to-end workflow](docs/04_WORKFLOW.md)
- [Deployment guide](docs/06_DEPLOYMENT.md)
- [Research paper draft](CiviLedger_%20Draft%20(1).docx)
