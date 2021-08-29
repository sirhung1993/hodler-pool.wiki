## Terms

These terms below are scoped in a specific blockchain implementation such as Cardano or Bitcoin Network.

- Transaction **(Tx)** -> a movement of asset(1) in the network - smallest data-unit.
- Block -> a piece of data/information, it usually is a set of transactions.
- Chain -> a collection of blocks in which each block have a **"unbreakable"(2)** link/connection to the previous one.

## Why?

There are a lot of reasons explain why blockchain technology existence. The list below focus on finance domain.

- The conventional finance organizations such as commercial banks require a centralized ledger(maybe a database or a heap of papers) for recording all Tx in and out.
- The accountants will do their jobs mapping all Tx in and Tx out with some complicated tax and fee formulas -> finance reports
- The finance reports are transferred to the upper level of the pyramid such as CFO or CEO.

All the processes above are not transparent, they are processed behind-the-scenes. 

Numbers manipulation will twisted the truth for optimize the stakeholders benefits.

Centralized systems could be evolved to monopoly disaster such as [Wall Street Crash](https://en.wikipedia.org/wiki/Wall_Street_Crash_of_1929).

There is not a warning sign before it happened, information is manipulated.

Blockchain does exist to decentralize the complicated finance system. 

It's an enlightenment on how to make the systems become more transparent and difficult to manipulation.

As the Bitcoin Genesis Block secret message : 

 **The Times 03/Jan/2009 Chancellor on brink of second bailout for banks.**

This message reveal about [Bailout Banks](https://www.investopedia.com/articles/economics/09/financial-crisis-review.asp) which is a typical for "too-big-to-fail" or centralized/monopoly system.

## What?

Blockchain is an **irreversible** database. Blocks of data/information are chained to together like the image below.

[[/static/blockchain.jpeg|Blockchain diagram]]

In order to modify a block content, it need to update all the previous block which require tremendous effort to recalculate.

However, blockchain itself cannot build a decentralized system. It need a **consensus protocol** defining the "game" rules.

The rules in which all the "players" must follow. There is no exception, no discrimination and no referees/middle-man.

There are a lot of consensus protocols, each protocol offers a difference system characteristic

[[/static/consensus_protocol.png|Consensus protocols]]

The combination of blockchain and consensus protocols is the foundation layer of all blockchain applications.
This foundation layer is fortified by several cryptography techniques and other technologies which could be defensed against cyber attack or hackers.

## How?

### Blockchain irrevesible 

Take Legacy Bitcoin implementaion as an example:

[[/static/chain.png|Chained by trapdoor-function diagram]]

* Trapdoor function is SHA256 (explain below)
* Chain parameter:
    * Previous BlockHash (store the digital fingersprint of the previous block)
        * If Previous Block content is manipulated -> the new BlockHash will violated the old BlockHash stored in next Block
        * In a word, to modified a old Block, it requires to recalculate all blocks after that block.  
    * Nonce ( what make Bitcoin need to mine )
        * it is a random number which guarantees that the block digital fingersprint achieve **Network Diffculty**
    * Network Diffculty is a dynamic parameter setting "game rules".

#### Proof Of Work mining diagram

[[/static/mining.png|Proof Of Work - mining diagram]]

* The game rule is to find a **Nonce** satisfied **Network Diffculty**
* Every miner/worker must accept this rule -> **Decentralized System**

#### Trapdoor function

[[/static/trapdoor_function.png|Trapdoor function diagram]]


* Also called one-way function
* It is easy to calculate ***f(x)*** 
* ***inverse-f(x)*** is impossible to calculate (ideal function)
* In the above example , it requires to bruteforce guessing ***Nonce*** number in digest space ***2^256***
* There is an analogy between ***SHA256 digest space*** and total grains of sand on Earth. 



### Decentralized ledger



## Notes

- (1) asset in blockchain usually refer to digital asset such as tokens. Cardano native token is ADA. Bitcoin native token is BTC. There is an analogy between national currencies and native tokens. The native token is fully/widely used in their Network. 
- (2) "unbreakable" chain could be cracked in the extreme conditions such as 51% attack or split-brain network.