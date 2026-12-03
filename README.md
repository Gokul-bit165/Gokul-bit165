<div align="center">

<img src="assets/hero.svg" width="100%" alt="Gokul V — AI Engineer, Agentic Systems, Product Builder. Engineering intelligent systems. Building products that solve real problems.">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=2800&pause=900&color=2FBB4F&center=true&vCenter=true&width=560&height=44&lines=Building+Agentic+AI+Systems;Engineering+LLM-Powered+Applications;Computer+Vision+%26+Deep+Learning;Turning+Ideas+into+Working+Products;Full-Stack+AI+Engineering" alt="Rotating focus areas: agentic AI systems, LLM-powered applications, computer vision and deep learning, turning ideas into working products, full-stack AI engineering">

Building intelligent applications across Generative AI, Computer Vision and full-stack engineering.

<p><a href="https://linkedin.com/in/gokul-v-92bbb5329/"><img src="https://img.shields.io/badge/LinkedIn-0B0F14?style=flat-square&logo=linkedin&logoColor=2FBB4F" alt="LinkedIn"></a> <a href="mailto:gokul9942786@gmail.com"><img src="https://img.shields.io/badge/Email-0B0F14?style=flat-square&logo=gmail&logoColor=2FBB4F" alt="Email"></a> <a href="https://huggingface.co/GokulV"><img src="https://img.shields.io/badge/Hugging_Face-0B0F14?style=flat-square&logo=huggingface&logoColor=2FBB4F" alt="Hugging Face"></a> <a href="https://leetcode.com/u/Gokul_leetcode/"><img src="https://img.shields.io/badge/LeetCode-0B0F14?style=flat-square&logo=leetcode&logoColor=2FBB4F" alt="LeetCode"></a> <a href="https://www.hackerrank.com/profile/gokulvm_ad24"><img src="https://img.shields.io/badge/HackerRank-0B0F14?style=flat-square&logo=hackerrank&logoColor=2FBB4F" alt="HackerRank"></a></p>

</div>

## <img src="assets/stickers/brain.png" width="34" align="absmiddle" alt=""> About

I'm a B.Tech Artificial Intelligence & Data Science student at Bannari Amman Institute of Technology (graduating 2028) and Vice Chairman of the IEEE Student Branch there. I like owning a problem end to end: understanding it, designing the system, building it, and testing it until the numbers can be trusted.

Most of what I build sits where models meet real software:

- **Agentic and LLM systems** where the model proposes and deterministic code decides — retrieval, tool calling, guarded browser agents, evidence trails.
- **Computer vision pipelines** — detection, tracking, proctoring and perception, trained and evaluated on real data.
- **The product around the model** — FastAPI and Node backends, PostgreSQL/MySQL schemas, React and Next.js frontends, Docker, cloud deployment.

## <img src="assets/stickers/rocket.png" width="34" align="absmiddle" alt=""> Selected work

### MetroVoice AI · voice-first clinical consultation
<p align="center"><img src="assets/projects/metrovoice.gif" width="640" alt="MetroVoice AI screens: live voice dictation, consultation workspace, clinical agent, doctor queue"></p>

Doctors dictate; the system produces structured clinical records. A GPU speech pipeline (Silero VAD → DeepFilterNet3 → ECAPA-TDNN speaker verification → Faster-Whisper large-v3 → Qwen2.5-3B correction) feeds SOAP-note generation, voice-triggered prescriptions with allergy checks, and a clinical agent that answers over a patient's own history through **patient-isolated ChromaDB collections**. Includes a VRAM budget and model load order so the stack fits one consumer GPU.<br>
`FastAPI` `Next.js` `PostgreSQL` `ChromaDB` `Faster-Whisper` `Qwen2.5` `Docker` · Prototype, not clinically validated · [Repository →](https://github.com/Gokul-bit165/AI-Voice-Hospital-Consultation-System)

### Hybrid Frontend Assessment Engine
Grades HTML/CSS/JS challenges by how they're built and how they render. A **structural pipeline** (JSDOM, signature-based node matching, Levenshtein text tolerance) runs beside a **visual pipeline** (Puppeteer screenshots diffed against a golden master with Pixelmatch), and the two scores are merged. Queue-backed evaluation workers, timed test sessions, and integrity checks for full-screen exits, tab switches and copy/paste.<br>
`Node.js` `Express` `React` `Vite` `MySQL` `Puppeteer` `JSDOM` `Docker Compose` · [Repository →](https://github.com/Gokul-bit165/Assessment)

### Release-evidence platform for LLM apps
<p align="center"><img src="assets/projects/qe.gif" width="640" alt="Release-evidence platform screens: release verdict report and adversarial security tests"></p>

Pre-release verification for LLM applications: agents propose risks and tests; deterministic code executes, measures and decides. Covers grounding checks, adversarial tests, a failure taxonomy and a release recommendation, with every number written to a **hash-chained ledger**. Typed with `mypy --strict`, with a large offline test suite.<br>
`Python` `Multi-agent` `pytest` `mypy` · Team project · [Repository →](https://github.com/Gokul-bit165/Reimagining-Quality-Engineering-for-LLM-Enabled-Systems)

### ScoutingFeed · football analytics from broadcast video
<p align="center"><img src="assets/projects/scoutingfeed.gif" width="640" alt="ScoutingFeed output: tracked players on broadcast footage, team heatmaps, precision-recall curve"></p>

Turns match footage into tactical data: a custom-trained YOLO11m detector (validation mAP50 0.873), ByteTrack identities, K-Means kit clustering for team assignment, RANSAC homography onto a 105 × 68 m pitch, and a Kalman filter to carry the ball through occlusions. Outputs possession, passes, heatmaps and distance covered.<br>
`PyTorch` `YOLO11` `OpenCV` `ByteTrack` · [Repository →](https://github.com/Gokul-bit165/Football_tracking_system)

### Loom AI · textile manufacturing intelligence
<p align="center"><img src="assets/projects/loom.gif" width="640" alt="Loom AI screens: executive overview, loom performance, root-cause analysis"></p>

Decision support for weaving and textile plant managers, built on one rule: every business number traces back to a source factory log. Validated ingestion into PostgreSQL, deterministic pandas analytics for production vs. target, downtime and revenue, and an LLM layer that only explains results and never computes them. Live machine-data integration is planned, not built.<br>
`FastAPI` `PostgreSQL` `Alembic` `pandas` `Next.js` `pytest` · [Repository →](https://github.com/Gokul-bit165/Loom-AI)

### CARTGUARD · browser agent for small-business purchasing
<p align="center"><img src="assets/projects/cartguard.gif" width="640" alt="CARTGUARD screens: savings dashboard, practice-shop search, cart with traps, checkout"></p>

Agentware 2026, Browser Agent track. Reads supplier sites that have no API, compares true order cost, fills carts in practice shops and re-reads them to catch pre-ticked add-ons, price changes, altered quantities and hidden prompt-injection text. Ends in a proof pack and replayable action trail, and **never places an order**. Team project: I built the name-only price search and the comparison dashboard.<br>
`Python` `Playwright` `Next.js` `Ollama` `Docker` · [Repository →](https://github.com/Gokul-bit165/CardGuard)

<details>
<summary><b>More projects</b></summary>
<br>

| Project | What it is | Stack |
|---|---|---|
| [LearnQuest](https://github.com/Gokul-bit165/LearnQuest-Team4) | Gamified learning platform with an LLM tutor, Judge0 code execution, and YOLO + MediaPipe webcam proctoring (team) | FastAPI · React · MongoDB · ChromaDB |
| [TraceGuard](https://github.com/Gokul-bit165/NPC-TraceGaurd) | Correlates phishing-email and login evidence into one explainable, graded incident (team) | Python |
| [AIRA](https://github.com/Gokul-bit165/AIRA) | Smart-glasses prototype: phone camera → YOLOv8 → planned steps, FAISS memory, safety-priority alerts | FastAPI · React · FAISS |
| [RescueCore](https://github.com/Gokul-bit165/RESCUE_BOT) | Command portal for ESP32-CAM rescue rovers: live MJPEG, gas/temperature telemetry, YOLOv8 video forensics | FastAPI · React · PostgreSQL · ESP32 |
| [Dawai Bol](https://github.com/Gokul-bit165/DawaiBol) | Voice-first medicine companion for older patients who can't read prescriptions | TypeScript · Python |
| [Razorpay P37](https://github.com/Gokul-bit165/razorpay-p37) | Contract-aware recovery engine for partial refunds in split settlements | Python · Streamlit |
| [CardioVista](https://github.com/Gokul-bit165/CAD_detection_3d_heart) | CAD and stenosis prediction from clinical data, shown on an interactive 3D heart (research prototype) | Python · TypeScript |
| [Hybrid IR benchmark](https://github.com/Gokul-bit165/modern-information-retrieval) | BM25 vs. FAISS dense retrieval vs. reciprocal-rank fusion, scored with P@5 and MRR | Python · FAISS |
| [SmartStudy RAG](https://github.com/Gokul-bit165/SmartStudy-RAG-Open-Source-AI-Tutor-for-College-Materials-) | Chat with your own course PDFs through a fully open-source RAG pipeline · [demo](https://smartstudy-frontend-sepia.vercel.app) | React · Python · ChromaDB |
| [AgenciAI](https://github.com/Gokul-bit165/AgenciAI) | Validates healthcare-provider data from CSVs and PDFs with a local Llama 3 and OCR | Python · Ollama · Docker |
| [Invoice OCR](https://github.com/Gokul-bit165/Printed-invoice-extractor-webapp) | Invoice images/PDFs → Tesseract OCR → regex parsing → structured CSV | FastAPI · Tesseract |
| [Smart Traffic AI](https://github.com/Gokul-bit165/AI_Smart_traffic_project) | Accident and ambulance detection on traffic video | YOLO · OpenCV |

</details>

## <img src="assets/stickers/trophy.png" width="34" align="absmiddle" alt=""> Achievements & leadership

| Event / organization | Result |
|---|---|
| **MOBILITYX 2.0** · 2025 | Hackathon winner, ₹20,000 prize |
| **FIESTAA'25** · KPR Institute of Technology | First prize, paper presentation |
| **HackXelerate'25** | Finalist |
| **IEEE Student Branch, BIT** | Vice Chairman · Digital Lead |

## <img src="assets/stickers/telescope.png" width="34" align="absmiddle" alt=""> What I'm exploring

**Building now:** browser agents with verifiable guardrails · evaluation and evidence pipelines for LLM systems · retrieval architectures (hybrid search, per-tenant isolation)<br>
**Exploring next:** MCP and tool-integrated agents · multi-agent orchestration · industrial AI on live machine data · scalable AI product architecture

## <img src="assets/stickers/toolbox.png" width="34" align="absmiddle" alt=""> Toolbox

| Area | Tools I've shipped with |
|---|---|
| AI / ML | Python · PyTorch · scikit-learn · XGBoost · pandas · NumPy |
| Computer vision | YOLO (v8, 11) · OpenCV · MediaPipe · ByteTrack |
| LLM & agents | RAG · ChromaDB · FAISS · sentence-transformers · Ollama · tool calling · Faster-Whisper |
| Backend | FastAPI · Node.js / Express · PostgreSQL · MySQL · MongoDB · SQLAlchemy |
| Frontend | React · Next.js · TypeScript · Vite · Tailwind CSS |
| Delivery | Docker / Compose · Azure Container Apps · GitHub Actions · Git |

<div align="center">
<br>
<img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,opencv,fastapi,nodejs,postgres,mysql,mongodb,react,nextjs,ts,tailwind,docker,azure,githubactions&perline=8&theme=dark" alt="Python, PyTorch, scikit-learn, OpenCV, FastAPI, Node.js, PostgreSQL, MySQL, MongoDB, React, Next.js, TypeScript, Tailwind CSS, Docker, Azure, GitHub Actions">
</div>

## <img src="assets/stickers/chart-increasing.png" width="34" align="absmiddle" alt=""> Activity

<div align="center">

<img src="./profile-3d-contrib/profile-night-green.svg" width="100%" alt="3D view of Gokul's GitHub contribution calendar with language breakdown and commit statistics">

<img src="https://streak-stats.demolab.com?user=Gokul-bit165&background=0B0F14&border=1E2A22&stroke=1E2A22&ring=2FBB4F&fire=0D74E7&currStreakNum=F2F5F3&sideNums=F2F5F3&currStreakLabel=2FBB4F&sideLabels=93A39A&dates=93A39A&disable_animations=true" width="600" alt="GitHub contribution streak for Gokul-bit165">

</div>

<p align="center"><img src="assets/tech-banner.png" width="100%" alt="Decorative banner of developer tool logos on a circuit-board background"></p>

## <img src="assets/stickers/link.png" width="34" align="absmiddle" alt=""> Let's build something

Open to AI engineering, ML and full-stack internships, and to teams building agentic products. The fastest way to reach me is [LinkedIn](https://linkedin.com/in/gokul-v-92bbb5329/) or [email](mailto:gokul9942786@gmail.com).

<sub>Section stickers adapted from <a href="https://github.com/microsoft/fluentui-emoji">Microsoft Fluent Emoji</a> (MIT).</sub>
