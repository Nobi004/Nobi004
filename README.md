<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E3A8A,100:0891B2&height=220&section=header&text=Mahmudun%20Nobi&fontSize=46&fontColor=FFFFFF&fontAlignY=35&animation=fadeIn&desc=Generative%20AI%20Engineer%20%7C%20Team%20Lead%20%7C%20Dhaka%2C%20Bangladesh&descAlignY=55&descSize=18&descAlign=50" width="100%" alt="header banner"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=20&duration=3000&pause=1200&color=38BDF8&center=true&vCenter=true&width=650&height=45&lines=Generative+AI+Engineer+%40+Joint+Venture+AI;Turning+GenAI+Prototypes+into+Production+Systems;Building+Driftgate+-+LLM+Prompt+Regression+Testing;Dhaka%2C+Bangladesh+-%3E+Shipping+for+Global+Markets" alt="Typing SVG"/>
</a>

<br/>

<img src="https://komarev.com/ghpvc/?username=nobi004&label=Profile%20Views&color=0891b2&style=for-the-badge" alt="Profile views"/>
<a href="https://linkedin.com/in/mahmudun-nobi"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:mdmnb435@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://kaggle.com/mahmudun-nobi"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle"/></a>

</div>

<br/>

## 👋 About Me

I'm a **Generative AI Engineer & Team Lead** at **Joint Venture AI (Betopia Group)**, where I turn brittle GenAI prototypes into production systems — schema-validated, observable, and tested, not vibes-checked. My work spans **document AI** (OCR → transformer-based token classification → graph neural networks for structured extraction), **LLM inference optimization**, and developer tooling that makes GenAI pipelines as rigorously testable as any other piece of software.

Originally trained as an **Electrical & Electronic Engineer** (Faridpur Engineering College, '25), now based in **Dhaka, Bangladesh** — building toward AI products for a global market.

<sub>🏆 2nd Runner-Up, SEC EEE FEST 2024</sub>

A few numbers from the production side of the work:

<div align="center">

![Revenue Generated](https://img.shields.io/badge/Revenue_Generated-%24250K%2B-2ea44f?style=for-the-badge)
![App Installs](https://img.shields.io/badge/App_Installs-1K%2B_in_7_Days-0066CC?style=for-the-badge)
![Hallucination](https://img.shields.io/badge/Hallucination-Down_40%25-9B59B6?style=for-the-badge)
![Extraction Errors](https://img.shields.io/badge/Extraction_Errors-Down_35%25-E67E22?style=for-the-badge)
![Latency](https://img.shields.io/badge/Latency-Down_50%25%2B-16A085?style=for-the-badge)

</div>

## ⚡ Right Now

- 🔭 Leading GenAI systems work at **Joint Venture AI (Betopia Group)**
- ⚙️ Building **Driftgate** — a Go-native regression-testing CLI for LLM prompts, solo, nights and weekends
- 📚 Deepening: LLM training infrastructure · Go systems engineering · production MLOps · agentic systems at scale
- 🎯 **Open to Generative AI Engineer / AI Systems Tech Lead roles** — remote-first, open to relocation

---

## 🚀 Flagship Work

### 🛡️ Driftgate
**Regression testing for LLM prompts, shipped as a single static binary.**
Most prompt changes ship on vibes — "I read the output, looks fine." Driftgate turns that into an actual test suite: define expected behaviors as assertions, run them against every prompt change, catch regressions before they reach production. Written in Go specifically so it compiles to one dependency-free binary — the whole point is that it runs inside air-gapped and regulated enterprise environments where `pip install` isn't an option. Currently expanding assertion types and CI integrations ahead of a public launch via GoReleaser + Homebrew.
`Go` `CLI` `Regression Testing` `Air-Gapped Deployment`

### 📄 Production Insurance-Document Extraction Pipeline
**A 3-stage extraction system for ACORD 25/101 forms that survives messy real-world scans.**
PaddleOCR handles layout-aware text extraction, LayoutLMv3 runs multi-head BIO token classification, and a GAT + GraphSAGE combination reasons over the document spatially — because insurance forms aren't linear text, they're a grid of related fields. Outputs strict, null-safe JSON with hybrid confidence routing (graph ≥ 0.85 → model ≥ 0.75 → rule-based fallback). Cut extraction errors by **35%**.
`PyTorch` `LayoutLMv3` `PaddleOCR` `Graph Neural Networks`

### ⚙️ Adaptive LLM Inference Gateway
**A systems-design deep dive into adaptive LLM serving — under real constraints, not unlimited cloud budget.**
Built entirely on free-tier Kaggle T4 GPUs (16GB VRAM, zero budget), serving the Qwen2.5-Instruct family (0.5B–1.5B, AWQ int4). Development order was eval-first: a frozen eval set and a mock backend shipped before a single GPU cycle was spent — because you can't optimize what you haven't measured yet.
`LLM Serving` `Qwen2.5` `Systems Design` `GPU-Constrained Inference`

<details>
<summary><b>🗂️ More work — ALPVS, offline vision systems, earlier extraction pipelines</b></summary>
<br/>

- **ALPVS (AI Policy Validation System)** — Fully offline, air-gapped policy validation architecture, documented to enterprise standard with a full TDR and CTO-level architecture blueprint.
- **Offline OCR/Vision Toolkit** — A fully offline Streamlit application built to SOLID principles, with a pluggable model registry for swapping vision backbones without touching the pipeline.
- **Early ACORD Extraction Engine** — Gemma-based extraction with an image-preprocessing pipeline and section-by-section validation-retry loops, an earlier iteration of the graph-based system above.

</details>

---

## 🛠️ Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)

**AI / ML**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit_learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

**Document AI / Computer Vision**
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

**Infra / Tools**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

---

## 📊 GitHub Analytics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=nobi004&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" width="49%" alt="nobi004's GitHub stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nobi004&layout=compact&theme=tokyonight&hide_border=true" width="42%" alt="Top languages"/>

<img src="https://streak-stats.demolab.com/?user=nobi004&theme=tokyonight&hide_border=true" width="65%" alt="GitHub streak stats"/>

</div>

---

<div align="center">

## 📫 Let's Talk

If you're hiring for GenAI/LLM systems work, or just want to talk shop about making AI pipelines actually production-grade, my inbox is open.

<a href="mailto:mdmnb435@gmail.com"><img src="https://img.shields.io/badge/Say_Hello-mdmnb435%40gmail.com-1E3A8A?style=for-the-badge&logo=gmail&logoColor=white" alt="Say hello"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0891B2,50:1E3A8A,100:0F172A&height=120&section=footer" width="100%" alt="footer banner"/>

</div>
