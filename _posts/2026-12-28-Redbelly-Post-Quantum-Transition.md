---
layout: post
author: Vincent
tags: security cryptography
---

On 30 November, Anthropic published four theoretical papers on lattice cryptography [[1]](https://x.com/AnthropicAI/status/2127538548119339339). 
Within days the United States National Security Agency advised an immediate acceleration of the post-quantum transition 
[[2]](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), 
and the Australian Signals Directorate published two blog posts of its own: AI and the future of cryptography 
[[3]](https://www.cyber.gov.au/blog/ai-and-the-future-of-cryptography), addressing the research, and 
Acting now on post-quantum cryptography [[4]](https://www.cyber.gov.au/blog/acting-now-on-post-quantum-cryptography), 
telling Australian organisations to stop treating the transition as a planning exercise.
The position in all of them was the same: the post-quantum standards held, and the schedule for everything that is still classical moved forward.

Redbelly Network has been going for some time. This post sets out where the Redbelly Blockchain already stands against the 
ASD's milestones and describes how a new Australian Research Council Linkage project with the University of Sydney that Redbelly is 
contributing to this end.

### What the Australian Signals Directorate has asked for

The Australian Signals Directorate (ASD)'s guidance states that organisations should have a refined post-quantum transition plan by the end of 2026, 
covering security goals, risk tolerances, dependencies and the value of the data being protected. They should have started the transition 
by the end of 2028, beginning with critical systems, those holding highly sensitive or long-lived data, and those that are hard to update. 
They should also have completed this transition by the end of 2030, by ceasing to use traditional asymmetric cryptography such as RSA, 
Diffie-Hellman, ECDH and ECDSA [[4]](https://www.cyber.gov.au/blog/acting-now-on-post-quantum-cryptography).

Three controls in the Information Security Manual [[5]](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/ism) 
carry this:
- ISM-2073 requires that a post-quantum transition plan be developed, implemented and maintained.
- ISM-1917 requires that new cryptographic equipment, applications and libraries support ML-DSA-87, ML-KEM-1024, SHA-384, SHA-512 and AES-256 
by no later than 2030.
- ISM-1996 permits hybrid schemes, provided at least one component is an ASD-approved algorithm.

Due to the lack of interoperability and maintainability, ASD will no longer approve ML-KEM-768 and ML-DSA-65 after 2030.
In addition, it recommends organisation to use only the latest version of TLS, which is TLS 1.3,
and to apply the vendor updates that enable post-quantum algorithms within it.

The ASD's planning guidance sets out a five-phase framework 
[[6]](https://www.cyber.gov.au/resources-business-and-government/governance-and-user-education/governance/planning-post-quantum-cryptography): 
locate, assess, triage, implement, and communicate and educate. The first two phases are inventory work, and they are the ones most organisations
have not finished.

### What the research said

Anthropic's released four papers on 30 November [[1]](https://x.com/AnthropicAI/status/2127538548119339339), the principal one is a 283-page 
treatment titled Galactic quasi-polynomial quantum algorithms for integral and module lattices, accompanied by a machine-checked Lean 
4 formalisation. The algorithm was found by an unreleased internal Claude model. It attacks the structured lattice problems that underpin 
ML-KEM and ML-DSA and gets asymptotically faster as the ring dimension grows.

The algorithm is galactic in the sense that its advantage appears only at unpractical sizes. In particular, running this algorithm directly has 
been estimated to require billions of logical qubits. This algorithm also offers no improvement to classical attacks on mainstream lattice 
systems and none to quantum attacks on unstructured lattices. Trail of Bits, a cybersecurity auditing firm, has reviewed the results and
recommends no immediate action for deployments of ML-KEM, ML-DSA or FN-DSA 
[[7]](https://blog.trailofbits.com/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results/). 

The NSA, the Office of the National Cyber Director and CISA confirmed this observation and said jointly that the recent advances 
do not present an immediate and widespread threat to that cryptography. Similarly, the United Kingdom's National Cyber Security Centre said the work does 
not threaten the deployed post-quantum standards. Eight companies publicly backed the government guidance: Amazon, Anthropic, Apple, Cloudflare, 
Google, Microsoft, OpenAI and Oracle.

### And then every one of those agencies told people to move faster anyway.

The NSA advises National Security Systems owners, operators and vendors "to immediately accelerate the transition to post-quantum cryptography" 
[[2]](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/). 
Its answer to when is now, so it attaches no deadline. In particular, it states that delaying modernization exposes sensitive information, 
increases costs, and disrupts critical mission systems and explains that Frontier AI companies have engaged with the U.S. government to disclose 
discoveries that impact the security of some cryptographic systems currently in use.

Just like the NSA, the ASD also asks for an inventory of cryptographic dependencies, a risk assessment and a triage and that 
systems support cryptographic agility. In particular, the ASD also urges organisations to respond faster by stating that 
AI systems can find weaknesses in some traditional asymmetric cryptography
[[3]](https://www.cyber.gov.au/blog/ai-and-the-future-of-cryptography).

### Where the Redbelly Blockchain already stands

Redbelly Network has already its own Post-Quantum Transition Plan. 
The Redbelly Blockchain was designed by the University of Sydney and CSIRO, funded by the ARC in 2018, and has been part of 
the Australian Government's National Blockchain Roadmap since 2020. In 2025 the Reserve Bank of Australia used it to trade Australian 
dollars. It is infrastructure, and it falls squarely inside the category the ASD asks organisations to prioritise: long-lived data on 
systems that are hard to update.

Redbelly Network's software is already in part post-quantum. 
For example, every connection between Redbelly nodes runs TLS 1.3, and the Go runtime the node stack is 
built on has negotiated the hybrid group X25519MLKEM768 by default since version 1.24. 
A hybrid of a classic key exchange with ML-KEM is what ISM-1996 permits, and it answers the NSA's point by preventing an adversary from
decrypting in the future what is captured on the wire today. The ML-KEM-768 parameter is only approved until 2030, 
so upgrading to ML-KEM-1024 remains scheduled work.

The cryptographic inventory is complete. Redbelly has surveyed every repository across its stack, covering the chain, the identity layer and 
the tokenisation platform, and recorded where each quantum-vulnerable primitive is used: ECDSA over secp256k1 for accounts and transactions, 
Ed25519 for node identity and consensus messages, BLS12-381 for superblock attestation, and RSA-2048 for service authentication. 
That is the ASD's locate-and-assess work, and it is finished.

The transition plan runs ahead of the ASD's dates. Redbelly's plan carries a short-term programme completing in 2027 and a long-term 
programme completing in 2029, a year before the ASD's deadline, and two years before it for the first tranche, which gives every user the ability 
to protect their assets with a post-quantum key and tests it on a public testnet first.

Redbelly's consensus uses BLS aggregate signatures, and aggregation is the property that no standardised post-quantum scheme reproduces.
A BLS aggregate is 96 bytes regardless of how many nodes signed it. Substituting ML-DSA-44 directly, at the largest governor count the network 
has run with, replaces those 96 bytes with 118,580, a factor of more than twelve hundred, paid on every block, and this will likely affect 
throughput, therefore more research is needed to understand how to minimise this impact.
The same gap appears on the privacy side, replacing a privacy-preserving proof system, while keeping proofs small enough to verify on-chain, 
remains an open one.

### A new research project with the University of Sydney

Redbelly Network and the University of Sydney have been awarded an Australian Research Council Linkage Project entitled Enabling Privacy in 
Accountable Blockchain Technology (LP260100837), running from 2027 to 2029, to work on the privacy half of that gap. The Chief Investigator 
is Dr Sri AravindaKrishnan Thyagarajan of the School of Computer Science, whose field is privacy-enhancing cryptography and post-quantum 
security and the Partner Investigator is the Founder and Chief Science Officer of Redbelly Network.

The problem the project tackles is to obfuscate the sender key, the recipient key and the transfer amounts. That is 
enough to de-anonymise a user and value their holdings, which is the step that precedes a wrench attack: in 2025 there were some 158,000 theft 
incidents attributable to poor privacy guarantees, with at least 80,000 victims.

The existing answers buy privacy by giving up accountability. Zcash hides sender, recipient and amount behind zero-knowledge proofs, but anyone 
can generate a key pair, so participation is anonymous and no one is answerable. Monero mixes each transaction with decoy inputs using 
linkable ring signatures. Dusk and Zama compute on encrypted state with fully homomorphic encryption, at a cost no high-throughput network can 
carry. Layer-2 approaches move the problem off-chain and centralise it. 
None of them is compatible with the independent identity verification that makes Redbelly compliant in the first place.

The project's goal is an approach it calls accountable privacy in the post-quantum era: transaction details are hidden during normal operation, and identities may 
be opened only under conditions that are precisely defined and auditable and decided by consensus, with the opening itself leaving publicly 
verifiable evidence, so that the authority performing it is as accountable as the user it exposes. 

The project has three aims:

1. Analyse what stops privacy-preserving blockchains from holding their users accountable, and define the adversarial model, which covers malicious users, colluding validators attempting to link private transactions, and over-reaching opening authorities, along with the guarantees the system must provide: unlinkability for compliant users, traceability of misbehaviour, and non-frameability, where an attacker cannot pin a misbehaviour on an innocent user.
2. Design and prove protocols that deliver those guarantees, built modularly so that a quantum-vulnerable component can be replaced by a post-quantum one without redesigning the system around it.
3. Integrate the result into the Redbelly Blockchain, benchmark it under realistic workloads and validator-set sizes, and measure what substituting post-quantum components costs in throughput, latency, bandwidth and node memory.
The post-quantum requirement runs through all three aims. The first identifies which components must move to post-quantum assumptions to preserve privacy and accountability together, and carries that transition cost into the ranking of candidate designs; the second designs around it, and the third measures it. 

This project solves a topical issue as Australian institutions are getting hacked and customers data are being stolen.
In December, the private data of around 15 million Australian customers have been stolen. Cyberattacks are now the new normal. 
ASD reported 82,000 cybercrime attacks over the last year, which accounts for 1 attack every 6 minutes. This is why post-quantum 
privacy is vital.

### References

[1] Anthropic, announcement of the lattice cryptography results, 30 November 2026. https://x.com/AnthropicAI/status/2127538548119339339

[2] National Security Agency, NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect Nation. https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/

[3] Australian Signals Directorate, AI and the future of cryptography. https://www.cyber.gov.au/blog/ai-and-the-future-of-cryptography

[4] Australian Signals Directorate, Acting now on post-quantum cryptography. https://www.cyber.gov.au/blog/acting-now-on-post-quantum-cryptography

[5] Australian Signals Directorate, Information Security Manual. https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/ism

[6] Australian Signals Directorate, Planning for post-quantum cryptography. https://www.cyber.gov.au/resources-business-and-government/governance-and-user-education/governance/planning-post-quantum-cryptography

[7] Trail of Bits, Answering your questions about Anthropic's lattice cryptography results. https://blog.trailofbits.com/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results/
