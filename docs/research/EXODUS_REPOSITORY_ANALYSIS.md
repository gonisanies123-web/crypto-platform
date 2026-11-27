# Exodus Open-Source Repository Analysis

**Status:** Research only. No Exodus source code has been copied into this project, and this report does not authorize reuse of any component.

**Repositories reviewed**

- [ExodusOSS/hydra](https://github.com/ExodusOSS/hydra) — public mirror of the Exodus ecosystem monorepo; default branch `master`; TypeScript; repository-level license is not declared in the metadata reviewed. Snapshot examined: commit [`e550f650f968c3abf2d9a00c03ac22b2d1898ec3`](https://github.com/ExodusOSS/hydra/tree/e550f650f968c3abf2d9a00c03ac22b2d1898ec3).
- [ExodusOSS/crypto](https://github.com/ExodusOSS/crypto) — cross-runtime crypto primitives; JavaScript; MIT according to repository metadata and `LICENSE`. Snapshot examined: commit [`256ab25e70585ae035a3e98683607d429521dddc`](https://github.com/ExodusOSS/crypto/tree/256ab25e70585ae035a3e98683607d429521dddc).
- [ExodusOSS/assets](https://github.com/ExodusOSS/assets) — asset/network libraries used by Exodus apps and partners; JavaScript; no repository-level license surfaced in repository metadata. Snapshot examined: commit [`de40e45db8438cee1c166f9367a930bc5ad5b295`](https://github.com/ExodusOSS/assets/tree/de40e45db8438cee1c166f9367a930bc5ad5b295).

This is an evidence-based review of repository metadata, root listings, manifests, documentation and representative packages. It is not a full line-by-line audit of these large repositories. In particular, licenses must be checked at the exact package/path and revision before any reuse.

## 1. Repository architecture

### Hydra

The observed top-level layout separates `adapters/`, `apps/`, `features/`, `libraries/`, `modules/`, `sdks/`, and `docs/`. Examples include:

- `features/wallet/`: BIP-39 wallet lifecycle feature; manifest depends on `@exodus/bip39`, `@exodus/crypto`, key utilities and the atoms abstraction.
- `features/tx-signer/`: transaction signer feature, with API and module layers; documentation describes software signing through a seed-based signer/keychain and hardware signing through Ledger/Trezor flows.
- `adapters/keystore-mobile/`: mobile secure key-value storage adapter. Its README delegates to a React Native Keychain integration and exposes get/set/delete/lock/unlock operations.
- `adapters/storage-encrypted/`: encrypted storage adapter with TypeScript source and tests; its manifest and package license need inspection before any reuse.
- `libraries/atoms/`: state/data abstraction described in its package manifest as a `get`, `set`, `observe` interface.
- `sdks/headless`, `sdks/headless-react`, `sdks/argo`, and `apps/sdk-playground` / `apps/sdk-minimal-demo`: SDK distribution and demonstration structure.

`nx.json` defines task defaults, dependency-aware build/test/typecheck orchestration and cache inputs/outputs. The root TypeScript configuration enables `strict` and `noUncheckedIndexedAccess`. Individual package manifests show a mixture of pnpm and Yarn commands/configuration in the mirror; do not assume one uniform package-manager story from selected files alone.

### Crypto

`package.json` exports runtime-specific entry points for random bytes, UUIDs, hashing and HMAC across browser, React Native, Node and default targets, as well as modules for sodium, Keccak, Blake2b, secp256k1 and Curve25519. The regular JavaScript code is mostly small adapter/dispatch modules; browser and native randomness ultimately depend on `globalThis.crypto.getRandomValues`. The React Native README explicitly calls out the `react-native-get-random-values` polyfill and `Buffer` compatibility requirement. Tests distinguish browser/native/Node paths and include curve and signing suites.

The manifest lists `@noble/ed25519`, `@noble/hashes`, and `@noble/secp256k1` as runtime dependencies. The repository includes several other cryptographic packages in development/test dependencies; presence in the manifest is not a recommendation to adopt all of them.

### Assets

The repository is arranged by network/family, including `bitcoin/`, `ethereum/`, `solana/`, and others, plus `shield/`, `web3/` and `docs/`. The `docs/asset-packages.md` describes a common asset package pattern:

- `<asset>-meta`: asset constants and metadata.
- `<asset>-lib`: asset-specific utilities such as encoding/address helpers.
- `<asset>-api`: monitoring, fee/network and RPC-facing code.
- `<asset>-plugin`: documented as the package with the public interface guarantee, creating an asset from an injected client interface.

Bitcoin has `bitcoin-api`, `bitcoin-lib`, `bitcoin-meta`, `bitcoin-plugin` and related packages. Solana has `solana-api`, `solana-lib`, `solana-meta`, and `solana-plugin`. Ethereum includes network metadata/plugins and an `ethereumjs` package. These package boundaries are useful architectural examples, not evidence that the whole codebase is licensed uniformly.

## 2. Wallet modules and key lifecycle

The Hydra `features/wallet/README.md` documents create/import, lock/unlock, existence and passphrase-change calls. It explicitly states that a `seedStorage` implementation is injected and is responsible for encryption. This is a valuable separation of wallet lifecycle from storage/encryption implementation. It also means the wallet feature itself should not be treated as proof that any particular storage configuration is safe: the integrator must assess the injected storage implementation and platform behavior.

`features/tx-signer/README.md` shows a signer delegating to a software or hardware wallet. The README and package manifest establish architectural roles, not a complete security analysis of signing behavior. A candidate integration would require reviewing source, tests, transitive dependencies, serialization boundaries and the transaction review flow before adoption.

The mobile keystore adapter documents an authentication prompt and platform accessibility/security-level options. Its README's example uses `@exodus/react-native-keychain`, and its manifest declares `@exodus/atoms`, `buffer-json` and `minimalistic-assert`. It is not a drop-in Expo Go solution based solely on documentation; native module support, current maintenance and platform build requirements must be independently tested.

## 3. Cryptography

`@exodus/crypto` centralizes runtime-specific CSPRNG, hash and HMAC adapters and selected primitive bindings. The browser implementation of `randomBytes` checks the requested size, allocates a `Buffer`, and invokes `crypto.getRandomValues`. The native entry routes to the browser implementation and documents the required Web Crypto polyfill. The implementation and tests show that polyfills are part of the platform contract, not optional deployment polish.

The project must not infer from a public crypto-primitives package that it supplies a complete wallet cryptographic lifecycle. BIP mnemonic handling, derivation paths, chain-specific key handling, key encryption, storage, signing and secure UI are separate concerns. Any use requires lockfile pinning, dependency review, test vectors, runtime-specific testing and security review. No Exodus code was copied in this research milestone.

## 4. Blockchain adapters, assets and transactions

The Assets package structure separates metadata, local utilities, networking/monitoring and a plugin boundary. For Bitcoin, `bitcoin-lib` exports key-identifier helpers, BIP-125 constants, transaction sequence helpers and bump-type selection. `bitcoin-api` describes transaction/fee monitors and node RPC/networking responsibilities. Its manifest illustrates a substantial chain-specific dependency surface (BIP, address encodings, transaction utilities, retries and socket/network clients).

The asset package documentation explicitly warns that internal `<asset>-lib` interfaces are not necessarily the same across assets. This supports designing our own stable `ChainAdapter` interface around per-chain modules rather than assuming one generic implementation can erase consensus and transaction-model differences.

Hydra contains feature directory names for balances, fees, transaction signing, simulation, transaction logs and wallet accounts; these directory names are discovery clues only and do not replace review of source and behavior. Repository evidence supports an extensible modular approach but not copying implementation wholesale.

## 5. SDK architecture and shared libraries

Hydra's headless SDK and feature organization suggest composition of wallet capabilities through injectable dependencies and distinct API/module/plugin surfaces. The `atoms` abstraction encapsulates values with get/set/observe behavior. This is a state-composition pattern, not a mandatory dependency. Our architecture should preserve explicit interfaces and inject platform storage/RPC/provider implementations without taking on a large framework prematurely.

## 6. Testing and build practices observed

- Hydra root `nx.json` configures dependency-aware builds, tests, integration tests, lint, typecheck and caching; root TS options include strict mode and unchecked-index protection.
- Individual Hydra feature manifests expose `test`, `typecheck`, `lint`, and sometimes `build` scripts.
- Crypto's scripts cover test, lint, coverage and multiple JS engines, including Hermes, JSC and d8; test filenames distinguish runtimes and cryptographic primitive suites.
- Assets' root manifest specifies Yarn 4.3.1, workspace packages, Lerna-based scripts, TypeScript, ESLint, Prettier, unit and integration test commands. Its README says access to Exodus private packages requires Exodus credentials, so a clean public checkout may not be fully installable with a no-credential policy.
- The reviewed files establish test/build architecture but no test suite was executed as part of this research.

## 7. Dependency and deployment implications

These are source repositories, not ready-made drop-in services. Their manifests include internal workspace packages and, in Assets, documentation about access to private Exodus packages. Hydra package manifests include both MIT and `UNLICENSED` packages. Platform adapters may depend on native libraries or runtime polyfills. Consequently, dependency installation, production bundling, app signing, deployment and operational provider configuration must be separately evaluated. No paid service or external credential was used for this source review.

## 8. Findings and limitations

1. Hydra has useful architecture patterns and selected package-level MIT components, but its repository metadata has no top-level license and some packages explicitly say `UNLICENSED`.
2. Crypto has a clear MIT license at the repository root and is a relatively focused study/reuse candidate, subject to auditing its exact commit and dependencies.
3. Assets has useful chain package boundaries, but no repository-level license surfaced. Individual package manifests and LICENSE files may grant MIT for selected packages; this must not be generalized to all package contents.
4. Open-source does not mean safe to copy into a wallet. Security-sensitive portions need source-level review, independent tests and legal review.
5. The research used pinned commit URLs to make the findings reproducible; repository branches can advance.
6. No source was cloned into this project, no files outside this report were changed, and no wallet/financial operation was implemented.

## Sources

- [Hydra repository and snapshot](https://github.com/ExodusOSS/hydra/tree/e550f650f968c3abf2d9a00c03ac22b2d1898ec3)
- [Hydra Nx task configuration](https://github.com/ExodusOSS/hydra/blob/e550f650f968c3abf2d9a00c03ac22b2d1898ec3/nx.json)
- [Hydra strict TypeScript configuration](https://github.com/ExodusOSS/hydra/blob/e550f650f968c3abf2d9a00c03ac22b2d1898ec3/tsconfig.json)
- [Hydra wallet feature README](https://github.com/ExodusOSS/hydra/blob/e550f650f968c3abf2d9a00c03ac22b2d1898ec3/features/wallet/README.md)
- [Hydra transaction signer README](https://github.com/ExodusOSS/hydra/blob/e550f650f968c3abf2d9a00c03ac22b2d1898ec3/features/tx-signer/README.md)
- [Hydra mobile keystore README](https://github.com/ExodusOSS/hydra/blob/e550f650f968c3abf2d9a00c03ac22b2d1898ec3/adapters/keystore-mobile/README.md)
- [Crypto repository snapshot](https://github.com/ExodusOSS/crypto/tree/256ab25e70585ae035a3e98683607d429521dddc)
- [Crypto README](https://github.com/ExodusOSS/crypto/blob/256ab25e70585ae035a3e98683607d429521dddc/README.md)
- [Crypto package manifest](https://github.com/ExodusOSS/crypto/blob/256ab25e70585ae035a3e98683607d429521dddc/package.json)
- [Crypto LICENSE](https://github.com/ExodusOSS/crypto/blob/256ab25e70585ae035a3e98683607d429521dddc/LICENSE)
- [Assets repository snapshot](https://github.com/ExodusOSS/assets/tree/de40e45db8438cee1c166f9367a930bc5ad5b295)
- [Assets README](https://github.com/ExodusOSS/assets/blob/de40e45db8438cee1c166f9367a930bc5ad5b295/README.md)
- [Assets package model](https://github.com/ExodusOSS/assets/blob/de40e45db8438cee1c166f9367a930bc5ad5b295/docs/asset-packages.md)
- [Bitcoin API package manifest](https://github.com/ExodusOSS/assets/blob/de40e45db8438cee1c166f9367a930bc5ad5b295/bitcoin/bitcoin-api/package.json)
- [Bitcoin library package manifest](https://github.com/ExodusOSS/assets/blob/de40e45db8438cee1c166f9367a930bc5ad5b295/bitcoin/bitcoin-lib/package.json)
- [Bitcoin library entry point](https://github.com/ExodusOSS/assets/blob/de40e45db8438cee1c166f9367a930bc5ad5b295/bitcoin/bitcoin-lib/src/index.js)
