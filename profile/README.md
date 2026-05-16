<div align="center">

  <a href="https://zeroauth.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zeroauth-dev/ZeroAuth/main/public/zeroauth-mark-dark.svg">
      <img src="https://raw.githubusercontent.com/zeroauth-dev/ZeroAuth/main/public/zeroauth-mark.svg" width="120" alt="ZeroAuth" />
    </picture>
  </a>

  <h1>ZeroAuth</h1>

  <p><strong>Authentication where a breach exposes <em>nothing</em>.</strong></p>

  <p>
    Zero-knowledge identity verification for regulated industries — BFSI, healthcare, government.
    Built on <strong>Pramaan™</strong>, the patented cryptographic system behind it
    (Indian Patent <a href="https://search.ipindia.gov.in/IPOJournal/Journal/Patent">202311041001</a>).
  </p>

  <p>
    <a href="https://zeroauth.dev"><strong>zeroauth.dev</strong></a> ·
    <a href="https://zeroauth.dev/docs/">Documentation</a> ·
    <a href="https://zeroauth.dev/docs/getting-started/quickstart">Quickstart</a> ·
    <a href="https://zeroauth.dev/docs/reference/api-reference">API reference</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" />
    <img src="https://img.shields.io/badge/node-%3E%3D20-brightgreen" alt="Node 20+" />
    <img src="https://img.shields.io/badge/typescript-strict-blue" alt="TypeScript strict" />
    <img src="https://img.shields.io/badge/zk-Groth16%2FBN128-purple" alt="Groth16 over BN128" />
    <img src="https://img.shields.io/badge/L2-Base%20Sepolia-0052ff" alt="Base Sepolia" />
    <img src="https://img.shields.io/badge/status-pilot--phase-orange" alt="Pilot phase" />
  </p>

</div>

---

## What we're building

A hosted identity API that lets your users prove who they are without you — or
us — ever holding the credential. The biometric never leaves the device; what
the server sees is a Groth16 zero-knowledge proof, a Poseidon commitment, and
a DID anchored on an L2.

If the database is exfiltrated tomorrow, the attacker gets cryptographic
commitments and expired proofs. Nothing reversible. Nothing replayable.

Three authentication surfaces share the same API key and verifier:

| Surface | Use case |
|---|---|
| **ZK biometric** | Bank KYC, attendance, transaction confirmation — any flow that previously stored a biometric template. |
| **SAML 2.0** | Enterprise SSO with Okta / Azure AD / Ping. ZeroAuth acts as the SP. |
| **OAuth 2.0 / OIDC** | Authorization-code + PKCE with discovery + JWKS. |

---

## Pramaan™ × ZeroAuth

We separate the **invention** from the **product**:

- **Pramaan™** is the patented cryptographic protocol — the irreversibility
  guarantee, the proof construction, the DID derivation, the audit chain.
  It is the IP. Indian Patent **202311041001**, owned by Yushu Excellence
  Technologies Pvt. Ltd.
- **ZeroAuth** is the open-source reference implementation of Pramaan —
  the developer-facing API, SDKs, dashboard, and docs that ship at
  [zeroauth.dev](https://zeroauth.dev).

You can build on ZeroAuth without a patent license; you cannot
independently implement Pramaan and call it Pramaan.

---

## Repositories

| Repo | What it is |
|---|---|
| **[ZeroAuth](https://github.com/zeroauth-dev/ZeroAuth)** | The live reference implementation — central API, developer console, React dashboard, Docusaurus docs, Solidity contracts, Circom circuit, the in-tree `@zeroauth/verifier` workspace, and the Docker stack that runs at `zeroauth.dev`. |
| **[ZeroAuth-Governance](https://github.com/zeroauth-dev/ZeroAuth-Governance)** | The audit surface — shared security policy, naming conventions, threat models, compliance mappings (DPDP, IRDAI, RBI, MeitY), and the evidence-pack manifest sources buyers receive at SOW. |
| **[.github](https://github.com/zeroauth-dev/.github)** | This profile + org-level community health files. |

Coming as standalone repos when their first external consumer ships:
`ZeroAuth-Mobile-SDK`, `ZeroAuth-IoT`, `ZeroAuth-Verifier` (the workspace
graduates out of the monorepo once a second service consumes it).

---

## The crypto stack

| Primitive | What it does | Source of truth |
|---|---|---|
| **Groth16 over BN128** | Succinct proof of biometric possession | [`ZeroAuth/circuits/identity_proof.circom`](https://github.com/zeroauth-dev/ZeroAuth/tree/main/circuits) |
| **Poseidon** | ZK-friendly commitment to the biometric hash | Circom + on-chain |
| **SHA-256** | Hash chain over append-only audit events | [`ZeroAuth/verifier/src/audit-log.ts`](https://github.com/zeroauth-dev/ZeroAuth/blob/main/verifier/src/audit-log.ts) |
| **Ed25519 / secp256k1** | Device signing + on-chain identity | Standard libs |
| **TLS 1.3** | Transport | Caddy + Let's Encrypt |

All primitives are peer-reviewed. We do not invent crypto; we compose it.

---

## Standards & governance

Engineering discipline is a first-class artifact, not a side effect.

- **Threat model** (canonical) lives in the [governance repo](https://github.com/zeroauth-dev/ZeroAuth-Governance/blob/main/docs/threat-model/canonical.md) and is cross-referenced from every mitigating commit (`A-NN` markers).
- **ADRs** under [`ZeroAuth/adr/`](https://github.com/zeroauth-dev/ZeroAuth/tree/main/adr) — every direct dependency, every architectural pivot, gets a numbered record.
- **CLAUDE.md** at the root of each repo is the constitution for AI-assisted development: language rules, non-goals, source-of-truth pointers.
- **Compliance mappings** for DPDP, IRDAI, RBI, MeitY are in [`ZeroAuth-Governance/docs/compliance/`](https://github.com/zeroauth-dev/ZeroAuth-Governance/tree/main/docs/compliance) — marked *provisional* until external counsel review (target Q3 2026).

Each release ships an **evidence pack** — a buyer-facing bundle of the threat
model, audit-log integrity report, dep trail, ADRs, and SHA-256 checksums of
every governance source. The manifest is tracked in
[`evidence-pack-sources/`](https://github.com/zeroauth-dev/ZeroAuth-Governance/tree/main/evidence-pack-sources).

---

## Try it

```bash
git clone https://github.com/zeroauth-dev/ZeroAuth.git
cd ZeroAuth
cp .env.example .env
./scripts/deploy.sh dev
# → http://localhost:3000
```

Or hit the live deployment directly:

```bash
curl https://zeroauth.dev/api/health
```

API reference, SAML/OIDC integration guides, and the SDK quickstart are at
[zeroauth.dev/docs](https://zeroauth.dev/docs).

---

## Status

We are in **pilot phase**. The reference implementation runs in production at
`zeroauth.dev` and is used by us; the first commercial pilot is in
negotiation. We are deliberately not chasing scale until the pilot validates
the deployment model with a regulated tenant.

Roadmap-of-record:
- Verifier graduates out of the workspace into its own service repo (gated on second consumer)
- Mobile SDK (iOS / Android) cuts its first private beta
- IoT firmware lands for Orange Pi reference hardware
- External counsel review of DPDP / IRDAI mappings (target Q3 2026)
- External cryptographer review of Pramaan (scheduled)

If you are a regulated entity considering ZeroAuth for a pilot, reach out at
[pilot@zeroauth.dev](mailto:pilot@zeroauth.dev).

---

## Security disclosure

Vulnerabilities go to **security@zeroauth.dev** with the subject line `[vuln]`.
We respond within 72 hours. Coordinated disclosure timeline lives in
[`ZeroAuth-Governance/docs/shared/incident-response.md`](https://github.com/zeroauth-dev/ZeroAuth-Governance/blob/main/docs/shared/incident-response.md).

Do not file security-sensitive issues on the public tracker.

---

<div align="center">

  <sub>
    <strong>Yushu Excellence Technologies Pvt. Ltd.</strong> · India ·
    <a href="https://zeroauth.dev">zeroauth.dev</a> ·
    Pramaan™ is a trademark of Yushu Excellence Technologies Pvt. Ltd.
  </sub>

</div>
