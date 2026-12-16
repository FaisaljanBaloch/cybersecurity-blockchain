# Blockchain

## Table of Contents

- [Distributed Ledger](#distributed-ledger)
- [P2P network](#p2p-network)
- [Types of Blockchain](#types-of-blockchain)
- [Coin vs. Token](#coin-vs-token)
  - [Coin](#coin)
  - [Token](#token)
  - [Types of tokens](#types-of-tokens)
- [Transactions](#transactions)
- [Bitcoin](#bitcoin)
  - [Merke Tree](#merke-tree)
  - [Bitcoin transactions](#bitcoin-transactions)
- [Smart Contracts](#smart-contracts)
- [Ethereum](#ethereum)
  - [Smart Contracts in Ethereum](#smart-contracts-in-ethereum)
  - [Merkle proofs in Ethereum](#merkle-proofs-in-ethereum)
- [Consensus models](#consensus-models)
  - [Common consensus models](#common-consensus-models)
  - [Proof of Work (PoW)](#proof-of-work-pow)
    - [Problems](#problems)
  - [Proof of Stake (PoS)](#proof-of-stake-pos)
    - [Eventual-consensus PoS protocols](#eventual-consensus-pos-protocols)
  - [Algorand](#algorand)
  - [Proof of Authority / Proof of Identity consensus model](#proof-of-authority--proof-of-identity-consensus-model)
  - [Proof of Elapsed Time (PoET) consensus model](#proof-of-elapsed-time-poet-consensus-model)

A blockchain is a decentralized, distributed digital ledger that stores transactions in interconnected blocks.

- a **distributed ledger**, storing **transaction data**, grouped into **blocks** that constitute a **growing and inalterable** linked list

## Distributed Ledger

A database that is replicated across several nodes or computing devices. Each node has an identical copy of the ledger. Each participant node of the network updates itself independently. The ledger is not maintained by any central authority.

**Blockchains** are one form of distributed ledger technology.

- **Full node**: Stores and validates blockchain information.
- **consensus** Mechanism through which nodes agree on the blockchain's state.
- **wallet**: Manages cryptographic keys and allows users to initiate transactions.

## P2P network

A peer-to-peer network allows nodes to exchange transactions and blocks. Many wallets also use this
protocol to connect to full nodes.

**Initial Blockchain Download (IBD)**: Before a full node can validate unconfirmed transactions and recently-mined blocks, it must download and validate all blocks from block 1 (the block after the hardcoded genesis block) to the current tip of the best blockchain. Also referred **initial sync**.

**Block Broadcasting**: when a miner discovers a new block, it broadcasts the new block to its neighbor peers.

**Transaction Broadcasting**: is similar to block broadcasting, but concerning transactions.

## Types of Blockchain

| Public blockchain           | Private blockchain                |
| --------------------------- | --------------------------------- |
| Anyone can participate      | Participation is restricted       |
| Decentralized participation | Controlled by authorized entities |
| Bitcoin, Ethereum           | Enterprise or consortium networks |

> Blockchain is particularly useful when multiple parties need a shared, tamper-resistant database without centralized control.

## Coin vs. Token

### Coin

- Native cryptocurrency of a blockchain.
- Used for payments and transaction fees.
- Examples: BTC and ETH.

### Token

- Digital asset created on an existing blockchain.
- Can represent access rights, services, or other assets.

### Types of tokens

- **utility token**: represents the right to get products/services from the token emitte
- **security token**: digital asset whose value derives from a tradable asset; subsequently, it is liable to government laws

A cryptocurrency coin’s initial value is set during its launch through a preset sale price, a negotiated exchange listing, or a liquidity pool ratio, and then quickly shifts based on supply, demand, and market sentiment.

## Transactions

Transactions describe payments for goods and services, made by means of **coins**.

- parties are identified by their public keys
- every payment must be digitally signed

## Bitcoin

![Bitcoin](/images/blockchain/bitcoin.png)

Each block’s transactions are hashed in a **Merkle Tree**, until a unique hash (the Merkle Root) is produced and stored in the block’s header, together with the hash of the previous block header.

### Merke Tree

![bitcoin's markle tree](/images/blockchain/merkle-tree.png)

A **Merkle Tree** is constructed by hashing paired data (the leaves),
then pairing and hashing the results until a single hash remains,
the **Merkle Root**.

### Bitcoin transactions

Bitcoin transactions are linked together.

- **input**: reference to an output of a previous transaction
- **output**: amount of virtual currency to be transferred

![bitcoin transactions](/images/blockchain/transactions.png)

Each one has one or more inputs and one or more outputs. If output > total input, the transaction is not valid.

If input = 50 but the payer wants to send only 25 to the receiver, there will be two outputs worth 25 (payment + “change” for the payer).

- the receiver sends his/her public key to the payer
- the payer creates the transaction, specifying the output and the "**signature script**" that includes the hash of the public key of the receiver
- the payer signs the transaction with its private key
- the transaction is sent by the payer to the network of full nodes
- the full nodes verify and add the transaction, **if valid**, to the blockchain

## Smart Contracts

- program stored into the blockchain (created with special transactions; provided with a unique address)
- expression of a contractual logic
- can implement any algorithm
- deterministic behaviour(but pay attention to concurrent executions!)
- can interact with other smart contracts

- **DApp (Decentralized Application)**: frontend + decentralized logic
- **ICO (Initial Coin Offering)**: crowdfunding for a single project, in exchange for ICO-specific tokens
- **DAO (Decentralized Autonomous Organization)**: autonomous organization ruled by a smart contract

## Ethereum

Ethereum allows developers to program and deploy smart contracts on the blockchain, to enable complex transactions that go far beyond the mere transfer of virtual currency.

There are two types of accounts in Ethereum:
• normal accounts, controlled by public-private key pairs (i.e., human users)
• contract accounts, controlled by their own internal code

Ethereum uses the Elliptic Curve Digital Signature Algorithm (ECDSA), with elliptic curve secp256k1, to validate the origin and integrity of messages.

Private key (256 bit) and public key (512 bit) are generated when a new blockchain account is created.

Best practice: hardware wallet to securely store the private key.
Account = last 20 bytes of hash **Keccak-256**(public key)

> Ethereum has accounts that have balances, whereas Bitcoin just has transactions.

### Smart Contracts in Ethereum

Each smart contract has a **unique address**, assigned by means of a **special transaction**.

After such a transaction, the smart contract becomes an immutable part of the blockchain.

### Merkle proofs in Ethereum

![modified merkle tree for ethereum](/images/blockchain/eth-merkle-tree.png)

In Ethereum, the state is an enormous data structure called a **modified Merkle Patricia Trie**. Every block header contains not just one Merkle tree, but three trees (for transactions, receipts,
state).

## Consensus models

A key aspect of blockchain technology is **determining which user publishes the next block**. This is solved through implementing one of many possible consensus models.

- For **permissionless** blockchain networks there are generally many publishing nodes competing at the same time to publish the next block.

- They usually do this **to win cryptocurrency**. They are generally **mutuall y distrusting users** that may only know each other by their public addresses.
- Each publishing node is likely motivated by a desire for **financial gain**, not the well-being of the other publishing nodes or even the network itself.
- The initial state of the system is agreed upon (e.g., the genesis block).
- Users agree to the consensus model by which blocks are added to the system.
- Every block is linked to the previous block by including the previous block header’s hash digest (except for the first ‘genesis’ block, which has no previous block and for which the hash of the previous block header is usually set to all zeros).
- Every block is linked to the previous block by including the previous block header’s hash digest (except for the first ‘genesis’ block, which has no previous block and for which the hash of the previous block header is usually set to all zeros).

### Common consensus models

- Proof of Work
- Proof of Stake
- Round Robin
- Proof of Authority / Proof of Identity
- Proof of Elapsed Time

### Proof of Work (PoW)

- full nodes compete to create next stable block of the blockchain
- execution of a moderately complex job (feasible, anyway), easily verifiable
- PoW requires specialised hardware (ASIC: Application-Specific Integrated Circuit)

1. calculate the hash of some data (including a pseudorandom component)
2. repeat until the result is less or equal a certain **threshold**
3. the full node that completes first, proposes its block for being added to the blockchain
4. for each consolidated block, the full node receives a **reward** in terms of coins
5. the threshold is periodically recomputed to guarantee that the required computing time remains almost constant (a few minutes)

In **Bitcoin**, a **SHA-256 hash of Merkle root** + previous block header + random nonce is repeatedly computed, until the result does not exceed a certain threshold.

**New blocks will only be added to the blockchain if their hash is at least as challenging as a difficulty value expected by the consensus protocol.**

#### Problems

PoW is very expensive in terms of energy.

### Proof of Stake (PoS)

With PoS, the blockchain maintains ownership of a population of coins staked by participants.

To add a new block, a participant is **elected**. The chance of being elected is proportional to the size of the **stake**.

**Advantages**:

- reduced risk of centralisation
- energy efficiency

**Problems**:

- electing a participant requires **randomness**
- possible security breaches (e.g., nothing at stake)

#### Eventual-consensus PoS protocols

Eventual-consensus protocols apply some form of a longest-chain rule to the blockchain. The immutability of a block increases gradually with the number of blocks created on top of it.

### Algorand

Each new block is generated via the **BA\*** protocol, which is a simple, highly efficient Byzantine Agreement protocol.

The players of BA\* are chosen to be a much smaller subset of all nodes. Each of them proposed a block of transactions. Then they converge to one block.

Algorand has **smart contracts**!

### Proof of Authority / Proof of Identity consensus model

- publishing nodes must have their **identities proven and verifiable** within the blockchain network
- publishing nodes have a reputation to preserve / increase
- the lower the reputation, the less likelihood of being able to publish a block
- applies to permissioned blockchain networks only

### Proof of Elapsed Time (PoET) consensus model

- each publishing node requests a wait time from a secure **hardware time source** within their computer system
- the secure hardware time source will generate a **random wait time**
- publishing nodes take the random time they are given and become **idle** for that duration
- once a publishing node wakes up from the idle state, it creates and publishes a block to the blockchain network
- any publishing node that is still idle will stop waiting, and the entire process starts over
- requires a permissioned and trusted execution environment

**[&larr; Goto Home](../README.md)**
