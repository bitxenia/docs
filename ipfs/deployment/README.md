# Deployment Infrastructure

The goal of the **deployment infrastructure** was to host the static files of a website on **IPFS** and ensure their accessibility through a web browser, guaranteeing their correct interpretation. At the same time, a philosophy based on **strictly community-oriented applications** was prioritized for the selection of technologies and tools from the ecosystem that were used.

Before detailing the system, it is necessary to briefly explain the concept of **pinning**. When a file is uploaded to IPFS, it is processed through a hashing function that produces a unique **Content Identifier (CID)**. From that moment, any node that wishes to retrieve the file can do so using that CID. However, persistence is not guaranteed — the file will eventually become inaccessible over time.

For this reason, the concept of **pinning** exists. Pinning consists of fixing a file or directory so that this information is treated as essential, thus preventing the node from eventually discarding it. This concept is **central to the implemented solution**.


## Tools Used

### Collaborative Clusters in IPFS

A **cluster** is a group of IPFS nodes that act together to pin content. They operate by synchronizing their **pin set**, meaning the list of files and directories pinned at a given moment.  

A **collaborative cluster** follows this same principle but allows users to collaborate without requiring local administrative privileges to modify pinned files. This delegation enables specific nodes within the community to orchestrate the cluster collectively.  
In this way, the same community maintains both the operational management and the deployment mechanism of the application — consistent with the philosophy of community-based applications.

### IPNS

The **CID** of an application changes whenever its content is modified. This can become a problem for web applications, since their address would change every time an update occurs. To address this issue, IPFS provides **mutable pointers** — objects that point to a specific CID but can be updated when new versions are published.

This mechanism allows a stable address to be shared while the underlying content evolves. The **InterPlanetary Name System (IPNS)** is responsible for this functionality, allowing the creation of mutable pointers that can be updated without altering the permanent content identifiers.  
Each IPNS record corresponds to a unique address known as an **IPNS name**.

These IPNS names can be considered as dynamic links that can be refreshed while preserving the verifiability and traceability provided by content addressing. The owner of the private key can sign and publish new records at any time, ensuring control over content updates.

Once content is hosted on IPFS and published through an IPNS name, another challenge arises: IPNS names are represented as long alphanumeric hashes, rather than short, human-readable identifiers. This can make it difficult for users to access or remember site addresses easily. The following section discusses the chosen alternative to solve this problem.

Example of an IPNS name address:
- `/ipns/k51qzi5uqu5dhkdbjdsaauyk5iyq82uzpjb0is3x6oy9dcmrr8dbcezv7v9fya`

### ENS

**Ethereum Name Service (ENS)** is a decentralized naming protocol built on the **Ethereum blockchain**. It functions similarly to DNS, in the sense that it translates identifiers such as names and hashes into human-readable formats. By operating on Ethereum’s blockchain, it is secure, decentralized, and transparent.

ENS is specifically designed to translate identifiers like wallet addresses, hashes, and metadata — including IPFS addresses. It is possible to configure an ENS record that automatically resolves to an IPNS address. This allows the use of readable names that are easier to share and access, effectively solving the main usability issue of IPNS up to this point.

Furthermore, when the hosted content is updated, it is not necessary to modify the ENS record itself, since it will always point to the same IPNS name.

### Gateways

Modern web browsers do not always support IPFS or ENS natively. Some, such as **Opera** or **Brave**, allow direct access to IPFS addresses or **.eth** domains. However, most browsers do not provide this functionality, limiting access to decentralized content.

To overcome this limitation, **Ethereum and IPFS gateways** are used. An **Ethereum gateway** translates a **.eth** domain into an **IPNS** address, while an **IPFS gateway** retrieves the corresponding content from the distributed network through **HTTP requests**. Some gateways can correctly render a website when the referenced directory follows a proper structure. This is particularly useful for displaying a modern webpage in the same way as it would appear through a traditional HTTP server.

In our case, the **Limo** service was used. Limo supports **ENS** addresses and retrieves **IPFS** files, acting as a gateway for both services. To use it, it is only necessary to add the suffix **.link** to the ENS name. For example, a site at `domain.eth` can be accessed through `domain.eth.link`. The domain `domain.eth` itself resolves to an **IPFS** address, and thus the associated files are retrieved automatically.

While gateways improve accessibility from traditional browsers, they also introduce a certain degree of centralization. However, there are multiple gateway services for both IPFS and Ethereum, allowing redundancy and continued access even if one of them fails.

<img width="384" height="384" alt="Gateways" src="https://github.com/user-attachments/assets/72915ef1-aaa0-44a8-bb38-30d2628d443c" />

## Trusted and Collaborative Nodes

Since the value pointed to by the **IPNS name** changes with every project update, it becomes necessary to select a group of nodes that can be trusted for this purpose. Otherwise, a potential attacker could modify the record, invalidate it, or redirect it. For the same reason, not every node within the cluster should have the ability to modify the **pin set** — the list of CIDs pinned by the cluster.

**IPFS Cluster** takes this into account and distinguishes between a **trusted node** and a **follower node** for its implementation of **collaborative clusters**. In Bitxenia’s context, these are referred to as **trusted nodes** and **collaborator nodes**, respectively.

### Trusted Node
This node has the ability to modify the **IPNS name**, as well as update its configuration and **pin set**. Trusted nodes are an essential part of the cluster, since they are the only ones capable of modifying the content. This does not imply centralization, as the community can form its own groups of trusted nodes and update content independently — similar to creating a **fork** in a GitHub project.

### Collaborator Node
This node is only responsible for pinning the files established by the trusted nodes and updating its **pin set** when instructed. Like trusted nodes, collaborator nodes must pin all necessary files to ensure full data replication. Their purpose is to increase content availability and prevent data loss. In an ideal scenario, several trusted nodes are available simultaneously. This prevents a **single point of failure** and ensures the continuity and validity of the cluster. Furthermore, even if trusted nodes are temporarily offline, collaborator nodes preserve the latest cluster state, thereby guaranteeing **availability** and **persistence** of the hosted content.

## Deployment Pipeline

### Continuous Deployment

To achieve a continuous deployment process that automatically integrates with a Git repository, a **script** was designed to run autonomously on each trusted node in the cluster.
In this largely horizontal architecture, there is no central server orchestrating updates. This eliminates any single point of failure and improves the system’s resilience.
Therefore, any trusted node can update its content and instruct collaborator nodes to refresh their copies accordingly. The system must also remain functional even if some nodes do not receive updates simultaneously, thereby avoiding **race conditions** — situations where multiple processes attempt to modify a resource at the same time.

As previously mentioned, due to IPFS’s **content-addressing** model, if two nodes upload identical content, they obtain the same **CID**. This property allows any trusted node to update both the content and the IPNS name independently of the others.
When a node detects a new change, it retrieves the updated static code and immediately instructs collaborator nodes to pin the corresponding CID.
If the node is the first to detect the update, it also notifies the rest of the cluster to stop pinning the old CID.

### Compilation and Build Process

Compilation tools do not always generate identical output files across successive builds from the same source code, due to factors such as the inclusion of timestamps or internal hashes.
For example, **Next.js** can produce different static files even when the source code remains unchanged.
This represents a challenge for the proposed approach, since nodes compiling locally might obtain distinct CIDs for the same code, leading to unsynchronized content.

To mitigate this issue, an **automated hook** was implemented and integrated into the repository’s workflow.
This hook compiles the code only once per **commit** on the main branch.
In this way, trusted nodes can detect changes in the branch containing the compiled files, perform a **pull** of those generated assets, and ensure that all nodes obtain the same **CID**.

For a user to connect and contribute as a collaborator node within a cluster, they must access an **IPFS address** from which the `service.json` file can be retrieved.
This configuration file contains the necessary information to correctly integrate into the cluster, including the **multiaddresses** of trusted nodes.
Since these nodes can be added or removed over time, the file is subject to modifications and must therefore be treated as an integral part of the deployment process.

Each time the file is updated — for example, after a change in the Git repository where it is hosted — it must be re-pinned in the cluster and its associated **IPNS name** updated.
This ensures that users can always access the most recent version of the configuration file through a verifiable and distributable link.

Example of a **multiaddress** using the **QUIC** protocol:

- `/ip4/123.123.123.123/udp/9096/quic/p2p/12D3KooWLW...yPcuZJR`

## Trusted Node Implementation

Based on this analysis, we can conclude that the most effective way to deploy a static web page on **IPFS** is through the use of a **collaborative cluster** composed of **trusted nodes** integrated with the project’s Git repository.
Each trusted node updates the **IPNS** address whenever a change occurs, and an **ENS** record is used to translate that IPNS address into a human-readable name.

### General Architecture

The tool is composed of three main containers:

- **Kubo:** the IPFS node responsible for connecting to the IPFS network to publish and retrieve content.  
- **IPFS Cluster:** manages pinned content and coordinates with other nodes in the cluster.  
- **Watcher:** monitors the project’s Git repositories and the `service.json` file, orchestrating actions across the other two containers.

Communication between containers is carried out through their respective **HTTP APIs**.
The watcher container is based on **Alpine Linux** and uses **POSIX-compliant scripts** to ensure maximum portability.

Interaction Map Between Trusted Node Containers:

<img width="1520" height="730" alt="Interaction Map Between Trusted Node Containers" src="https://github.com/user-attachments/assets/ebe44f2f-32df-48a6-bcc9-ef48d5d59943" />

## Deployment Pipeline (Watcher Flow)

The **watcher** container periodically compares the latest **commit** of a remote branch with a locally cloned copy.

When a change is detected — either in the content or in the `service.json` file — it executes the following sequence:

1. Uploads the content and the `service.json` file to the cluster, obtaining their respective **CIDs**.  
2. Manually publishes both CIDs to the IPFS network using **Kubo**.  
3. Verifies that all nodes in the cluster have pinned the new CIDs.  
4. Updates the corresponding **IPNS** records.  
5. Removes the old pins from the cluster to free up resources.

Sequence diagram for the case in which the *watcher* detects a change. Note that, for clarity, the steps related to publishing the IPNS name of `service.json` are omitted, as they are exactly the same as in the content update case.

<img src="https://github.com/user-attachments/assets/7defb56a-d9dd-4cc7-9427-21c4129aeee3"
     alt="Watcher sequence diagram"
     width="55%" />

### IPNS Key Management

Each trusted node requires a **persistent identity**, defined by a **node identifier (PeerID)** and a **private key**, which must be preserved between executions.
This identity is listed in the `service.json` file, which collaborator nodes use to join the cluster.

All trusted nodes share the same **private IPNS keys** to update records collaboratively.
Two separate keys are used: one for static content and another for `service.json`.
An **interactive script** simplifies the initial generation of these configurations, including identities, IPNS keys, repository addresses, and other required parameters.

### Availability

Two factors can affect content availability:

- **IPNS Propagation:** A new record may not be immediately distributed across the entire **DHT**. Therefore, the new value is first successfully published before the old cluster content is removed.  
- **New CID Indexing:** Manually publishing content through **Kubo** before updating IPNS ensures that the new version becomes immediately accessible from gateways or external nodes.

This approach introduces slight latency to the update process but guarantees continuous availability of at least one valid version of the content.

## Limitations

While this approach enables a decentralized and community-managed deployment, it presents certain technical and operational limitations:  
#### Full content update 
Each time a change is made to the application directory, a new complete version of the content must be pinned. This forces collaborator nodes to re-download the entire directory, which can result in a high cost in terms of bandwidth and time, especially for large files.  

#### IPNS caching issues
The TTL (time-to-live) parameter of IPNS determines how long a record remains cached on a node before being queried again from the Distributed Hash Table (DHT). If a high TTL is configured, recent changes may take longer to propagate. Conversely, a low TTL reduces update latency but increases the number of network queries, potentially degrading performance. However, not all nodes always maintain the most recent version of a name that has been successfully republished.  

#### Private key distribution
Since IPNS updates require signed records with a private key, all trusted nodes must share the same key to issue valid records. This removes a single point of failure but at the same time increases the risk of exposure if the key is compromised.  

#### Port opening requirement
IPFS Cluster operation requires port 9096 to be open for inter-node communication. This requirement may represent a barrier for some users, especially those with restrictive network configurations or limited technical knowledge.

## Result

The solution allows deploying a trusted node through a single command (**make up**), which automatically handles the monitoring, deployment, and publication of the content on **IPFS**. Although it is optimized for web applications, the tool is agnostic regarding content type, making it equally suitable for documentation, static resources, or repositories.  
Combined with an **ENS** record and a compatible **gateway**, this solution provides a user experience comparable to that of a modern **HTTP server**, while offering the inherent advantages of a **community-driven, decentralized, and low-cost infrastructure**.

## Further Reading

With the deployment environment established, the following section introduces the [**Application Infrastructure**](https://github.com/bitxenia/docs/blob/main/ipfs/application/README.md), detailing how the application logic, shared state, and peer connections among users operate.


