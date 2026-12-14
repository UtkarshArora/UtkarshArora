<img src="assets/banner.svg" width="100%" alt="Terminal showing profile.json for Utkarsh Arora: Full-Stack Software Engineer, Software Developer Intern at Easley-Dunn Productions, 3 years at Wipro, MS CS from NYU Courant"/>

I build full-stack products and the AI agents behind them: React and TypeScript on the front, FastAPI and Postgres behind it, and code-level guardrails around the model. I spent 3 years as a full-stack engineer at Wipro on a B2B fintech invoicing platform and completed my MS in CS at NYU Courant in May 2026. I also like going low-level, from OS internals to CUDA kernels.

**[LinkedIn](https://linkedin.com/in/utkarsharora10)** · **[Email](mailto:utkarsharora18@gmail.com)** · **[CV](https://drive.google.com/file/d/1oghWA5fwHVyMxJYYfYoeXoeRskCK-ieS/view?usp=sharing)**

### Right now

- Software Developer Intern at **Easley-Dunn Productions**, building a React/TypeScript frontend and data visualizations
- Next on [expense-assistant](https://github.com/UtkarshArora/expense-assistant): an eval suite gated in CI, and streaming responses
- Open to Full-stack, FrontEnd, AI engineering, and forward-deployed roles

---

### Featured work

**AI agents with guardrails in code, not in the prompt**

| Project                                                                                                                                                  | What it does                                                                                                                                   | The part worth reading                                                                                                                                                                                                           |
| :------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[expense-assistant](https://github.com/UtkarshArora/expense-assistant)**<br><sub>React/TS · FastAPI · Postgres · Claude API</sub>                      | Employees and managers ask questions about expenses in plain English. A Claude tool-use loop queries Postgres and reads policy docs to answer. | Model-written SQL is limited to one read-only SELECT. Auth0 roles map to Postgres row-level security, the loop stops after 8 turns with a forced final answer, and every tool call is saved as a trace.                          |
| **[Gauntlet](https://github.com/UtkarshArora/Gauntlet)** · [live](https://readerroom.base44.app/)<br><sub>React 19 · TanStack Start · Oasis · VEED</sub> | Team hackathon build. DTC brands test an ad on an AI crowd built from real reader comments before paying to run it.                            | A deterministic gate rejects any agent reaction that cites a comment its persona isn't built from. Ad claims must quote the product page word for word, and the rewrite is scored only by holdout readers it never learned from. |

**Systems and GPU**

| Project                                                                                                 | What it does                                                                    | The part worth reading                                                                                                                            |
| :------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| **[FP16 Tensor Core GEMM](https://github.com/UtkarshArora/GEMM)**<br><sub>CUDA C++ · A100 · Slurm</sub> | Matrix multiply using WMMA Tensor Core instructions on NYU's HPC cluster.       | 28,871 GFLOPS on 4096 x 4096 matrices, 6.6x faster than my own tiled FP32 kernel.                                                                 |
| **[miniOS](https://github.com/UtkarshArora/miniOS)**<br><sub>C · C++</sub>                              | Simulators for four core OS subsystems.                                         | Round robin and priority scheduling with active/expired deques, address translation, a demand-paging virtual memory manager, and disk scheduling. |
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

1. **Start from the user's friction.** The best feature is the one that removes a step someone repeats every day.<br>
   _Example: at Wipro, I cut 2 to 3 page navigations from every invoice approval._

2. **Verify, don't assume.** Output only counts once it's checked, whether it comes from my own optimized code or from an AI model.<br>
   _Example: my GPU benchmark compares the fast result against a simple, known-correct version, and my AI agents run model output through code checks before acting on it._

3. **Measure, and say what the number means.** An optimization stays only if the numbers show it helps, and every result says what it was compared against.<br>
   _Example: my GEMM kernel's 6.6x speedup is measured against my own FP32 kernel, not NVIDIA's libraries._

4. **Understand the layer below.** Knowing how my tools work makes me faster at using and debugging them.<br>
   _Example: I've built a transformer from scratch, simulated an OS scheduler and memory manager, and hand-written GPU kernels._

5. **Ship in small, safe slices.** Each version works end to end and is safe for whoever can use it at that point.<br>
   _Example: the expense assistant started as a local, single-user tool whose database access was read-only from day one. Before opening it to more users, I added Auth0 sign-in, roles and Postgres row-level security. At Wipro, I ran monthly production releases._

---

### Experience

| When                  | Where                   | Role                                                                                                                                                                                 |
| :-------------------- | :---------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Now                   | Easley-Dunn Productions | Software Developer Intern                                                                                                                                                            |
| June 2025 to Apr 2026 | NYU Lindsay Lab         | Research Assistant, wildlife detection (RT-DETR vs YOLOv11)                                                                                                                          |
| Sept 2024 to May 2026 | NYU Courant             | MS Computer Science                                                                                                                                                                  |
| Jul 2021 to Jul 2024  | Wipro                   | Software Engineer, full-stack on a B2B fintech invoicing platform. Redesigned invoice approvals to save 100+ page navigations a day, mentored 2 new engineers, ran monthly releases. |

Also: winner of Wipro's internal GenAI Ideathon, and 2 peer-reviewed papers in ML and IoT.

---

### Toolbox

<p>
<img src="https://skillicons.dev/icons?i=ts,js,py,java,cpp,c,react,angular,vite,tailwind,fastapi,postgres,kafka,docker,aws,cloudflare,githubactions,pytorch,linux,git&perline=10" alt="Tech stack icons"/>
</p>

<sub>Also: CUDA, Spark, Hive/MapReduce, FAISS, Auth0, Slurm</sub>
