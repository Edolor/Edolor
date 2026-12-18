# Aghoghomena (Mena) Akasukpe

I'm a forward deployed AI engineer at [Farpoint Technologies](https://www.farpointhq.com/) in the Greater Toronto Area. That means I sit inside a client's team, find the work an LLM can take off them, and get it into production. Before that I spent five months on the agent runtime of Farpoint's own product, and my MSc thesis was on attacking and defending LLM judges.

[aghoghomena.com](https://www.aghoghomena.com) · [LinkedIn](https://www.linkedin.com/in/aghoghomena-akasukpe/) · [arXiv:2611.13595](https://arxiv.org/abs/2611.13595)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" width="840" alt="Agents: MCP, LangGraph, LangChain, CrewAI, Vertex AI. Data and ops: PostgreSQL, MongoDB, Docker, Kubernetes, Terraform, GitHub Actions, OpenTelemetry, Prometheus, Grafana. Languages: Python, TypeScript, C#, Go. Web: Next.js, React, FastAPI, Django, Laravel, .NET, Electron.">
</picture>

## Problems I've worked on

Most of this code is in private client repositories, so the table describes the work. The numbers come from our own test sets on those projects.

| The problem | What I built | Result, or how it is checked |
| --- | --- | --- |
| **A resume parser that misses work history.** A recruitment platform was paying a vendor for a parser that left out more than a quarter of what candidates had done. | An LLM parser that must point to the line in the resume each fact came from. A fact it can't tie to a line is dropped, so it can't invent one either. | On our test set it found all of the work history, against 72% for the vendor's parser. |
| **Lender agreements reviewed by hand.** A real-estate developer's team read every agreement clause by clause looking for terms that would hurt them. | An assistant that goes through the agreement the same way and quotes the clause behind each issue it raises. | 106 agreements' worth of cases with known right answers, rerun on every change. A reviewer checks a flagged issue against the quoted clause. |
| **A funding grant that has to become a plan.** A tourism organization gets grants with pages of conditions, and someone has to turn each into a budgeted campaign. | An agent that reads the grant and writes the campaign plan, with costs, straight into Asana, the project tool the team already uses. | The plan lands as tasks the team can edit, so nothing is final until a person has gone through it. |
| **A phone agent nobody has tested on difficult callers.** | A voice agent, and a simulator that plays 65 different callers against it: people who interrupt, ramble and change their minds. | The agent goes through all 65 before a real caller reaches it. |
| **An agent that can change things on your computer.** Farpoint's product is a desktop app where an LLM agent does tasks for you using tools. | Its MCP client (the piece that connects it to outside tools), its memory of past conversations, and its control of a browser. | Anything that changes something runs in two steps: the agent prepares the action, a person approves it, then it runs. |
| **An LLM grading another LLM's work.** Teams use one model as the judge of another, and the judge reads whatever it is given. | My MSc thesis at Ontario Tech (completed 2026): attacks that plant text in the material being graded to push the judge's verdict, and defences that make the judge quote its evidence. | One paper is a public preprint, linked below. The second is under review. |

## Things you can open

<table>
<tr>
<td valign="top" width="58%">
<a href="https://namebreeder.vercel.app"><img src="assets/namebreeder.png" alt="Namebreeder home page"></a>
<br><br>
<b><a href="https://github.com/Edolor/namebreeder">Namebreeder</a></b> · <a href="https://namebreeder.vercel.app">try it live</a> · TypeScript
<br>
For anyone naming a business who hates every name they have thought of. You describe it in one line and get eight names on a canvas. Drag one name onto another and four new ones come back. Each name is checked for a free domain, and the ones you keep show the history of the word with its sources.
</td>
<td valign="top">
<b><a href="https://github.com/Edolor/cipherwhisperer">Cipher Whisperer</a></b> · Python, LangGraph
<br>
Give it a message with a coded passage buried in it. It pulls the passage out, works out which cipher it probably is, and sends it to the matching decryptor. An early project that taught me how to route work between steps of an agent.
<br><br>
<b>Model poisoning demo</b> · <a href="https://github.com/Edolor/poisoning_face_recognition_frontend">frontend</a>, <a href="https://github.com/Edolor/poisoning_face_recognition_backend">backend</a> · Python, TypeScript
<br>
A face recognition model that has been tampered with during fine-tuning, and a page where you can see what the tampering does to its answers.
</td>
</tr>
</table>

## Research

*IFRS Compliance Verification: An Open Multi-LLM Benchmark and Content-Conditioned Ensemble Classifier.* Preprint, [arXiv:2611.13595](https://arxiv.org/abs/2611.13595).
I tested whether a group of LLMs can check a company's financial statements against accounting rules, and built a classifier that decides how far to trust their combined answer.

A second paper, on the security of LLM judges, is under review.

<details>
<summary>Earlier experience and certifications</summary>
<br>

Three years as a software engineer before Farpoint: web platforms in Python and TypeScript, then healthcare claims systems in C#.

AWS Certified Machine Learning Specialty · CompTIA Security+ · ISC2 Certified in Cybersecurity

</details>

I like talking about agents, LLM evaluation and AI security. The links at the top are the best way to reach me.
