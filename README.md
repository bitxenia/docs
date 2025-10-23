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

The documentation is organized into sections, following a logical path from conceptual foundations to practical implementation details:

- **[Introduction](introduction.md)**  
  Overview of the motivation, goals, and principles behind Bitxenia.

- **[IPFS Ecosystem](ipfs/README.md)**  
  - **[Deployment Infrastructure](ipfs/deployment_infrastructure.md):** how we host and replicate applications using IPFS Clusters, IPNS, and ENS.  
  - **[Application Infrastructure (AstraDB)](ipfs/application_infrastructure.md):** how we use OrbitDB and libp2p to manage distributed state and data.

- **[Blockchain Ecosystem](blockchain/README.md)**  
  - **[Swarm](blockchain/swarm.md):** decentralized storage over Ethereum.  
  - **[Ethereum](blockchain/ethereum.md):** smart contracts and naming services that complement IPFS-based systems.

- **[User Interfaces](user_interfaces.md)**  
  How decentralized backends connect to accessible and user-friendly front-end layers.
