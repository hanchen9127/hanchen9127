<div align="center">
  <h1>Hi, I'm Hanchen Wang</h1>
  <h3>Software Engineer · AI Agent Systems · Sydney</h3>
  <p>I build useful software, reliable AI systems, and the engineering process around them.</p>
  <p><b>The University of Sydney</b> · Master of Computer Science · B. Advanced Computing (Honours), First-Class · Dean's List 2025</p>
  <a href="https://www.linkedin.com/in/hanchen-wang-a55aa0426/"><img src="https://img.shields.io/badge/LinkedIn-Hanchen%20Wang-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:hcwang9127@gmail.com"><img src="https://img.shields.io/badge/Email-hcwang9127%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Open%20to%20Software%20%26%20AI%20Engineering%20roles-2EA043?style=for-the-badge" alt="Open to Software and AI Engineering roles"/>
  <img src="https://img.shields.io/badge/Full%20work%20rights%20in%20Australia-555555?style=for-the-badge" alt="Full work rights in Australia"/>
</div>

---

## Selected work

<table>
<tr>
<td width="50%" valign="top">

### Hej · Project Manager

> AI-assisted data annotation platform, built for Arc Intelligence.

| Team | Delivery | Performance |
|---|---:|---:|
| 8 people, 7 sprints | 63/63 stories | 405 → 7 requests |

Led Scrum delivery and release assurance, and personally fixed N+1 reads with batched endpoints.

**Annotation page 3.39 s → 0.57 s · Dashboard −83%**

Python · FastAPI · PostgreSQL · Next.js · React · GitHub Actions

</td>
<td width="50%" valign="top">

### [ThinkXecAI](https://github.com/hanchen9127/ThinkXecAI) · Solo Developer

> Open-source Java agent platform with tool use, RAG, and live execution traces.

| Runtime | Retrieval | Quality |
|---|---:|---:|
| Think-Execute loop | Naive / Hybrid / Agentic | 2,400+ tests in CI |

Built alone from zero to [v2.0](https://github.com/hanchen9127/ThinkXecAI/releases/tag/v2.0.0), spec-first, with every decision recorded: [106 ADRs](https://github.com/hanchen9127/ThinkXecAI/tree/main/docs/adr).

Java 21 · Spring AI · PostgreSQL + pgvector · BM25 · React · SSE · Docker

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Smart Food Expiry Tracker](https://github.com/Jingwei-Lin/smart-food-expiry-tracker) · Technical Lead

> Mobile app that turns groceries into expiry reminders, recipes, and donations.

| Contribution | Coverage | Product flow |
|---|---:|---|
| 67/168 commits (40%), team of 4 | 200+ Jest tests | Barcode → reminders → recipes → donation |

Built barcode lookup, a multi-provider LLM recipe pipeline, and an offline-safe donation data pipeline.

TypeScript · React Native (Expo) · Jest · Open Food Facts · OpenStreetMap

</td>
<td width="50%" valign="top">

### [MA-AIF](https://github.com/hanchen9127/factorised-MA-AIF) · Honours Research

> Multi-agent active inference for repeated strategic games, supervised by Dr Michael Harré.

| Method | Evaluation | Result |
|---|---:|---:|
| Bayesian Model Reduction | 240 controlled simulations | First-Class Honours |

Extended an AAMAS 2025 framework so agents can learn, forget, and adapt across games.

Python · PyTorch · NumPy · SciPy · pandas

</td>
</tr>
</table>

---

## Project details

<a name="hej"></a>

<details>
<summary><b>Hej: delivery, release assurance, and performance</b></summary>

<br>

**Delivery.** Ran weekly Scrum for an 8-person University of Sydney capstone team around the client's meetings, turning the client's principles into design proposals.

| Outcome | |
|---|---:|
| User stories delivered | 63 / 63 |
| Merged PRs | 96 |
| Inherited defects closed | 30 / 30 |

**Release assurance.** An 88-case evaluation harness running against the real API, a release gate, a claim–evidence matrix, and structured handover documentation.

**AI-assisted team tooling.** An Agent Skill that keeps contribution records up to date, a delivery dashboard, and spec-driven onboarding workflows.

**Performance.** There was no slow query, just too many fast ones: a 200-item page sent 404 requests and ran 6,882 SQL statements. I batched the reads and removed the per-item repetition, and the output stayed identical.

| Page | Before → after | Requests |
|---|---:|---:|
| Annotate, 200 items | 3,390 → **571 ms** (5.9×) | 405 → 7 |
| Project page, 8 tasks | 119 → **49 ms** (−59%) | 13 → 6 |
| Dashboard, 51 projects | 519 → **89 ms** (−83%) | 107 → 9 |

*The repository is private (client work), so details are available on request.*

</details>

<a name="thinkxecai"></a>

<details>
<summary><b>ThinkXecAI: architecture, decisions, and retrieval</b></summary>

<br>

<p align="center">
  <img src="assets/thinkxecai-agentic-run.gif" width="760" alt="An Agentic run: a chat is opened from the overview, the question is sent, the agent searches the knowledge bases and reads documents step by step, then answers with sources"/>
  <br><sub>An Agentic run on the synthetic FlowPay benchmark, started from the overview: five tool steps, then an answer that names its sources.<br>Retrieval works across English and Chinese: this knowledge base is mostly Chinese, so an English question is answered in English, citing Chinese section titles.</sub>
</p>

```mermaid
flowchart LR
  UI["React trace UI"] -->|message| RUN

  subgraph AGENT["Agent run · Spring Boot"]
    direction TB
    RUN["Run queue<br/>one run per chat"] --> THINK["Think<br/>model picks the next step"]
    THINK -->|tool call| EXEC["Execute<br/>guarded tools"]
    EXEC -->|result| THINK
  end

  THINK <--> LLM["Model registry<br/>DeepSeek · Qwen · Gemini"]

  EXEC --> RAG
  EXEC --> DATA["Data tools<br/>read-only SQL · typed lookups"]

  subgraph RAG["Retrieval modes"]
    direction TB
    N["Naive<br/>exact vector search"]
    H["Hybrid<br/>vector + BM25 → fusion → re-ranker"]
    A["Agentic<br/>agent plans its own searches"]
  end

  RAG --> DB[("PostgreSQL<br/>pgvector · BM25")]
  DATA --> DB

  THINK -->|answer| SAVE["Saved with tokens<br/>and provenance"]
  SAVE -.->|SSE, every step| UI
```

**How it was built.** Spec-driven development: specs first, a written plan before every phase, then Claude Code builds to the spec. Every change passes a double review, mine first and then two reviewer subagents.

**Agent runtime.** A Think-Execute loop with tool calling, persistent conversation state, and real-time SSE streaming of each step and of the answer as it is written, with support for stopping and retrying a run. Sending is safe to repeat, each step is saved as it completes, a run cut off by a restart is marked interrupted, and a chat that loses its connection catches up on what it missed. A registry-based model layer means a new LLM provider plugs in without touching the loop.

**Safe tool use.** Server-side access checks on knowledge bases, a read-only SQL tool on its own limited login, and rejection of tool messages injected by the client.

**Retrieval (v2).** Switchable RAG modes, chosen per agent:

Knowledge bases can be in English, Chinese, or both: multilingual `bge-m3` embeddings handle meaning across languages, and the BM25 index uses the ICU tokenizer, which splits Chinese text into words ([ADR 085](https://github.com/hanchen9127/ThinkXecAI/blob/main/docs/adr/v2/adr085_bm25_tokenizer.md)).

| Mode | How it retrieves |
|---|---|
| Naive | Exact vector search with pgvector |
| Hybrid | Vector + BM25, fused, then a local re-ranker |
| Agentic | The agent plans its own searches and data queries within a budget |

A benchmark scores every mode on retrieval, answers, tool use, and cost, with model judges cross-checked by word overlap, a second judge and DeepEval. Measured first, then improved, on 240 test cases:

| | Naive | Hybrid | Agentic |
|---|---:|---:|---:|
| Evidence in the first 10 sections | 0.387 | **0.532** | — |
| Answers that pass | 0.53 | **0.60** | 0.59 |
| Multi-turn cases, with a simulated user | 0.33 | 0.42 | **0.54** |
| Tokens per case | 3,650 | 3,697 | 147,375 |

Hybrid beats Naive on evidence and answers at about the same cost; Agentic wins when a conversation holds facts back, at about 40 times the tokens ([results](https://github.com/hanchen9127/ThinkXecAI/blob/main/docs/evaluation/three-modes.md)).

Every search in the trace shows how each section was found: its dense rank, keyword rank, and re-ranker score.

<p align="center">
  <img src="assets/thinkxecai-retrieval-provenance.png" width="760" alt="Trace of a knowledge search listing each returned section with its dense rank, BM25 keyword rank and re-rank score"/>
  <br><sub>One search from the run above. The query is in English, and the sections it found are a mix of English and Chinese, because retrieval works across both languages.</sub>
</p>

**Decision records, for example:**

- [ADR 042](https://github.com/hanchen9127/ThinkXecAI/blob/main/docs/adr/v1/adr042_one_run_at_a_time_per_session.md): one run at a time per chat, so tool results never interleave
- [ADR 030](https://github.com/hanchen9127/ThinkXecAI/blob/main/docs/adr/v1/adr030_sql_tool_single_statement_own_connection.md): read-only SQL on its own connection, after a review reproduced a write
- [ADR 088](https://github.com/hanchen9127/ThinkXecAI/blob/main/docs/adr/v2/adr088_exact_vector_search.md): exact vector search replaced the HNSW index, which could silently miss sections
- [ADR 087](https://github.com/hanchen9127/ThinkXecAI/blob/main/docs/adr/v2/adr087_hybrid_pipeline.md): Hybrid fuses dense and BM25 results by reciprocal rank, then re-ranks them
- [ADR 103](https://github.com/hanchen9127/ThinkXecAI/blob/main/docs/adr/v2/adr103_sse_resume_and_streaming.md): numbered messages let a chat resume after a lost connection, while the answer streams as it is written

</details>

<a name="food-tracker"></a>

<details>
<summary><b>Smart Food Expiry Tracker: data pipelines and user research</b></summary>

<br>

<table>
<tr>
<td align="center" width="33%"><img src="assets/food-scan.gif" width="220" alt="Scanning a barcode to add an item to the fridge"/><br><sub>Scan a barcode, get an expiry date</sub></td>
<td align="center" width="33%"><img src="assets/food-recipes.gif" width="220" alt="Ticking fridge items and generating recipes with an LLM"/><br><sub>Recipes from what's about to expire</sub></td>
<td align="center" width="33%"><img src="assets/food-donation.png" width="220" alt="List of nearby food banks and soup kitchens with distances"/><br><sub>Nearby donation points, from OpenStreetMap</sub></td>
</tr>
</table>

<sub>Screens from the team's <a href="https://github.com/Jingwei-Lin/smart-food-expiry-tracker/tree/main/userguide">user guide</a>, recorded on a real phone.</sub>

- **Barcode lookup** through Open Food Facts, with shelf-life estimated by category
- **Multi-provider LLM recipe pipeline** with structured JSON validation, secure API key storage, and unified error handling
- **Donation data pipeline** built on OpenStreetMap, with offline snapshots, a backup-server fallback, and protection against overwriting good data with empty data
- **UX from a 4-person think-aloud study:** shows item creation dates, and adds swipe-to-delete with confirmation
- Tested on iOS and Android; 78/80 in the codebase assessment

</details>

<a name="ma-aif"></a>

<details>
<summary><b>MA-AIF: research question, method, and finding</b></summary>

<br>

**Thesis:** *Learn to Forget: Bayesian Model Reduction in Strategic Multi-Agent Active Inference* (First-Class Honours)

<p align="center">
  <img src="assets/ma-aif-bmr-flowchart.png" width="640" alt="Flowchart of learning the transition model with Bayesian Model Reduction: baseline and proposed Epsilon BMR, reduced prior and posterior, evidence comparison, model selection or averaging"/>
  <br><sub>How an agent learns its transition model with BMR: the baseline method and the proposed Epsilon BMR, which prunes weak beliefs before comparing and averaging models.</sub>
</p>

- Added **Bayesian Model Reduction** so agents prune and average their learned world models, which lets them forget and adapt across strategic games
- Designed a **belief separation** metric that measures how clearly an agent's model tells apart keeping its current role from switching
- **240 controlled simulations:** 3 conditions × 4 game sequences × 20 seeds, 1,000 steps each
- **Reproducible pipeline:** CSV-driven game generation, Nash equilibrium computation, chi-square and Fisher's exact tests
- **Finding:** pruning cuts both ways. It preserves prior strategic knowledge but increases short-term surprise.

<p align="center">
  <img src="assets/ma-aif-vfe-surprise.png" width="760" alt="Grid of free-energy curves over 1,000 steps for three BMR conditions and four game sequences, 20 runs each with the mean highlighted"/>
  <br><sub>Surprise (variational free energy) over 1,000 steps, 20 seeds per plot; rows are BMR conditions, columns are game sequences. In the Chicken sequences, returning to the first game surprises agents without BMR or with baseline BMR the most; Epsilon BMR is less surprised and settles faster.</sub>
</p>

</details>

---

## Education

**The University of Sydney**

- Master of Computer Science · 2026
- Bachelor of Advanced Computing (Honours) · 2022–2025 · **First-Class Honours**
- Majors: Software Development; Data Science and Artificial Intelligence · WAM 80+
- Dean's List of Excellence in Academic Performance, 2025

## Skills

| Area | |
|---|---|
| Languages & frameworks | Java · Python · TypeScript · SQL · Spring Boot · Spring AI · FastAPI · React · React Native |
| Data & infrastructure | PostgreSQL · pgvector · BM25 · Docker · GitHub Actions |
| AI engineering | Agent architecture · RAG · Prompt and context engineering · Evaluation |
| AI-assisted development | OpenSpec / Spec-Kit · Claude Code · MCP servers · Agent Skills · AI-assisted code review |
| Engineering practice | Automated testing · Performance profiling · Technical documentation · Scrum · Jira |

## Also

| Project | What it shows |
|---|---|
| [SupportGenerator](https://github.com/hanchen9127/SupportGenerator) | Python geometry algorithms and automated tests for 3D-printing support structures (Asiga project) |
| [GeneAnalysis](https://github.com/hanchen9127/GeneAnalysis) | R Shiny and machine-learning classifiers for kidney-transplant outcomes across 636 patients |

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=hanchen9127&label=Profile%20views&color=555555&style=flat" alt="Profile views"/>
</p>
