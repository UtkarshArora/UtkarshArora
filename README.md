<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:2563EB&height=190&section=header&text=Utkarsh%20Arora&fontSize=44&fontColor=FFFFFF&fontAlignY=36&desc=Full-stack%20engineer%20%C2%B7%20AI%20agents%20%C2%B7%20systems&descSize=18&descAlignY=58" width="100%" alt="Utkarsh Arora banner"/>

I build full-stack products and the AI agents behind them: React and TypeScript on the front, FastAPI and Postgres behind it, and code-level guardrails around the model. I spent 3 years as a full-stack engineer at Wipro on a B2B fintech invoicing platform and completed my MS in CS at NYU Courant in May 2026. I also like going low-level, from OS internals to CUDA kernels.

**[LinkedIn](https://linkedin.com/in/utkarsharora10)** · **[Email](mailto:utkarsharora18@gmail.com)** · **[Resume](https://drive.google.com/file/d/1b1r3OlY0FQn8xpnBeMb3qinAByiM3fhs/view?usp=sharing)**

### Right now

- Software Developer Intern at **Easley-Dunn Productions**, building a React/TypeScript frontend and data visualizations
- Next on [expense-assistant](https://github.com/UtkarshArora/expense-assistant): an eval suite gated in CI, and streaming responses
- Open to full-stack, AI engineering, and forward-deployed roles

---

### Featured work

**AI agents with guardrails in code, not in the prompt**

| Project                                                                                                                                                  | What it does                                                                                                                                   | The part worth reading                                                                                                                                                                                                           |
| :------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[expense-assistant](https://github.com/UtkarshArora/expense-assistant)**<br><sub>React/TS · FastAPI · Postgres · Claude API</sub>                      | Employees and managers ask questions about expenses in plain English. A Claude tool-use loop queries Postgres and reads policy docs to answer. | Model-written SQL is limited to one read-only SELECT. Auth0 roles map to Postgres row-level security, the loop stops after 8 turns with a forced final answer, and every tool call is saved as a trace.                          |
| **[Gauntlet](https://github.com/UtkarshArora/Gauntlet)** · [live](https://readerroom.base44.app/)<br><sub>React 19 · TanStack Start · Oasis · VEED</sub> | Team hackathon build. Newsletter publishers test a sponsor's ad on an AI crowd built from their real reader comments before running it.        | A deterministic gate rejects any agent reaction that cites a comment its persona isn't built from. Ad claims must quote the product page word for word, and the rewrite is scored only by holdout readers it never learned from. |

**Systems and GPU**

| Project                                                                                                 | What it does                                                                    | The part worth reading                                                                                                                            |
| :------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| **[FP16 Tensor Core GEMM](https://github.com/UtkarshArora/GEMM)**<br><sub>CUDA C++ · A100 · Slurm</sub> | Matrix multiply using WMMA Tensor Core instructions on NYU's HPC cluster.       | 28,871 GFLOPS on 4096 x 4096 matrices, 6.6x faster than my own tiled FP32 kernel.                                                                 |
| **[miniOS](https://github.com/UtkarshArora/miniOS)**<br><sub>C · C++</sub>                              | A small operating system with four subsystems.                                  | Round robin and priority scheduling with active/expired deques, address translation, a demand-paging virtual memory manager, and disk scheduling. |
| **[picoLLM](https://github.com/UtkarshArora/picoLLM)**<br><sub>PyTorch</sub>                            | A decoder-only GPT-style model written from scratch and trained on TinyStories. | Multi-head self-attention with causal masking, RMSNorm, a SiLU feed-forward, and nucleus sampling.                                                |

**Hackathon win**

| Project                                                                                                     | What it does                                                                                                                                                   | Result                         |
| :---------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------- |
| **[FanTouchDown](https://github.com/UtkarshArora/SuperBowl)**<br><sub>React · TypeScript · Gemini API</sub> | Lets small businesses ride Super Bowl moments without buying TV ads: it generates Instagram ads for big plays and runs fan prediction polls tied to discounts. | Won the Pulse AI NYC Hackathon |

<details>
<summary><b>More projects</b></summary>
<br>

- **[FinVERIFY](https://github.com/UtkarshArora/finverify_updated)**: hybrid retrieval for financial fact-checking (BM25 + BGE/FAISS, reciprocal rank fusion, cross-encoder reranking, Flan-T5). 91% citation accuracy on a small 8-query test set.
- **[Smart Order Router](https://github.com/UtkarshArora/sharesAllocation)**: Kafka pipeline that splits orders across venues with the Cont-Kukanov allocation model, Dockerized and deployed on AWS EC2.
- **[DetectionGame](https://github.com/UtkarshArora/DetectionGame)**: object detection pipeline with ResNet-50 and DETR.
- **[Spotifying](https://github.com/UtkarshArora/Spotifying)**: MapReduce and HiveQL analysis of music listening trends across 60 years of data.
- **Unity games**: [Gravity Flip](https://ua10.itch.io/gravity-flip) and [TowerStack](https://ua10.itch.io/towerstack), both solo and playable on itch.io.

</details>

---

### How I build

1. **Start from the user's friction.** At Wipro that meant cutting 2 to 3 page navigations from every invoice approval. In a hackathon it meant giving small businesses a way into Super Bowl hype without a TV budget.

2. **Verify, don't assume.** I check kernel output against expected results, and I treat model output as untrusted input that code has to approve.

3. **Measure, and keep only what helps.** When buffering made my GEMM kernel slower, I took it out. Every number I report says what it was measured against.

4. **Understand the layer below.** I've built a transformer, an OS, and Tensor Core kernels from scratch, so I know what my tools are doing under the hood.

5. **Ship, then harden.** I build a working version fast, then add tests, CI, and auth. At Wipro I ran monthly production releases.

---

### Experience

| When                  | Where                   | Role                                                                                                                                                                                 |
| :-------------------- | :---------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Now                   | Easley-Dunn Productions | Software Developer Intern                                                                                                                                                            |
| Feb 2026 to Apr 2026  | NYU Lindsay Lab         | Research Assistant, wildlife detection (RT-DETR vs YOLOv11)                                                                                                                          |
| Sept 2024 to May 2026 | NYU Courant             | MS Computer Science                                                                                                                                                                  |
| Jul 2021 to Jul 2024  | Wipro                   | Software Engineer, full-stack on a B2B fintech invoicing platform. Redesigned invoice approvals to save 100+ page navigations a day, mentored 2 new engineers, ran monthly releases. |

Also: winner of Wipro's internal GenAI Ideathon, and 2 peer-reviewed papers in ML and IoT.

---

### Toolbox

<p>
<img src="https://skillicons.dev/icons?i=ts,js,py,java,cpp,c,react,angular,vite,tailwind,fastapi,postgres,kafka,docker,aws,cloudflare,githubactions,pytorch,linux,git&perline=10" alt="Tech stack icons"/>
</p>

<sub>Also: CUDA, Spark, Hive/MapReduce, FAISS, Auth0, Slurm</sub>
