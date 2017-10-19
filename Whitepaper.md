**Introduction**
SonicEther is the first decentralized smart contract security-audit platform, designed to
systematically find vulnerabilities in smart contracts. These vulnerabilities threaten the
long-term adoption of blockchain technology and cryptocurrencies. We believe that issues of
usability and trust of these emergent technologies cannot be strengthened without first
addressing security, and that the alternative outcome will lead to the “wild west” of digital crime.
The SonicEther (XSE) platform is based on blockchain technology for decentralized consensus
that maintains a ledger and a history of security audits and reports. The reports are generated
whenever an audit of a smart contract is requested. The SonicEther network (SEN) is made up
of verifier nodes that perform the security audits and store the results in the decentralized
database.

**The Problem**
Blockchain technology is designed to solve a number of well-known weaknesses of the internet.
In Blockchain Revolution, Tapscott notes that by requiring all participants to use cryptography,
the consequences of reckless behaviour are limited to the individual who behaves recklessly, and
that this redirection of responsibility potentially solves wide-ranging problems ranging from
hacking to spam.
While this idealistic view of blockchain technology is popular among enthusiasts, maintaining
this view requires ignoring the increasing number of high profile exploitations of security
vulnerabilities in smart contracts. The unfortunate reality is this: once participants are able to
deploy and execute arbitrary computer code where cryptography no longer comes to the rescue,
all of the usual weaknesses introduced by human error are ripe for exploitation.

**Overview of the XSE**
SonicEther intervenes by providing a critical piece of infrastructure for trust: a decentralized
security platform for smart contracts​. Whereas all participants have previously been
required to use cryptography for protecting their digital assets, all software developers will now
be asked to submit their code through an automated security audit and crowdsourced bounty
system via independent verifiers. The security audits are mechanized, precise, and generate
public security reports, serving as a kind of firewall for the blockchain.
For the non-expert and expert user alike, trust becomes increasingly quantifiable; one need only
evaluate a smart contract’s security report via qsscan.io and observe whether or not it meets
their expectations. This functionality ensures that whenever projects update their code,
end-users are able to re-verify that no known vulnerabilities were introduced by the changes.
The platform rewards verifier-nodes in exchange for running security audits.
SonicEther ensures that all audited smart contracts conform to a security
standard​. There are thousands of new projects being released, and SonicEther’s primary goal
is to protect user funds from hacks. Although there are no absolute guarantees that a smart
contract will be free of all possible vulnerabilities, we can at least rule out the most commonly
known ones and provide users with a detailed security report. This report enables the developer
to correct problems prior to deployment and, once deployed, the report is forever linked to the
smart contract. When the developer puts a large enough bounty on the smart contract, the
platform crowdsources black/white hat hackers (independent verifiers) to perform human code
audits in order to compete for the token bounty.

**Why create a decentralized security platform?**
One could argue that it is not necessary to build a decentralized security platform. Why not
simply have a developer run checks and verify security properties on his own? Or, better yet,
why not hire a trusted consultant whose credentials inspire confidence and whose reputation is
on the line? Although these are reasonable and complementary ideas, we think this goes against
the very principles upon which the blockchain is intended; both options require placing trust in
a third-party, which is the antithesis of the decentralized ideal. Instead, we are automating
security audits as well as harnessing human intelligence and ensuring that the results are
verified by decentralized consensus.
How we improve the blockchain infrastructure
We improve the blockchain infrastructure by implementing a decentralized security protocol.
Our security library automates certain security checks and verifies properties, and does so in a
trustless manner. Our approach offers the following two core advantages.

1. The decentralized design allows end-users to directly verify programs without
relying​ ​on​ ​reputation
The most important contribution of blockchain technology is the decentralization of trust based
on incentive. Verified smart contracts are tagged with the version of the security library used by
the verifier and a security report is published. Independent verifiers are incentivized to scan the network for uncaught vulnerabilities, and developers are responsible to address vulnerabilities
when they are found.

2. We incentivize miners by making the verification and certification of smart
contracts​ ​part​ ​of​ ​the​ ​mathematical​ ​problem​ ​that​ ​a​ ​miner​ ​needs​ ​to​ ​solve
In a blockchain architecture, “miners” are participating entities that try to add transactions to
the chain. In the XSE, miners are called verifiers. A verifier needs to solve a mathematical
problem to add a new block of transactions to the open ledger. This problem is hard to solve, but
verifying the correctness of a proposed solution by a verifier is very easy. At the same time, the
hardness of the problem and the bounty for solving it makes verifiers honest and discourages
them from cheating. Our approach is to make the verification and certification of smart
contracts a part of the mathematical problem that a miner needs to solve. A verifier that certifies
a contract produces a proof that is easily verifiable and in turn, s/he is awarded a bounty. In case
a verifier finds a violation of security goals by a contract, s/he produces a counterexample that is
a witness to the violation and the entity that has created the contract pays a bounty fee to the
first verifier to do so.

**How we improve the developer’s process**
Well-intentioned software developers need help to produce better code. As pointed out by Luu et
al. , there is a semantic gap rooted in a misunderstanding of how code executes in the blockchain; consequently, there is a pressing need for better tools that can assist the developer in capturing vulnerabilities prior to deployment. The current way developers test code, manually, via open source code reviews and unit tests (if they are diligent), is not sufficient to meet the needs of blockchain technology, which ideally offers perfect security. All of the above methods are really manual methods that allow for human error. There is a need for tools that
offer as seamless and automatic an experience as possible, while minimizing the chance of
serious vulnerabilities slipping through the cracks.

**SonicEther, by example**
The utility of XSE is best illustrated by example. Suppose a developer plans to deploy a smart
contract written in Solidity on Ethereum. There is substantial risk when writing code that
accesses a monetary system, and the developer must be careful to ensure that no funds are lost
due to vulnerabilities.

In order to minimize risk, the developer submits his code for a security audit, and calls the
auditing function directly from his wallet sending a XSE token bounty to the SEN network.
Depending on the security needs of the program, the developer can decide how much bounty to
send. Then, the SEN broadcasts the audit request and verifiers immediately perform a set of
security checks in order to earn the bounty. Upon consensus, the network publishes a security
report that summarizes the results. The report classifies issues based on a severity system from
1–10; a 1 is a minor warning, a 10 is a major vulnerability. From that point on, if a serious
vulnerability is not immediately detected, the bounty remains until the specified time has
elapsed. At the end of the time period, the bounty is returned to the developer who requested the
audit.

When requesting an audit, the developer can choose either a public or private security report.
Private reports are encrypted using the public key of the smart contract and can be decrypted by
the owner/developer. The developer and the public can access a web portal called qsscan.io to
review any security report. By using seamless cryptographic hashing, security reports viewed by
the public exactly match the audited source code to prevent manipulation of report results.
A developer can perform security audits on a local machine prior to issuing a public audit, but
may find that the computational overhead is too high. Verifier nodes in the SEN are likely to have
greater computational capacity in terms of memory and processing cores than the average
developer’s machine. In the same way, by aggregating the power of human hackers with a large
bounty, the project is able to greatly surpass the coverage of a standard code review. Once the
code is ready for deployment, the developer is ultimately motivated to produce a public security
report in order to give users the reassurance that a decentralized security audit was performed.
When a security report identifies issues found within a smart contract, the developer can
publicly annotate the report with feedback. This gives developers the power to indicate
false-positives in the report, and the community can validate the annotations.
SonicEther does not guarantee 100% that the source code is flawless, but it provides a much
higher degree of assurance that the code is secure using both automated and crowdsourcing
methods. The SonicEther team commits to continuously engaging in research and
development, making regular improvements to the security library. When there are new
releases, developers can re-audit their smart contracts, demonstrating their commitment to
securing code and increasing public confidence.


**Team and objectives**
Our team has devoted their careers to helping developers produce more reliable code,
representing years of combined research and experience in the discipline of software
verification. The opportunity to apply these expertise towards the next generation of the digital
revolution is extremely exciting for everyone involved. There is a clear and urgent need for more
secure code.

We believe that automated security audits will help developers to deploy provably better code
that the public can trust without having to write formal specifications that contain more lines of
code than the program itself. Our aim is to automate checks and property verification as much
as possible. Each of these objectives should contribute to a healthier blockchain ecosystem. We
are excited to be distinguishing our project by addressing an infrastructural-level problem.
The remainder of this proposal details why a decentralized security platform is a necessary
technological advancement, and provides a high-level architecture of the platform.

**Why we should be concerned about smart contracts**
There is increasing evidence that a troubling percentage, perhaps greater than 40 percent, of
Ethereum smart contracts are vulnerable. It would be difficult to conclude that the remaining
smart contracts are safe because they may contain as yet unidentified vulnerabilities. This is not
a knock on Ethereum, as it is reasonable to assume that any platform that enables the execution
of arbitrary code that accesses the monetary system is at serious risk. The onus is clearly on the
developer to “get it right.”

**The DAO and others**
***Code is law. Or so they say.***

On June 17, 2016, what is now referred to as The DAO has since become synonymous with
perhaps one of the greatest would-be heists of modern times. To the tune of $55 million, an
Ether thief discovered a bug in a smart contract that allowed repeated ATM-like withdrawals.
There was no eject button, and once a smart contract is deployed, there’s no turning back. To the
attacker’s delight, smart contracts are immutable and publically available for the unscrupulous
to study and exploit.
Of course, what followed was the (in)famous and controversial Ethereum hard fork, intended to
correct the apparent wrong-doing of the attacker. Perhaps, to the outsider, it’s surprising that
the hard fork would be controversial; after all, who could condone the actions of the world’s
greatest thief? But, therein lies the problem: if, in fact, code is law, then should it not be
respected for how it was written? Although the developer of the smart contract undoubtedly did
not intend to offer an ATM service, the code itself, as written, most certainly did permit this
behaviour. If code is law, then the code and the law permitted the theft and there was no
wrongdoing.
Whatever your thoughts are on the code is law question, in our view one thing is certain: never
assume that a smart contract is safe. So long as code has access to a monetary system, and so
long as human beings want to make money, then no code is ever truly safe. All we can really do
is minimize the risk, and even better is when we can provably eliminate certain types of
vulnerabilities that are well-known to be exploitable and damaging. While it is true that there
does not exist any fully automated solution that can, without a shadow of a doubt, catch all
possible bugs in a computer program, we can confidently state that the risk can be greatly
minimized. In fact, one could argue that any bug worth finding will tend to be found, and those
that are not will tend to not matter.
Still, were there only one incident -- however damaging it was -- then perhaps our worries would
be out of proportion. The occasional theft could be absorbed as a kind of nuisance tax, and not
necessarily perceived as a catastrophe. (Ho hum another theft. It happens.) Unfortunately,
there is no such thing as bug insurance (not yet) and faulty code, when it surfaces, can indeed be
catastrophic. Beyond that, it’s simply impractical for there to be a hard fork whenever there is a
theft.

Of course, finding a bug isn’t easy. Even if the bug could self-identify, it would be difficult for an
automated solution to be absolutely certain without somehow understanding the original
intentions behind the code. Sometimes what looks like a bug is actually a feature! What can we
do?

Our response: learn and keep learning. Identify patterns and classes of vulnerabilities. Use
established techniques and improve them when necessary. Wrap this all up and make it a part of
a security library whose outputs are verified by decentralized consensus. Incentivize
contributors, and harness both the power of white and black hat hackers to assist in the effort.
Reward them when they succeed. Keep developers accountable.
Recent studies
The full extent to which security vulnerabilities plague smart contracts is unknown; however,
recent studies make it abundantly clear that there really is a plague. Below, we summarize a short selection of research papers that characterize some of the most serious vulnerabilities,
some of which highlight just how easy it is for developers to unknowingly make mistakes.

**Advancing the blockchain infrastructure**
We propose decentralized security audits as a means to inhibit the deployment of vulnerable
smart contracts. With the emergence of platforms like Ethereum, a new model for building
scalable distributed open-sourced applications has emerged that allows arbitrary smart contract
code to be executed without sufficient safeguards in place.
Decentralized Verification
Our decentralized platform for verification rewards participants who provide compute resources
for the purpose of running checks on smart contracts as well as independent verifiers who
contribute discriminating examples that break the code. These checks make up the Security
Library and are run by decentralized verifiers in our network. The SonicEther protocol
ensures the verification and certification of smart contracts is part of the mathematical problem
that a verifier needs to solve.
When a verifier certifies a contract, a higher margin of confidence is reached. When a violation
of security goals is found, the verifier produces a counterexample that is a witness to the
violation and the entity that has created the contract pays the bug bounty to the verifier. In
exchange for the costs of running the verification computations and providing trust to smart
contracts, verifier nodes are paid a computation fee. The Security Audit Engine takes an unverified smart contract as input, performs the
automated security and vulnerability checks, and produces a report. The developer then has the
option of reviewing any warnings or show stoppers. Verification results will be attached with a
version code that shows the scope of checks from that version of the Security Library.
The time taken to run the full tests in the Security Library scales with the complexity of the
smart contract code; therefore, verification rewards are proportional to computation time.
Verifiers require incentivization to motivate participation in this effort, and a token is issued for
users to access its features.
We believe that the smart contract developers will be motivated to use these features because of
the increased confidence the public gains when knowing that a smart contract was verified
transparently by consensus and by ongoing attempts by independent verifiers to break it to win
the bounty. Furthermore, as new vulnerabilities are discovered, the Security Library will evolve
and new versions will be released. When that happens, users will be motivated to re-verify their
smart contracts using the latest version of the Security Library, ensuring that their code is not
open to attack due to newly discovered vulnerabilities. This is similar to how users of software
can download patches to fix security vulnerabilities, or how users can update their anti-virus
application, except that the security of their funds is at stake instead of the security of their
personal computer.

Incremental releases and the subscription model
Software releases for the Security Library will have critical, major and minor update version
tags. When developers deploy code, they have the ability to flag the contract for re-verification
upon each critical/major/minor release on a subscription payment model. For very financially
sensitive contracts, developers can choose re-verification on all releases. For less sensitive
contracts, they can choose re-verification only on critical releases. When developers flag the
contract for verification, and a subsequent verification fails, they will be notified by the network
and can take immediate action.
The market price of the token transaction fee is an essential component of the platform that will
balance computational resource supply and recurring demand. Because the market price of the
token is free-floating, decentralized verifier nodes are incentivized by market forces to
dynamically bring on additional resources to meet demand.
A developer can choose to not subscribe because they are confident in their application and do
not want to pay subscription fees, but have a critical vulnerability in the code that is only
uncovered at a later date by a new release. There is a possibility that vulnerabilities may be discovered at a later date in contracts that have already been deployed to the network with an
earlier version of the Security Library.
Independent verification
In order to increase the health of the overall ecosystem, verifier nodes are able to perform
independent verification on existing smart contracts. In the process of an independent
verification, human verifiers can use any means at their disposal to break the code, and if a
smart contract is found to have major vulnerabilities, then the verifier is awarded the rolling bug
bounty that was attached to the contract, for doing work that improves the security of the whole
platform.
In open source software, developers are often unrewarded for finding bugs. Recently , Emin
Gün Sirer found two critical vulnerabilities in BitGo while on vacation, and wrote a friendly
email to alert them. In a common experience among security developers, he received a thankless
reply and later was actually snubbed by the BitGo CTO. The automated bounty reward payout
will allow skilled developers to perform independent verification via their verifier nodes and
earn immediate monetary rewards and public recognition without all the back-and-forth with
companies.

We believe that it will be possible for skilled developers to earn an income purely via
independent verification, by manually searching for security flaws in public smart contracts on
our platform. Financially sensitive contracts worth millions of dollars, should in theory have
bouty contracts worth at least tens of thousands of dollars before being deployed live. This will
increase the security of our platform and also incentivize more security experts to spend time in
the ecosystem and develop their skills due to the increased immediate value of their work.
Security Disclosure Strategy
Attackers might choose to leverage the security library as a tool for finding vulnerabilities in
existing smart contracts. Any detected vulnerabilities could then be used as a starting point for
planning an attack. Clearly, it is not our intention to facilitate the efforts of attackers, no matter
how unlikely it is that they would succeed.
In theory, this unfortunate scenario could be avoided from the start if all deployed smart
contracts were pre-audited by the XSE without ever providing attackers with access to the
complete security library. For this reason, we will take the following actions:

1. We will implement a staging period during the library release process, during which time
we will generate encrypted security reports that smart contract owners can access.

2. We will publish public statistics indicating the frequency with which critical issues are
present in smart contracts with the hope of motivating smart contract owners to read
security reports and take appropriate actions.
3. To avoid giving clues to would-be attackers, we will ensure that the existence of a report
will not be indicative of the existence of a vulnerability, nor will characteristics of the
encrypted report, such as its size, offer any reliable clues.
Whenever a new version of the security library is released, there may be a window of time in
which previously audited smart contracts have newly detectable vulnerabilities. This again,
could give an attacker the opportunity to use the security library as a starting point for planning
an attack, even if that window of opportunity is relatively small. This is a secondary purpose of
the independent verifier system - by leveraging human intelligence with bounties, we can bridge
the gap between inadequate automated checking and the converse - sophisticated automated
attacks.


**Architectural View**

The XSE is split into three conceptual categories:
1. SonicEther API
2. SonicEther Network (SEN)
3. SonicEther Reports
The SEN is its own independent decentralized network of verifier nodes that maintains the ledger
and generates security reports. As a service, the XSE may be thought of as platform-agnostic​.
This is true in the sense that there can be many variations of the security library, one of which
includes Solidity (for Ethereum), and variants that may cover other smart contract languages for
different platforms. Additionally, the SonicEther API is a tool that we provide that helps
end-users to verify smart contracts. SonicEther API for Ethereum
Here, we discuss the SonicEther API in terms of Ethereum, although the API itself may be
implemented for other platforms in the future.
The following list of functions are accessible to the end-user.


**register()**
All users must first register an Ethereum address by calling this function. This alerts the XSE to
monitor the transactions of the registered address.
**audit()**
A user can send the source code of a smart contract to the XSE to perform a security audit along
with a token bounty fee. Upon success of the automated check, the smart contract will be
digitally signed to prove that it passes critical security checks. At this point, an encrypted
security audit report is made available. The bug bounty remains on the contract to incentivize
independent verifiers, until the specified time limit runs out.
**deploy()**
A user can deploy a smart contract that has passed a security audit.
**subscribe()**
A user can create a subscription for their smart contract, which ensures that it will be audited
whenever new versions of the security library are released. This is advantageous so that
newly-discovered vulnerabilities can be detected in previously deployed smart contracts.
**upgrade()**
Upgrade an existing smart contract. The new version of the smart contract must pass a security
audit. Existing bounties are rolled forward.
SonicEther Network for Ethereum
The SonicEther Network (SEN) is a specialized decentralized blockchain network capable of
monitoring transactions related to a registered smart contract involving calls to the SonicEther
API. Essentially, the network monitors and reacts to function calls to the SonicEther API on
Ethereum as if the functions were called on the SEN itself.
The SEN is primarily responsible for performing security audits and confirming the results of
those audits by decentralized consensus. From this, security reports are generated, and all
security reports (encrypted or unencrypted) are published as part of the shared history of the
network.


**SonicEther Reports**
SonicEther Reports provide a public view of the “transactions” of the SEN. Mainly, these
transactions contain reports generated by calls to the SonicEther API for Ethereum. These
reports will be made visible via a web-based user-interface at qsscan.io.
Reports can be either public or private. Public reports are visible to everyone in a
human-readable form. Private reports are encrypted using the public key of the registered user.
 
 This implies that only the registered user can read the contents of the report. Once a smart
contract is deployed, the final security audit report of the smart contract is public. This allows
investors and other users of the smart contract to assess the security report themselves before
sending Ether.
Additionally, smart contract owners are encouraged to annotate the security report. Although
critical vulnerabilities will block the deployment of the smart contract via the SonicEther API,
lesser vulnerabilities (or those that may be prone to false positives) will not block the
deployment of the smart contract, but will be published as part of the public security report.
Owners are encouraged to indicate a response to all issued security warnings and flagged issues.
The response may be as simple as “this is a false positive” or “we are not concerned about this
issue,” or may be highly detailed. The onus is on the owner to provide as much information as
possible to anyone who may want to read the security report in order to increase the level of
trust. A “trust score” will be computed for each smart contract based upon a combination of the
findings in the security report, the size of the bounty, the length of time the bounty has been
active and feedback from the community.

**Off-chain Tools for Developers**
In addition to the decentralized security platform, we will provide a set of off-chain tools aimed
at simplifying the development, debugging, and deployment of smart contracts via the
SonicEther API. This includes the application of recent work by one of our team members into
creating smarter debugging tools.
Below, we describe the notion of “smart debugging,” that we hope to apply in the context of
smart contracts. We then show what the development procedure will look like from the
point-of-view of a developer.
Smart Debugging using discriminating examples
Software models with mathematical or logical foundations have proven valuable to software
engineering practice by enabling software engineers to focus on essential abstractions, while
eliding less important details of their software design. Like any human-created artifact, a model
might have imperfections at certain stages of the design process: it might have internal
inconsistencies, or it might not properly express the engineer’s design intentions.
We introduce the idea of a smart debugger that helps a non-expert developer to find flaws and
vulnerabilities based on the proven localization, understanding, and fix strategy. This work is
explored in depth in the dissertation Debugging Relational Declarative Models with
Discriminating Examples by founding team member Vajih Montaghami and PhD supervisor Dr.
Derek Rayside (University of Waterloo).
The need to debug arises because the expressed meaning model differs from the intended
meaning, but the user does not know where or why. Debugging can be a cumbersome and
time-consuming task that persists throughout the software lifecycle. Zeller , in his seminal book
on debugging imperative programs, evokes an inspiring image: Some people are true debugging
gurus. They look at the code and point their finger at the screen and tell you: “Did you try X?”
You try X and voila!, the failure is gone. What has the debugging guru done? They have identified, localized, and corrected the bug , and they have done this by first forming a
hypothesis.

We have developed tools and techniques to provide some automated support for this vision in
the context of relational logic models for software abstractions. Two such tools are called
Bordeaux and and Margaux (depicted in the architectural diagram below). These tools first help
the user identify and understand the bug by forming a hypothesis about what might be wrong
with the model and computing a discriminating example for the user to accept or reject. If the
user judges that a bug has been identified, then further automated analysis helps localize which
part of the model needs to change, and might provide a high-level conceptual description of the
correction (but the user still needs to make the correction by hand).
Examples, like test-cases for programs, are more valuable if they reveal a discrepancy between
the expressed model and the engineer’s design intentions. We propose the idea of discriminating
examples for this purpose. A discriminating example is synthesized from a combination of the
engineer’s expressed model and a machine-generated hypothesis of the engineer’s true
intentions. A discriminating example either satisfies the model but not the hypothesis, or satisfies the hypothesis but not the model. It shows the difference between the model and the
hypothesized alternative.

Validating that the model is a true expression of the engineer’s intent is an important and
difficult problem. One of the key challenges is that there is typically no other written artifact to
compare the model to: the engineer’s intention is a mental object. One successful approach to
this challenge has been automated example-generation tools, such as the Alloy Analyzer. These
tools produce examples (satisfying valuations of the model) for the engineer to accept or reject.
These examples, along with the engineer’s judgment of them, serve as crucial written artifacts of
the engineer’s true intentions.
We believe that smart debugging can ease the burden on the developer, who often struggles to
recognize gaps between what he intends the code to do versus what it really does. A smart
debugger enables the developer, who likely lacks training in formal methods, to apply
localization, understanding, and fixing of bugs.

**Frequently Asked Questions**
*Q.​ ​What​ ​is​ ​SonicEther?*
SonicEther is a decentralized security platform for smart contracts that tokenizes security
audits and report generation. The advantages of a decentralized security platform include
automation and trust.

*Q.​ ​What​ ​is​ ​the​ ​SonicEther​ ​team​ ​going​ ​to​ ​deliver?*
The SonicEther team will be developing the following:
1. A decentralized blockchain platform called the SonicEther Network that monitors
Ethereum transactions for registered users
2. A security library for Solidity
3. An implementation of the SonicEther API for Ethereum
A security library may also be developed to support languages other than Solidity, and the
SonicEther API may be implemented for other platforms. In this respect, the design is modular
and platform-agnostic.

*Q.​ ​ ​Aren’t​ ​human​ ​security​ ​audits​ ​and​ ​code​ ​reviews​ ​the​ ​state-of-the-art?*

To begin, let’s first acknowledge an unfortunate truth: software developers write buggy software
and, by and large, cannot be trusted to “get it right.” While seemingly a harsh critique, writing
correct, bug-free software is very difficult. (Every seasoned developer eventually comes around
to this conclusion.) In particular, the existence of software bugs is anticipated and accepted
when developing most popular applications, and perhaps most disconcerting from the security
perspective is that many visionaries are predicting that the majority of these applications will
run on the blockchain in the future.
One member of our team noted, anecdotally, that at a previous software company (a profitable
one at that), the backlog of bugs was in the hundreds, and the project manager was constantly
juggling a list of 20-30 features and bugs to work on in every 2-week sprint, struggling to make
any significant progress. In spite of an abundance of bugs, customers expressed satisfaction
about the product and mainly only reacted strongly when “show-stoppers” were uncovered.
Unfortunately, once you give programmers access to a monetary system via smart contracts, just
about any bug can be a show-stopper.
To improve software, most developers believe that they merely need to conduct more code
reviews and write more unit tests, but the cost/benefit calculation seldom favours increased testing. Although reliance on unit testing and code reviews may be acceptable for low-risk
applications, it is not acceptable when writing code for critical systems. Instead, computer chip
manufacturers, airplane and automobile manufacturers, and many others rely on automated
software verification to complement other best-practices. For similar reasons, our approach is to
take advantage of the years of research that have developed these sophisticated techniques.

*Q. Can I really trust a computer to find vulnerabilities better than a human can on
his​ ​own?*

While it is true that unit testing and code reviews go a long ways towards improving the quality
of software, it has been shown that techniques based on formal methods are better at finding the
most subtle and critical bugs that evade human inspection. This is true, in large part, because of
the ability of automated reasoning tools to simulate critical execution paths in a manner that
well exceeds the limitations of human cognition.
Another way to look at this is to consider what has transpired in recent years in algorithmic
trading. For years, it was believed that humans were better at trading than computers, until
eventually the computers took over . With a quick online search for “computers have taken over
Wall Street,” you’ll find numerous articles on this phenomenon.
Perhaps, not surprisingly, something similar is already underway with automated security
audits: maybe, when we start, we cannot match an experienced human except on the cost/speed
tradeoff, but with each new release the automated solution will be able to catch more and more
security issues in a transparent way until eventually the algorithms will beat humans.
In the meantime, we leverage human intelligence via an automated bounty for bugs that are
found by independent verifiers (white hat hackers).

*Q. Why tokenize security audits? Instead, why not form a security consulting*
company?

One could argue that it is not necessary to build a decentralized security platform. Why not
simply have a developer run checks and verify security properties on his own? Or, better yet,
why not hire a trusted consultant whose credentials inspire confidence and whose reputation is
on the line? Although these are reasonable ideas, we think this goes against the very principles
upon which the blockchain is intended; both options require placing trust in a human
third-party, which is the antithesis of the decentralized solution. Instead, we are taking a
systematic approach, ensuring conclusions about security are verified by decentralized
consensus. In fact, one of the first things we considered was creating a consulting company, but there are
several drawbacks to that method. For example, while security consulting companies already
exist, major and minor vulnerabilities still exist in about half of all smart contracts. The other
issue with consulting companies is that their methods are not transparent. Instead of trusting
the original programmer, the end-user is just trusting the consulting company instead. The third
issue with a consulting company is that the cost barrier is very high, which discourages
widespread usage.
We concluded that a systematic solution made more sense. It had to hit the three points above,
i.e., transparency, ease of verifiability, low cost. Just about the only solution that allows for these
three characteristics is the decentralized approach. By using multiple verifiers through the
blockchain, and opening up the security library, and paying via a token, our work would become
just enhancing the security library and publishing knowledge about security instead of
hand-holding each participant in a manual/high-cost way like with a consulting company. We’re
also capable of servicing a much larger number of projects (essentially all the projects); anyone
that wants to search their smart contracts for flaws can do so at a low cost (maybe 5-20 cents
compared to thousands of dollars for a consulting company).
One great feature of the network is independent verification. Since a lot of work in blockchains
are coming from open-source developers, who may not want to pay fees but can be sloppy with
their coding, this feature is really great for the health of the open-source community, and it’s
really only possible by putting our security library on the blockchain and paying these
independent verifiers with new tokens.


*Q.​ ​Why​ ​not​ ​use​ ​'Why3' or similar​ ​tool​ ​for​ ​formal​ ​verification​ ​instead?*

Existing projects such as Why3 are too inaccessible for the typical smart contract developer to
use. A similar argument can be made about the adoption of alternative programming paradigms,
such as functional programming (OCaml, Haskell, Clojure), where there ends up being a lot of
hype and promise but, upon closer inspection, not a lot of adoption by actual developers, who
still prefer Java, C#, C++, and Python. For all these reasons and more, SonicEther automates
as much of the security auditing process as possible by embedding it into the decentralized
consensus protocol, and relieving the developer from having to learn specialized techniques.



