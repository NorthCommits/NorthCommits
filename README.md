<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" alt="Swapnil Bhattacharya, GenAI engineer working on agents, RAG and LLM systems" width="100%">
</picture>

<p align="center">
  <a href="https://swapnil-bhattacharya-portfolio.vercel.app/"><img src="https://img.shields.io/badge/-Portfolio-0f766e?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/swapnilaiengineer/"><img src="https://img.shields.io/badge/-LinkedIn-0077B5?style=flat-square" alt="LinkedIn"></a>
  <a href="https://pypi.org/project/routeforge/"><img src="https://img.shields.io/badge/-PyPI-3775A9?style=flat-square&logo=pypi&logoColor=white" alt="PyPI"></a>
</p>

### Hi, I'm Swapnil

Your AI demo works. Now what? Getting it into a regulated team's daily workflow is the hard part, and that's where I work.

I'm a GenAI software engineer at Indegene in Hyderabad, building agents and RAG applications for healthcare and life sciences. I rarely start from a spec. I start from a slow review queue, or thousands of documents nobody can search, then build the fix and stay with it through delivery.

### At work

| What I built | What it changed |
|---|---|
| Knowledge-graph RAG over 10,000+ clinical documents | 92% answer accuracy in evaluation |
| LangGraph multi-agent workflow for a pharma content process | 88% of the manual work automated |
| Vision-language classifier for medical images | 95% accuracy, review time down 40% |
| LiteLLM router with fallbacks and latency-based routing | Predictable cost and speed |

### Outside work, across the stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg">
  <img src="./assets/stack-light.svg" alt="My projects by layer. Apps: Paddock, Prism. Agents: Mitosys, membus. Retrieval: FinanceVault, Extracta. Models: routeforge, GitaGPT, TermTune. Trust: Chilman, ToolGuard, promptlock." width="100%">
</picture>

### Featured

**[Paddock](https://github.com/NorthCommits/Paddock)** · [live app](https://paddock-project.vercel.app)<br>
Your AI agents publish pages, your team comments on them, and no agent acts on a teammate's request without approval. Connects over MCP, so you bring your own agent and model.<br>
<sub>FastAPI · Next.js · Postgres · MCP · OAuth 2.1</sub>

**[Chilman](https://github.com/NorthCommits/Chillman)** · core proxy built<br>
A privacy proxy that swaps Aadhaar, PAN, phone, UPI, bank and email details for tokens before a model sees them, then restores them in the reply. Records consent and handles erasure, with India's DPDP Act in mind.<br>
<sub>Python · FastAPI · AWS Lambda · DynamoDB · CDK</sub>

**[FinanceVault](https://github.com/NorthCommits/FinanceVault)**<br>
Ask questions about SEC 10-K filings from 10 public companies and get cited answers. Adaptive chunking, BM25 plus dense search, and cross-encoder reranking.<br>
<sub>Python · FAISS · OpenAI · Streamlit</sub>

**[ToolGuard](https://github.com/NorthCommits/ToolGuard-be)** · in progress<br>
A security scanner and regression harness for the tools MCP servers expose.<br>
<sub>Python · MCP</sub>

### Libraries you can install

| Package | What it does |
|---|---|
| [`routeforge`](https://pypi.org/project/routeforge/) | Sends each prompt to a model by task, complexity and cost |
| [`promptlock`](https://pypi.org/project/promptlock/) | Prompt versioning, output validation and run logs |
| [`membus`](https://pypi.org/project/membus/) | Scoped memory that agents can share across frameworks |
| [`mitosys`](https://pypi.org/project/mitosys/) | Splits a task across sub-agents based on how much effort it needs |

<details>
<summary><b>More things I've built</b></summary>
<br>

- [GitaGPT](https://github.com/NorthCommits/GitaGPT): Qwen2.5-3B fine-tuned with LoRA, running on a Mac through MLX
- [TermTune](https://github.com/NorthCommits/termtune): pharma English-to-Dutch fine-tuning with pre-registered evaluation (in progress)
- [Extracta](https://github.com/NorthCommits/extracta-server): layout-aware document extraction that keeps the reading order
- [Prism](https://github.com/NorthCommits/Prism-backend): an AI copilot that routes each message to a suitable model
- [VecDB](https://github.com/NorthCommits/Go-Vector-Database): a small vector database in Go with HNSW search
- [gametheory-cli](https://github.com/NorthCommits/gametheory-cli): LLM agents playing the Prisoner's Dilemma and the Ultimatum Game

</details>

### Open source

Fixed a shared-metadata bug in [cognee](https://github.com/topoteretes/cognee), a graph-based memory framework, with a regression test. Merged.

### Research

- [Neurodivergence in Higher Education: Data, Practice, and Pathways to Inclusion](https://research.birmingham.ac.uk/en/publications/neurodivergence-in-higher-education-data-practice-and-pathways-to/), *Education in Practice*, 2025 (co-authored)
- [Deploying open-source tools on cloud for record maintenance](https://ijacscc.iraj.in/paperdetails/20288), IJACSCC (co-authored)
- Contributed to data-centric research at the Centre for Human Brain Health, University of Birmingham

### What people say

> "...build agentic workflows with finesse and confidence."<br>
> <sub>Iman Sadhu, Senior Product Manager, AI and GenAI, who worked with me on the same team</sub>

> "...can complete even complicated tasks in a short period."<br>
> <sub>Mohammad Hijjawi, Senior AI Engineer, project teammate</sub>

<sub>More on <a href="https://www.linkedin.com/in/swapnilaiengineer/details/recommendations/">LinkedIn</a>.</sub>

### Background

- **Now:** Software Engineer (GenAI), Indegene
- **Before:** AI engineering and research roles at Amaloko AI and SpartX, app development at MediTask, data science at Fragma Data Systems, and co-founder of TaleTech, an AI animation startup
- **Education:** MSc Data Science, University of Birmingham · B.Tech Computer Science, SRM Institute of Science and Technology
- **Certification:** IBM RAG and Agentic AI

### Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=py,fastapi,ts,react,nextjs,go,postgres,mongodb,redis,aws,docker,pytorch" alt="Python, FastAPI, TypeScript, React, Next.js, Go, PostgreSQL, MongoDB, Redis, AWS, Docker, PyTorch">
</p>

**Agents and retrieval:** LangGraph, LangChain, LlamaIndex, MCP, A2A, Neo4j, FAISS<br>
**Models:** LoRA fine-tuning, MLX, LiteLLM, DSPy, Azure OpenAI, LLM evaluation

### Say hello

Working on getting AI agents into real workflows? [Send me a message](https://www.linkedin.com/in/swapnilaiengineer/). I'd like to compare notes.
