<img src="./assets/header.svg" alt="Purvansh Sahu. Backend, applied ML and agent systems; AI/ML intern at IIT Madras. Currently building Termer, Nexora, PRGuard AI, ARJUNA and DRISE." width="100%"/>

<img src="./assets/cards/about.svg" width="100%" alt="About: 4th-year CS student at Scaler School of Technology and BITS Pilani (2023 to 2027), based in Bangalore, AI/ML intern at IIT Madras. I build backend and AI systems where a model's output is never the last word: a deterministic verifier checks the outcome, every score cites its evidence, and every write waits for a human."/>

<p align="center">
  <a href="https://purvanshsahu.site"><img src="https://img.shields.io/badge/portfolio-purvanshsahu.site-161b22?style=for-the-badge&logo=googlechrome&logoColor=39d353&labelColor=0d1117" alt="Portfolio: purvanshsahu.site"/></a>
  <a href="https://linkedin.com/in/purvansh-sahu"><img src="https://img.shields.io/badge/linkedin-purvansh--sahu-161b22?style=for-the-badge&logo=linkedin&logoColor=39d353&labelColor=0d1117" alt="LinkedIn: purvansh-sahu"/></a>
  <a href="mailto:purvansh.23bcs10169@sst.scaler.com"><img src="https://img.shields.io/badge/email-say%20hi-161b22?style=for-the-badge&logo=gmail&logoColor=39d353&labelColor=0d1117" alt="Email"/></a>
</p>

<img src="./assets/terminal.svg" alt="Animated terminal. whoami prints Purvansh Sahu, backend and applied ML, AI/ML intern at IIT Madras. ls lists termer, nexora, prguard-ai, arjuna and drise. verify prints: Termer 89 tests across 5 challenges times 50 seeds; Nexora 10 of 10 invoice runs and 10 of 10 leave writes; PRGuard AI 0.92 F1 on 50 real CVE-fix PRs; ARJUNA 188 real flights with 0 expert labels missed; DRISE 0.623 field F1 and 100 percent schema-valid JSON." width="100%"/>

### `$ ls ~/projects`

<p align="center">
  <a href="https://github.com/purvanshh/Termer"><img src="./assets/cards/termer.svg" width="49%" alt="Termer, live. Hiring test that scores how a candidate debugs a broken simulated machine. 89 tests passing, 5 challenges by 50 deterministic seeds. Cloudflare Workers, Durable Objects, D1, Claude."/></a>
  <a href="https://github.com/purvanshh/Nexora"><img src="./assets/cards/nexora.svg" width="49%" alt="Nexora, live. Office-task agent that asks before every write and verifies the outcome itself. 10 of 10 invoice runs and 10 of 10 leave writes. Python, FastAPI, Playwright, OpenAI."/></a>
</p>
<p align="center">
  <a href="https://github.com/purvanshh/PRGuard-AI"><img src="./assets/cards/prguard.svg" width="49%" alt="PRGuard AI, live. Parallel Style, Logic and Security review agents. 0.92 F1 on CVE-fix PRs, under 30 seconds median review. Celery, Redis, ChromaDB, tree-sitter."/></a>
  <a href="https://uav-telemetry.vercel.app"><img src="./assets/cards/arjuna.svg" width="49%" alt="ARJUNA, in progress. Drone flight log forensics. 188 real flights, 0 expert labels missed. pyulog, NumPy, FastAPI, Next.js."/></a>
</p>
<p align="center">
  <a href="https://github.com/purvanshh/DRISE-experiments"><img src="./assets/cards/drise.svg" width="49%" alt="DRISE, model on Hugging Face. Documents to validated JSON with LayoutLMv3. 0.623 field F1, 100 percent schema-valid JSON. PyTorch, LayoutLMv3, PaddleOCR."/></a>
  <a href="https://github.com/purvanshh?tab=repositories"><img src="./assets/cards/more.svg" width="49%" alt="More projects: PayShield, Lynx, SentinelOps, Ollive and AuditLend. Browse all repositories."/></a>
</p>

<p align="center">
  <b>Live:</b>
  <a href="https://termer.termer.workers.dev">Termer</a> ·
  <a href="https://nexora-delta-red.vercel.app">Nexora</a> ·
  <a href="https://frontend-chi-three-97.vercel.app">PRGuard AI</a> ·
  <a href="https://uav-telemetry.vercel.app">ARJUNA</a> ·
  <a href="https://huggingface.co/purvanshh/drise-layoutlmv3-cord-funsd">DRISE model</a>
</p>

<details>
<summary>Project notes</summary>
<br/>

**Termer** · JavaScript, Cloudflare Workers, Durable Objects, D1, Claude
- One `curl` command, no account. A deterministic verifier checks the fix; an LLM judge scores six process dimensions and must cite a real command for every score; a human makes every decision
- 89 tests pass; all 5 challenge templates are valid across 50 seeds each
- Scores are memoised on `sha256(rubric + model + input)`, so the same work always gets the same score

**Nexora** · Python, OpenAI, FastAPI, Playwright, Pydantic
- Hand-written ReAct loop, no agent framework. Every POST/PUT/PATCH/DELETE pauses for approval
- 10/10 on the invoice task and 10/10 on the leave write; a separate verifier never reads the agent's own summary
- An ambiguous 500 on an invoice POST is recovered through a client-side ID, a 409 and a GET, not a duplicate write

**PRGuard AI** · Python, FastAPI, Celery, Redis, ChromaDB, tree-sitter
- 0.92 F1 on CVE-fix PRs from `python/cpython` and `nodejs/node`; 0.82 F1 on a 200-PR regression gate
- Confidence arbitration weights findings by source and flags disagreements between agents
- Under 30 s median review per PR; HMAC-verified, rate-limited webhooks with sandboxed clones

**ARJUNA** · Python, pyulog, NumPy, FastAPI, Next.js · IIT Madras internship, in progress
- Reproduces every expert label on 188 real flights (0 missed across 8 fault codes)
- Caught a flight told to hold 1.50 m that really flew at ≈0.55 m, using an independent height estimate
- Traced 126 flights with half the real barometric pressure to one board reading an MS5607 as an MS5611

**DRISE** · Python, PyTorch, LayoutLMv3, PaddleOCR, FastAPI
- 0.623 field F1 on 201 documents vs 0.486 for LLM-only and 0.504 for RAG+LLM
- 100% schema-valid, deterministic output; $0.000049 per document

</details>

<details>
<summary>More projects</summary>
<br/>

- [PayShield](https://github.com/purvanshh/PayShield): pre-shipment return-risk scoring for Indian e-commerce
- [Lynx](https://github.com/purvanshh/Lynx): identifies interview candidates in live calls via Bayesian fusion of six signal agents
- [SentinelOps](https://github.com/purvanshh/SentinelOps): incident reasoning with LangGraph, Qdrant RAG and model fallbacks
- [Ollive](https://github.com/purvanshh/ollive-assistant): AI gateway with cost-aware model routing and Llama Guard 3 safety
- [AuditLend (ALICe)](https://github.com/purvanshh/AuditLend-Intelligence-Core--ALICe-): calibrated credit decisioning with SHAP and drift detection

</details>

### `$ cat ~/experience`

<img src="./assets/cards/experience.svg" width="100%" alt="AI/ML Intern at IIT Madras, January 2026 to present. Evaluation pipelines and ablation studies for CNN-based plant disease detection from drone imagery under distribution shift, with ICAR-NRC for Banana. Now building ARJUNA flight log analysis."/>

### `$ which stack`

<img src="https://skillicons.dev/icons?i=py,ts,fastapi,nextjs,react,redis,postgres,docker,kubernetes,cloudflare,pytorch,githubactions&theme=dark" alt="Python, TypeScript, FastAPI, Next.js, React, Redis, PostgreSQL, Docker, Kubernetes, Cloudflare, PyTorch, GitHub Actions" height="40"/>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/purvanshh/purvanshh/output/profile-night-rainbow.svg"/>
  <img src="https://raw.githubusercontent.com/purvanshh/purvanshh/refs/heads/output/profile-green-animate.svg" alt="3D isometric chart of Purvansh's GitHub contributions over the past year, with commit, star, pull request and language stats" width="100%"/>
</picture>
