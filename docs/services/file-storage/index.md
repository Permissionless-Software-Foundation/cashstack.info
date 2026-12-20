---
sidebar_position: 1
---

# Decentralized File Hosting

The 'IPFS Layer' is **optional** backend infrastructure that leverages the power of the Cash Stack and adds features of the Inter-Planetary File System (IPFS). 

Both technologies compliment one another, by solving the others deficiencies. The blockchain guarantees availability of tamper-proof data, but it's not good at storing large content. IPFS is great at storing content, but it needs a permanent data layer (the blockchain) to coordinate file sharing.

<iframe width="639" height="359" src="https://www.youtube.com/embed/lDqTd8UP2ws" title="Cash Stack + IPFS" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share; fullscreen" allowfullscreen></iframe>

---

## The Vision: A Full-Stack Decentralized Web

The existing Bitcoin Cash stack is highly efficient at handling **Value** (money) and **State** (tokens and NFTs), but it has historically lacked the capacity to store the large-scale **Content** (images, video, media) that makes up the modern web.

By creating a **Protocol Bridge** known as the **[PSF File Pinning Protocol (PSFFPP)](https://psffpp.com)**, the system combines the best of two worlds:
*   **Bitcoin Cash (BCH):** Acts as the **Ledger of Truth**, providing native cryptocurrency for payments and small, immutable pointers to data.
*   **IPFS (Inter-Planetary File System):** Acts as the **Distributed Hard Drive**, capable of storing files of any size using content-addressable IDs (CIDs).

This allows for permissionless, censorship-resistant file storage and retrieval, which compliments the same features of money provided by blockchain technology. File storage is paid in BCH — each pin service publishes its price and payment address at `GET /ipfs/payment-address`.

---

## The PSF File Pinning Protocol (PSFFPP)

The [PSF File Pinning Protocol (PSFFPP)](https://psffpp.com) creates a permissionless marketplace for file retention. It is designed with the following targets:
*   **Cost:** Approximately **$0.01 USD per megabyte**.
*   **Duration:** A **one-year hosting guarantee**, which is renewable.
*   **Capacity:** Up to **100 MB per file**.
*   **Currency:** Payments are made in **BCH**, sent directly to the pin service's published payment address.

You can pin files right now, using [explorer.psffpp.com](https://explorer.psffpp.com).

### The Pin Claim Workflow

The process of hosting a file involves a specific sequence of operations:

1.  **IPFS Upload:** The user uploads a file to IPFS to generate a unique **CID**.
2.  **Payment:** The user sends BCH to the pin service's payment address, covering at least the quoted price for the file size.
3.  **Broadcast Pin Claim:** The user broadcasts a BCH transaction with an **OP_RETURN** data structure containing the **Lokad ID (0x00510000)**, the payment Transaction ID, the CID, and the filename.
4.  **Detection & Validation:** Independent pinning services (running `ipfs-file-pin-service`) monitor the blockchain. When they detect a Pin Claim, they independently validate that the payment covered the quoted price and download the file via IPFS.
5.  **Redundant Pinning:** If valid, the service "pins" the file, committing to host it for one year. Because multiple nodes operate independently, the network achieves **censorship-resistant redundancy** without a master server.

---

## Economic Engine: Pay in BCH, Verify on Chain

Instead of paying a central company like Amazon or Google, users pay in BCH and the payment itself becomes the proof: every pin is a real BCH transaction, and the Pin Claim that references it carries the payment txid on-chain. This model offers several advantages:
*   **Permissionless Access:** No accounts or API keys are required; anyone with a few cents of BCH can use the service.
*   **Value Flows to Operators:** Payments go to the pin-service operators who hold and serve the content, and the measured operator economy splits them by score.
*   **No Oracle, No Token Gate:** Pricing is operator-configured and published on-chain at `GET /ipfs/payment-address` — there is no token to buy and no USD price feed to trust.

---

## Data-Rich Tokens (SLP + IPFS)

This integration fundamentally upgrades what a token can be. Under this architecture, a token becomes a rich, layered digital asset:
*   **On-Chain (Genesis Data):** Core immutable data like the ticker and name.
*   **Immutable Layer (IPFS):** Linked via CID, this contains fixed metadata or media files that should never change.
*   **Mutable Layer (IPFS):** Linked via a **Mutable Data Address (MDA)**, allowing for updatable information like game stats or supply chain tracking while maintaining a decentralized history.

---

## Software Components

### psffpp

The [psffpp npm JavaScript library](https://www.npmjs.com/package/psffpp) allows developers to integrate the [PSF File Pinning Protocol (PSFFPP)](https://github.com/Permissionless-Software-Foundation/specifications/blob/master/ps010-file-pinning-protocol.md) into their own applications. This allows them to download files from or upload files to the PSFFPP network if they have access to a wallet and IPFS node.

### ipfs-file-pin-service

[ipfs-file-pin-service](https://github.com/Permissionless-Software-Foundation/ipfs-file-pin-service) runs on the same machine as the [SLP Token Indexer](/docs/core/slp-indexer/slp-indexer-software). When the Indexer detects a *Pin Claim* on the blockchain, it sends the information to *ipfs-file-pin-service* via a webhook. The File Pin Service evaluates the data and will pin the file if it meets the requirements. That file is then available for download from that node. A network of these File Pin Services ensure the data is stored redundantly across the world.

### file-pin-cli

[file-pin-cli](https://github.com/Permissionless-Software-Foundation/file-pin-cli) is a command-line interface (CLI) for interacting with a local instance of ipfs-file-pin-service. This CLI app is perfect for a developer to debug issues, or for an AI to drive the IPFS node and file handling ability.

---

## Developer Resources & Specifications

To build on the Completed Cash Stack, developers can utilize the following open-source tools and technical specifications.

### Key Specifications

| Spec | Name | Purpose |
| :--- | :--- | :--- |
| **[PS010](https://github.com/Permissionless-Software-Foundation/specifications/blob/master/ps010-file-pinning-protocol.md)** | **File Pinning Protocol** | Core rules for Pin Claims and Proof of Burn. |
| **[PS007](https://github.com/Permissionless-Software-Foundation/specifications/blob/master/ps007-token-data-schema.md)** | **Token Data Schema** | Standardized schema for token icons and media. |
| **[PS002](https://github.com/Permissionless-Software-Foundation/specifications/blob/master/ps002-slp-mutable-data.md)** | **SLP Mutable Data** | Mechanics for updating token data over time. |
| **[PS009](https://github.com/Permissionless-Software-Foundation/specifications/blob/master/ps009-multisig-approval.md)** | **Multisig Approval** | Governance for price setting and protocol updates. |

### Tooling

*   [**explorer.psffpp.com**](https://explorer.psffpp.com): Browse pinned files and generate Pin Claims.
*   [**TokenTiger.com**](https://tokentiger.com): Create NFTs with media hosted on the PSFFPP network.
*   **[ipfs-file-pin-service](https://github.com/Permissionless-Software-Foundation/ipfs-file-pin-service):** The server-side infrastructure for running your own pinning node.
*   **[file-pin-cli](https://github.com/Permissionless-Software-Foundation/file-pin-cli):** A CLI tool for controlling ipfs-file-pin-service.

### Documentation

- [PSFFPP.com](https://psffpp.com/docs/intro) - Official documentation site.

### Videos

- [upload.psfoundation.info Demo](https://youtu.be/d9AGMTRM3Ws?si=pNZkDcikPQO1Jpbe)
- [PSFFPP Technical Introduction](https://youtu.be/flaEm4RFzYA?si=adnqps_BKhzx0xy0)


For more information, visit [**PSFFPP.com**](https://psffpp.com) for protocol-specific details.
