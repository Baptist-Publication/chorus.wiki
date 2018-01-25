# Chorus

## Abstract

Various types of blockchain projects have come into existence continuously since the launch of Bitcoin, which have made contributions to the technology. While people believe that blockchains are supposed to relieve data isolation and accelerate cooperation, blockchains are in fact gradually becoming enormous isolated data silos with no credible connections between one another. For this reason, we expect to launch a unique blockchain project to solve this problem. 

We have researched preeminent projects with similar objects with us, such as Polkadot and Cosmos and managed to absorb their essence. Then we figured out that the blockchain router technology of ZhongAn Technology should be our direction of the attempt. Through contact and communication with the team, we decided to realize our goal base on blockchain router technology.

We made a bold hypothesis: we offer a basic blockchain network as the main chain, blockchain projects with diverse forms and objects connect to the main chain on the basis of main chain’s basic agreement. The sub-chains realize credible connections through the main chain. The blueprint is similar to a chorus. Different sub-chains are like different parts. Every singer can make a contribution to singing a wonderful song together in adept ways. This is where our project name, “Chorus”, comes from. 

There is no doubt that Chorus resides in the open source community, learning from extraordinary projects for algorithms and codes. It is an ideal pattern to leverage the open source community and in return, make our project open source. In Chorus, we reference codes from ZhongAn Technology’s Annchain project and some Tendermint algorithms. Thanks to their efforts, Chorus went online smoothly.

As a blockchain project, for sure developers care about the design schema of Chorus.

#### Consensus Algorithm

The consensus model Chorus adopts is "PoS + PBFT". The network participants join the next election of the validators by staking their tokens. Chorus will hold such election every certain number of blocks. During the election, participants gain voting power according to the number of tokens they staked. After the election, the newly-elected validators generate new blocks via the PBFT consensus mechanism. Every time a block is successfully generated, the proposer receives tokens as a reward. 

#### Smart Contract

Chorus only provides the basic protocol while the sub-chain will implement the smart contract and application. We have implemented a sub-chain which supports Ethereum Virtual Machine. We will launch it as a part of the Chorus network in the near future. It is also said that iKhofi, a smart contract engine developed by ZhongAn Technology, will become open source. And we are planning to implement a sub-chain correspondingly. To summarize, it is not Chorus’s first priority to implement detailed business logic directly. Instead, Chorus aims to bridge different blockchains together.

#### Development language

Golang is our primary development language. We are also developing Java/Kotlin version nodes. In the future, clients in these two languages are primarily recommended by the team. Any developer interested in this project can join the development community with your preferred language. 

#### Promotion Plan

The iteration period of our plan is two weeks, and every two weeks we will provide a new version of the client.
Chorus has realized the most basic function of a blockchain, but there is still a long way to go to achieve the goal. We have planned several milestones in 2018:

- The main chain network officially launches; (2018.01.23 completed)
- Network opens to all nodes. Anyone can become a validator;
- An official introduction of chain routing protocol, sub-chains are open to join up;
- An introduction to sub-chain supporting Ethereum Virtual Machine;
- An introduction to storage-oriented sub-chain to solve the capacity problem in other sub-chains.

Meanwhile, we will also provide complete technical specifications and various documents for Chorus in the near future for the reference of interested friends.
