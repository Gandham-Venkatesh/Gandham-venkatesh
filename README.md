<div align="center">

# Venkatesh Gandham

<p><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1500&color=2F81F7&center=true&vCenter=true&width=620&lines=Building+AI+products+end+to+end;Founder+%26+Full-Stack+Engineer+at+TunePixel+Studio;Previously+AI+Evaluation+Engineer+at+Handshake+AI;Open+to+full-stack+and+AI+engineering+roles" alt="Building AI products end to end. Founder and Full-Stack Engineer at TunePixel Studio. Previously AI Evaluation Engineer at Handshake AI. Open to full-stack and AI engineering roles." /></p>

**Full-stack software engineer · AI and computer vision · LLM evaluation**

📍 Hyderabad, India · Open to full-stack, backend and AI engineering roles in India, remote, or abroad with visa sponsorship

<p><a href="https://venkateshgandham.com"><img src="assets/website-icon.png" height="20" align="absmiddle" alt="" />&nbsp;Website</a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://www.linkedin.com/in/venkateshgandham"><img src="https://skillicons.dev/icons?i=linkedin" height="20" align="absmiddle" alt="" />&nbsp;LinkedIn</a><br /><a href="mailto:venkateshgandham1004@gmail.com"><img src="https://skillicons.dev/icons?i=gmail&theme=light" height="20" align="absmiddle" alt="" />&nbsp;Email</a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://tunepixelstudio.com"><img src="assets/tunepixel.png" height="20" align="absmiddle" alt="" />&nbsp;TunePixel&nbsp;Studio</a></p>

<p><img src="https://skillicons.dev/icons?i=py,ts,js,java,cpp,react,nextjs,tailwind,nodejs,fastapi,flask,postgres,mongodb,sqlite,pytorch,opencv,sklearn,docker,githubactions,aws,linux,git,blender,vitest&perline=12" alt="Python, TypeScript, JavaScript, Java, C++, React, Next.js, Tailwind CSS, Node.js, FastAPI, Flask, PostgreSQL, MongoDB, SQLite, PyTorch, OpenCV, scikit-learn, Docker, GitHub Actions, AWS, Linux, Git, Blender, Vitest" /></p>

</div>

I build AI products end to end, from the API and job queue to the model and the interface. I solo-built TunePixel Studio, a live B2B SaaS for car dealerships, and I designed adversarial evaluation tasks for frontier language models at Handshake AI.

## 🌐 Website

<a href="https://venkateshgandham.com"><img src="assets/website.jpg" width="100%" alt="venkateshgandham.com: my name, my portrait, 40 steel balls sorted on steps, a car photo before and after, and a price curve under an alarm, each in a room of its own colour" /></a>

**[venkateshgandham.com](https://venkateshgandham.com)** shows what I built and how it works. It is a house cut open: a red ball rolls through every room and sets off what stands in it. My resume is there too, to read or to download.

[Work](https://venkateshgandham.com/work) · [TunePixel Studio](https://venkateshgandham.com/work/tunepixel-studio) · [Experience](https://venkateshgandham.com/experience) · [About](https://venkateshgandham.com/about) · [Resume](https://venkateshgandham.com/resume) · [Contact](https://venkateshgandham.com/contact)

## ⚡ Highlights

| 3,700+ | 40+ | 0.65 → 0.83 | 1,200+ |
| :---: | :---: | :---: | :---: |
| backend tests in CI | accepted AI eval tasks | IoU on a model I trained | commits on a solo-built SaaS |

## 💼 Experience

### Founder & Full-Stack Engineer · [TunePixel Studio](https://tunepixelstudio.com)

*Aug 2025 – present · Hyderabad, India*

TunePixel turns car dealers' lot photos into studio-quality marketing images. I built it alone, from architecture to deployment.

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white) ![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

- **Backend:** FastAPI and SQLAlchemy, a durable job queue (leases, retries, idempotency, circuit breaker) around external AI image and video services, a 360° spin-video pipeline (FFmpeg, PyAV), and a REST API with API keys and HMAC-signed webhooks
- **Frontend:** a Next.js, React and TypeScript dealer portal with a human review step that checks every image against its source photo, plus an in-browser WebGL photo editor (masking, heal/clone, undo history, before/after)
- **Computer vision:** a GPU engine that combines SAM 3 segmentation, BiRefNet matting and Blender-rendered studio scenes, plus a U-Net (EfficientNet-b5) glass-segmentation model I trained, raising validation IoU from 0.65 to 0.83 over five training campaigns
- **Quality and security:** tenant isolation, SSRF protection, brute-force limits and file validation, with every change gated by GitHub Actions CI: 3,700+ backend tests (pytest) plus Vitest and Playwright suites
- **Workflow:** I coordinate parallel AI coding agents on separate branches, each CI-gated and reviewed before merge (95 branches, 1,200+ commits)

### AI Evaluation Engineer (contract) · Handshake AI

*Aug 2026 – Oct 2026 · Remote*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)

- Authored 40+ accepted adversarial evaluation tasks used to benchmark frontier language models, each clearing a 14-stage automated review (task soundness, verifier security, difficulty gating)
- Calibrated difficulty so that fewer than 40% of agent trials succeed while every task stays solvable by a qualified engineer
- Wrote deterministic reference simulators in Python for concurrency-heavy domains, including a preemptive real-time kernel with priority inheritance and deadlock-cycle detection
- Hardened verifiers against reward hacking by root-access agents: anti-tamper digests, symlink-substitution checks and blocking of skipped tests
- Built a local evaluation harness that measures task difficulty before submission, cutting the feedback cycle from about 2.5 hours to 45 minutes

### Software Developer Intern · Turtil

*May 2025 – Jun 2025 · Hyderabad, India*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

- Built an AI-based recommendation engine with Python, FastAPI and scikit-learn that combines trained ML models with rule logic to generate personalized nudges
- Developed and tested its REST APIs and containerized the application with Docker

## 🚀 Projects

### [LootWatch](https://github.com/Gandham-Venkatesh/offerzone)

A real-time price-error monitor for Indian stores (Flipkart, Croma, Reliance Digital, Ajio and more) and 27 public Telegram deal channels. It sends prioritized alerts through ntfy with SQLite deduplication and runs every 5 minutes on GitHub Actions, backed by 380+ automated tests.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white) ![ntfy](https://img.shields.io/badge/ntfy-317F6F?style=flat-square&logo=ntfy&logoColor=white)

### [Offline GPT](https://github.com/Gandham-Venkatesh/OfflineGPT-Android)

A fully offline AI chat app: an Android frontend talks to a FastAPI and llama.cpp backend on Termux, running TinyLLaMA locally with no internet access.

![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![llama.cpp](https://img.shields.io/badge/llama.cpp-000000?style=flat-square) ![Termux](https://img.shields.io/badge/Termux-000000?style=flat-square)

### CineRecommend

A full-stack movie recommender with a React frontend and a Flask REST API with JWT authentication, serving a hybrid scikit-learn recommendation engine.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

## 🧰 Tech stack

| Area | Tools |
| --- | --- |
| **Languages** | Python, TypeScript, JavaScript, SQL, Java, C/C++ |
| **Backend** | FastAPI, SQLAlchemy, Node.js, Flask, REST APIs, job queues, webhooks, JWT auth |
| **Frontend** | React, Next.js, Tailwind CSS, Zustand, WebGL |
| **Databases** | PostgreSQL, SQLite, Microsoft SQL Server, MongoDB |
| **AI and ML** | PyTorch, U-Net (segmentation_models_pytorch), OpenCV, scikit-learn, Pandas, NumPy, SAM 3, BiRefNet |
| **LLM evaluation** | adversarial task design, LLM benchmarking, pass@k difficulty calibration, reward-hacking mitigation, Terminus-2 / Harbor, prompt and context engineering, MCP |
| **Testing and DevOps** | pytest, Vitest, Playwright, Docker, GitHub Actions CI/CD, Git, Linux, AWS, GPU VMs, Blender (headless) |
| **AI coding tools** | Claude Code (skills, subagents, multi-agent workflows), OpenAI Codex |

## 🎓 Education

**B.Tech in Artificial Intelligence and Machine Learning** · Nalla Narsimha Reddy Group of Institutions, Hyderabad · 2022 – 2026 · CGPA 8.84/10

## 📫 Get in touch

Most of my production work, including TunePixel Studio, lives in private repositories. I'm happy to walk through the code and architecture in an interview.

**Website:** [venkateshgandham.com](https://venkateshgandham.com) · **Email:** [venkateshgandham1004@gmail.com](mailto:venkateshgandham1004@gmail.com) · **LinkedIn:** [linkedin.com/in/venkateshgandham](https://www.linkedin.com/in/venkateshgandham)
