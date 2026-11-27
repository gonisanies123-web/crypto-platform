# Architecture Comparison: Exodus References and crypto-platform

## Scope and baseline

The reference evidence comes from pinned snapshots of [Hydra](https://github.com/ExodusOSS/hydra/tree/e550f650f968c3abf2d9a00c03ac22b2d1898ec3), [Crypto](https://github.com/ExodusOSS/crypto/tree/256ab25e70585ae035a3e98683607d429521dddc), and [Assets](https://github.com/ExodusOSS/assets/tree/de40e45db8438cee1c166f9367a930bc5ad5b295). The `crypto-platform` repository was newly created and empty at the time previously inspected; therefore, there is no existing implemented application architecture to compare. This comparison maps the product requirements supplied in the project conversation to observed upstream patterns. It does not modify or endorse changing the project's architecture.

## Comparison matrix

| Concern | Observed Exodus OSS pattern | crypto-platform target from requirements | Gap / recommendation |
|---|---|---|---|
| Repository decomposition | Hydra separates adapters, apps, features, libraries, modules and SDKs. Assets is organized by chain and package role. | Explicit apps, services, packages, database, infra and docs monorepo structure. | Preserve explicit boundaries; avoid mirroring Exodus tree or copying proprietary conventions. Establish workspace dependency rules and architecture decision records. |
| Wallet capability composition | Hydra features have distinct package boundaries; wallet README documents injected `seedStorage`; headless SDK and API/module splits support composition. | Shared Wallet Core, independent clients and adapters. | Define `WalletCore` public APIs and injected interfaces first. Make secret-bearing capabilities unavailable from server packages by dependency graph and CI policy. |
| Key storage | Wallet lifecycle depends on injected seed storage; separate encrypted storage and mobile keystore adapters exist. | Client-only keys; platform-specific secure storage; backend must never hold seed material. | Current project must explicitly define browser threat limits and device storage contracts before implementing mnemonic lifecycle. No backend seed or encrypted-seed table. Validate platform implementation independently. |
| Cryptographic primitives | Crypto exports runtime-specific implementations; CSPRNG uses Web Crypto and expects RN polyfill; noble dependencies are visible. | Audited, minimal, strict TypeScript wallet core; no custom crypto. | Start with standards and candidate evaluation, not adopting wholesale. Validate current versions, runtime entropy fail-closed behavior, vectors and lockfile. Do not mix legacy dependencies simply because they exist upstream. |
| Chain support | Assets partitions per network into metadata, library, API and plugin; internal library APIs may differ by chain. | Bitcoin, EVM and Solana adapters with chain-specific transaction semantics. | Strong architectural fit. Define an application-owned `ChainAdapter` contract with optional capabilities and exact amount types. Do not force identical transaction semantics across UTXO/account-based chains. |
| Stable interfaces | Assets docs designate plugin as public interface guarantee; internal library interface is not necessarily uniform. | Shared typed interfaces between wallet, clients and services. | Document semantic guarantees, network identifiers, units, errors, finality and idempotency; avoid exposing chain internals as shared generic JSON. |
| Transaction signing | Hydra tx-signer docs delegate to software and hardware signers; wallet/keychain concerns are separated. | Local-only signing after explicit review of immutable transaction details. | Add a mandatory review-decoding and user-confirmation layer before any signer interface. Treat signer output and broadcast as separate; never let backend build unsigned payload and silently change its meaning. |
| Admin/control plane | The three reviewed repo examples do not establish the requested ROOT ADMIN architecture. | Separate admin app/API, RBAC, MFA, audit and zero key visibility. | Keep admin outside wallet trust boundary; grant access only to public operational data/config. Add authorization tests and append-only audit controls in later phases. |
| Market data | Hydra has rates/market-history related feature names; Assets includes metadata and market-sensitive modules, but this study did not fully inspect them. | Independent provider-aware market data with source/timestamp/staleness. | Define source provenance and stale-data semantics before UI. No fixture values may be presented as real; dev fixtures must be conspicuous and isolated. |
| Services and providers | Upstream repositories contain networking/adapters and chain APIs, and rely on provider/integration specifics. | Modular API gateway, indexer, market data and provider orchestrators; no credentials assumed. | Create provider interfaces with disabled/pending states. Keep external credentials out of initial foundation and don’t require subscription services for local CI. |
| Tests and build | Hydra Nx task defaults and strict TypeScript; Crypto runtime-specific/engine-specific tests; Assets unit and integration scripts. | GitHub Actions for no-credential, no-financial-operation quality checks. | Adopt principles (strict TS, per-runtime tests, dependency-aware tasks) but initially keep tooling lean and publicly installable. Do not copy proprietary test harnesses or require paid CI. |
| Licenses | Crypto root is MIT; Hydra and Assets have mixed package licensing and no root license surfaced. | Original independent project. | Maintain an SBOM and package-by-package license review. No bulk copying or default assumption of MIT. |

## Recommended target boundaries (not implementation)

```text
apps/                  presentation and platform integration only
services/              public, key-blind APIs and provider orchestration
packages/wallet-core/  client-only secret and signing boundary
packages/chain-adapters/ chain-specific address/transaction semantics
packages/shared-types/ stable contracts without secret payload types
packages/validation/   shared request/input schemas
packages/design-system/ original UI primitives and design tokens
packages/telemetry/    redacted event contracts; never accept key material
database/              public account references, provider metadata, operations audit
infra/                 local/test support and self-hostable observability
```

This is an independent proposal grounded in the supplied requirements; it is not copied from Hydra. The primary security rule is an explicit package boundary: server-side projects must not import `wallet-core`, and wallet-core must not expose key material in serializable API contracts.

## Recommended sequence

1. Complete baseline documentation and pin non-negotiable trust boundaries.
2. Select a package manager and minimal CI/toolchain; confirm all initial installs work without private credentials.
3. Specify shared API and chain types, including exact-unit strings and typed error/finality semantics.
4. Define Wallet Core contracts and test vectors before implementations. Review candidate libraries/license and platform support.
5. Implement one local-only wallet-core slice with deterministic known test vectors; test no secret egress.
6. Implement one chain adapter at a time in test environments; include parsing/decoding and failure handling before send flows.
7. Add web/mobile UX after interfaces and error semantics are stable.
8. Build operations/admin controls only with explicit permissions and no wallet-key reachability.
9. Consider external providers only after contracts, eligibility, local test strategy and approvals are known.

## Changes not recommended based on this study

- Do not copy Hydra or Assets wholesale.
- Do not import an `UNLICENSED` package.
- Do not treat runtime-specific cryptographic package exports as proof of end-to-end wallet security.
- Do not choose providers or embed provider credentials before contracts and security review.
- Do not implement transaction, swap, fiat or staking operations in this research phase.
- Do not revise `crypto-platform` architecture until this research is reviewed, as requested.
