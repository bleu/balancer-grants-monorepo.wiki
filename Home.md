# **Bleu's Balancer Tools Monorepo**

Welcome to the **Balancer Tools** repository. At Bleu, we're committed to enhancing the Balancer user experience, presenting a comprehensive suite of functionalities, analytics, and utilities.

## **Repository Structure**

### **Apps**

Explore our deployable applications in the [`apps/`](./apps) directory:

- **Balancer Tools** ([`apps/balancer-tools/`](./apps/balancer-tools)): Crafted with Next.js, each subdirectory stands as a distinct module in our extensive application.

  - **Pool Metadata** ([`apps/balancer-tools/src/app/metadata/`](./apps/balancer-tools/src/app/metadata)): Empowers pool owners to enhance their pools with metadata, enriching discoverability and clarity.

  - **Internal Manager** ([`apps/balancer-tools/src/app/internalmanager/`](./apps/balancer-tools/src/app/internalmanager)): Streamlines management of your internal balances.

  - **Stable Swap Simulator** ([`apps/balancer-tools/src/app/stableswapsimulator/`](./apps/balancer-tools/src/app/stableswapsimulator)): Dive deep into stable pool behaviors.

  - **Pools Simulator** ([`apps/balancer-tools/src/app/poolsimulator/`](./apps/balancer-tools/src/app/poolsimulator)): An extension of the Stable Swap Simulator to analyze stable pools intricately.

  - **DAO Admin** ([`apps/balancer-tools/src/app/daoadmin/`](./apps/balancer-tools/src/app/daoadmin)): Tool currently dropped from active development.

  - **Historical APR** ([`apps/balancer-tools/src/app/apr/`](./apps/balancer-tools/src/app/apr)): A visual guide to Balancer pools' historical APR.

- **Gyro ECLP API** ([`apps/gyro-eclp-api/`](./apps/gyro-eclp-api)): [Description needed]

- **Pool Metadata** ([`apps/pool-metadata/`](./apps/pool-metadata)): Bridges pools to their corresponding IPFS CIDs.

    - **Contracts** ([`apps/pool-metadata/contracts`](./apps/pool-metadata/contracts)): Foundry project presenting the PoolMetadataRegistry contract.

    - **Subgraph** ([`apps/pool-metadata/contracts`](./apps/pool-metadata/contracts)): A Subgraph project updating via events from the PoolMetadataRegistry contract and supports the NextJS frontend with data.

### **Packages**

The [`packages/`](./packages) directory shelters the core components:

- **GQL** ([`packages/gql/`](./packages/gql)): Bridges the UI and the Subgraph's GraphQL server.

- **Math** ([`packages/math-poolsimulator/`](./packages/math-poolsimulator) & [`packages/math-stableswapsimulator/`](./packages/math-stableswapsimulator)): Mathematical backbone for pool mechanisms.

- **Utils** ([`packages/utils/`](./packages/utils)): Ensuring coding consistency and simplified maintenance.

- **Eslint Configuration** ([`packages/eslint-config/`](./packages/eslint-config)): Our code quality guard.

- **TS Config** ([`packages/tsconfig/`](./packages/tsconfig)): Safeguarding type integrity and code standardization.

## **Getting Started**

### Prerequisites

- Node.js version `18.14.0` is a must. Installation via [asdf](https://asdf-vm.com/) is preferred.

- Dive into [Foundry](https://book.getfoundry.sh/getting-started/installation):

  ```bash
  curl -L https://foundry.paradigm.xyz | bash
  source ~/.bashrc
  foundryup
  ```

### Installation

1. **Setup Node.js**:

   ```bash
   git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.11.1
   asdf plugin add nodejs
   asdf install nodejs 18.14.0
   ```

2. **Clone the Repository**:

   ```bash
   git clone --recurse-submodules git@github.com:bleu-studio/balancer-tools.git
   ```

3. **Manage Packages with pnpm**:

   ```bash
   npm install -g pnpm
   pnpm i
   ```

## **License**

The predominant license is the GNU General Public License Version 3 (GPL v3), referenced in [`LICENSE`](./LICENSE), barring explicit exceptions listed in this README or within the source files.

### Exceptions

<!-- TODO: Remember to identify and include the MIT licensed projects integrated into this repository. Note: Only projects where source code has been directly adopted require attribution. Look for MIT licensed projects that we copied to here and must be mentioned. This includes licenses from the math packages and Balancer/Gyro/FX, but excludes dependencies' own licenses unless we copied their source code. MIT licenses require to show attribution.-->

## **Contributing**

Contributions are warmly welcomed. Raise issues, propose PRs, or reach out directly to balancer@bleu.studio for discussions.

---

Heartily crafted by Bleu, with immense gratitude to the Balancer Grants committee for their financial endorsement.