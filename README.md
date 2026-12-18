<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="840" alt="Aghoghomena (Mena) Akasukpe. Forward Deployed AI Engineer at Farpoint Technologies, Greater Toronto Area. LLM agents, evaluation, AI security.">
</picture>

I work inside a client's team on jobs a model can do, and ship them to production. Recent work: a resume parser that beat a paid vendor's on work history, a lender-agreement reviewer checked against a 106-case test set, and a benchmark of one agent built in five frameworks. I have three research papers on AI security and evaluation, one published by IEEE.

[aghoghomena.com](https://www.aghoghomena.com) · [Case studies](https://www.aghoghomena.com/work) · [Writing](https://www.aghoghomena.com/writing) · [LinkedIn](https://www.linkedin.com/in/aghoghomena-akasukpe/)

## Built at work

This code is private, so here it is in words. Where a number appears, the last column says what it measured.

| The problem | What I built | How it is checked |
| --- | --- | --- |
| **A resume parser that misses work history.** A recruitment platform paid a vendor whose parser dropped parts of what candidates had done. | An LLM parser that must point to the line in the resume each fact came from. A fact it can't tie to a line is dropped. | On 18 hand-labelled test cases mine found all of the work history. The vendor's parser found 72% on the same cases. |
| **LLM summaries can misquote people.** A summary of a recorded interview that puts words in a candidate's mouth is a hiring risk. | Video calls inside the same platform, with transcripts and LLM summaries. | Every quote in a summary is matched against the transcript before it is shown. |
| **A phone agent untested on difficult callers.** A colleague had built a voice agent for intake calls. | I extended it so each answer is tied to what the caller said, then built a simulator that plays 65 kinds of caller against it, including ones who interrupt or change their minds. | A second model grades each simulated call, so we find the callers the agent fails before a real caller does. |
| **Lender agreements reviewed by hand.** A real-estate developer's team read each agreement clause by clause for terms that would hurt them. | An assistant that goes through the agreement the same way and quotes the clause behind every issue it raises. | A 106-case test set with known right answers, rerun on every change. |
| **A funding grant that has to become a plan.** A tourism organization receives grants with pages of conditions, and someone has to turn each one into a budgeted campaign. | A server with 14 tools, built on MCP (a standard way for a model to call outside tools), that lets an agent read the grant and build the campaign in Asana, which the team already uses. | The agent's output is 108 Asana tasks that the team reviews and edits before use. |
| **An agent that acts on your computer must not do damage.** Farpoint's own desktop app lets an agent do the work you describe in chat. | Over five months: the agent's MCP client with OAuth sign-in, its memory of past conversations, and its browser control. [Case study](https://www.aghoghomena.com/work/agentic-coding-platform). | Anything that changes something is prepared by the agent and approved by a person before it runs. The MCP client has over 1,200 tests. |

## Built on my own time

Four projects I built alone.

<table>
<tr>
<td valign="top" width="50%">
<a href="https://www.aghoghomena.com/work/inlet-five-frameworks"><img src="assets/inlet-leaderboard.jpg" alt="Leaderboard: LangGraph 87.3%, Strands Agents 87.3%, Google ADK 86.7%, Microsoft Agent Framework 85.5%, CrewAI 84.8%"></a>
<br><br>
<b><a href="https://www.aghoghomena.com/work/inlet-five-frameworks">One agent, five frameworks</a></b>
<br>
Tests whether the choice of agent framework changes how good the agent is.
<br><br>
I built a helpdesk for a made-up clinic, then built its patient-intake agent five times: LangGraph, CrewAI, Strands Agents, Microsoft Agent Framework and Google ADK. All five share one MCP server, one prompt and one scorer. Across 55 patient messages, 84.8% to 87.3% were handled fully correctly, too close to separate, and every build caught all 8 emergencies. The frameworks did differ in what they sent the model, and the most expensive cost over twice as much per run as the cheapest. <a href="https://www.aghoghomena.com/writing/one-agent-five-frameworks">Write-up</a>.
</td>
<td valign="top" width="50%">
<a href="https://www.aghoghomena.com/work/reelkit"><img src="assets/reelkit.jpg" alt="Reelkit: a video timeline, a preview and an assistant panel listing the edits it made"></a>
<br><br>
<b><a href="https://www.aghoghomena.com/work/reelkit">Reelkit</a></b>
<br>
Tests whether small models running on a laptop can edit video.
<br><br>
A desktop video editor that a model edits through the same operations a person uses: 53 MCP tools and one shared undo history. I wrote a benchmark of 150 challenges on real NASA footage, graded by inspecting the frames each edit produced. After I fixed the problems the first run showed, two small local models (4 and 9 billion parameters, on a 6 GB laptop GPU) passed 95.2% and 94.2% of the checks.
</td>
</tr>
<tr>
<td valign="top">
<a href="https://namebreeder.vercel.app"><img src="assets/namebreeder-canvas.jpg" alt="Namebreeder canvas with four name cards, one being dragged onto another"></a>
<br><br>
<b><a href="https://github.com/Edolor/namebreeder">Namebreeder</a></b> · <a href="https://namebreeder.vercel.app">try it live</a>
<br>
Name generators hand you a long list with no way to steer it.
<br><br>
Here you describe what you are naming in one line and get eight names on a canvas. Drag one name onto another and four new ones come back. Each name is checked against domain registries for a free address, and the ones you keep show the history of the word with its sources. Tell it why you dislike a name and later batches follow that rule.
</td>
<td valign="top">
<a href="https://room.aghoghomena.com"><img src="assets/reading-room.jpg" alt="A 3D library with three glass orbs on pedestals in front of bookshelves"></a>
<br><br>
<b><a href="https://www.aghoghomena.com/work/reading-room-3d">The reading room</a></b> · <a href="https://room.aghoghomena.com">walk in</a>
<br>
A portfolio you walk through.
<br><br>
My home page as a dim 3D library, built with React Three Fiber. Each piece of work sits inside a glass orb, and a group of work opens into its own alcove. It can be used from the keyboard alone and honours the reduced-motion setting.
</td>
</tr>
</table>

## Tools

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/toolkit-dark.svg">
  <img src="assets/toolkit-light.svg" width="840" alt="Agents: MCP, LangGraph, LangChain, CrewAI, Vertex AI. Data and ops: PostgreSQL, MongoDB, Docker, Kubernetes, Terraform, GitHub Actions, OpenTelemetry, Prometheus, Grafana. Languages: Python, TypeScript, C#, Go. Web: Next.js, React, Vue, FastAPI, Django, Laravel, .NET, Electron.">
</picture>

## Research

My MSc thesis at Ontario Tech (completed 2026) looked at LLMs used to audit financial statements: first whether they can do the job, then how easily text planted in what they read can push them to a wrong verdict, and how to defend them.

- *IFRS Compliance Verification: An Open Multi-LLM Benchmark and Content-Conditioned Ensemble Classifier.* Preprint, [arXiv:2611.13595](https://arxiv.org/abs/2611.13595). The first half of the thesis. I tested whether a group of LLMs can check a company's statements against accounting rules, and trained a classifier that decides how far to trust their combined answer.
- A paper on the second half, attacking and defending those LLM auditors, is under review.
- *A Per-Bag Suspicion-Based Bagging Strategy for Fighting Poisoning Attacks in Classification.* Published by IEEE, Privacy, Security and Trust Conference (PST 2025). [Paper](https://www.researchgate.net/publication/398309325_A_Per-Bag_Suspicion-Based_Bagging_Strategy_for_Fighting_Poisoning_Attacks_in_Classification). Earlier work on models trained on data an attacker has tampered with. One small autoencoder per class learns what clean samples look like, and a sample its own class's autoencoder reconstructs badly is less likely to be drawn for training. With half the labels on MNIST flipped, the ensemble still reached 98.06% accuracy.

## Writing

- [One agent, five frameworks](https://www.aghoghomena.com/writing/one-agent-five-frameworks). December 2026. The full method and results behind the benchmark above.
- [What building and breaking AI systems taught me](https://www.aghoghomena.com/writing/building-and-breaking-ai). December 2026. Five families of AI attack, sorted by where the attacker acts.
- [Role-based access control using Next.js middleware](https://www.aghoghomena.com/writing/role-based-access-control-nextjs-middleware). May 2024. A walkthrough with the full code.

<details>
<summary>Smaller projects</summary>
<br>

- **[Edolor](https://www.aghoghomena.com/work/edolor-organizer).** A macOS menu-bar organizer I use every day, with its own MCP server so coding agents can read and change the same data the app shows.
- **[Site assistant](https://www.aghoghomena.com/work/site-assistant).** Answers questions about my work only from my site's own pages, with a hard daily spending limit. It is built and tested but not live yet.
- **[ZenboBridge](https://www.aghoghomena.com/work/zenbo-bridge).** Makes an ASUS Zenbo home robot scriptable from a Mac over Wi-Fi.
- **[Cipher Whisperer](https://github.com/Edolor/cipherwhisperer).** A LangGraph pipeline that pulls a coded passage out of a message, guesses the cipher and tries to break it.
- **Model poisoning demo** ([frontend](https://github.com/Edolor/poisoning_face_recognition_frontend), [backend](https://github.com/Edolor/poisoning_face_recognition_backend)). A poisoning attack on a fine-tuned face recognition model, with a page to try it.

</details>

<details>
<summary>Earlier experience and certifications</summary>
<br>

Three years as a software engineer before Farpoint: web platforms in Python and TypeScript, then healthcare claims systems in C#.

AWS Certified Machine Learning Specialty · CompTIA Security+ · ISC2 Certified in Cybersecurity

</details>
