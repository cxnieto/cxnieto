<h1 align="center">Christian Xavier Nieto</h1>

<p align="center">
  <strong>Applied AI Developer</strong> · Building Systems. Designing Experiences.<br>
  Panama · UTC-5 · open to internships, junior roles and remote work
</p>

<p align="center">
  <img alt="I build AI products that work outside the notebook" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&pause=1400&color=64FFDA&center=true&vCenter=true&width=620&lines=I+build+AI+products+that+work+outside+the+notebook;Voice+assistants+%C2%B7+tool-using+agents+%C2%B7+local+LLMs;From+microphone+to+answer%2C+understanding+every+piece" />
</p>

<p align="center">
  <a href="https://christian-nieto.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-0a0f1e?style=for-the-badge&logo=vercel&logoColor=64ffda" /></a>
  <a href="https://www.linkedin.com/in/christian-xavier-nieto/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:christianxnietog@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-64ffda?style=for-the-badge&logo=gmail&logoColor=0a0f1e" /></a>
  <a href="https://linktr.ee/christianxnietog"><img alt="Linktree" src="https://img.shields.io/badge/Linktree-39E09B?style=for-the-badge&logo=linktree&logoColor=white" /></a>
</p>

---

## What I'm building: [NEO](https://github.com/cxnieto/neo)

A voice assistant that runs **100% on your PC**. It listens, understands, acts and answers without sending your voice to any server.

```mermaid
flowchart LR
    A["Listen<br/>VAD"] --> B["Wake<br/>'Neo'"] --> C["Transcribe<br/>faster-whisper"] --> D{"Decide"}
    D -- simple command --> E["Rule<br/>no LLM"]
    D -- open question --> F["Local LLM<br/>Ollama · qwen2.5"]
    E --> G["Act<br/>tools + safety"]
    F --> G
    G --> H["Speak<br/>Piper TTS"]
```

| Stage | What it does | What I learned |
|---|---|---|
| **Listen** | Detects speech and drops silence before using the GPU | Cheap filtering before expensive processing is the best optimization |
| **Wake** | Only reacts to "Neo"; everything else is ignored | Privacy is a design decision, not a setting |
| **Transcribe** | Whisper on GPU, CPU fallback | Every hardware dependency needs a plan B |
| **Decide** | Deterministic rules first, local LLM only when needed | Not everything needs an LLM: rules are faster and predictable |
| **Act** | PC control, SQLite memory, web, screen vision | A useful agent needs limits: risk tiers, audit log, voice ID |
| **Speak** | Offline neural voice, interruptible | In voice UX, latency and barge-in matter more than the model |

**[See the interactive case study →](https://christian-nieto.vercel.app/#neo)**

## Other projects

| Project | What it is | Stack | Lesson |
|---|---|---|---|
| [**cross-games**](https://github.com/cxnieto/cross-games) | Real-time social network for gamers: chats, forums, stories, presence, Steam | TypeScript · Fastify · Socket.IO · Postgres · React | Layered back-end, raw parameterized SQL, idempotent migrations |
| [**portafolio**](https://github.com/cxnieto/portafolio) | My portfolio, with an interactive walkthrough of NEO | React 19 · TypeScript · Vite | Teaching a system by making it visible |
| [**mini-twitter-php**](https://github.com/cxnieto/mini-twitter-php) | Microblogging with auth, sessions and feeds | PHP 8 · PDO · MySQL | Session auth and prepared statements end to end |
| [**pov-parkour-game**](https://github.com/cxnieto/pov-parkour-game) | First-person parkour speedrun inspired by Wipeout | Unity · C# | Game loops: state has to survive any input order |

## Experience

- **Junior Developer, LUGANI S.A.** · Mar 2023 – present · part-time<br>
  Production systems alongside senior developers: root-cause debugging, QA and release validation. JavaScript · PHP · SQL · C++
- **Lead Programmer, Latin American Game Jam** · [No Time To Do](https://ryquedev.itch.io/no-time-to-do)<br>
  Full game shipped in 9 days with a team of 3, among 100+ participants.
- **Student Council President, UIPR Panama Campus** · Aug 2025 – Aug 2026
- **B.S. Video Game Design & Development, Inter American University of Puerto Rico** · GPA 3.86 · Dean's List · Honors Program

## Stack

| | |
|---|---|
| **Applied AI** | Python · Ollama · local LLMs · faster-whisper · Piper TTS · tool-using agents |
| **Back-end & data** | Node.js · TypeScript · Fastify · Socket.IO · PostgreSQL · SQLite · PHP · MySQL |
| **Front-end** | React · Vite · Tailwind · HTML/CSS |
| **Foundations** | C++ · C# · Unity · data structures · Git |

## Learning in public

- **Now:** AI for Video Games (GAME 3400). State machines, behavior trees, GOAP, HTN and Markov chains: how agents decide.
- **Next:** NEO 2.0, answering from my own notes (RAG) and measuring answer quality with automated evals.
- **Next:** linear algebra and probability, to understand models instead of only using them.

---

<p align="center">
  Spanish native · professional English · UTC-5 year-round, so the overlap with US business hours never shifts.<br>
  <a href="https://christian-nieto.vercel.app"><b>christian-nieto.vercel.app</b></a>
</p>
