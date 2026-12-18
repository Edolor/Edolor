# Aghoghomena (Mena) Akasukpe

I'm a forward deployed AI engineer at [Farpoint Technologies](https://www.farpointhq.com/) in the Greater Toronto Area. I sit inside a client's team, find the work an LLM can take off them, and get it into production.

[aghoghomena.com](https://www.aghoghomena.com) · [LinkedIn](https://www.linkedin.com/in/aghoghomena-akasukpe/) · [arXiv:2611.13595](https://arxiv.org/abs/2611.13595)

## Problems I work on

Most of this code lives in private client repositories, so here is the work in words.

**A model that reads a document and makes things up.**
A recruitment platform was paying for a resume parser that missed more than a quarter of candidates' work history. I built an LLM parser that has to point to the line in the resume each fact came from, and drops anything it can't point to. On our test set it found all of the work history. The vendor found 72%.

**Long documents nobody has time to read twice.**
A real-estate developer's team reviews lender agreements by hand. I built an assistant that goes through an agreement clause by clause and quotes the clause for every issue it raises, so a reviewer can check the claim in seconds. For a tourism organization I built an agent that reads a funding grant and turns it into a costed campaign plan in Asana.

**An agent that can act, and so can do damage.**
Before the client work I spent five months on Farpoint's own product, a desktop app where an LLM agent does tasks for you using tools. I wrote the parts that connect it to outside tools (the MCP client), let it remember past conversations, and let it drive a browser. Anything that changes something goes through two steps: the agent prepares the action, a person approves it, and only then does it run.

**"It looks better" is not a test.**
Every one of these ships with a way to measure it: a set of cases with known right answers, rerun on every change. For the review assistant that is 106 cases. For a voice agent I built a simulator with 65 caller personas, so the agent is tested against people who interrupt, ramble and change their minds before a real caller ever reaches it.

**A judge that can be talked into a verdict.**
Teams now use one LLM to grade another. My MSc thesis at Ontario Tech (completed 2026) asked how easily that judge can be tricked by text planted in what it is grading. More easily than you'd hope. Most of the thesis is about how to stop it, and it is the reason I don't ship an AI feature that can't show where its answer came from.

## Tools I use

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" width="840" alt="Agents: MCP, LangGraph, LangChain, CrewAI, Vertex AI. Languages: Python, TypeScript, JavaScript, C#, Go, PHP. Web: Next.js, React, Vue, FastAPI, Django, Laravel, .NET, Electron. Data and ops: PostgreSQL, MongoDB, Docker, Kubernetes, Terraform, GitHub Actions, OpenTelemetry, Prometheus, Grafana.">
</picture>

## Things you can open

<a href="https://namebreeder.vercel.app"><img src="assets/namebreeder.png" width="840" alt="Namebreeder home page"></a>

**[Namebreeder](https://github.com/Edolor/namebreeder)** · [live](https://namebreeder.vercel.app) · TypeScript
For anyone naming a business who hates every name they have thought of. You describe it in one line, mix names together on a canvas, and keep or pass on what comes back. Every name shows a domain that is actually free and the word's real, sourced history.

**[Cipher Whisperer](https://github.com/Edolor/cipherwhisperer)** · Python, LangGraph
Finds a block of cipher text inside ordinary text, works out which cipher it probably is, and sends it to the matching decryptor.

**Model poisoning demo** · [frontend](https://github.com/Edolor/poisoning_face_recognition_frontend), [backend](https://github.com/Edolor/poisoning_face_recognition_backend) · Python, TypeScript
Shows a poisoning attack working against a fine-tuned face recognition model, with a page where you can try it.

**[aghoghomena.com](https://github.com/Edolor/Repertoire-FE)** · Next.js, MDX
The source of my site and writing.

## Research

- *IFRS Compliance Verification: An Open Multi-LLM Benchmark and Content-Conditioned Ensemble Classifier.* Preprint, [arXiv:2611.13595](https://arxiv.org/abs/2611.13595). Can a group of LLMs check a company's financial statements against accounting rules, and how do you know when to trust the answer?
- A second paper, on the security of LLM judges, is under review.

## Before this

Three years as a software engineer: web platforms in Python and TypeScript, then healthcare claims systems in C#.

AWS Certified Machine Learning Specialty · CompTIA Security+ · ISC2 Certified in Cybersecurity

If you're working on agents, LLM evaluation or AI security, I'm happy to talk.
