<div align="center">

# Utkarsh Arora

**Full-stack engineer building LLM agents, GPU kernels, and production web apps**

MS Computer Science, NYU Courant (May 2026) · New Jersey / NYC

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&pause=1000&color=7C3AED&center=true&vCenter=true&width=640&lines=Agentic+LLM+apps+%7C+tool+use+%2B+guardrails;Full-stack+%7C+React+%2B+TypeScript+%2B+FastAPI+%2B+Postgres;GPU+%7C+CUDA+Tensor+Core+GEMM+on+A100;Systems+%7C+OS+internals+%2B+Kafka+pipelines)](https://git.io/typing-svg)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/utkarsharora10)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:utkarsharora18@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-111111?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1b1r3OlY0FQn8xpnBeMb3qinAByiM3fhs/view?usp=sharing)

</div>

---

## `$ whoami`

```ts
const utkarsh = {
  role: "Full-stack software engineer",
  now: "Software Developer Intern @ Easley-Dunn Productions (React/TypeScript, data viz)",
  before:
    "3 years @ Wipro on a B2B fintech invoicing platform (Angular/TypeScript, Java middleware)",
  education: "MS Computer Science, NYU Courant (May 2026)",
  focus: [
    "Agentic LLM apps",
    "Full-stack products",
    "Systems + GPU programming",
  ],
  status: "Open to full-stack, AI engineering, and forward-deployed roles",
};
```

---

## `$ ls ~/projects`

<table>
<tr>
<td width="50%">

### 🟣 [Expense Assistant](https://github.com/UtkarshArora/expense-assistant)

**Multi-user agent that answers questions over expense data**

```
React/TS → FastAPI → Claude tool-use loop → Postgres
├── query_db: model SQL limited to one read-only SELECT
├── Auth0 (PKCE, RS256/JWKS) + Postgres row-level security
├── 8-turn cap, forced final answer, full tool-call traces
└── pytest suite in GitHub Actions on every push and PR
```

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Anthropic](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)

</td>
<td width="50%">

### 🔴 [Gauntlet](https://github.com/UtkarshArora/Gauntlet) · [live](https://readerroom.base44.app/)

**AI reader crowd that pre-tests newsletter ads (hackathon)**

```
reader comments → 12 grounded personas → crowd agents
├── Code gate rejects any reaction citing a fake comment
├── Ad claims verified by exact quotes from product page
├── Rewriter trains on one half, holdout half scores it
└── Oasis agent rooms with timeout fallback to direct LLM
```

![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Cloudflare](https://img.shields.io/badge/Workers-F38020?style=flat&logo=cloudflare&logoColor=white)

</td>
</tr>
<tr>
<td width="50%">

### 🟢 FP16 Tensor Core GEMM(https://github.com/UtkarshArora/GEMM)

**CUDA C++ matrix multiply on NVIDIA A100**

```
WMMA Tensor Core instructions, FP16
├── 28,871 GFLOPS on 4096 x 4096 matrices
├── 6.6x over my own tiled FP32 baseline
└── Run on NYU HPC via Slurm
```

![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)

</td>
<td width="50%">

### 🔵 [miniOS](https://github.com/UtkarshArora/miniOS)

**Operating system internals in C/C++**

```
Four subsystems
├── Scheduling: round robin + priority (active/expired deques)
├── Address translation
├── Demand-paging virtual memory manager
└── Disk scheduling
```

![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)

</td>
</tr>
<tr>
<td width="50%">

### 🟡 [picoLLM](https://github.com/UtkarshArora/picoLLM)

**GPT-style transformer from scratch**

```
Decoder-only, PyTorch, trained on TinyStories
├── Multi-head self-attention + causal masking
├── RMSNorm + SiLU feed-forward
└── Nucleus (top-p) sampling
```

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

</td>
<td width="50%">

### 🏆 [FanTouchDown](https://github.com/UtkarshArora/SuperBowl)

**Winner, Pulse AI NYC Hackathon**

```
Super Bowl moment ads for small businesses
├── Detects big game moments, generates Instagram ads
└── Prediction polls: correct fans unlock bigger discounts
```

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat&logo=googlegemini&logoColor=white)

</td>
</tr>
<tr>
<td width="50%">

### 🟠 Smart Order Router(https://github.com/UtkarshArora/sharesAllocation)

**Streaming order allocation pipeline**

```
Kafka → Cont-Kukanov allocator → fills
├── Dockerized services
└── Deployed on AWS EC2
```

![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat&logo=amazonaws&logoColor=white)

</td>
<td width="50%">

### ⚪ [FinVERIFY](https://github.com/UtkarshArora/finverify_updated)

**Hybrid RAG for financial fact-checking**

```
BM25 + BGE/FAISS → RRF → MiniLM rerank → Flan-T5
├── 91% citation accuracy (8-query test set)
└── Extended from a teammate's original repo
```

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)

</td>
</tr>
</table>

---

## `$ cat skills.txt`

```
LANGUAGES   TypeScript · JavaScript · Python · Java · C/C++ · CUDA · SQL
FRONTEND    React · Angular · Vite · Tailwind · shadcn/ui
BACKEND     FastAPI · REST · Auth0/OAuth (PKCE, JWT) · Kafka
DATA        PostgreSQL (row-level security) · FAISS · Spark · Hive/MapReduce
AI / ML     LLM tool use · agent guardrails · RAG · PyTorch · transformers · object detection
INFRA       Docker · AWS EC2 · GitHub Actions · Slurm/HPC · Cloudflare Workers
```

---

## `$ git log --oneline`

```
💼  Easley-Dunn Productions   Software Developer Intern, React/TypeScript + data viz
🏆  Pulse AI NYC Hackathon    Winner: FanTouchDown
🔬  NYU Lindsay Lab           Research Assistant, wildlife detection (RT-DETR vs YOLOv11), 2026
🎓  NYU Courant               MS Computer Science (Sept 2024 to May 2026)
💼  Wipro                     Software Engineer, B2B fintech invoicing platform (Jul 2021 to Jul 2024)
                              Redesigned invoice approvals: 100+ page navigations saved daily
                              Mentored 2 new engineers, ran monthly production releases
🏆  Wipro GenAI Ideathon      Winner, presented to a company VP
📄  Publications              2 peer-reviewed papers in ML + IoT
```

---

<div align="center">

`// always building, always shipping`

</div>
