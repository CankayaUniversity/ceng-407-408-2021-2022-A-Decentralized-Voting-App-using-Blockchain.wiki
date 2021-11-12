Hüseyin Şen Kaya, Çağıl Dişbudak, Mustafa Alperen Akkaya, and Buse Zengin

{c1811042, c1711022, c1811003, c1711073}@student.cankaya.edu.tr

Department of Computer Engineering, University of Çankaya

Ankara, Turkey

Nov 12, 2021, version 0.1

# Table of Contents

- [Table of Contents](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#table-of-contents)
- [Abstract](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#abstract)
- [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#introduction)
- [E-Voting vs Traditional Voting](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#e-voting-vs-traditional-voting)
  - [Problems and Solutions of Developing Online Voting Systems](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#problems-and-solutions-of-developing-online-voting-systems)
- [Blockchain](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#blockchain)
  - [How Blockchain Works?](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#how-blockchain-works)
  - [Consensus Algorithms](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#consensus-algorithms)
  - [Proof of Work](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#proof-of-works)
  - [How Secure is Blockchain](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#how-secure-is-blockchain)
- [Voting app with Blockchain](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#voting-app-with-blockchain)
  - [Blockchain - Based Voting](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#blockchain---based-voting)
  - [Blockchain Vulnerability According to Collusion](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#blockchain-vulnerability-according-to-collusion)
  - [Related Works](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#related-works)
    - [Voatz](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#voatz)
    - [Agora Voting](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#agora-voting)
      - [Problems This App Is Trying To Solve](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#problems-this-app-is-trying-to-solve)
      - [Benefits of This App](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#benefits-of-this-app)
      - [Using Technologies](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#using-technologies)
- [Conclusion](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#conclusion)
- [References](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Literature-Review#references)

# Abstract

The purpose of this document is to use the blockchain as a service to implement the e-voting system. It is also to talk about and configure solutions developed to counter the risks of electronic voting. This article focuses on specific risks, anticipates multiple challenges, and offers solutions. Citizens who voted in traditional elections are not sure about the accuracy of the election results lately. For this reason, voters and candidate citizens are not satisfied with the traditional system. While not being sure of its accuracy, it also deciphers transparency and privacy. It also takes a long time to count the votes. It is possible to replace the traditional election system with an easier one. These problems are solved with the e-voting system. The e-voting system provides a more reliable and accurate choice for voters. In this system, blockchain technology is used to ensure the security and data integrity of the votes. Subsequently, thanks to blockchain technology, the announcement time of the votes are considerably reduced. In this article, voting-related information is discussed only to describe and explain the blockchain system. Elaboration of the system can only be elaborated with the concept of "voting". In fact, the system only works if it is known who will vote. It will be used at events such as polls or community elections.

# Introduction

Elections are held to ensure democracy in countries. There are candidates who will represent the country, who will take important steps for the future of the country, and voters who will vote for these candidates. The votes of everyone who voted in these elections play an important role in this direction. Voting should be reliable and transparent, and privacy should be ensured. Afterwards, this process should not take long for a healthy and efficient result. Waiting for a long time brings to mind the idea of manipulating the votes. These manipulation events in paper selections also occur quite frequently. In order to eliminate such problems, it is useful to use votes in online systems.
The e-voting system will facilitate the election process. However, this system should not have any open, privacy and security concerns. Blockchain technology is used to eliminate these concerns. In this way, the e-voting system is developed. Blockchain is a mechanism that will best ensure security, privacy and data integrity for voters. It has many features. The chains in the blockchain cannot be changed and since all the information contained in it is recorded in many places, its accuracy is confirmed. This would be the solution to the over-central problem. Changing the information in a block is not possible because it is noticed by other blocks. Blockchain increases information security as it keeps information in all its blocks. All chains are interconnected. Therefore, all information is kept in the last node. It is sufficient to search only the last node for results. This will greatly reduce the time to wait for the election result.
Electronic voting with blockchain technology is an adequate solution for traditional voting. Regarding the security and privacy of the voters' voting process, the solutions that will prevent the short time in the announcement of the voting result are discussed in this article and presented as follows.

# E-Voting vs Traditional Voting

E-voting is the process of voting for election purposes and determining the result of the votes, with the help of an electronic device or over the internet.
Voting and counting of votes can be done faster and more accurately with e-voting. Also, no one is needed to count the votes in e-voting. Thus, a financial gain is also achieved. One of the benefits of e-voting is that people who can vote but have difficulty in going to polling stations (who are away from the voting center during the election, physically disabled, etc.) can vote easily from their home devices. This way, more people can vote.
Although countries have not used only E-Voting until now, some European countries have allowed voting over the internet as well as voting at the ballot box. With e-voting, heavy traffic that may occur on the election day and traffic accidents that may occur as a result can be prevented. In addition, E-voting is an environmentally friendly system. In the selections made with e-voting, excessive paper usage is also avoided. The most important benefit of e-voting is that it is safe. In this way, extra votes can be avoided by mistake. The votes cast can be tracked instantly. Thus, voting is done more transparently.
Another factor that ensures transparency is the use of open source codes. In this way, anyone who wishes can examine the codes. Confidence in voting also increases. Although e-voting has many benefits, it also has some risks.Make sure that the votes cast go to the right place. For this, the control of an impartial mechanism is necessary.
Another danger is that malicious people can hijack the software. If these people achieve their goals, they can ensure that the election results in the way they want. Or they may cause the selection to be repeated. As you can see, there are advantages and disadvantages to e-voting and classical voting. E-voting will become more common in the future as security problems are minimized.

## Problems and Solutions of Developing Online Voting Systems

There are multiple problems and solutions according to blockchain election systems. Instead of traditional voting, online voting systems must meet certain conditions.
Many e-voting systems are used in different areas. The country leading this system, Estonia, used this system between 2005-2007 [1]. Blockchain system has just started to become widespread. It will come into widespread use in the future. There are many articles that favor voting for blockchain technology [2]. In a vote in [3], the required qualifications in the system are e-mail and name, surname. This is a situation that can be easily hacked. Can vote on behalf of someone else using any e-mail and name and surname information. This method does not guarantee any of the qualities of an e-voting system, such as security, data integrity or confidentiality. In the [4], researchers saw blockchain technology as a solution for such problems. The main point is to ensure the confidentiality of the votes and the reliability of the data by storing it on the chain.
It is also about a solution for a solution with another blockchain [5]. The main goal here is to remove the need for the database. Blockchain technology is used for various fields such as IoT. New approaches have emerged from this field due to the fact that they are different devices and each one processes different data. Another area used is to define a one-time signature for the anonymity of the voting citizen [6]. But the problem here is that the public key will be defined for each candidate in the election, which complicates the signing process for each newly added candidate and increases CPU power. Therefore, the one-time signature system is not dependent on the trust center.

- **Eligibility**

  Only legit people can vote in the online voting process. One of the solutions for this situation is to allow users to vote with the identity card to be defined, but there are some problems with this situation as well. For example, illegal users can be added to this situation.

- **Unreusability**

  Voters are only required to vote once. However, the privacy of the voters must be respected. Like this,it is difficult to ensure both reusability and voter anonymity.

- **Privacy**

  Privacy in online voting means that no one but the voter knows what voters will be cast by another participant. Multiple techniques are used to meet this requirement: blind signatures, homomorphic encryption, and mix-networks.

- **Fairness**

  Fairness is that no one is aware of the votes cast. The votes are encrypted before the voters send the elections and these elections are decrypted after the voting is over. If anyone has any of the keywords required for decryption, the system is not secure.
  Invalid ballot papers must be detected and not taken into account during voting and All valid ballots should be tallied correctly [7].

# Blockchain

Blockchain technology is a solution for the problem of centralization. It’s a system for keeping records like a ledger by everyone, without central authority. Blockchain, which entered our lives with the first cryptocurrency Bitcoin, does not offer editing in old data. Therefore, it works not like traditional databases, but as a digital ledger where transactions are listed one after the other. Many people think that Satoshi Nakamoto, inventor of Bitcoin, created Blockchain technology. Technically, he only created the first real life implementation of it, Bitcoin. In fact, that word blockchain is never even mentioned in Satoshi’s original whitepaper. The closest he comes to saying Blockchain is “chain of blocks”.
Each block contains transaction information and the encrypted hash code of the previous block. Because each block is cryptically linked to the previous one, changing any of them changes all subsequent blocks. This ensures that the data is never changed. [8]

## How Blockchain Works?

As the name suggests, data in the blockchain is stored in blocks. Networked computers, called miners, bring together the processed data, archive and block them in accordance with encryption standards. The data of all transactions is eventually converted into a hash function.
To give an example from the Bitcoin network, the encryption system called SHA-256 is used to create a hash function. SHA-256 standard, whether the input data consists of a single letter or a novel of hundreds of pages in length, it always provides an output of 64 hexadecimal characters.
Blocks and encryption information are checked by volunteer participants named “node” who support the network. If enough confirmations are received, the block is added to the chain. An imaginary chain is formed by sequential listing of blocks connected to each other with special ciphers.[8]

## Consensus Algorithms

Consensus algorithms are algorithms in computer science that allow consensus to be reached on a given data, distributed processes or systems. In these algorithms, systems or processes do not need to be reliable in order for them to be compromised. For this reason, consensus algorithms are used to ensure the mutual trust-free nature of the blockchain. For example Bitcoin uses Proof of Work. [9]

## Proof of Works

The method in which the computer proves that it has worked for a specified job is called Proof-of-Work (PoW). Proof-of-work is simply like solving a puzzle that requires a lot of processing power or effort. Although the puzzle is difficult, the solution is easy to verify. If we take the PoW algorithm used in the Bitcoin network as an example, miners are asked to generate the hash code of the transactions that take place in SHA-256 format. Since it is extremely easy to do this operation under normal conditions, a condition such as "Let such a hash code be formed that there are 'n' zeros at the beginning" is set. Miners make many attempts to find the random number called "nonce" in order to generate the specified number of zeros at the beginning of the hash code. They continue this process with a method called brute force, by trying again and again until they find the right result. The first miner to find the correct "nonce" number and get the specified number of zeros at the beginning of the hash code reaches its goal. [9]

## How Secure is Blockchain

Of course, it's not just the encrypted blocks that make blockchain special. Thanks to the distributed network, the level of security increases many times compared to central databases. In case of inconsistency in the stored data, the data in the majority of the computers in the network is considered valid. Thus, a strong defense mechanism is formed against changes in data by malicious people. To give an example from the Bitcoin network for easy understanding, malicious people need to take over more than half of the network in order to make changes to the recorded data. To implement this method, called 51% attack (Attack 51%), astronomical computing power is needed. For a person or institution to have such processing power, all Bitcoin miners in the world would have to single-handedly control more than half of their hardware.

# Voting app with Blockchain

## Blockchain - Based Voting

Blockchain is evaluated as the best alternative to traditional voting in terms of security, privacy, accuracy, consistency and speed. If a voting chain is designed in a voting with a large number of participants, the level of security should be high. The first thing to be taken care of is people. Intervention should not be allowed. The solution to be realized should be designed in such a way that there is no human intervention. For this reason, it is imperative that all nodes in the chains in the blockchain are closed. Entries where the vote is invalid will not be considered. In such a system, stealing or changing votes will be prevented.
The other problem is hackers. To fix this problem, it is necessary to enter the system as a citizen. Each voter has only one right to vote. This way votes will be guaranteed. When the vote is cast, the system is informed by the institution (government) that received the vote. And the system marks that the voter is exercising his right to vote. Since a vote is cast once, a second vote is not authorized. Therefore, no outside intervention can be made.

## Blockchain Vulnerability According to Collusion

Organizations that are partners in the multi-owner blockchain system, which is one of the methods used in blockchain technology, are aware of which votes will be added to which blockchain chain. In this process, certain owners come together to form a subset of co-owners. This can result in theft when cooperated. Such transactions are irreversible as there is no central authority and they do not have any enforcement power other than the agreement of the co-owners.
In the single-owner chain system, different organizations in the same system decide by agreement which vote will be transferred to which blockchain chain.If a malicious action from the organizations controlling the voting system gains access to all blockchain servers, the system is vulnerable, from the inside or outside. It has more disadvantages than multi-owner blockchain.
As a solution to these, consensus should be achieved for each ballot in the multi-owner blockchain system. The final votes in the chain will be the basis for the actual votes. Co-owner organizations must agree on the ballot to avoid false winners.

## Related Works

- ### **Voatz**

  Voatz blockchain based voting platform. Voatz has App-based mobile voting platforms. The Voatz app partners with other companies to authenticate. It uses facial recognition technology for authentication and then maps it to the phone with the security PIN or biometric key. This protects voter privacy and data is never stored or shared. [10]

- ### **Agora Voting**

  Agora is a blockchain based application where anyone can vote securely and easily from any electronic device. [11]

  - #### _Problems This App Is Trying To Solve_
    - Inadequate secure voting practices,
    - Too much money spent on ballot papers,
    - It takes a long time to announce the results,
    - Difficulty of access to voting centers,
    - Voting-related violence
      \
      &nbsp;
  - ####  _Benefits of This App_
    - The votes cast cannot be changed by another person.
    - Every voter can access the voting results in a transparent manner.
    - Votes cast by voters are confidential.
    - Voter turnout becomes easier.
    - The cost of voting is reduced.
    - Violence related to voting is prevented.
      \
      &nbsp;
  - #### _Using Technologies_
    - Skipchain
    - Cotena
    - Valeda

Other blockchain-based voting apps: Citizens Foundation, eBallot, Scytl, Democracy Earth Foundation, Coalichain, Luxoft, Polys, DemocracyOS. [12]

# Conclusion

In order to ensure democracy, elections must be reliable and transparent. At the same time, voters must also trust the system. The fact that these requirements are met in the paper-based traditional system is the source of these concerns. For a more reliable and faster voting, e-voting system should be used. Blockchain technology is used in this system. It also provides for collecting votes, keeping records and verifying identities. In this way, the proposed blockchain mechanism creates a strong e-voting system ground.

# References

[1] A. Barnes, C. Brake, and T. Perry, “Digital Voting with the use of Blockchain Technology,” Available: https://www.economist.com/sites/default/files/plymouth.pdf [Nov. 20, 2018]

[2] A. Barnes, C. Brake, and T. Perry, “Digital Voting with the use of Blockchain Technology,” Available: https://www.economist.com/sites/default/files/plymouth.pdf [Nov. 20, 2018]

[3] M. Pawlak, A. Poniszewska-Marańda and N. Kryvinska, "Towards the intelligent agents for blockchain e-voting system," Procedia Computer Science, vol. 141, pp. 239-246, 2018.

[4] P. Tarasov and H. Tewari, "The Future of E-voting," IADIS International Journal on Computer Science and Information Systems, vol. 12, no. 2, pp. 148-165.

[5] R. Hanifatunnisa and B. Rahardjo, "Blockchain based e-voting recording system design," 2017 11th International Conference on Telecommunication Systems Services and Applications (TSSA), Lombok, 2017, pp. 1-6.

[6] A. Reyna, C. Martín, J. Chen, E. Soler and M. Díaz, "On blockchain and its integration with IoT. Challenges and opportunities", Future Generation Computer Systems,vol. 88, pp. 173-190, 2018.

[7] usvotefoundation. U.S. Vote Foundation: https://www.usvotefoundation.org/blockchain-voting-is-not-a-security-strategy, received from. (Kyle, 2021)

[8] Enver, H. (2018, 7 13). The Ultimate Blockchain Technology Guide: A Revolution To Change The World. 101Blockchains: https://101blockchains.com/ultimate-blockchain-technology-guide#what_is_blockchain_tech, received from

[9] Hay, S. (21, 1 14). What is Blockchain Technology. Bitcoins: https://99bitcoins.com/what-is-blockchain/ ,received from

[10] Voatz. Security is our top priority. Voatz: https://voatz.com/security-and-technology/

[11] Agora. (2017). What is Agora. Agora: https://www.agora.vote/about

[12] Kyle, W. (2021, 10 21). Could Blockchain Help the Growth of Online Voting? Impakter: https://impakter.com/blockchain-online-voting/ ,received from
