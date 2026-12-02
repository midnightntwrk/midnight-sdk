# Midnight SDK

> [!WARNING]
> **This repository is deprecated.** compact-js and platform-js now each have their own repository. That is where development, issues and releases happen from now on:
>
> - **compact-js** (`compact-js`, `compact-js-node`, `compact-js-command`): [midnightntwrk/compact-js](https://github.com/midnightntwrk/compact-js)
> - **platform-js**: [midnightntwrk/platform-js](https://github.com/midnightntwrk/platform-js)
>
> Please open new issues and pull requests in those repositories. The code here is kept for reference only and will not be updated.
>
> New releases use the `@midnightntwrk` npm scope (no hyphen), for example [`@midnightntwrk/compact-js`](https://www.npmjs.com/package/@midnightntwrk/compact-js). The last releases from this repository were `@midnight-ntwrk/compact-js` 3.0.2 and `@midnight-ntwrk/platform-js` 3.0.0.

Developer hub for [Midnight](https://midnight.network). This repo provides a map of all Midnight repositories and the components they produce, a [compatibility matrix](./COMPATIBILITY.md) for testnets and mainnet, and an [ecosystem overview](./ECOSYSTEM.md) of the full architecture. It used to hold the source code for the `compact-js` and `platform-js` libraries, which provide the execution environment for Compact smart contracts; that code now lives in [compact-js](https://github.com/midnightntwrk/compact-js) and [platform-js](https://github.com/midnightntwrk/platform-js).

**Networks:** Local (`undeployed`) for fastest iteration, Preview / Preprod for public testnets, Mainnet for production. See [COMPATIBILITY.md](./COMPATIBILITY.md) for which versions are deployed on each network and which client libraries are compatible.

## Repositories and Components

### Infrastructure (server-side)

| Repository | Produces | Artifacts |
|---|---|---|
| [midnightntwrk/midnight-node](https://github.com/midnightntwrk/midnight-node) | Node | [Docker](https://hub.docker.com/r/midnightntwrk/midnight-node) |
| [midnightntwrk/midnight-ledger](https://github.com/midnightntwrk/midnight-ledger) | Ledger, Proof Server*, On-chain Runtime | [Docker](https://hub.docker.com/r/midnightntwrk/proof-server), [npm](https://www.npmjs.com/package/@midnight-ntwrk/onchain-runtime-v3) |
| [midnightntwrk/midnight-indexer](https://github.com/midnightntwrk/midnight-indexer) | Indexer API, Chain Indexer, Wallet Indexer | [Docker](https://hub.docker.com/r/midnightntwrk/indexer-api) |
| [input-output-hk/partner-chains](https://github.com/input-output-hk/partner-chains) | Partner Chains | GitHub releases |
| [midnightntwrk/midnight-local-dev](https://github.com/midnightntwrk/midnight-local-dev) | Local dev stack | Docker Compose |
| [midnightntwrk/midnight-faucet](https://github.com/midnightntwrk/midnight-faucet) | Faucet (tNIGHT) | Docker |
| [midnightntwrk/midnight-explorer](https://github.com/midnightntwrk/midnight-explorer) | Block Explorer | Docker |
| [midnightntwrk/midnight-cnight-to-dust-dapp](https://github.com/midnightntwrk/midnight-cnight-to-dust-dapp) | cNgD App — cNIGHT-generates-Dust registration (Cardano) | — |

*Proof Server can be run as shared infrastructure or locally by DApp developers for proof generation.

### Client-side (libraries and tools)

| Repository | Produces | Artifacts |
|---|---|---|
| [LFDT-Minokawa/compact](https://github.com/LFDT-Minokawa/compact) | Compact toolchain manager (`compact`) — installs and updates compiler versions, compiles contracts (`compact compile`). Also: `compactc` (compiler), Compact language, Compact runtime | [Releases](https://github.com/midnightntwrk/compact/releases), [npm](https://www.npmjs.com/package/@midnight-ntwrk/compact-runtime) |
| [midnightntwrk/compact-js](https://github.com/midnightntwrk/compact-js) | compact-js, compact-js-node, compact-js-command | [npm](https://www.npmjs.com/package/@midnightntwrk/compact-js) |
| [midnightntwrk/platform-js](https://github.com/midnightntwrk/platform-js) | platform-js | [npm](https://www.npmjs.com/package/@midnightntwrk/platform-js) |
| [midnightntwrk/midnight-js](https://github.com/midnightntwrk/midnight-js) | 12 `@midnight-ntwrk/midnight-js-*` packages, [testkit-js](https://github.com/midnightntwrk/midnight-js) (E2E testing via midnight-js, dapp-connector-api, and wallet-sdk) | [npm](https://www.npmjs.com/package/@midnight-ntwrk/midnight-js-contracts) |
| [midnightntwrk/midnight-wallet](https://github.com/midnightntwrk/midnight-wallet) | Wallet SDK (`wallet-sdk-*` packages) | [npm](https://www.npmjs.com/package/@midnight-ntwrk/wallet-sdk-facade) |
| [midnightntwrk/midnight-dapp-connector-api](https://github.com/midnightntwrk/midnight-dapp-connector-api) | DApp Connector API | [npm](https://www.npmjs.com/package/@midnight-ntwrk/dapp-connector-api) |
| [midnightntwrk/midnight-wallet-dapp](https://github.com/midnightntwrk/midnight-wallet-dapp) | Wallet DApp (reference app) | [Docker](https://hub.docker.com/r/midnightntwrk/wallet-dapp) |
| [midnightntwrk/midnight-node](https://github.com/midnightntwrk/midnight-node) | Midnight Toolkit — CLI for deploying and interacting with contracts | [Docker](https://hub.docker.com/r/midnightntwrk/midnight-node-toolkit) |


## Developer Paths

### Smart Contract Developers

Write and test Compact smart contracts.

- [LFDT-Minokawa/compact](https://github.com/LFDT-Minokawa/compact) — install the `compact` toolchain manager to install compilers and compile contracts (`compact compile`)
- [Compact language reference](https://docs.midnight.network/compact) — documentation
- [Midnight Toolkit](https://github.com/midnightntwrk/midnight-node) — CLI for deploying and interacting with contracts
- [create-mn-app](https://github.com/midnightntwrk/create-mn-app) — scaffold a new project
- [example-counter](https://github.com/midnightntwrk/example-counter) / [example-bboard](https://github.com/midnightntwrk/example-bboard) — reference contracts (use as templates)
- [testkit-js](https://github.com/midnightntwrk/midnight-js) — E2E testing framework using midnight-js, dapp-connector-api, and wallet-sdk (in the midnight-js repo)
- [Examples](https://docs.midnight.network/category/examples) — walkthroughs

### DApp Developers

Build web and Node.js applications on Midnight.

- [Getting started](https://docs.midnight.network/getting-started) — first-time setup
- [midnight-js](https://github.com/midnightntwrk/midnight-js) — DApp framework; install [`@midnight-ntwrk/midnight-js`](https://www.npmjs.com/package/@midnight-ntwrk/midnight-js) for core modules, plus individual provider packages as needed
- [create-mn-app](https://github.com/midnightntwrk/create-mn-app) — scaffold a new project
- [midnight-wallet-dapp](https://github.com/midnightntwrk/midnight-wallet-dapp) — reference DApp showing the provider pattern and wallet integration
- [midnight-wallet](https://github.com/midnightntwrk/midnight-wallet) — wallet SDK, useful as an integration layer for Node.js DApps and with [testkit-js](https://github.com/midnightntwrk/midnight-js)
- [DApp Connector API](https://github.com/midnightntwrk/midnight-dapp-connector-api) — wallet-DApp interface
- [Tutorials](https://docs.midnight.network/category/tutorials) — end-to-end walkthroughs

DApps need a local infrastructure stack (proof-server + indexer + midnight-node) or connection to a public testnet. See [midnight-local-dev](https://github.com/midnightntwrk/midnight-local-dev).

### Tool Builders

Build new tooling, providers, or frameworks on Midnight.

- [platform-js](https://github.com/midnightntwrk/platform-js) — core abstractions and types that midnight-js and other frameworks build on
- [midnight-js](https://github.com/midnightntwrk/midnight-js) — reference implementation of a DApp framework; study its provider pattern to build alternatives
- [midnight-wallet-dapp](https://github.com/midnightntwrk/midnight-wallet-dapp) — reference for the provider pattern in practice
- [compact-js](https://github.com/midnightntwrk/compact-js) — if building tooling that works with compiled Compact contracts
- [DApp Connector API](https://github.com/midnightntwrk/midnight-dapp-connector-api) — spec for wallet-DApp communication

### Wallet Builders

Build wallets or integrate Midnight into existing wallets.

- [midnight-wallet](https://github.com/midnightntwrk/midnight-wallet) — wallet SDK; [`wallet-sdk-facade`](https://www.npmjs.com/package/@midnight-ntwrk/wallet-sdk-facade) is the key entry point (also used by Node.js DApps as an integration layer)
- [DApp Connector API](https://github.com/midnightntwrk/midnight-dapp-connector-api) — the interface between wallets and DApps
- [platform-js](https://github.com/midnightntwrk/platform-js) — shared types and abstractions
- [Wallet SDK release notes](https://docs.midnight.network/relnotes/wallet) — latest changes and migration guides

## Libraries (moved)

These libraries have moved to their own repositories. Each one is published under the new `@midnightntwrk` npm scope.

| Library | New home | npm | Description |
|---------|----------|-----|-------------|
| compact-js | [midnightntwrk/compact-js](https://github.com/midnightntwrk/compact-js) | [@midnightntwrk/compact-js](https://www.npmjs.com/package/@midnightntwrk/compact-js) | TypeScript execution environment for Compact smart contracts compiled with `compactc` |
| compact-js-node | [midnightntwrk/compact-js](https://github.com/midnightntwrk/compact-js) | [@midnightntwrk/compact-js-node](https://www.npmjs.com/package/@midnightntwrk/compact-js-node) | Node.js platform layer — ZK file configuration, clustering, workflows, RPC |
| compact-js-command | [midnightntwrk/compact-js](https://github.com/midnightntwrk/compact-js) | [@midnightntwrk/compact-js-command](https://www.npmjs.com/package/@midnightntwrk/compact-js-command) | CLI tooling for compiled Compact contracts (deploy, circuit management) |
| platform-js | [midnightntwrk/platform-js](https://github.com/midnightntwrk/platform-js) | [@midnightntwrk/platform-js](https://www.npmjs.com/package/@midnightntwrk/platform-js) | Core abstractions, utilities, and types for building Midnight services and libraries |

The `compact-js/` and `platform-js/` folders in this repository hold the old code, kept for reference only. They will not be updated. To build, test or change these libraries, clone the new repositories.

## Contributing

compact-js and platform-js no longer take contributions here. Open issues and pull requests in [midnightntwrk/compact-js](https://github.com/midnightntwrk/compact-js) or [midnightntwrk/platform-js](https://github.com/midnightntwrk/platform-js), and follow the contribution guide in each repository.

## License

[Apache-2.0](./LICENSE)
