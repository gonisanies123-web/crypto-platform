# Reusable Components Review

**Decision:** Nothing is approved for copying or dependency adoption by this report. Items below are candidates for further review, not a blanket permission or technical recommendation. Always pin the source commit, inspect package-level license and notices, inspect the full dependency tree, run security tests and preserve required notices.

| Candidate / exact source path | License evidence observed | Dependencies evidenced by package manifest | Reuse assessment and security implications |
|---|---|---|---|
| `ExodusOSS/crypto` repository root, especially `randomBytes.*`, `hash.*`, `hmac.*`, `secp256k1.mjs`, `keccak.mjs` | Repository metadata says MIT; root `LICENSE` is MIT, Copyright Exodus Movement 2022. | Runtime: `@noble/ed25519`, `@noble/hashes`, `@noble/secp256k1`. Further development/test dependencies in `package.json` are not necessarily runtime dependencies. | Best candidate for a focused legal and technical follow-up. It provides primitives and runtime dispatch, not a complete wallet. Validate Web Crypto source and polyfills on each target, Node/browser export resolution, Buffer handling, and key lifetime. Keep secret-bearing operations on client. Preserve MIT copyright/license if adopting code. |
| `ExodusOSS/hydra/adapters/fetch-factory` | `package.json` declares MIT; package includes `LICENSE`. | No runtime dependency listed in the inspected manifest. | Generic HTTP header utility may be low-risk but is not wallet-specific. Review host/domain matching carefully before use; incorrect allow-list behavior can disclose credentials. Avoid porting Exodus-specific defaults/identifiers. |
| `ExodusOSS/hydra/adapters/keystore-mobile` | `package.json` declares MIT and includes `LICENSE`. | Runtime: `@exodus/atoms` workspace dependency, `buffer-json`, `minimalistic-assert`; README integrates `@exodus/react-native-keychain` and React Native platform selection. | Candidate only after validating current package compatibility, supported Expo/EAS native builds, platform accessibility settings, lock behavior and failure handling. Not demonstrated as usable in Expo Go. Review data serialization and confirm encrypted secrets are never mirrored to app databases/backups/logging. |
| `ExodusOSS/hydra/adapters/storage-encrypted` | Package includes a `LICENSE`; repository root has no declared license. The package-specific license text should be re-opened and confirmed against the exact selected commit before reuse. | Package manifest/source not fully assessed for all transitive dependencies in this study. | Not approved. Encryption design, KDF parameters, key ownership, format/version migration, error paths and tests must be audited before considering it. Never infer safety from the directory name. |
| `ExodusOSS/hydra/features/wallet` | `package.json` declares MIT. | `@exodus/atoms`, `@exodus/bip39`, `@exodus/crypto`, `@exodus/key-utils`, `@exodus/safe-string`, `make-concurrent`, `minimalistic-assert`; development references include keychain/storage packages. | Architectural and potential source candidate, but it expects injected `seedStorage`; encryption is explicitly the storage provider's responsibility. Must audit the integration contract and ensure no mnemonic reaches server/telemetry. Full runtime behavior not audited here. |
| `ExodusOSS/hydra/features/tx-signer` | `package.json` declares MIT. | Runtime lists `@exodus/asset-lib`, `@exodus/basic-utils`, `@exodus/key-identifier`, `@exodus/key-utils`, `@exodus/models`, `minimalistic-assert`; keychain and chain plugins appear in dev/peer test setup. | Not approved for immediate integration. Review signing paths, chain transaction serialization, hardware transport, review UI, key isolation, and dependency policy. The documentation outlines delegation, not a complete assurance case. |
| `ExodusOSS/assets/bitcoin/bitcoin-lib` | Package manifest declares MIT and package contains a LICENSE in the reviewed snapshot. | Runtime: `@exodus/key-utils`, `minimalistic-assert`; `@exodus/bip44-constants` appears as dev dependency. | Narrow Bitcoin utility candidate after reviewing individual source and tests. The `src/index.js` exports BIP-125 and transaction-sequence helpers; this is not a complete Bitcoin wallet adapter. Preserve notices and verify chain rules independently. |
| `ExodusOSS/assets/bitcoin/bitcoin-api` | Package manifest declares MIT and package contains a LICENSE in the reviewed snapshot. | A sizable chain/network dependency surface, including `@exodus/asset-lib`, `@exodus/bip32`, `@exodus/bitcoin-lib`, `@exodus/bitcoinjs`, `@exodus/crypto`, address encoding libraries, retry, socket/network libraries and others. | Higher review burden. It includes networking/RPC/fee/transaction monitoring. Audit endpoint trust, response validation, retry/idempotency and public address privacy. Avoid bringing broad dependencies into the first milestone. |
| `ExodusOSS/assets/solana/solana-plugin` | Package contains a LICENSE in the reviewed snapshot; its `package.json` should be read at the candidate commit before relying on its license/dependencies. | Not fully reviewed. | Research target only. The package structure is concrete, but no reuse recommendation without reading plugin source, manifest, tests and dependency licenses. |
| `ExodusOSS/assets` root and arbitrary packages | No repository-level license was surfaced. Individual package metadata and LICENSE files vary. | Root package manifest uses Yarn 4.3.1 workspaces, Lerna, Nx-related tooling and numerous packages. README notes Exodus private package access may require Exodus credentials. | Do not copy the repository wholesale or assume all assets are MIT. Conduct exact per-package and transitive dependency inventory. Private dependency access is not available/assumed for this project. |
| `ExodusOSS/hydra/libraries/atoms` | Manifest explicitly says `UNLICENSED`. | Workspace dependencies including `@exodus/proxy-freeze`, `@exodus/storage-interface`, delay, eventemitter3, lodash and others. | Do not reuse source absent separate written permission. The get/set/observe design can be independently reimplemented from functional requirements without copying code. |
| `ExodusOSS/hydra/adapters/platform-info` | Manifest explicitly says `UNLICENSED`. | React Native peer/dev dependency in the manifest. | Do not copy or depend on it absent permission. |

## Components that should not be reused without further permission

- Any package marked `UNLICENSED`, including the observed `libraries/atoms` and `adapters/platform-info` examples.
- Any file/package without a clearly applicable license at the relevant path and source revision.
- Any closed-source Exodus app code, trademarks, logos, product art, screenshots, proprietary UI assets or brand expression. This report does not grant rights to any such material.
- Any Hydra or Assets package for which only repository metadata is known but the package-level license has not been verified.
- Transitive dependencies whose licenses or redistribution conditions have not been inventoried.

## Integration gate for any candidate

Before adding a candidate as code or a dependency:

1. Record exact repository, commit SHA, package path, package version, license file and copyright notice.
2. Determine whether the package is self-contained, published, or depends on private/workspace packages.
3. Generate an SBOM and review every direct/transitive dependency license and known vulnerability.
4. Pin exact versions and commit a lockfile; review install scripts and native modules.
5. Read source, tests, error paths and platform conditionals. For cryptography, verify vectors against independent standards and implement target-runtime tests.
6. Run browser, Node, Android and iOS checks as appropriate; test missing/broken entropy provider behavior.
7. Ensure keys, mnemonics and signed payloads cannot flow to logs, analytics, crash reports, servers or admin surfaces.
8. Obtain legal and security review; preserve applicable notices.
9. Keep an alternative implementation plan in case upstream becomes unavailable or incompatible.

**No Exodus source has been copied into `crypto-platform`.**
