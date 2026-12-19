<div align="center">

# Venkatesh Gandham

<p><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1500&color=2F81F7&center=true&vCenter=true&width=620&lines=Building+AI+products+end+to+end;Founder+%26+Full-Stack+Engineer+at+TunePixel+Studio;Previously+AI+Evaluation+Engineer+at+Handshake+AI;Open+to+full-stack+and+AI+engineering+roles" alt="Building AI products end to end. Founder and Full-Stack Engineer at TunePixel Studio. Previously AI Evaluation Engineer at Handshake AI. Open to full-stack and AI engineering roles." /></p>

**Full-stack software engineer · AI and computer vision · LLM evaluation**

Hyderabad, India · Open to full-stack, backend and AI engineering roles in India, remote, or abroad with visa sponsorship

[LinkedIn](https://www.linkedin.com/in/venkateshgandham) · [Email](mailto:venkateshgandham1004@gmail.com) · [TunePixel Studio](https://tunepixelstudio.com)

<p><img src="https://skillicons.dev/icons?i=py,ts,js,java,cpp,react,nextjs,tailwind,nodejs,fastapi,flask,postgres,mongodb,sqlite,pytorch,opencv,sklearn,docker,githubactions,aws,linux,git,blender,vitest&perline=12" alt="Python, TypeScript, JavaScript, Java, C++, React, Next.js, Tailwind CSS, Node.js, FastAPI, Flask, PostgreSQL, MongoDB, SQLite, PyTorch, OpenCV, scikit-learn, Docker, GitHub Actions, AWS, Linux, Git, Blender, Vitest" /></p>

</div>

I build AI products end to end, from the API and job queue to the model and the interface. I solo-built TunePixel Studio, a live B2B SaaS for car dealerships, and I designed adversarial evaluation tasks for frontier language models at Handshake AI.

## Experience

### Founder & Full-Stack Engineer · [TunePixel Studio](https://tunepixelstudio.com)

*Aug 2025 – present · Hyderabad, India*

TunePixel turns car dealers' lot photos into studio-quality marketing images. I built it alone, from architecture to deployment.

- **Backend:** FastAPI and SQLAlchemy, a durable job queue (leases, retries, idempotency, circuit breaker) around external AI image and video services, a 360° spin-video pipeline (FFmpeg, PyAV), and a REST API with API keys and HMAC-signed webhooks
- **Frontend:** a Next.js, React and TypeScript dealer portal with a human review step that checks every image against its source photo, plus an in-browser WebGL photo editor (masking, heal/clone, undo history, before/after)
- **Computer vision:** a GPU engine that combines SAM 3 segmentation, BiRefNet matting and Blender-rendered studio scenes, plus a U-Net (EfficientNet-b5) glass-segmentation model I trained, raising validation IoU from 0.65 to 0.83 over five training campaigns
- **Quality and security:** tenant isolation, SSRF protection, brute-force limits and file validation, with every change gated by GitHub Actions CI: 3,700+ backend tests (pytest) plus Vitest and Playwright suites
- **Workflow:** I coordinate parallel AI coding agents on separate branches, each CI-gated and reviewed before merge (95 branches, 1,200+ commits)

### AI Evaluation Engineer (contract) · Handshake AI

*Aug 2026 – Oct 2026 · Remote*

- Authored 40+ accepted adversarial evaluation tasks used to benchmark frontier language models, each clearing a 14-stage automated review (task soundness, verifier security, difficulty gating)
- Calibrated difficulty so that fewer than 40% of agent trials succeed while every task stays solvable by a qualified engineer
- Wrote deterministic reference simulators in Python for concurrency-heavy domains, including a preemptive real-time kernel with priority inheritance and deadlock-cycle detection
- Hardened verifiers against reward hacking by root-access agents: anti-tamper digests, symlink-substitution checks and blocking of skipped tests
- Built a local evaluation harness that measures task difficulty before submission, cutting the feedback cycle from about 2.5 hours to 45 minutes

### Software Developer Intern · Turtil

*May 2025 – Jun 2025 · Hyderabad, India*

- Built an AI-based recommendation engine with Python, FastAPI and scikit-learn that combines trained ML models with rule logic to generate personalized nudges
- Developed and tested its REST APIs and containerized the application with Docker

## Projects

- **[LootWatch](https://github.com/Gandham-Venkatesh/offerzone)**: a real-time price-error monitor for Indian stores (Flipkart, Croma, Reliance Digital, Ajio and more) and 27 public Telegram deal channels. It sends prioritized alerts through ntfy with SQLite deduplication and runs every 5 minutes on GitHub Actions, backed by 380+ automated tests. *Python, SQLite, GitHub Actions*
- **[Offline GPT](https://github.com/Gandham-Venkatesh/OfflineGPT-Android)**: a fully offline AI chat app. An Android frontend talks to a FastAPI and llama.cpp backend on Termux, running TinyLLaMA locally with no internet access. *Android, FastAPI, llama.cpp*
- **CineRecommend**: a full-stack movie recommender with a React frontend and a Flask REST API with JWT authentication, serving a hybrid scikit-learn recommendation engine. *React, Flask, scikit-learn*

## Tech stack

- **Languages:** Python, TypeScript, JavaScript, SQL, Java, C/C++
- **Backend:** FastAPI, SQLAlchemy, Node.js, Flask, REST APIs, job queues, webhooks, JWT auth
- **Frontend:** React, Next.js, Tailwind CSS, Zustand, WebGL
- **Databases:** PostgreSQL, SQLite, Microsoft SQL Server, MongoDB
- **AI and ML:** PyTorch, U-Net (segmentation_models_pytorch), OpenCV, scikit-learn, Pandas, NumPy, SAM 3, BiRefNet
- **LLM evaluation:** adversarial task design, LLM benchmarking, pass@k difficulty calibration, reward-hacking mitigation, Terminus-2 / Harbor, prompt and context engineering, MCP
- **Testing and DevOps:** pytest, Vitest, Playwright, Docker, GitHub Actions CI/CD, Git, Linux, AWS, GPU VMs, Blender (headless)
- **AI coding tools:** Claude Code (skills, subagents, multi-agent workflows), OpenAI Codex

## Education

- **B.Tech in Artificial Intelligence and Machine Learning**, Nalla Narsimha Reddy Group of Institutions, Hyderabad (2022 – 2026) · CGPA 8.84/10

## Get in touch

Most of my production work, including TunePixel Studio, lives in private repositories. I'm happy to walk through the code and architecture in an interview.

**Email:** [venkateshgandham1004@gmail.com](mailto:venkateshgandham1004@gmail.com) · **LinkedIn:** [linkedin.com/in/venkateshgandham](https://www.linkedin.com/in/venkateshgandham)
