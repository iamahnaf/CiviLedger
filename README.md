# CiviLedger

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

## Requirements

- Node.js 18 or newer and npm
- PostgreSQL 16 recommended (the Sequelize models use PostgreSQL-specific JSONB and array types)
- MetaMask for the citizen wallet flow
- Docker Compose is optional and can start the local PostgreSQL service

## Local Development

Run the following from the repository root unless a step says otherwise.

### 1. Install dependencies

```powershell
cd contracts
npm install
cd ../backend
npm install
cd ../frontend
npm install
cd ..
```

### 2. Start PostgreSQL

Use a local PostgreSQL installation, or start the repository's PostgreSQL-only Compose service:

```powershell
docker compose up -d postgres
```

The Compose defaults are database `civiledger`, user `postgres`, and password `postgres`. These are for local development only.

### 3. Configure local environment files

In PowerShell:

```powershell
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/.env.example frontend/.env
```

Check `backend/.env` and set the PostgreSQL connection values. Set `JWT_SECRET` to a long random development value. For a local Hardhat node, either provide the four local test keys printed by Hardhat in the corresponding backend key variables, or set `DERIVE_LOCAL_KEYS=true`. That option derives publicly known Hardhat test keys and must only be used with a local test chain.

The frontend defaults to the local API at `http://localhost:4000`. The local chain settings use RPC `http://127.0.0.1:8545` and chain ID `31337`.

### 4. Start and deploy the local blockchain

In a terminal, start the Hardhat node and keep it running:

```powershell
cd contracts
npm run node
```

In another terminal, deploy the contracts:

```powershell
cd contracts
npm run deploy:local
```

Deployment generates `contracts/deployments/localhost.json` and synchronizes the contract ABIs for the backend. On a fresh local chain, register the demo issuers and grant the demo oversight role once:

```powershell
npm run seed:local
```

Run this command from `contracts/`. The demo seed script is for a fresh local chain, not a live network.

### 5. Migrate and start the backend

```powershell
cd backend
npm run migrate
npm run dev
```

The API listens at `http://localhost:4000`; `GET /health` is the basic health check. Backend seeders are available through `npm run seed`, but use them only for local demo data.

### 6. Start the frontend

In another terminal:

```powershell
cd frontend
npm run dev
```

Open `http://localhost:5173`.

### 7. Configure MetaMask for local testing

Add a network with the following settings:

| Setting | Value |
| --- | --- |
| Network name | Hardhat Local |
| RPC URL | `http://127.0.0.1:8545` |
| Chain ID | `31337` |
| Currency symbol | `ETH` |

Import a test account from the local Hardhat node only if needed. Never use Hardhat test keys with a public network or real funds.

## Useful Commands

Run workspace commands from the corresponding directory.

| Workspace | Command | Purpose |
| --- | --- | --- |
| Contracts | `npm test` | Run the Hardhat contract tests |
| Contracts | `npm run compile` | Compile Solidity contracts |
| Contracts | `npm run deploy:local` | Deploy to the running local Hardhat node |
| Contracts | `npm run seed:local` | Register demo issuers on a fresh local chain |
| Backend | `npm run migrate` | Apply Sequelize migrations |
| Backend | `npm run dev` | Start the API with nodemon |
| Backend | `npm run seed` | Apply backend demo seeders; local development only |
| Frontend | `npm run build` | Type-check and create a production build |
| Frontend | `npm run lint` | Run ESLint (requires ESLint to be installed/configured) |

There is currently no backend test script. Validate backend changes against a local PostgreSQL instance and the local chain.

## Project Documentation

- [Product goals and audience](PRODUCT.md)
- [Visual and interaction design](DESIGN.md)
- [System overview and prototype decisions](docs/01_PROJECT_OVERVIEW.md)
- [Database schema](docs/02_database_schema.json)
- [Repository structure](docs/03_PROJECT_STRUCTURE.md)
- [End-to-end workflow](docs/04_WORKFLOW.md)
- [Deployment guide](docs/06_DEPLOYMENT.md)
- [Research paper draft](CiviLedger_%20Draft%20(1).docx)
