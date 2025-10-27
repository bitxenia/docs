# Swarm

**Swarm** is a decentralized storage solution within the Ethereum ecosystem, used here for deploying the project’s **static website**.
Built on an Ethereum *sidechain*, Swarm enables immutable, verifiable content publishing while still allowing updates through *feeds*.

## Feed

Each file or directory published to Swarm is associated with a **Content Identifier (CID)**, making the data immutable.
To allow updates while preserving immutability, Swarm introduces **feeds**, which act as pointers similar to **IPNS** in IPFS.
A feed provides a stable entry point that always resolves to the latest version of the content, enabling seamless site updates.

## Postage Stamps

Storage in Swarm requires a **postage stamp**, a payment mechanism for allocating space on the network.
Each stamp includes a **time-to-live (TTL)** value calculated based on its `depth` and `amount` parameters, determining the duration and persistence of the uploaded content.

## Deployment

To deploy the frontend, a postage stamp must first be purchased using the **BZZ** token.
Using the **`swarm-cli`** tool, the static website can then be published and linked to its corresponding feed.

During development, since no public **gateway** was available for the **Sepolia testnet**, a local Swarm node was configured to point to that network.
A **gateway-proxy** provided by the Swarm team was also set up to expose the gateway endpoint and enable access to the deployed site without requiring a real token environment.

This setup demonstrates how Swarm can serve as a decentralized, blockchain-based alternative to traditional static hosting, combining **immutability**, **verifiability**, and **updatability** through Ethereum’s ecosystem.

## Further Reading

To explore how dynamic and collaborative applications build upon the concepts introduced here, see the [Ethereum section](../ethereum/README.md), which details the integration of smart contracts and on-chain logic within the Bitxenia ecosystem.
