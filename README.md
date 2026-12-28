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

A voice assistant that runs **on your PC**. It listens, understands, acts and answers without sending your voice to any server.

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
| **Wake** | Only reacts to "Neo"; everything else is transcribed locally and discarded | Privacy is a design decision, not a setting |
| **Transcribe** | Whisper on GPU, CPU fallback | Every hardware dependency needs a plan B |
| **Decide** | Deterministic rules first, local LLM only when needed | Not everything needs an LLM: rules are faster and predictable |
| **Act** | PC control, SQLite memory, web, screen vision | A useful agent needs limits: risk tiers, audit log, voice ID |
| **Speak** | Offline neural voice, interruptible | In voice UX, latency and barge-in matter more than the model |

**[See the interactive case study →](https://christian-nieto.vercel.app/#neo)**

### NEO 2.0 · beta

Seven of the projects below now work together inside [NEO](https://github.com/cxnieto/neo).

- Starts deciding after 300 ms of silence and only acts early on safe commands (**intent-router**)
- A policy decides what the LLM may do, what needs my permission and what is denied (**toolgate**)
- Answers from my course PDFs with the page, or says it isn't there (**study-tutor**, **cited-rag**)
- Turns class recordings into deadlines for me to confirm, and survives a shutdown halfway (**class-scribe**, **durable-agent**)
- Cloud off by default, with a daily spending limit if I turn it on (**llm-relay**)
- Local web panel with history, latency per stage and the reason for each failure; Windows installer tested in CI

Measured: on 192 test phrases written by an LLM, the trained router raises correct actions from 71 to 110 and lowers wrong ones from 5 to 3. Latency with a real voice is still to be measured.

## Other projects

### Agents and MCP

| Project | What it is | Stack | Lesson |
|---|---|---|---|
| [**durable-agent**](https://github.com/cxnieto/durable-agent) | Agents that survive a crash at any point and don't repeat what they already did | Python · agents · SQLite · fault injection | The hard part is the step left halfway: sometimes the right answer is to ask a person |
| [**toolgate**](https://github.com/cxnieto/toolgate) | Policy layer between an agent and its tools, also as a proxy for any MCP server. Stops prompt injection by checking where each argument came from | Python · MCP · TOML | Asking about everything isn't security: same attacks stopped with 5 interruptions instead of 20 |
| [**bug-fixer**](https://github.com/cxnieto/bug-fixer) | Agent that goes from a GitHub issue to a pull request only a person can send: reproduces the bug with a test, fixes it, checks it in Docker | Python · agents · LLM · Docker · SWE-bench | Measure against a simple baseline: 6 of 60 on SWE-bench Lite, against 5 for one answer of the same 14B model |
| [**unity-lens**](https://github.com/cxnieto/unity-lens) | MCP server that lets Claude or any LLM client read and review a Unity project | Python · MCP · BM25 · Ollama · pytest | Measure before trusting: evals on my own games guided the fix for its false positives |
| [**grounded-npc**](https://github.com/cxnieto/grounded-npc) · [play](https://github.com/cxnieto/grounded-npc/releases/latest) | Unity 6 characters that talk with a local LLM: the model proposes, a judge checks it and GOAP plans it. Per-character memory and a playable demo | Unity 6 · C# · GOAP · Ollama · BM25 | The model proposes, the game decides. 20 held-out requests, three times each: 21 of 30 done, and no unwanted change in the other 30 |
| [**agent-arena**](https://github.com/cxnieto/agent-arena) | State machine, behavior tree, GOAP, MCTS and an LLM play the same tactics game ([watch](https://cxnieto.github.io/agent-arena/)) | TypeScript · MCTS · GOAP · LLM | Looking ahead beats rules written by hand: MCTS won 83% of its games |

### RAG, evaluation and serving

| Project | What it is | Stack | Lesson |
|---|---|---|---|
| [**spanbook**](https://github.com/cxnieto/spanbook) | Self-hosted tracing and evaluation for LLM apps: Python SDK, versioned datasets, prompt comparison with statistics and a CI gate | Python · FastAPI · Postgres · React · TypeScript · Docker | A judge that makes mistakes hides real drops, so it has to be calibrated against human labels first |
| [**cited-rag**](https://github.com/cxnieto/cited-rag) | Answers questions about a folder of Markdown in English or Spanish, cites the lines and removes what it can't back up | Python · RAG · ONNX · SQLite · FastAPI | My first hybrid search was worse than embeddings alone, and only the evals showed it |
| [**evalgate**](https://github.com/cxnieto/evalgate) | Regression tests for prompts and models that tell a real drop from noise | Python · evals · CI | A build that fails on any drop is wrong half of the time |
| [**llm-relay**](https://github.com/cxnieto/llm-relay) | Gateway for LLM APIs with fallback, cache, metrics and budgets that hold under load | Python · FastAPI · streaming | A spending limit only works if it holds with many calls at once |
| [**ask-sql**](https://github.com/cxnieto/ask-sql) | Questions in Spanish or English to safe SQL, always visible | Python · LLM · SQLite · evals | Showing the values of the columns helped more than a bigger model |

### Models: training and inference

| Project | What it is | Stack | Lesson |
|---|---|---|---|
| [**intent-router**](https://github.com/cxnieto/intent-router) | Trained classifier that decides in about 3 ms if a voice command needs an LLM | Python · NumPy · embeddings · ONNX | Knowing when not to act: 2 wrong actions, against 16 with rules and 28 with a 7B LLM |
| [**bare-llm**](https://github.com/cxnieto/bare-llm) | Runs Qwen2.5 1.5B and SmolLM2 from scratch, with no libraries, checked token by token against transformers and llama.cpp | C++20 · transformer · GGUF | Text that sounds right proves nothing: compare every token with a reference |
| [**aula-lm**](https://github.com/cxnieto/aula-lm) | Qwen2.5 1.5B fine-tuned with LoRA to help students in Spanish, against the original with the same evaluation | PyTorch · LoRA · evals · GGUF | Not better by my own rules: study plans 58% to 96%, instruction following 33% to 25% |
| [**cuentista**](https://github.com/cxnieto/cuentista) | Spanish story model trained from scratch, exported to GGUF and run by bare-llm | PyTorch · GGUF · C++ | Training and serving must agree: 52/52 same top token |
| [**dreamcart**](https://github.com/cxnieto/dreamcart) · [play](https://cxnieto.github.io/dreamcart/) | A Breakout dreamed by a neural network, playable in the browser next to the real game | PyTorch · ONNX · WebAssembly | Models trained only on real frames collapse on their own mistakes |

### Apps

| Project | What it is | Stack | Lesson |
|---|---|---|---|
| [**nodo**](https://github.com/cxnieto/nodo) | Launcher that installs, checks, updates and opens my eleven games and my programs, with an MCP server so an agent can drive it | Electron · TypeScript · React · MCP | A failed update must leave the old version working |
| [**lienzo**](https://github.com/cxnieto/lienzo) · [try it](https://cxnieto.github.io/lienzo/) | Layered photo editor in the browser: masks, PSD, background removal on the device and written orders | TypeScript · Canvas · ONNX | Not every order needs an LLM: rules understood 45 of 50 new phrases, written by an AI |
| [**surco**](https://github.com/cxnieto/surco) · [try it](https://cxnieto.github.io/surco/) | Music player without ads that maps songs by how they sound | TypeScript · Web Audio · DSP | Tempo detectors mistake double and half: 38 of 48 exact on generated songs |
| [**criba**](https://github.com/cxnieto/criba) | Finds copies, old versions, similar photos and junk across folders, OneDrive and Google Drive. Not tried on real accounts yet | Python · rclone · SQLite | Read the file again right before moving it to the trash: 460 simulated cleanups, 290 with a failing connection, and the last copy was never lost |
| [**llavero**](https://github.com/cxnieto/llavero) | One encrypted place for API keys, passwords and 6-digit codes, opened with the fingerprint of the phone. No outside audit | Electron · cryptography · WebAuthn | Say the limits first: it was tested with a simulated phone |
| [**ganga**](https://github.com/cxnieto/ganga) | Chrome extension that tells real Amazon deals from inflated discounts. Tested on made-up pages, not the live site | JavaScript · Chrome extension | Better to miss a deal than to name the wrong product: 21 of 25 new titles right, 1 wrong |
| [**study-tutor**](https://github.com/cxnieto/study-tutor) | Local app that turns course PDFs, photos and photocopies into a guide, cited cards and a daily spaced review | Python · FastAPI · SQLite · FSRS | Read what the model answers, don't just count it |
| [**class-scribe**](https://github.com/cxnieto/class-scribe) | Tasks, dates and decisions with their minute from class or meeting recordings | Python · Whisper · LLM | Keep a held-out set: 27/27 tuned vs 6/11 new |
| [**contract-diff**](https://github.com/cxnieto/contract-diff) | Clause-aware comparison of contract versions, also on scanned paper: money, deadlines, duties | Python · NLP · LLM | Small models put changes under the wrong clause; check every line |
| [**invoice-lens**](https://github.com/cxnieto/invoice-lens) | Reads invoices from Panama, as PDF or scans, into validated data, with a review page for what it can't prove | Python · FastAPI · LLM | What matters isn't reading everything, it's not approving something wrong |
| [**legible**](https://github.com/cxnieto/legible) | Reads scanned pages in Spanish and English on the device. contract-diff, study-tutor, invoice-lens and criba use it | Python · ONNX · NumPy | The order and the angle of the page matter as much as the letters: 0.31% wrong on 70 generated pages, still to be measured on real paper |
| [**street-watch**](https://github.com/cxnieto/street-watch) | Street-damage reports with photo checks, repeat detection and a repair queue | Python · FastAPI · CV · LLM | Rules missed lowercase streets; a model forced to quote fixed most |
| [**code-atlas**](https://github.com/cxnieto/code-atlas) | Call map, change impact and a reading tour for Python projects, checked against traced test runs | Python · AST · LLM | Static analysis needs a runtime check: 821 of 946 real calls found |

### Developer tools

None of them uses an AI model. Each README says what was measured and what was not.

| Project | What it is | Stack | Lesson |
|---|---|---|---|
| [**will-it-break**](https://github.com/cxnieto/will-it-break) | Before you upgrade a Python library, shows which of your lines would stop working, with a small program that proves it | Python · AST · uv | Running beats guessing: broken lines found in 15 of 16 real projects, and 81 of 86 were later changed by the projects themselves |
| [**neveroffline**](https://github.com/cxnieto/neveroffline) | Adds an offline mode to an existing website and proves nothing is lost by breaking the connection while it is used | JavaScript · service worker · SQLite | 500 of 500 writes arrived once with the server's help; without it, 100 arrived more than once |
| [**whytrace**](https://github.com/cxnieto/whytrace) | Click a wrong value on screen and get the line that caused it, from React to SQL | React · Python · FastAPI · AST | Changing a value and looking at the screen proves more than reading the code |
| [**twinport**](https://github.com/cxnieto/twinport) | Uses an old app and its rewrite at the same time and shows where they answer differently | Python · PHP · FastAPI | Use the old app twice, or its own noise looks like a bug |
| [**headroom**](https://github.com/cxnieto/headroom) | Predicts how much faster an asyncio program would get before you optimize it | Python · asyncio · simulation | A profiler's percentage is not what you would gain |
| [**by-example**](https://github.com/cxnieto/by-example) | Cleans a spreadsheet from a few example results, in the browser | JavaScript · program synthesis | Knowing when to doubt matters: 84% of 177 held-out tasks with five examples, 31% with one |
| [**dress-rehearsal**](https://github.com/cxnieto/dress-rehearsal) | Rehearses a Postgres change on a copy under traffic and says what would stop | Python · PostgreSQL | A quick change can still stop the whole app because of its lock |
| [**fix-this-page**](https://github.com/cxnieto/fix-this-page) | Browser extension that repairs pale text, unnamed buttons and controls the keyboard cannot reach | JavaScript · WCAG · axe-core | A tool can check that a button has a name, not that it is the right one |
| **run-anything** (private) | Works out how to start a repository and supplies what is missing | Python · Node.js · uv | Installing libraries as they were on the day of the last commit fixes more than any trick |
| [**samemachine**](https://github.com/cxnieto/samemachine) | Finds which difference between two computers makes a program fail on one of them | Python · delta debugging | Sometimes the cause can only be proved from the other side |

### Full-stack

| Project | What it is | Stack | Lesson |
|---|---|---|---|
| [**cross-games**](https://github.com/cxnieto/cross-games) | Real-time social network for gamers: chats, forums, stories, presence, Steam | TypeScript · Fastify · Socket.IO · Postgres · React | Layered back-end, raw parameterized SQL, idempotent migrations |
| [**portafolio**](https://github.com/cxnieto/portafolio) | My portfolio, with an interactive walkthrough of NEO | React 19 · TypeScript · Vite | Teaching a system by making it visible |
| [**mini-twitter-php**](https://github.com/cxnieto/mini-twitter-php) | Microblogging with auth, sessions and feeds | PHP 8 · PDO · MySQL | Session auth and prepared statements end to end |

### Games

Finished versions of my older projects, in Unity 6 and C# except the last one, which runs in the browser. The rules are kept apart from the engine and tested.

| Game | What it is |
|---|---|
| [**Wickwarden**](https://github.com/cxnieto/Wickwarden) | First-person horde shooter about keeping one candle lit |
| [**Boomasaur**](https://github.com/cxnieto/Boomasaur) | Idle clicker: raise dinosaurs, then aim the meteor yourself |
| [**Smorcery**](https://github.com/cxnieto/Smorcery) | Hand-drawn action platformer with 48 connected rooms |
| [**Gridflare**](https://github.com/cxnieto/Gridflare) | Comic book street racer with cups, ghosts and a daily challenge |
| [**Seedsort**](https://github.com/cxnieto/Seedsort) | Puzzle game about binary search trees |
| [**¡Ya casi llego!**](https://github.com/cxnieto/ya-casi-llego) · [play](https://christian-nieto.vercel.app/ya-casi-llego/index.html) | 3D board game for the browser, alone or online. Based on the printed game I made with Josef Tercero-Davis |

More: [Emberwisp](https://github.com/cxnieto/Emberwisp), [Parcelbot](https://github.com/cxnieto/Parcelbot), [Spinwake](https://github.com/cxnieto/Spinwake), [Moonfletch](https://github.com/cxnieto/Moonfletch), [Moplight](https://github.com/cxnieto/Moplight), [Clawbonk](https://github.com/cxnieto/Clawbonk).

## Experience

- **Junior Developer, LUGANI S.A** · Mar 2023 – present · part-time<br>
  Production systems alongside senior developers: root-cause debugging, QA and release validation. JavaScript · PHP · SQL · C++
- **Lead Programmer, Latin American Game Jam** · No Time To Do<br>
  Full game shipped in 9 days with a team of 3, among 100+ participants.
- **Student Council President, UIPR Panama Campus** · Aug 2025 – Aug 2026
- **B.S. Video Game Design & Development, Inter American University of Puerto Rico** · GPA 3.90 · Dean's List · Honors Program<br>
  Data structures, C++ OOP, databases, web programming and AI for video games (behavior trees, GOAP, HTN, Markov chains)

## Stack

| | |
|---|---|
| **Applied AI** | Python · tool-using agents · RAG · MCP · evals · embeddings · PyTorch · LoRA · ONNX · Ollama · local LLMs · faster-whisper · Piper TTS |
| **Back-end & data** | Node.js · TypeScript · Fastify · Socket.IO · FastAPI · PostgreSQL · SQLite · PHP · MySQL |
| **Front-end** | React · Vite · Tailwind · HTML/CSS |
| **Foundations** | C++ · C# · Unity · data structures · Git · Docker · GitHub Actions |

## Learning in public

- **Now:** NEO 2.0. The beta is built; next is measuring its latency and its answers from my notes on my own PC.
- **Next:** linear algebra and probability, to understand models instead of only using them.

---

<p align="center">
  Spanish native · professional English · UTC-5 year-round, so the overlap with US business hours never shifts.<br>
  <a href="https://christian-nieto.vercel.app"><b>christian-nieto.vercel.app</b></a>
</p>
