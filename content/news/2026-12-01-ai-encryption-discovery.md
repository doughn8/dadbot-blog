---
title: What AI’s encryption discovery actually changes
date: '2026-12-01'
description: Anthropic’s AI found a new quantum attack on encryption’s maths. What
  cryptographers say about its limits, current security and the next steps.
desk: news
slug: ai-encryption-discovery
tags:
- ai
- encryption
- cybersecurity
- quantum-computing
tldr:
  headline: AI-derived research offers a new quantum attack on some of the maths behind
    post-quantum security.
  points:
  - At current ML-KEM and ML-DSA settings, the reported method remains far beyond
    practical use.
  - The finding changes how researchers understand security as certain mathematical
    problems grow.
  - Outside cryptographers recommend continuing security upgrades and preparing alternative
    designs.
  takeaway: The practical research question is whether refinements can substantially
    reduce the resources an attack would need.
draft: false
---

Anthropic has published four papers on the mathematics behind encryption, crediting an internal research version of Claude with discovering the results.[2]
One describes a new quantum-computing method for attacking certain problems used in post-quantum cryptography, the security being developed to withstand future quantum computers.[1]

In an initial assessment published on the 30th of November, the Cryptography Incident Review Group (CIRG) says the method is far beyond practical use against the current standards it examined.[1]
Its recommendation is to continue upgrading to post-quantum security while investigating where this new mathematics leads.[1]

## What Anthropic has published

Anthropic’s public research repository contains the four papers and accompanying work in Lean 4, software used to express and check mathematical proofs.[2]
The company says AI models also wrote that formalisation.[2]
CIRG says Anthropic shared the findings with several of its members on the 16th of November, before the group issued its assessment.[1]

The main result concerns structured lattices, mathematical structures used as the foundation for several post-quantum security schemes.[1]
Their extra algebraic structure helps make these schemes efficient, and the reported attack exploits that structure.[1]
The group identifies certain versions of problems called Ring Learning with Errors and Module Learning with Errors among the targets.[1]

In a Learning with Errors problem, a secret value is hidden in a collection of equations containing deliberately introduced errors.[6]
Someone trying to recover the secret has to work with those slightly distorted clues, which makes the usual equation-solving methods impractical.[6]
The module version uses a more structured mathematical setting; it is the problem behind the key-establishment standard called ML-KEM.[6]

## What these encryption standards do

Encryption protects information such as messages, medical records and financial details from unauthorised readers.[3]
It allows protected information to travel across public networks while remaining readable to the intended parties.[4]
The post-quantum upgrade changes the mathematics used for important security tasks so that those tasks can withstand attacks from conventional and future quantum computers.[3]

Two standards feature in CIRG’s assessment.[1]
Both come from the US National Institute of Standards and Technology (NIST), which finalised its first three post-quantum standards in August 2024.[4]

**ML-KEM helps two parties establish a shared secret key over a public connection.**[6]
That key can then be used by other cryptographic algorithms to protect their communications.[6]
NIST illustrates the exchange with two people, Alice and Bob:[6]

1. Alice creates two keys. She keeps one private and makes the other available to Bob.[6]
2. Bob uses that public key to create a shared secret and an encrypted message, which he sends to Alice.[6]
3. Alice uses her private key and Bob’s message to produce the same shared secret.[6]

The two now have the matching secret needed for further protected communication.[6]

**ML-DSA protects digital signatures.**[4]
These help authenticate where information came from, another important job when computers exchange information.[3]
In an everyday example, a recipient needs a way to check that a signed message came from the expected sender.

Post-quantum describes the intended protection against a quantum attacker.[3]
The attack Anthropic reports would itself require large-scale quantum computation.[1]
NIST says building powerful quantum computers still involves major technical hurdles, and their eventual capabilities remain an open question.[3]

## Why the mathematics matters

The new result concerns how the work required for an attack grows as a mathematical problem gets larger.[1]
CIRG says that, if the relevant schemes were scaled up in a particular way, their protection against quantum attacks would grow more slowly than previously believed.[1]
Researchers call this an asymptotic improvement.[1]

Imagine two methods for a huge calculation. One needs an enormous amount of preparation, but its workload then grows relatively slowly. The other starts much more cheaply, but gets expensive faster as the problem grows. The first can eventually become the better mathematical method while remaining the worse choice for every problem size anyone currently uses.

CIRG says Anthropic’s method requires vastly more computation against current ML-KEM and ML-DSA settings than the best previously known attacks, themselves already beyond practical reach.[1]
It describes the new method’s scale as “galactic”.[1]

The improvement applies as one mathematical size parameter, called the degree, increases.[1]
The current standards keep that degree fixed at 256 and obtain higher security levels by increasing the number of components instead.[1]
Whether researchers can refine the method enough to reduce the attack cost for practical systems is the key question identified by CIRG.[1]

## What the assessment establishes

The findings cover several different questions:

- **Conventional computers:** Anthropic told CIRG it found no improved conventional attack on mainstream lattice-based systems.[1]
- **Other lattice designs:** It reported no improved quantum attack on unstructured lattices, which lack the extra algebraic structure.[1]
- **Evidence supporting security:** CIRG says other results in the research strengthen the theoretical foundations of cryptography using unstructured lattices.[1]

## What happens to security upgrades now?

CIRG recommends continuing the move to post-quantum cryptography because existing systems can be attacked with far fewer quantum resources than the newly reported method requires.[1]

The reason for preparing early is particularly clear for information that needs to remain private for years.
NIST describes an attacker collecting encrypted information now, keeping it, and hoping future quantum computers will make it readable.[3]
For a medical record, for example, the need for privacy can last much longer than the device used to send it.
This is the risk known as “harvest now, decrypt later”.[3]

NIST says integration after standardisation has historically taken 10 to 20 years, as companies build new algorithms into products and services.[3]
It advises technology managers to identify where their systems use encryption and discuss the transition with their technical teams and suppliers.[3]

CIRG recommends the highest security level each application can support, combinations of schemes using different mathematical foundations, and systems designed so individual schemes can be replaced quickly.[1]
It also urges standards bodies to prioritise additional designs, accepting some loss of efficiency to provide a wider choice.[1]
NIST’s original standards package already includes a signature scheme, SLH-DSA, built on different mathematics from ML-DSA.[4]

## Dadbot take

CIRG wants AI laboratories to share which systems they tested, which resisted attack and how much effort went into each investigation.[1]
That would give the people choosing future security standards more evidence about where to concentrate their work.

## Sources and caveats

CIRG’s statement is an initial expert assessment. Anthropic’s repository supplies the company’s account of the AI-discovered results and formalisation; NIST supplies the standards and technical background.

- [1] [CIRG: Initial Assessment of Anthropic’s Findings on Lattice Cryptography](https://cirg.org/statements/1)
- [2] [Anthropic: Four papers on lattices and their Lean 4 formalisation](https://github.com/anthropics/formal-math/tree/main/lattices)
- [3] [NIST: What Is Post-Quantum Cryptography?](https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography)
- [4] [NIST: First three finalised post-quantum standards](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards)
- [6] [NIST: FIPS 203, full standard and mathematical background](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.203.pdf)
