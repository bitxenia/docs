# Welcome to the Bitxenia Docs

This repository contains the **official documentation and technical references** for the **Bitxenia ecosystem** — a set of experimental infrastructures, tools, and case studies designed to explore new ways of building **resilient, community-owned, and decentralized web applications**.

Bitxenia was born from the idea that the Internet should be **open, collaborative, and collectively maintained**.  
Our work combines **research and implementation** to evaluate how modern peer-to-peer technologies can replace traditional centralized cloud infrastructures, enabling communities to host and evolve their own software.

This documentation is based on the research project  
**_“Ecosystem Analysis for the Implementation of Platform-as-a-Service Architectures for Community, Distributed, and Decentralized Applications.”_**

Here you’ll find detailed explanations of how we designed, built, and deployed different **peer-to-peer infrastructures**, focusing on two major technological ecosystems:

- **IPFS** and its related protocols (libp2p, OrbitDB, ENS), used to build decentralized file systems and application layers.  
- **Blockchain / Ethereum**, used to explore smart contracts, decentralized storage (Swarm), and name resolution (ENS).

## What you’ll find here

The documentation is divided into several sections, following a progressive path from conceptual foundations to implementation details:

- **[Introduction](introduction/README.md)**  
  Overview of the motivation, goals, and principles behind Bitxenia.

- **[IPFS Ecosystem](ipfs/README.md)**  
  - **[Deployment Infrastructure](ipfs/deployment/README.md):** how we host and replicate applications using IPFS Clusters, IPNS, and ENS.  
  - **[Application Infrastructure (AstraDB)](ipfs/application/README.md):** how we use OrbitDB and libp2p to manage distributed state and data.

- **[Blockchain Ecosystem](blockchain/README.md)**  
  - **[Swarm](blockchain/swarm/README.md):** decentralized storage over Ethereum.  
  - **[Ethereum](blockchain/ethereum/README.md):** smart contracts and naming services that complement IPFS-based systems.

- **[User Interfaces](interfaces/README.md)**  
  How the decentralized backend connects to accessible front-end layers.
