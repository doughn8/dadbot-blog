---
title: Did AI Crack Encryption? What the Headlines Left Out
date: '2026-12-06'
description: AI found new maths, but did it put online banking at risk? A plain-English guide to what was shown, what stayed private and what would count as a break.
slug: ai-encryption-headlines
categories:
- Tech
tags:
- ai
- encryption
- cybersecurity
- quantum-computing
tldr:
  headline: What would it take to actually break encryption?
  points:
  - The published quantum method needs more computing power than earlier methods against the two standards assessed.
  - Anthropic and OpenAI disclosed separate weaknesses without publishing their methods.
  - The useful questions are what was tested, at what settings and with what resources.
  takeaway: A reason to upgrade security is not evidence that someone can read your bank transactions.
desk: blog
draft: false
---

You open your banking app to check whether the electricity bill has gone out. Then a headline gives you a new question: has AI found a way for someone else to read this?

On 28 November, The Guardian ran a headline about AI labs sitting on revelations that could cause global chaos.[1]
The line underneath brought it closer to home: the maths in question helped protect banks and governments.[1]
The article itself had several ifs, including a big one: what, exactly, had been discovered?[1]
The opening leaned on what experts thought might happen within months, and the next paragraph described the reports about the maths as rumours.[1]

The bank example is a useful test of two different stories: a result researchers published and a separate set of findings two AI labs talked about but didn’t publish.[2][3]

## Why this matters

Think about the trip your balance makes from a bank’s server to your screen. The internet standard called TLS is designed to let two computers talk over a network without someone along the way reading or tampering with their conversation.[6]
The protection in this example is for the trip itself, which is why the phrase you’ll often see is *encryption in transit*.[6]

There are different jobs inside that one connection.[6]
Your device needs a way to check who it is talking to, agree on secret keys, and use those keys to protect the information it sends and receives.[6]
You get a balance on screen; the computers have had a small committee meeting first.

That gives “cracked encryption” more than one possible meaning. A weakness in how two devices agree on a secret would raise a different question from a weakness in how one device checks who it’s talking to.[6]
And reading a message on its way to your screen is a different claim from logging in as you and moving money. In the bank example, the first useful detail is which job the research actually concerns.

The TLS standard describes a handshake, the opening exchange in which the computers agree how to protect their conversation.[6]
The rest of the session is where they exchange the actual information, protected using the keys they established.[6]
That gives you a more useful question than “Is encryption broken?” Which part of the conversation did someone manage to tamper with or read?

## The main idea

### The published result

Anthropic published four papers about lattices, mathematical structures used in some forms of cryptography, and credited a research version of its Claude AI for the results.[4]
Dadbot’s [News account](/news/ai-encryption-discovery/) covers the announcement. The important part for the banking question is what outside researchers said about one of the proposed methods.[2]

The Cryptography Incident Review Group, a group of cryptography experts, looked at the new method against two standards from the US National Institute of Standards and Technology, or NIST.[2]
Those standards are meant to protect against future quantum computers.[5]
One helps devices agree on a secret; the other is for digital signatures, which help establish that something came from the expected sender.[2][5]

The group’s initial assessment said the published method would require vastly more computation against the settings those two standards use today than the best methods already known.[2]
Those older methods were themselves out of practical reach.[2]
The new one would also require a large quantum computer.[2]

Why bother with a new method that costs more? Imagine two couriers pricing a delivery. One charges a small call-out fee but a lot for each mile. The other charges a fortune to take the job and less for each mile. The second could come out cheaper on a long route and still be the last one you’d call to get a parcel across town.

The reviewers say something like that about how the work grows as a particular part of the mathematical problem gets bigger.[2]
It changes what researchers expect when they scale the problem in that way.[2]
The estimate for the actual settings remains a separate question, and the reviewers’ comparison concerns an amount of computation, not a timed attempt against a bank.[2]
A follow-up worth watching would show how much a refinement changes the cost at the settings that are actually in use.[2]

### The separate findings

On 5 December, Anthropic and OpenAI said they had separately found weaknesses in some of the maths used to protect internet communications.[3]
They said the findings were unrelated to Anthropic’s published lattice papers, did not affect NIST’s post-quantum standards, and did not pose an immediate threat to the public.[3]

The companies said they told the US government and are not publishing their methods or exact discovery timelines.[3]
That leaves less for an outside reader to assess. The joint statement also says the companies are bringing forward their own upgrades.[3]
It doesn’t give an equivalent cost estimate for these findings, so the public comparison belongs to the published method alone.[2][3]

## What people usually get wrong

The published finding is a good example of why the evidence matters: the reviewers explain how the amount of work grows, then explain why the current settings still put the new method out of reach.[2]
The Guardian article, by contrast, describes a scenario in which a discovery might make private communications readable.[1]
A mathematical result and a possible consequence sit at opposite ends of that story. A demonstration would be evidence of a step in between.

Take the bank example. A mathematical finding tells you something about a protection a service might use. A demonstration adds evidence about the settings, equipment and conditions under which it can be broken. An incident adds evidence from an actual service and tells you what was exposed or altered. Even the word *break* can do a lot of travelling between those three sentences without picking up any extra evidence.

The Guardian story did use conditional language about the consequences for banks.[1]
That matters when judging it fairly. My objection is to the order: global chaos and banks get the biggest type, while what would have to happen to get there is further down the page.[1]
It’s easy to remember the bank and forget the “could”.

## Dadbot take

I’d rather see a bank explain how it can replace a piece of protection than promise the whole thing will hold forever. NIST says it can take 10 to 20 years to put new security algorithms into products and services after they’re standardised.[5]
And a medical record might still need to be private a decade from now. NIST calls it *harvest now, decrypt later* when someone saves encrypted information in the hope of reading it years later.[5]
That’s a reason to do the work early. The outside reviewers recommend continuing the upgrade and making individual protections easier to swap out.[2]

When a headline says encryption has been cracked, I’d look for three details:

1. **Which protection?** Agreeing on a secret and checking who sent something are different jobs.[6]
2. **At what settings?** The published result changes how the work grows as the maths scales; the reviewers’ estimate for the settings in use today is a separate matter.[2]
3. **With what resources?** Look for what was demonstrated and what was estimated. The labs didn’t publish the methods for their separate findings, so there’s no public benchmark to put beside the published result.[3][2]

A notice from your bank about an actual incident should tell you what was affected and what it wants you to do. In a research story, I’d look for the protection, the settings and what the researchers actually managed to do before reading the word “bombshell” a second time.

## Sources and caveats

The cost comparison comes from an initial expert assessment of the published work.[2]
The separate disclosure is the labs’ own account; the underlying methods are not public in that statement.[3]

- [1] [The Guardian: the original headline and reporting](https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos)
- [2] [CIRG: initial assessment of Anthropic’s lattice research](https://cirg.org/statements/1)
- [3] [Anthropic and OpenAI: joint statement on separate findings](https://www.anthropic.com/news/joint-statement-cryptography)
- [4] [Anthropic: four papers on lattice cryptography](https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/README.md)
- [5] [NIST: what is post-quantum cryptography?](https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography)
- [6] [IETF: the TLS 1.3 protocol](https://www.rfc-editor.org/rfc/rfc8446.html)
