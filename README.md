<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0f3d3e,100:0d9488&height=200&section=header&text=Purvansh%20Sahu&fontSize=56&fontColor=e6edf3&fontAlignY=36&desc=Backend%20%C2%B7%20Applied%20ML%20%C2%B7%20Agent%20Systems&descSize=18&descAlignY=58&animation=fadeIn" alt="Purvansh Sahu: Backend, Applied ML, Agent Systems" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3200&pause=900&color=0D9488&center=true&vCenter=true&width=640&lines=I+build+AI+systems+that+check+their+own+work.;Deterministic+verifiers+%2B+LLM+judges.;Agents+that+ask+before+they+write.;ML+research+intern+%40+IIT+Madras." alt="I build AI systems that check their own work. Deterministic verifiers plus LLM judges. Agents that ask before they write. ML research intern at IIT Madras."/></a>

<br/>

<a href="https://purvanshsahu.site"><img src="https://img.shields.io/badge/Portfolio-purvanshsahu.site-0d9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
<a href="https://linkedin.com/in/purvansh-sahu"><img src="https://img.shields.io/badge/LinkedIn-purvansh--sahu-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:purvansh.23bcs10169@sst.scaler.com"><img src="https://img.shields.io/badge/Email-Say%20hi-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<img src="https://komarev.com/ghpvc/?username=purvanshh&style=for-the-badge&color=0d9488&label=Profile+views" alt="Profile views"/>

</div>

<br/>

I'm a 4th-year CS student at **Scaler School of Technology & BITS Pilani** (2023–2027) and an **ML research intern at IIT Madras**, based in Bangalore. I build backend and AI systems where a model's output is never the last word: a deterministic verifier checks the outcome, every score cites its evidence, and writes wait for a human.

<div align="center">
<img src="./assets/terminal.svg" alt="Animated terminal. whoami prints Purvansh Sahu, backend and applied ML, ML research intern at IIT Madras. ls lists termer, nexora, prguard-ai, arjuna and drise. verify prints: Termer 89 tests across 5 challenges times 50 seeds; Nexora 10 of 10 invoice runs and 10 of 10 leave writes; PRGuard AI 0.92 F1 on 50 real CVE-fix PRs; ARJUNA 188 real flights with 0 expert labels missed; DRISE 0.623 field F1 and 100 percent schema-valid JSON." width="100%"/>
</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:0d9488&height=2&section=header" alt="" width="100%"/>

## 🚀 Featured Projects

### 🖥️ [Termer](https://github.com/purvanshh/Termer)
<a href="https://termer.termer.workers.dev"><img src="https://img.shields.io/badge/Live-Cloudflare%20Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white" alt="Live on Cloudflare Workers"/></a>
<a href="https://github.com/purvanshh/Termer"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code on GitHub"/></a>

A hiring test usually checks *whether* the fix worked, not *how* the engineer got there. Termer hands a candidate a broken simulated machine in their own terminal, from one `curl` command and with no account. A deterministic verifier checks the fix, an LLM judge scores how they worked on six process dimensions (citing the exact commands behind every score), and a human makes every decision.

- **89 tests pass**; all 5 challenge templates are valid across 50 seeds each: broken at start, solvable, deterministic, not fixed by restarting everything
- Calibration holds on every template: a careful candidate scores **4.25–4.67**, a speed demon **2.5–2.86**, and a candidate who gives up gets INCOMPLETE
- Scores are memoised on `sha256(rubric + model + input)`, so the same work always gets the same score, and a citation that doesn't point at a real command goes to a human

<details>
<summary><b>How it works</b></summary>
<br/>

- Each session is a **Durable Object** running a deterministic world model (files, config, services, HTTP, logs) on a logical clock. Services read config only when started, so forgetting a restart is a real, visible mistake
- The judge retrieves rubric clauses with **BM25 + dense embeddings fused with RRF**, then asks Claude for a score, rationale and citations per dimension in a strict schema
- Gates run after the judge: no passing submit means no score; probing the grader caps root cause at 2; injection attempts go to a human with no penalty
- A daily improver measures judge–human agreement (quadratic-weighted κ) and shadow-scores rubric edits on 10% of live sessions before promoting them
- Bash 3.2 client plus a native PowerShell twin, both rendered from one config file

`JavaScript` `Cloudflare Workers` `Durable Objects` `D1` `Claude` `Bash` `PowerShell` `Next.js`
</details>

### 🏢 [Nexora](https://github.com/purvanshh/Nexora)
<a href="https://nexora-delta-red.vercel.app"><img src="https://img.shields.io/badge/Live-Demo-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"/></a>
<a href="https://github.com/purvanshh/Nexora"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code on GitHub"/></a>

An office task like *"log the latest Acme Corp invoice"* looks simple until an agent picks the wrong sender, repeats a write that already landed, or reports a success it never checked. Nexora does these tasks end to end against a mock company (mail, finance, HR): it plans, runs real tools, asks before every write, and checks the outcome itself.

- **10/10** passes on the invoice task and **10/10** on the leave write (a sample, not a reliability figure)
- A separate verifier re-derives expected values from the source APIs and never reads the agent's own summary
- An ambiguous 500 on an invoice POST is recovered through a client-side `invoice_id`, a 409 and a matching GET, not a duplicate write

<details>
<summary><b>How it works</b></summary>
<br/>

- Hand-written **ReAct loop** (gpt-4o-mini, temperature 0) over a REST client, a Playwright browser, a sandboxed file tool and an `ask_user` tool. No LangChain, CrewAI or LangGraph
- Every POST/PUT/PATCH/DELETE pauses with the exact JSON payload for approve or reject; ambiguous requests get a clarifying question
- 5xx and connection errors retry; 4xx validation errors don't, because the planner has to fix the request
- **What broke:** the first leave-write batch passed 0/10. The agent's POSTs were right, but the verifier built its expectations from facts the model skipped saving. The verifier now parses expectations from the task text only, and the next batch passed 10/10

`Python` `OpenAI` `FastAPI` `Playwright` `httpx` `Pydantic v2` `Typer` `pytest` `Streamlit`
</details>

### 🛡️ [PRGuard AI](https://github.com/purvanshh/PRGuard-AI)
<a href="https://frontend-chi-three-97.vercel.app"><img src="https://img.shields.io/badge/Live-Demo-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"/></a>
<a href="https://github.com/purvanshh/PRGuard-AI"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code on GitHub"/></a>

Code review eats senior hours, and rushed reviews let vulnerabilities through. PRGuard runs **Style, Logic and Security agents in parallel** on every PR and posts confidence-scored inline feedback.

- **0.92 F1** (0.92 precision, 0.92 recall) on 50 real CVE-fix PRs from `python/cpython` and `nodejs/node`; **0.82 F1** on a 200-PR synthetic regression gate
- A Confidence Arbitrator weights findings by source (rule-based 0.9, LLM reasoning 0.6, inferred 0.3) and flags cross-agent disagreements
- **< 30 s** median review per PR, with 288 test cases at 77% coverage

<details>
<summary><b>How it works</b></summary>
<br/>

- Three Celery agents on dedicated queues; Style retrieves project conventions from ChromaDB, Logic feeds tree-sitter AST summaries to the LLM, Security combines regex rules with security-prompted LLM detection
- Webhook pipeline: HMAC-SHA256 verification, Redis replay protection, timestamp validation, per-repo/IP rate limits, sandboxed clones
- **What broke:** one truncated LLM response killed all 4 batch workers. Fixed with guarded JSON parsing, per-PR checkpoints and a `--resume` flag
- OpenTelemetry traces, Prometheus metrics, WebSocket live streaming

`Python` `FastAPI` `Celery` `Redis` `ChromaDB` `tree-sitter` `DeepSeek` `PostgreSQL` `Docker`
</details>

### 🚁 ARJUNA: Flight Log Analysis
<a href="https://uav-telemetry.vercel.app"><img src="https://img.shields.io/badge/Live-Demo-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"/></a>
<img src="https://img.shields.io/badge/IIT%20Madras-Internship%20%C2%B7%20in%20progress-8B1A1A?style=for-the-badge" alt="IIT Madras internship, in progress"/>

A drone's controller holds its estimate on the setpoint, so *setpoint minus estimate* looks fine even when the drone is somewhere else. ARJUNA reads a flight log and reports every fault code, plus what the drone was **told**, what it **thought** and what **really** happened.

- Reproduces **every expert label on 188 real flights** (0 missed across 8 fault codes) and matches the manual flight/bench/ground triage on every flight
- On reference flight 144832 the drone was told 1.50 m and really flew at **≈0.55 m**, caught by an independent height built from a range sensor or delay-corrected GPS
- Found 126 flights reading about half the real barometric pressure, all on one board, which points at an MS5607 being read as an MS5611

<details>
<summary><b>How it works</b></summary>
<br/>

- Imports ULog with pyulog, verifies the hash chain and keeps one timeline where missing data is NaN, never 0
- Rule checks for all 13 fault codes in the ARJUNA Flight Logging Standard v1.1, plus quadcopter physics checks (hover balance, thrust residual, per-motor efficiency fit), in about a second with no AI
- Any CSV is converted to a standard `.ulg` first (units and FRD→FLU frame flip inferred and written down; unmappable columns are dropped and listed, never guessed)
- An AI agent investigates with code tools; a validator removes any sentence whose numbers don't trace to a tool result. GPS coordinates and engineer labels never reach the model

`Python` `pyulog` `NumPy` `FastAPI` `Next.js` `OpenAI` `Hugging Face Spaces` `Vercel`
</details>

### 📄 [DRISE](https://github.com/purvanshh/DRISE-experiments)
<a href="https://huggingface.co/purvanshh/drise-layoutlmv3-cord-funsd"><img src="https://img.shields.io/badge/Model-Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Model on Hugging Face"/></a>
<a href="https://github.com/purvanshh/DRISE-experiments"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code on GitHub"/></a>

Layout-aware document parsing, PDF or image → validated JSON. DRISE pairs **LayoutLMv3 + PaddleOCR** with a deterministic post-processing pipeline that normalises, validates and enforces cross-field constraints, so every value traces back to an OCR token.

- **0.623 field F1** and 24.4% exact match on 201 annotated documents, ahead of LLM-only (0.486) and RAG+LLM (0.504) baselines, tested with McNemar's exact test
- **100% schema-valid JSON**, deterministic output for identical input
- **$0.000049 per document**, about 3× cheaper than the LLM-only baseline, self-hosted

`Python` `PyTorch` `LayoutLMv3` `PaddleOCR` `FastAPI` `Docker` `Pydantic`

<details>
<summary><b>📦 More projects</b></summary>
<br/>

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [PayShield](https://github.com/purvanshh/PayShield) | Pre-shipment return-risk scorer for Indian e-commerce; PR-AUC 0.80 → 0.95 across data-maturity stages | XGBoost, FastAPI, Redis, SHAP |
| [Lynx](https://github.com/purvanshh/Lynx) | Identifies interview candidates in live calls by fusing six signal agents via Bayesian log-odds | FastAPI, React, MediaPipe |
| [SentinelOps](https://github.com/purvanshh/SentinelOps) | Incident reasoning with LangGraph, Qdrant RAG and auto-degrading model fallbacks | LangGraph, Qdrant, Ollama |
| [Ollive](https://github.com/purvanshh/ollive-assistant) | AI gateway with cost-aware OSS/frontier routing and sub-300 ms Llama Guard 3 safety | FastAPI, Next.js, Langfuse |
| [AuditLend (ALICe)](https://github.com/purvanshh/AuditLend-Intelligence-Core--ALICe-) | Calibrated credit decisioning (AUC-ROC 0.976) with SHAP and KS drift detection | XGBoost, Celery, PostgreSQL |

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:0d9488&height=2&section=header" alt="" width="100%"/>

## 🔬 Experience

**Machine Learning & Python Intern · IIT Madras** *(Jan 2026 – present, remote)*
Config-driven evaluation pipelines and ablation studies on CNN-based aerial plant disease detection from drone imagery under distribution shift, with ICAR–National Research Centre for Banana on field constraints. Now building ARJUNA flight log analysis.

## 🧰 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,bash,fastapi,nextjs,react,tailwind,redis,postgres,mongodb,docker,kubernetes,cloudflare,vercel,pytorch,githubactions,grafana&perline=9" alt="Python, TypeScript, JavaScript, Bash, FastAPI, Next.js, React, Tailwind, Redis, PostgreSQL, MongoDB, Docker, Kubernetes, Cloudflare, Vercel, PyTorch, GitHub Actions, Grafana"/>
</p>

<p align="center"><b>AI systems:</b> multi-agent orchestration · LLM-as-judge · RAG (BM25 + dense, RRF) · LangGraph · Transformers · XGBoost · SHAP · Celery · Langfuse · Prometheus</p>

## 📊 GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=purvanshh&show_icons=true&theme=transparent&hide_border=true&title_color=0d9488&icon_color=0d9488&text_color=8b949e&count_private=true" alt="Purvansh's GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=purvanshh&layout=compact&theme=transparent&hide_border=true&title_color=0d9488&text_color=8b949e&langs_count=8" alt="Purvansh's most used languages"/>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/purvanshh/purvanshh/refs/heads/output/github-snake-dark.svg"/>
  <img src="https://raw.githubusercontent.com/purvanshh/purvanshh/refs/heads/output/github-snake.svg" alt="A snake eating Purvansh's GitHub contribution graph" width="100%"/>
</picture>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d9488,50:0f3d3e,100:0d1117&height=110&section=footer" alt="" width="100%"/>
