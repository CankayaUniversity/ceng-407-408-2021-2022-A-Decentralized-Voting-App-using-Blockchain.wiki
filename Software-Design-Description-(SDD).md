# Contents

- 1\. [INTRODUCTION.](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#1-introduction)
  - 1.1 [Purpose](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#11-purpose)
  - 1.2 [Scope](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#12-scope)
  - 1.3 [Overview](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#13-overview)
  - 1.4 [Definitions and Acronyms](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#14-definitions-and-acronyms)
- 2\. [SYSTEM OVERVIEW](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#2-system-overview)
- 3\. [SYSTEM DESIGN](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#3-system-design)
  - 3.1 [Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#31-use-case-diagram)
  - 3.2 [Architecture Design of DVS](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#32-architecture-design-of-dvs)
    - 3.2.1 [RegisterRecord](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#321-registerrecord)
    - 3.2.2 [ApproveVoter](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#322-approvevoter)
    - 3.2.3 [CreateCandidateAccount](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#323-createcandidateaccount)
    - 3.2.4 [LogInOut](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#324-loginout)
    - 3.2.5 [Voting](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#325-voting)
    - 3.2.6 [CurrentVote](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#326-currentvote)
    - 3.2.7 [RemainingTime](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#327-remainingtime)
    - 3.2.8 [CountingVotes](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#328-countingvotes)
    - 3.2.9 [ElectionResult](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#329-electionresult)
  - 3.3 [Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#33-class-diagram)
  - 3.4 [Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#34-activity-diagram)
- 4\. [USER INTERFACE DESIGN](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#4-user-interface-design)
  - 4.1 [DVS Homepage](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#41-dvs-home-page)
  - 4.2 [DVS Login-Sign Up-Contact](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#42-dvs-login-sign-up-contact)
  - 4.3 [DVS Voting Page](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#43-dvs-voting-page)
  - 4.4 [DVS Election Result Page](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-A-Decentralized-Voting-App-using-Blockchain/wiki/Software-Design-Description-(SDD)#44-dvs-election-result-page)
- [REFERENCES]()

# 1 INTRODUCTION

## 1.1 Purpose

This software design disclosure document explains the design details of the system that
uses the blockchain as a service to implement the e-voting system. This document details and
configures the operation and design of the system. This document focuses on specific risks,
anticipates multiple challenges, and aims to deliver solutions by designing.
The target audience is the candidate or voters who will participate for any vote. The
important point in the electronic voting system is the security and accuracy of the votes cast.
The system is blockchain-based to ensure accuracy. After all, the security in the system is that
the users' accounts are also provided with high reliability by voting. Our goal in the project is
to create an environment that is faster, more precise, fair, and at the same time safe and
accurate for users who will benefit from the system rather than traditional voting.
The system first obliges the user to create and secure an account in order to benefit from
the system. The system has a more understandable interface design so that the user can vote
more confidently and to clarify the game, and then the voter is informed about who and how
they will vote. The system records the user's vote, defines a vote for each user, and the system
counts the recorded results. If a voting chain is designed in a vote with many participants, the
level of security is high. Therefore, it becomes mandatory for all nodes in the blockchain to be
closed. Entries with invalid voting will not be considered. In such a system, theft or alteration
of votes will be prevented. After the voter casts a vote, the system marks the voter's right to
vote. Since one vote is cast once, a second vote is not taken. For this reason, no outside
intervention can be made and security is ensured.

## 1.2 Scope

This document contains a full description of the 'Voting System using Blockchain' design.
Blockchain can be defined as a blockchain of digital data stored in a public database
stacked together. This creates the public ledger. In other words, the public ledger represents
all the data on the blockchain. The disadvantages of decentralized systems can be overcome
by using blockchain. Few approaches of Ethereum blockchain include decentralization,
immutability, transparency. We chose the Ethereum blockchain because so many applications
are developed with Ethereum and open sources are so common [1].
The Ethereum blockchain allows us to execute code with the Ethereum Virtual Machine
(EVM) on the blockchain with a smart contract . Smart contracts are where all the business
logic of our application lives. This is where we will actually code the decentralized part of our
application. Smart contracts are responsible for executing business logic as well as reading
and writing data to the blockchain. Smart contracts are written in a programming language
called Solidity, which is very similar to Javascript. The main reason we chose Solidity is that
our group has experience in Javascript. Our app will have a front-end appointment with
HTML, CSS and Javascript. This client will be equipped with a back-end server, connected to
an Ethereum blockchain that we will establish. At this very moment, it will go into the bag called MetaMask. With our personal MetaMask account, we will be able to connect to our
local Ethereum block and interact with our smart contract. We will code all the business logic
related to our dApp in an Election contract with the Solidity
programming language. We will implement this smart contract on our native Ethereum
blockchain and prepare the plan for accounts to start voting.

## 1.3 Overview

The first part is the part that explains the purpose and content of the project. In addition,
this section includes definitions and abbreviations of terms used in the project.
The architectural structure of the system is explained in the second part. The contents of
the database tables are explained in this section.
The DFD used to model which software flow of the system is shown in the third section.
Class diagram, Use Case diagram, and activity diagram are found here. Function properties of
all pages: Name, Type, Description, Resources, Operations are in this section.
The interface design of the pages and their interactions with each other are shown in the
fourth section.

## 1.4 Definitions and Acronyms

| TERM     | DEFINITION                   |
| -------- | ---------------------------- |
| DVS      | Decentralized Voting System  |
| EC       | Election Candidate           |
| Ganache  | Personal Ethereum Blockchain |
| Truffle  | Development Environment      |
| MetaMask | Cryptocurrency Wallet        |
| Ethereum | Blockchain                   |

# 2 SYSTEM OVERVIEW

- ### 2.1.1 User Characteristics

Decentralized Voting System is a voting system using blockchain technology on the online
platform. In the design, the Decentralized Voting System database is located on the
department server and the Decentralized Voting System database will hold the information to
be created and accessed. There are nine Record Tables to keep this information in the
database. These:

1. Voter Registration: The ID/ and password required for registration can be kept.
2. ConfirmVoter: User account information is verified by the admin.
3. CreateCandidateAccount : Creates a candidate profile to be a candidate for manager
   selection.
4. LogInOut: will do the job to log in and out of the system.
5. Voting : Voting is convenient with the voting function.
6. CurrentVote: The current state of the votes is processed from this function.
7. Remaining Time: Election is continued until the end of the voting.
8. CountingVotes: Votes are calculated by the system.
9. ElectionResult : The user displays the voting at the end of the election thanks to the
   “Result” button.
   On the Decentralized Voting System homepage, there are Login, Register items needed
   with the system. Login to the system is done on the Login page, and registration is done on
   the Register page. In the system, the entire flow of events takes place on the Voting page,
   where the user can directly select the voting. The information provided by the CurrentVote,
   RemainingTime, CountingVotes functions can be accessed from the ready page where the
   Voting function is located. Each of these pages is closed in the system for each user before
   they are registered to the system. After the users complete the registration and login process in
   order, the voting step becomes active and provides access to the information.
   All pages and functions in the system are explained in detail in the System Design section.

# 3 SYSTEM DESIGN

## 3.1 Use Case Diagram

![useCaseDiagram](https://user-images.githubusercontent.com/47068465/147838476-435387b0-9088-4fd2-a584-49e9ebb9ad64.jpg)

## 3.2 Architecture Design of DVS

- ### 3.2.1 RegisterRecord

Name : Register Record Page

Description : This is the page where users will be registered when they login to the web page.

Inputs : ID/mail and password

Operations:

- Name: Register()
- Pre-condition : Connected to site
- Post-condition : If the admin approves the registration order of the user, it is registered to the system.

Flow of Events:

1. Voters enters the system
2. S/He clicks the “register now” button
3. S/He fills the application form
4. S/He clicks the “register” button

- ### 3.2.2 ApproveVoter

  Name : Approve Page

  Description : Admin checks whether the voter’s information is correct or not.

  Inputs : None

  Operations:

  - Name: Approve()
  - Pre-condition : The user has applied to register in the system.
  - Post-condition : The registration of the user takes place.
  - Flow of Events:

    - 1. Admin checks the information of the applicant from the list.
      - a. If the given information is correct
        - i. Admin approves the form
        - ii. Admin generates the new online account
        - iii. Admin generates password for the voter
    - b. If the given information wrong
      - i. Admin send mail to voter for the wrong information

- ### 3.2.3 CreateCandidateAccount

  Name : CreateCandidateAccount Page

  Description : Admin creates all election candidates new accounts.

  Inputs : Candidates’ information (ID/mail and password)

  Operations:

  - Name: Create()
  - Pre-condition : The candidate is registered in the system.
  - Post-condition : Admin creates a profile for users who are candidates for election. The user is registered in the system as a candidate.

  Flow of Events:

  1. Admin clicks “Create Candidate” from the nav bar.
  2. Admin creates a new form for every candidate.
  3. Admin fills the form according to candidate’s information.
  4. Admin clicks the “Create” button.
  5. System will create an account and password that will be School ID Number.

- ### 3.2.4 LogInOut

  Name : LogInOut Page

  Description : Users enter the system.

  Inputs :

  - Voters: ID/Mail and password
  - EC: ID/Mail and password
  - Admin ID and password

  Operations:

  - Name: LogIn(), LogOut()
  - Pre-condition : The candidate is registered in the system.
  - Post-condition : The user can log in/out the system. User has the right to look at the elections and vote on the DVS website.

  Flow of Events:

  1. User click “LogIn” button and enter id and password
     - A. If the id and password is valid, user logs into the system.
     - B. If the id and password is not valid, screen will give an error message.
  2. User click “LogOut” button
     - A. The login screen open

- ### 3.2.5 Voting

  Name : Voting

  Description : The person who is supported in the election is voted.

  Inputs : Candidate list.

  Operations:

  - Name: Vote()
  - Pre-condition : The candidate is registered in the system.
  - Post-condition : Voting takes place.

  Flow of Events:

  1.  Votes for one of the candidates listed on the screen.
  2.  After completing the game, s/he presses the “Confirm” button.

- ### 3.2.6 CurrentVote

  Name : CurrentVote

  Description : See instant voting results.

  Operations:

  - Pre-condition : The candidate is registered in the system.
  - Post-condition : When the Current vote option is clicked, how many votes each candidate received is displayed

  Outputs: Total votes cast so far Number of votes received by candidates

- ### 3.2.7 RemainingTime

  Name : RemainingTime

  Description : See how long until the voting ends

  Inputs : Voting start and end times.

  Operations:

  - Name: Time()
  - Pre-condition : The candidate is registered in the system.
  - Post-condition : The counter decreases according to the end time of the voting. Outputs: Time to end of voting

- ### 3.2.8 CountingVotes

  Name : CountingVotes

  Description : It is the counting of all the votes used until the end of the election to determine
  the election result.

  Inputs : Votes Cast

  Operations:

  - Name: Vote()
  - Pre-condition : The candidate is registered in the system. Users have voted.
  - Post-condition : Counting of votes is completed. Announced by admin.

  Flow of Events:

  - 1. All votes cast until the end of the election period are counted.

- ### 3.2.9 ElectionResult

  Name : ElectionResult

  Description : Voters can see the result of the election.

  Inputs : None

  Operations:

  - Name : Result()
  - Pre-condition : The candidate is registered in the system. Users have voted.
  - Post-condition : The election result has been published. It is announced to users.

  Flow of Events:

  - 1. S/He clicks the on “result” button.
  - 2. The system will display the result of the election via graph.

## 3.3 Class Diagram

![classDiagram](https://user-images.githubusercontent.com/47068465/147838486-9c6e8aba-b549-4c50-8b7f-ee43b6550d05.jpg)
As shown in Figure 2, the diagram symbolizes the connection between the systems in the
DVS project. The Admin class assumes the role of administrator in the system and is
responsible for managing the profiles of other voters and candidate users who will benefit
from the system. It also enables the election to be voted to be created through the system.
Voter and candidate classes are responsible for the voting function in the election. In the
system, a wallet is also created in the voter class thanks to MetaMask. This process is
explained in detail under the Scope heading. The CastVote class handles how the votes cast
by candidates and voters are recorded and created in the system. Votes are recorded in the
system using the IDs and Time parameters assigned to each of the candidates and voters. This
class is actually related to the SmartContract class from which the actual votes are generated.
The class responsible for reading and writing data to the blockchain is connected with the
Ethereum class. The Ethereum class creates blocks and makes room for votes to be received.
In this way, the voting process is ready for users. The Server class, on the other hand,
provides the management of the counting processes of the votes by keeping and using the user
information, the remaining time in the voting process and the votes given in the system and
has a connection with the Result class. The Result class is responsible for managing the
announcement of votes using the server class.

## 3.4 Activity Diagram

![activityDiagram](https://user-images.githubusercontent.com/47068465/147838493-f304e22e-e088-42c0-8242-49756529a0f9.jpg)
Figure 3 shows how scenario creation works as an activity diagram. In the first step, the
voter registers to the system. The information entered by the users is saved on the server.
Another step is to create the MetaMask wallet, through which the user will vote, and a
blockchain is created for each user, thanks to MetaMask. In this way, an environment is
created for recording the votes cast. As shown in the fifth step, the administrator responsible
for system Admin logs into the system. Creates the Election Interface. In the sixth step, it
starts the voting and activates the election interface. The user then logs in and is directed to
the Election Interface platform to vote. The user votes. His vote is added to the ethereum
blockchain. Finally, in the ninth step, voting counting is done by the system. The result of the
election is announced by the admin.

# 4 USER INTERFACE DESIGN

## 4.1 DVS Home Page
![dvsHomePage1](https://user-images.githubusercontent.com/47068465/147838500-cb9d467d-09c1-4bc1-9ed2-ac4041ff8dfe.jpg)
![dvsHomePage2](https://user-images.githubusercontent.com/47068465/147838502-fc20ede6-ec6a-450c-813e-a4d03e5e5bf2.jpg)  ![DVS Home Page 2]()

## 4.2 DVS Login-Sign Up-Contact
![dvsLogin](https://user-images.githubusercontent.com/47068465/147838519-80171e15-840f-47bc-98a6-0e29a70bf939.jpg)
Login, Sign Up and Contact options are available on the home page of our Online Voting
site. When the Login option is clicked, the user logs into the system by entering their
Metamask information, user name and password. When the Sign Up option is clicked, it is
registered with the Metamask account. When the Contact option is clicked, the admin's
information is accessed in order to contact the system admin.

## 4.3 DVS Voting Page
![dvsVotingPage](https://user-images.githubusercontent.com/47068465/147838520-fa6f152f-1d23-4529-9e5f-baae5c327e69.jpg)
Another page is the voting page. At this stage, click on the 'vote' box under the candidate
to be selected. Since the votes cast cannot be withdrawn, there will be no return to this page.

## 4.4 DVS Election Result Page
![dvsElectionResultPage](https://user-images.githubusercontent.com/47068465/147838521-e17c7913-8674-4793-9764-d0d8609a0c1b.jpg)
On this page, where the election results will be announced, the candidate with the most
votes is displayed with their information.

# REFERENCES

[1] Ethereum, «Ethereum,» 23 Dec 2021. [Online]. Available: https://ethereum.org/en/what-isethereum/. [Accessed: 29 Dec 2021].
