# User Interfaces

One of the fundamental architectural decisions of the project was to develop each use case as an independent package, encapsulating within each one the specific logic required to operate on its respective ecosystem (IPFS or Ethereum).
This modularity made it possible to abstract the technical complexity behind each solution and expose simple, reusable interfaces, facilitating integration from any client application — especially from the browser.

Thanks to this approach, it was possible to build multiple graphical interfaces that, without replicating business logic, can interact with different modules according to the selected context or ecosystem.
This versatility allowed not only to demonstrate each use case in isolation, but also to combine them within a single integrated environment.

## Astrawiki-web

Astrawiki-web component diagram:

<img width="60%" alt="Wiki Bitxenia - Page 2(15)" src="https://github.com/user-attachments/assets/29c9279c-89f4-44f7-8cff-a49a4d4af476" />

It represents a **knowledge repository**, with discussions attached to each article, similar to repositories such as Wikipedia.
Additionally, all data are hosted on the evaluated decentralized networks —both IPFS and Swarm— and are fully accessible from the browser.

### Functionality

From the main page, users can select among three different ecosystems:

- **Example Server**  
- **IPFS**  
- **Blockchain**

Once the ecosystem is selected, the user can access a **search bar** to look for an existing article or create a new one.

When **creating an article**, it is possible to assign it a name and a description, which can be written in Markdown to provide formatting.
Once inside an article, users can access the **version history** (where a specific version of the article can be viewed), **edit the article** (only the content can be modified), and **open the chat** associated with that article.

Each article includes a **real-time chat** that serves as a discussion thread for improving or modifying the content.
Within the chat, users can send and reply to messages, using an alias configured in their profile.
To maintain identity consistency across chats, users can log in with the same credentials across all sessions.

## Astrawiki CLI

A terminal front-end developed for the knowledge repository use case and specifically for the IPFS ecosystem.  
It includes all the functionalities of the knowledge repository —such as creating, editing, and viewing articles, checking past versions, and even collaborating— which are detailed in the IPFS section.  
Additionally, it provides a **Docker container** that allows easily starting a node without requiring a Node installation or other dependencies.  
It runs as a **daemon**, meaning it starts and runs in the background until instructed otherwise.

Its purpose is twofold: on one hand, to demonstrate the versatility of the modular package model used to create different front-ends, and on the other, to serve as a convenient container for the **trusted node** previously developed for IPFS.

### Architecture

It consists of a client —launched with each command (`start`, `add`, `get`, `edit`, `list`, etc.)— and a server that runs in the background.  
The server initializes the IPFS knowledge repository instance and uses its API when receiving **HTTP requests**.

## Astrachat CLI

A terminal front-end developed for the real-time messenger use case and for the Ethereum ecosystem.

### Functionality

This implementation allows users to create a chat, join an existing one, and send or read the latest messages.  
It does not include functionality for modifying the alias or replying to a specific message.

## Related repositories

- **Astrawiki-web** — web UI  
  https://github.com/bitxenia/astrawiki-web

- **Astrawiki CLI** — terminal UI for IPFS knowledge repo  
  https://github.com/bitxenia/astrawiki-cli

- **Astrachat CLI** — terminal UI for Ethereum chat  
  https://github.com/bitxenia/astrachat-cli
