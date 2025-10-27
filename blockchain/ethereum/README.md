# Ethereum

For the use cases of the knowledge repository (Astrawiki) and the real-time messenger (Astrachat), we needed a tool that could operate in a **read–write** manner. Since **Swarm** only handles static files, we looked for an alternative within the blockchain ecosystem and ultimately chose **Ethereum**.

Smart contracts involved in the knowledge repository:

<img width="45%" alt="Smart contracts involved in the knowledge repository" src="https://github.com/user-attachments/assets/90779f9d-ef83-4da6-949a-feee9af642cf" />

Both use cases were resolved in very similar ways, following the **Factory design pattern**. There exists a *Factory smart contract* that creates other *smart contracts* (either `Article` or `Chat`, depending on the use case).

Creation of an article:

<img width="60%" alt="Creation of an article" src="https://github.com/user-attachments/assets/f62a46d3-7e00-40b2-90d9-e645e499f4d3" />

In this architecture, the **Factory** contract maintains a mapping with all created articles and their corresponding addresses. To access a specific article, the user must first query the Factory to obtain the article’s address. Since each article is itself a smart contract, its content can be queried or modified directly by interacting with that contract.  

Retrieving an article’s content:

<img width="60%" alt="Retrieving an article’s content" src="https://github.com/user-attachments/assets/9cdd0555-0230-482d-9a65-56b9964d8481" />

## Real-time Messaging

The main difference between Astrawiki and Astrachat lies in how messages must be seen by other users participating in the conversation as soon as they are sent. This is not strictly necessary for the knowledge repository but is essential for the messenger.

To address this requirement, the **events** of Solidity (the programming language used for Ethereum smart contracts) were used...

The main difference between the knowledge repository and the real-time messenger lies in how messages must be seen by other users participating in the conversation as soon as they are sent. This is not strictly necessary for the knowledge repository but is essential for the messenger.

To address this requirement, the **events** of Solidity (the programming language used for Ethereum smart contracts) were used. When a message is sent, an event is emitted. This event is received by a previously initialized listener immediately before obtaining the corresponding Chat in the frontend. When the event is received, the frontend updates the display in real time, showing the new message without needing to reload the conversation.

For the messenger, it was also necessary to identify each user. This was achieved through **wallets**, where each user is identified by their wallet address. Each wallet has a public key (used as the user’s identifier) and a private key that serves as authentication to perform transactions on the user’s behalf. To simplify conversation reading, a user alias was added and stored in a special contract called **ChatFactory**. Each user can choose or change their alias when connecting with their wallet, and it is reused automatically in subsequent sessions.

Finally, to allow users to reply to specific messages, a way to uniquely identify each message was required. The identifier is created by hashing together the block timestamp, the sender’s identifier, and the message count in the chat at the time of sending. When a message is sent as a reply (the parent message), the parent identifier is stored along with it. This mechanism allows reconstructing threaded conversations and tracking message relationships over time. Everything is handled within the corresponding **Chat** smart contract.
