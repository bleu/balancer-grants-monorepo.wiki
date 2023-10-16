# **Bleu's Balancer Tools Monorepo**

Welcome to the **Balancer Tools** repository. At Bleu, we're committed to enhancing the Balancer user experience, presenting a comprehensive suite of functionalities, analytics, and utilities.

## **Repository Structure**

### **apps/**

Explore our deployable applications in the [`apps/`](./apps) directory:

- **Balancer Tools** ([`apps/balancer-tools/`](./apps/balancer-tools)): Crafted with Next.js, each subdirectory stands as a distinct module in our extensive application.

  - **Pool Metadata** ([`apps/balancer-tools/src/app/metadata/`](./apps/balancer-tools/src/app/metadata)): Empowers pool owners to enhance their pools with metadata, enriching discoverability and clarity.

  - **Internal Manager** ([`apps/balancer-tools/src/app/internalmanager/`](./apps/balancer-tools/src/app/internalmanager)): Streamlines management of your internal balances.

    - [Video of Internal Manager App Tour](https://www.loom.com/share/0b04ce0ae00a4e58a71e43e5f8f470f1?sid=98d5ee66-62d9-4972-9902-85ef68d2f94a)

  - **Pools Simulator** ([`apps/balancer-tools/src/app/poolsimulator/`](./apps/balancer-tools/src/app/poolsimulator)): Dive deep into stable, Gyro and FX pool behaviors.

    - [Stable Pools Demo Video](https://www.loom.com/share/b833f62e24b145c0b9c8796e3f1d83a0)
    - [Gyro Pools and Cross AMM Analysis Demo Video](https://www.loom.com/share/84dabff2a6ab4032bcf8037bd6935391)
    - [FX Pools Demo Video](https://www.loom.com/share/d9415d219439432481f962966d409b4a?sid=17797527-49b7-4d4f-9a3f-c4a6e0bd26bf)

  - **DAO Admin** ([`apps/balancer-tools/src/app/daoadmin/`](./apps/balancer-tools/src/app/daoadmin)): Tool currently dropped from active development.

  - **Historical APR** ([`apps/balancer-tools/src/app/apr/`](./apps/balancer-tools/src/app/apr)): A visual guide to Balancer pools' historical APR.

- **Gyro ECLP API** ([`apps/gyro-eclp-api/`](./apps/gyro-eclp-api)): [Gyro E-CLP](https://docs.gyro.finance/gyroscope-protocol/concentrated-liquidity-pools/e-clps) has parameters that are calculated off-chain and save it on contract initialization. This minimal API calculates those values based on more intuitive parameters. If you would like more information check this [technical documentation](https://2063019688-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MU527HCtxlYaQoNazhF%2Fuploads%2Fh7LxmzxixMlcZfja8q2K%2FE-CLP%20high-precision%20calculations.pdf?alt=media&token=f4fd00a2-3cb7-4318-a8f3-ed06ecdf52dd).

- **Pool Metadata** ([`apps/pool-metadata/`](./apps/pool-metadata)): Bridges pools to their corresponding IPFS CIDs.

    - **Contracts** ([`apps/pool-metadata/contracts`](./apps/pool-metadata/contracts)): Foundry project presenting the PoolMetadataRegistry contract.

    - **Subgraph** ([`apps/pool-metadata/contracts`](./apps/pool-metadata/contracts)): A Subgraph project updating via events from the PoolMetadataRegistry contract and supports the NextJS frontend with data.

### **packages/**

The [`packages/`](./packages) directory shelters the core components:

- **GQL** ([`packages/gql/`](./packages/gql)): bridges the UI and Balancer's Subgraphs GraphQL servers.

- **Math** ([`packages/math-poolsimulator/`](./packages/math-poolsimulator) & [`packages/math-stableswapsimulator/`](./packages/math-stableswapsimulator)): Mathematical backbone for pool mechanisms.

- **utils** ([`packages/utils/`](./packages/utils)): shared code consistency and simplified maintenance.

- **eslint Configuration** ([`packages/eslint-config/`](./packages/eslint-config)): repo-wide JS/TS linting configs.

- **TS Config** ([`packages/tsconfig/`](./packages/tsconfig)): tsconfig.json templates for different types of packages.

### **lib/**

the lib in the root of this repo is a symlink stemming from a requirement from [Foundry](https://github.com/foundry-rs/foundry), which we use in the pool metadata contracts and uses git submodules to manage dependencies. Most of the times you won't need to care about it, and you don't need to recurse submodules unless you need to build the pool metadata contracts.