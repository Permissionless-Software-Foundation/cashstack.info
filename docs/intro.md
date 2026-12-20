---
sidebar_position: 1
---

# Introduction

The Cash Stack is a framework for building blockchain-based web and phone applications. It allows modern 'web2' applications to access these decentralized 'web3' primitives:

- **Money** transfer using Bitcoin Cash (BCH)
- **Tokenization** to create fungible tokens and NFTs
- **File Hosting** using [IPFS](https://ipfs.tech/)
- **Encrypted Messaging** using a combination of technologies
- **Social Media** using a combination of technologies


Currently the focus is on the Bitcoin Cash blockchain, but the infrastructure may be expanded some day to other blockchains like eCash (XEC), AVAX X-Chain, and other UTXO-based blockchains. The Cash Stack sets itself apart from other software and blockchain-based frameworks by placing strong emphasis on the following areas:

- **Censorship Resistance**: circumventing State or corporate attempts to block or tamper with data.
- **Self Sufficiency**: reducing or eliminating dependency on third parties.
- **JavaScript** is the only programming language used.
- **Docker Compose** is used to orchestrate the different sub-components. If you view the software subcomponents as 'lego blocks', Docker Compose is used to assemble the blocks into a functional application.
- **Ubuntu Linux** is the target operating system for all software.

The Cash Stack is maintained by the [Permissionless Software Foundation](https://psfoundation.info). It is the primary tool used to fulfil the PSF mission to *develop, promote, and maintain software that makes it easy for individuals to protect their privacy, circumvent censorship, and engage in economic activity.*

The Cash Stack is not just a library or even a single repository. It is a collection of code repositories that are orchestrated much like Lego blocks. Many of the pieces are interchangeable and re-configurable. This allows a wide range of business applications to be built.

All Cash Stack infrastructure can run on a standard, desktop computer with 32 GB of RAM, 1TB SSD hard drive, and the Ubuntu Linux operating system. These typically cost about $400 USD. With just a computer and an internet connection, this infrastructure can serve between 1,000 and 10,000 users (or about 5 million API requests per day) and be maintained by a single individual. Computers can be scaled in parallel for larger applications.

The Cash Stack is infrastructure for communities and entrepreneurs. It allows experimentation with local currencies (tokens), international hard money (cryptocurrency), secure communication, censorship-resistant data, and unregulated social media.

## The bright line: the Core and the Services

Every deployment of the Cash Stack draws a bright line between two groups of components.

### Cash Stack Core

**The Core (Tier 0)** is the minimal chain stack — four components that every deployment runs, each building on the one below it:

| Component | What it adds | Default ports |
|---|---|---|
| [BCHN full node](/docs/core/bchn-full-node) | validates and propagates the blockchain — the settlement layer that produces the truth every other component reads | RPC `8332` · P2P `8333` |
| [Fulcrum indexer](/docs/core/fulcrum-indexer) | fast address and transaction indexing (Electrum protocol): balances, history, UTXOs | `50001` TCP · `50002` SSL |
| [PSF SLP indexer](/docs/core/slp-indexer/slp-indexer-software) | token-layer indexing — SLP/token data and Pin Claims derived from the chain | tx REST `5454` · slp-db `5020` |
| [psf-bch-api](/docs/core/psf-bch-api) | the single REST surface over everything below it — the heart of the stack | REST `5942` |

Everything above this line is chain infrastructure: the components a deployment always needs, no matter what it does.

### Services

**The Services (Tier 1)** are optional components that need a Core underneath. Each adds one capability, and a project assembles exactly the legos it needs:

| Service | What it adds | Default ports |
|---|---|---|
| [ipfs-bch-wallet-service](/docs/services/reduce-server-costs/ipfs-bch-wallet-service) | BCH wallet transport over an IPFS JSON-RPC channel — the server side | Helia `5668`/`5669` · REST `5032` |
| [ipfs-bch-wallet-consumer](/docs/services/reduce-server-costs/ipfs-bch-wallet-consumer) | the node's public REST front door — unified BCH routes and file-pinning surface | Helia `4101`/`4103` · REST `5015` |
| [ipfs-file-pin-service](/docs/services/file-storage/ipfs-file-pin-service) | paid file pinning (PS010 Pin Claims), mesh participation, and the measured operator economy | Helia `4001`/`4003` · REST `5031` |

The Services combine blockchain and [IPFS](https://ipfs.tech/): [helia-coord](/docs/services/helia-coord) for node discovery and self-healing mesh formation, [circuit relays](/docs/services/circuit-relay) for nodes behind firewalls, and [ipfs-service-provider](/docs/services/ipfs-service-provider) as the boilerplate for building new services.

### Applications

**Applications (Tier 2)** are built on top of the Core and the Services: wallets and web apps ([front-end templates](/docs/front-end/web-apps)), decentralized file hosting through the [PSFFPP file-pinning economy](https://psffpp.com), and any other business assembled from the same blocks.

Because every component declares what it talks to, any path through the stack can be traced: a wallet app talks to a Service (or straight to psf-bch-api), a Service talks to the Core, and the Core talks to the blockchain.

## Support

If you have questions or need technical support, the PSF community maintains [this Telegram channel for technical discussions](https://t.me/bch_js_toolkit) and [this Telegram channel for governance discussions](https://t.me/permissionless_software). When asking questions, keep in mind that this is an open source project. The channel is for community members to support one another, but no one is paid or expected to help anyone who is rude.

## The layered view

The Cash Stack is inspired by the [OSI model](https://www.bmc.com/blogs/osi-model-7-layers/). It helps software developers discuss technical issues, by framing the conversation with regard to 'which layer in the stack' any one particular issue lives. This makes it easier to isolate (and ultimately fix) networking issues. Where the Core-vs-Services split describes *what a deployment assembles*, the layers describe *the path data travels* between an app and the blockchain — both models apply to all blockchain-based applications, regardless of the specific blockchain used. For example, this model applies to BTC, BCH, XEC, BSV, ETH, and AVAX.


![The Cash Stack](./img/cash-stack-rough.png)

The layers of the stack show the path that data travels between an app and the blockchain. Here is an explanation of each layer:

- **Application** is the end-user software. The wallet, trading app, social media, or other app that the user interacts with directly. In addition to the user interface (UI), this layer also includes command line interfaces (*CLI*), *application libraries* which include business logic and high-level abstractions.

- **Interface Library** is the library that *application libraries* call in order to interact with the blockchain or other web3 back end resource. In many cases, this layer is made up of [bch-js](https://www.npmjs.com/package/@psf/bch-js), [bch-consumer](https://www.npmjs.com/package/bch-consumer), or their various extension libraries.

- **API** is either a REST API or JSON RPC server software. This layer is called by the layer above it (the interface library), for the purpose of communicating across the internet. The API provides a single interface for applications to call, in order to indirectly interact with back end services like databases, indexers, and full nodes.

- **Indexers** are like small search engines, which crawl the blockchain data, and piece together metadata that is not directly available from the raw blockchain. An example of this is the [Fulcrum](https://github.com/Permissionless-Software-Foundation/docker-fulcrum) indexer, which is responsible for tracking address balances, transaction history, and UTXOs. Another common indexer is the [SLP Token Indexer](https://github.com/Permissionless-Software-Foundation/psf-slp-indexer-g2), which tracks all SLP tokens on the blockchain.

- **Full Nodes** are the most basic blockchain software. This is the software that interacts directly with the blockchain, by broadcasting transactions and verifying new blocks. Full Nodes often use a JSON RPC or REST API to communicate.

## Architecture

The same stack can be visualized below as a *dependency graph*. Viewed this way, it can be seen that [psf-bch-api](/docs/core/psf-bch-api) is the heart of the Cash Stack. It's a REST API server that creates [a single web2 interface](https://bch.fullstack.cash) to talk to the all the other blockchain infrastructure: 
- Full node
- Fulcrum indexer
- SLP Token Indexer.

![bch-api dependency graph](./img/bch-api-dependency-graph.png)

[Learn more about psf-bch-api.](/docs/core/psf-bch-api)
