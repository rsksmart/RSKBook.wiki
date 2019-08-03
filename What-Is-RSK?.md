RSK platform is a decentralized blockchain based on Proof-of-Work Consensus that uses Bitcoin as its native cryptocurrency.

RSK combines:
* A decentralized blockchain supporting a distributed account-based ledger, that uses PoW merge-mining for Consensus
* A two-way pegged Bitcoin Sidechain (for BTC denominated exchange) based on a Federation secured with custom HSM-modules. 
* A Turing-complete resource-accounted deterministic virtual machine for the execution of smart contracts that can interact with the ledger
 * A fast synchronization network supporting state sync and light clients.

Its main features are the following.
 
## Turing-Complete virtual Machine

RSK virtual machine (RVM) is the core of the Smart-contract platform. Smart-contracts are executed by all network full nodes. The result of the execution of a smart-contract can be the processing of inter-contract messages, creating monetary transactions and changing the state of contracts persistent memory. The RVM is compatible with EVM at the op-code level, allowing Ethereum contracts to run flawlessly on RSK. Currently the VM is executed by interpretation. In a future network upgrade the RSK community is aiming to improve the VM performance substantially. One proposal is to emulate the EVM by dynamically re-targeting EVM opcodes to a subset of Java-like bytecode, and a security-hardened and memory restricted Java-like VM will become the new VM (RVM2).  This may bring RSK code execution to a performance close to native code.

## Sidechain

A sidechain is an independent blockchain whose native currency is pegged to the value of another blockchain currency automatically by using proofs of payment. There is a two-way peg when two currencies can be exchanged freely, automatically, and without incurring in a price negotiation. In RSK, the Smart Bitcoin (RBTC) is two-way pegged to the BTC.

In practice, when BTC are exchanged for RBTC, no currency is “transferred” between blockchains in a single transaction. When a transfer occurs, some BTCs are locked in Bitcoin and the same amount of RBTC is unlocked in RSK. When RBTC needs to be converted back into BTC, the RBTC get locked again in RSK and the same amount of BTC are unlocked in Bitcoin. 

Fully trust-minimized and third-party-free two-way pegs can be created if two platforms have Turing-complete smart-contracts. But since Bitcoin does not currently support smart-contracts nor native opcodes to validate external SPV proofs, part of the two-way peg system in RSK requires trust on a set of a semi-trusted third-parties (STTP), that we collectively call the Federation. No single STTP can control the locked BTCs, but only a majority of them has the ability to release BTC funds. Each STTP protects a HSM which contains a private key that protects the BTC that are locked. The HSM can sign transactions upon receiving commands from the RSK blockchain. After the majority has signed, the transaction unlocks the BTC that need to be transferred back into Bitcoin. Note that if a user transfers BTC into RBTC and back, she will normally not receive "the same" bitcoins that were sent to RSK (the original UTXOs). Therefore do not lock RBTC for specific users, but for the whole RSK network.

The locking and unlocking of funds is done by the Federation without any human intervention. A requirement for being part of the Federation is the ability to audit the proper behavior of the software that manages the RSK node, specially regarding the correctness of the component that decides on releasing BTC funds. RSK Labs developed the firmware for its Hardware Security Modules (HSM) that STTPs use in order to provide maximum security for their private keys. In the future, the HSMs will enforce more validations to further improve security.  

As of January 2019, the RSK Federation comprises 15 well-known, and highly-secure notaries. Leading Blockchain companies currently integrate the RSK Federation and participate in an autonomous protocol to securely lock bitcoins. In exchange for their work, Federation members are awarded a 1% of the transaction fees generated on RSK, in order to cover the hardware and maintenance costs. There is an automated process to modify the composition of the federation. Each federation member can either accept or reject a composition change. The process, which is infrequent, is commanded by a smart-contract, so it’s open to the public. The protocol has an consensus enforced delay of one week until the change is activated. This allows users to transfer the bitcoins back to the Bitcoin network in case they do not trust the new Federation composition.

If Bitcoin adds special opcodes or extensibility to validate SPV proofs as a hard-fork, and once the new system is proved secure and trust-free, the Federation role as STTPs will no longer be necessary, and the RSK community may implement the changes to adapt RSK to the trust-free system. The RSK community also have proposed a Drivechain BIP, which enables miners to participate in the securing of the bitcoins in the peg, and decreases the trust required on the STTPs even more.

## Merged Mining

Satoshi consensus, based on Proof-of-Work, is the only consensus system that prevents the rewrite of blockchain history at low cost. The academic community is advancing the knowledge and study of Proof-of-Stake as an alternative, but currently PoW provides the highest proven security. Merge mining is a technique that allows Bitcoin miners to mine simultaneously other cryptocurrencies with near zero marginal cost. The same mining infrastructure and setup they use to mine Bitcoins is reused to mine RSK simultaneously. This means that, as RSK rewards the miners with additional transaction fees, the incentive for merged mining becomes high. 

We have identified three phases for RSK merge-mining growth:

1. bootstrapping phase: merge-mining is below 30% of Bitcoin harate. 
2. Stable phase: merge-mining is between 30% and 60% of Bitcoin hashrate.
3. Mature phase: merge-mining is higher than 60% of Bitcoin hashrate.

RSK has left behind its bootstrapping phase, when rogue merge-miners could revert RSK blockchain at low cost. As of January 2019, more than 40% of Bitcoin miners are engaged in RSK merge-mining. But as RSK fees remain low compared to Bitcoin block reward, the cost to attack RSK by a double-spent is lower than Bitcoin’s. 
RSK has some properties to reduce the risk of double-spend attacks, such as long miner rewards maturity. 
Still RSK Lab research team has developed several protections to prevent attacks during the stable and mature phases of the project:

* Signed notifications: RSK clients can make use of signed notifications by notaries. Nodes can use these notifications to detect Sybil attacks and inform the user. 

* Armadillo or Transparent double-spend trails: this is a method where all RSK merge-mining tags are augmented with additional information that can be used to detect selfish RSK forks that are public in the Bitcoin blockchain. Selfish-fork proofs are automatically constructed and these proofs are presented to the RSK nodes, which spread them over the network. The proofs force nodes to enter a “safe mode” where no transaction is advertised as confirmed. The safe mode prevents merchants and exchanges from accepting payments that could be double-spent. Once the proven selfish-fork is outpaced by the RSK mainchain in accumulated PoW, the network reverts to its normal state. This method is a deterrent for any RSK double-spent attempt (where the malicious miner still tries to collect Bitcoin rewards when mining the selfish fork). 
Once the platform enters the Maturity phase, we estimate the security of RSK will be enough to support the economy of worldwide financial inclusion.

## Fast payments and low-latency-network

RSK already enables 2nd layer off-chain payments networks, but still RSK aims to provide a much better on-chain payment network compared to Bitcoin. To achieve this RSK adopts the DECOR+ and FastBlock5 protocols, which allow reaching a 15 seconds average block rate that does not create incentives for mining centralization and selfish-mining. 

Since the creation of Bitcoin there has been a race towards lower intervals for PoW blockchain based cryptocurrencies. But low block interval may impact the stability and capability of the cryptocurrency network, so several design factors must be considered. First of all, the most important factor that affects the viability of short confirmation intervals is the number of stale blocks generated. The main factor that affects the stale block rate is the block propagation protocol.  For RSK we've carefully analyzed this protocol and we’ve run simulations in order to verify the performance, usability and security of the network. 

In Bitcoin, when two or more miners have solved blocks at equal height, there is a clear conflict of interests. Each competing miner wants his block to be selected by the remaining miners as the best-chain tip, while the remaining miners generally would not care which one is chosen from the two. However, all the remaining honest miners and users have a rational preference that the same block tip is chosen, because this reduces the reversal probability.  The DECOR+ consensus protocol sets the right economic incentives for a convergent choice, without requiring further interaction between miners. The DECOR+ protocol is a reward sharing strategy that incentivizes economically resolving the conflict such that:

The conflict is resolved deterministically when all parties have access to the same blockchain state information.
The chosen resolution maximizes all miners revenue (collectively) and for both the miners in conflict in case block rewards differ by a high margin
The chosen resolution maximizes censorship-resistance if competing blocks have approximately similar rewards.
Resolving the conflict takes negligible time.

## Transaction Privacy

RSK does not provide by itself better transaction privacy than Bitcoin and relies on pseudonyms. Nevertheless, the VM of RSK is Turing-complete, so anonymization technologies such as CoinJoin, ring Signatures or zCash can be implemented securely without third party trust.

## Scalability

RSK can scale far beyond Bitcoin in its current state. An RSK payment requires a fifth of the size of a standard Bitcoin payment. Using the proposed LTCP protocol, transaction size can be reduced to 1/50th of a Bitcoin transaction size. This immediately leads to a substantial increase in transaction volume capability. Besides, there are community proposals (RSKIPs) to enable user-selectable signature schemes: ECDSA, Schnorr and Ed25519. Because Ed25519 is more performant than Bitcoin ECDSA curve, using this scheme may lead to even more capacity.
