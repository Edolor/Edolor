# Aghoghomena (Mena) Akasukpe

I build LLM agents and the tests that decide whether they are ready to ship. I'm a forward deployed AI engineer at [Farpoint Technologies](https://www.farpointhq.com/) in the Greater Toronto Area, which means I work inside a client's team, find the work a model can take off them, and get it into production.

[aghoghomena.com](https://www.aghoghomena.com) · [Case studies](https://www.aghoghomena.com/work) · [Writing](https://www.aghoghomena.com/writing) · [LinkedIn](https://www.linkedin.com/in/aghoghomena-akasukpe/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tools-dark.svg">
  <img src="assets/tools-light.svg" width="840" alt="Agents: MCP, LangGraph, LangChain, CrewAI, Vertex AI. Data and ops: PostgreSQL, MongoDB, Docker, Kubernetes, Terraform, GitHub Actions, OpenTelemetry, Prometheus, Grafana. Languages: Python, TypeScript, C#, Go. Web: Next.js, React, Vue, FastAPI, Django, Laravel, .NET, Electron.">
</picture>

## Built on my own time

Four projects I built alone. Each one started from a question I wanted answered.

<table>
<tr>
<td valign="top" width="50%">
<a href="https://www.aghoghomena.com/work/inlet-five-frameworks"><img src="assets/inlet.jpg" alt="Leaderboard of five agent frameworks scored on 55 patient messages"></a>
<br><br>
<b><a href="https://www.aghoghomena.com/work/inlet-five-frameworks">One agent, five frameworks</a></b>
<br>
<i>Does the agent framework you pick change how good the agent is?</i>
<br><br>
I built a helpdesk for a made-up clinic, then built the same patient-intake agent five times: in LangGraph, CrewAI, Strands Agents, Microsoft Agent Framework and Google ADK. All five use one MCP server, one prompt and one scorer over 55 patient messages. Accuracy came out between 84.8% and 87.3%, too close to separate, and every build caught all 8 emergencies. What did differ was what each framework passed to the model, and one cost more than twice as much per run. <a href="https://www.aghoghomena.com/writing/one-agent-five-frameworks">Read the write-up</a>.
</td>
<td valign="top" width="50%">
<a href="https://www.aghoghomena.com/work/reelkit"><img src="assets/reelkit.jpg" alt="Reelkit video editor with a timeline and an assistant panel"></a>
<br><br>
<b><a href="https://www.aghoghomena.com/work/reelkit">Reelkit</a></b>
<br>
<i>Can a small model running on a laptop edit video?</i>
<br><br>
A desktop video editor that a model edits through the same operations a person uses: 53 MCP tools and one shared undo history. I wrote a benchmark that grades each edit by looking at the frames it produced. After fixing what the first run exposed, two small local models (4 and 9 billion parameters, on a 6 GB laptop GPU) passed 95.2% and 94.2% of the checks across 150 challenges on real NASA footage.
</td>
</tr>
<tr>
<td valign="top">
<a href="https://namebreeder.vercel.app"><img src="assets/namebreeder.jpg" alt="Namebreeder home page"></a>
<br><br>
<b><a href="https://github.com/Edolor/namebreeder">Namebreeder</a></b> · <a href="https://namebreeder.vercel.app">try it live</a>
<br>
<i>Why is naming something still a list of 50 suggestions?</i>
<br><br>
You describe what you are naming in one line and get eight names on a canvas. Drag one name onto another and four new ones come back. Each name is checked against domain registries for a free address, and the ones you keep show the history of the word with its sources. When you say why you dislike a name, that becomes a rule every later batch follows.
</td>
<td valign="top">
<a href="https://room.aghoghomena.com"><img src="assets/reading-room.jpg" alt="A 3D reading room with glass orbs on pedestals in front of bookshelves"></a>
<br><br>
<b><a href="https://www.aghoghomena.com/work/reading-room-3d">The reading room</a></b> · <a href="https://room.aghoghomena.com">walk in</a>
<br>
<i>What if a portfolio was a place?</i>
<br><br>
My home page as a dim 3D library, built with React Three Fiber. Each piece of work sits inside a glass orb, and groups of work open into their own alcove. It works from the keyboard, respects the reduced-motion setting, and can be driven by hand gestures through a laptop camera.
</td>
</tr>
</table>

## Built at work

This code is private, so here it is in words. The numbers come from our own test sets on each project.

| The problem | What I built | How it is checked |
| --- | --- | --- |
| **A resume parser that misses work history.** A recruitment platform was paying a vendor for a parser that left out more than a quarter of what candidates had done. | An LLM parser that must point to the line in the resume each fact came from. A fact it can't tie to a line is dropped. | On 18 hand-labelled test cases it found all of the work history. The vendor's parser found 72%. |
| **Call summaries nobody can trust.** The same platform runs interviews over video, and a summary that misquotes a candidate is worse than none. | In-app video calls with transcripts and LLM summaries. | Every quote in a summary is checked against the transcript before it is shown. |
| **A phone agent untested on difficult callers.** A colleague had built a voice agent for intake calls. | I extended it so each answer carries the caller's own words, then built a simulator that plays 65 kinds of caller against it: people who interrupt, ramble and change their minds. | An LLM judge grades each simulated call, so we see which callers it gets wrong before a real one does. |
| **Lender agreements reviewed by hand.** A real-estate developer's team read each agreement clause by clause for terms that would hurt them. | An assistant that goes through the agreement the same way and quotes the clause behind every issue it raises. | 106 cases with known right answers, rerun on every change. |
| **A funding grant that has to become a plan.** A tourism organization receives grants with pages of conditions, and someone has to turn each into a budgeted campaign. | An MCP server with 14 tools, so an agent can read the grant and build the campaign in Asana, the project tool the team already uses. | The plan arrives as 108 ordinary tasks that the team reviews and edits. |
| **An agent that can change things on your computer.** Farpoint's own product is a desktop app where you describe the work in chat and an agent does it. I spent five months on what that agent can reach. | Its MCP client (the piece that connects it to outside tools, with OAuth sign-in), its memory of past conversations, and its control of a browser. | More than 1,200 tests on the MCP client. Anything that changes something runs in two steps: the agent prepares it, a person approves it, then it runs. |

More on the last one: [agent infrastructure for an AI coding desktop app](https://www.aghoghomena.com/work/agentic-coding-platform).

## Research

Teams now use one LLM to grade another's work. My MSc thesis at Ontario Tech (completed 2026) asked how easily that judge can be tricked by text planted in what it is grading, and how to defend it.

- *IFRS Compliance Verification: An Open Multi-LLM Benchmark and Content-Conditioned Ensemble Classifier.* Preprint, [arXiv:2611.13595](https://arxiv.org/abs/2611.13595). I tested whether a group of LLMs can check a company's financial statements against accounting rules, and built a classifier that decides how far to trust their combined answer.
- *A Per-Bag Suspicion-Based Bagging Strategy for Fighting Poisoning Attacks in Classification.* Published by IEEE, Privacy, Security and Trust Conference (PST 2025). [Paper](https://www.researchgate.net/publication/398309325_A_Per-Bag_Suspicion-Based_Bagging_Strategy_for_Fighting_Poisoning_Attacks_in_Classification). A defence for models trained on data an attacker has tampered with. One small autoencoder per class learns what clean samples look like, and a sample its own class's autoencoder reconstructs badly is less likely to be used for training. With half the labels on MNIST flipped, the ensemble still reached 98.06% accuracy.
- A third paper, on the security of LLM judges, is under review.

## Writing

- [One agent, five frameworks](https://www.aghoghomena.com/writing/one-agent-five-frameworks). The full method and results behind the benchmark above.
- [What building and breaking AI systems taught me](https://www.aghoghomena.com/writing/building-and-breaking-ai). Five families of AI attack, sorted by where the attacker acts.
- [Role-based access control using Next.js middleware](https://www.aghoghomena.com/writing/role-based-access-control-nextjs-middleware). A walkthrough with the full code.

<details>
<summary>Smaller projects</summary>
<br>

- **[Edolor](https://www.aghoghomena.com/work/edolor-organizer).** A macOS menu-bar organizer I use every day, with its own MCP server so coding agents can read and change the same data the app shows.
- **[Site assistant](https://www.aghoghomena.com/work/site-assistant).** An assistant that answers questions about my work only from my site's own pages, with a hard daily spending limit. Built and tested, not live yet.
- **[ZenboBridge](https://www.aghoghomena.com/work/zenbo-bridge).** Turns an ASUS Zenbo home robot into something you can script from a Mac over Wi-Fi.
- **[Cipher Whisperer](https://github.com/Edolor/cipherwhisperer).** A LangGraph pipeline that pulls a coded passage out of a message, guesses the cipher and tries to break it.
- **Model poisoning demo** ([frontend](https://github.com/Edolor/poisoning_face_recognition_frontend), [backend](https://github.com/Edolor/poisoning_face_recognition_backend)). A poisoning attack on a fine-tuned face recognition model, with a page to try it.

</details>

<details>
<summary>Earlier experience and certifications</summary>
<br>

Three years as a software engineer before Farpoint: web platforms in Python and TypeScript, then healthcare claims systems in C#.

AWS Certified Machine Learning Specialty · CompTIA Security+ · ISC2 Certified in Cybersecurity

</details>
