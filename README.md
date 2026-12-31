# Hi, I’m Juan Pablo Toledo 👋

### Junior Data Engineer · ML Engineer · AI-assisted developer

Computer Engineering student at Universidad Nacional de Tucumán 🇦🇷. I build data pipelines, ML models and local LLM tools, and I use AI coding agents as part of my daily workflow, with tests, CI and security checks on everything they produce.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-pablo-toledo-860636278/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?logo=gmail&logoColor=white)](mailto:jptoledo1302@gmail.com)
![English](https://img.shields.io/badge/English-C1-2E7D32)
![Open to work](https://img.shields.io/badge/Open%20to-Remote%20%7C%20Hybrid-6f42c1)

---

## 🤖 How I work

I code mostly with **AI agents**. My job is to make sure what they produce solves the right problem and is safe to ship:

**Define** the requirement → **Build** with agents → **Review** the code → **Test** it (pytest + CI) → **Secure** it (lint, SAST, input validation) → **Document** it

Background that helps: 6 months reviewing LLM outputs and 1,000+ NLP training samples as a Data Annotator & AI Trainer.

---

## 🚀 Featured projects

### 🔍 [MVTec Quality Inspector](https://github.com/jotapeeeeeeee/MVTec-Quality-Inspector)
[![CI](https://github.com/jotapeeeeeeee/MVTec-Quality-Inspector/actions/workflows/ci.yml/badge.svg)](https://github.com/jotapeeeeeeee/MVTec-Quality-Inspector/actions/workflows/ci.yml)

Industrial visual anomaly detection (bottle, cable, metal nut) with a ResNet18 patch-memory model, FastAPI service, Next.js UI, drift monitoring and a RAG copilot. ONNX FP32 backend cuts p50 latency from **22.8 ms to 13.8 ms** vs PyTorch. Hardened against XSS, decompression bombs and unsafe model loading; runs as non-root in Docker.

`PyTorch` `ONNX Runtime` `FastAPI` `Next.js` `Docker` `RAG`

### 📊 [BCRA Financial Data Pipeline](https://github.com/jotapeeeeeeee/PROYECTO_BCRA)
[![CI](https://github.com/jotapeeeeeeee/PROYECTO_BCRA/actions/workflows/ci.yml/badge.svg)](https://github.com/jotapeeeeeeee/PROYECTO_BCRA/actions/workflows/ci.yml)

Medallion pipeline (Bronze → Silver → Gold) over the Argentine Central Bank API, with Delta Lake tables, data-quality checks, a portable Python package (SSRF-safe ingestion, parameterized SQL) and a dashboard.

`Databricks` `PySpark` `Delta Lake` `REST API` `SQL`

<img src="https://raw.githubusercontent.com/jotapeeeeeeee/PROYECTO_BCRA/main/images/dashboard_preview.png" alt="BCRA dashboard" width="700">

### 🧠 [Data Pipeline with LLM Analysis](https://github.com/jotapeeeeeeee/PipelineData-AI-Driven)
[![CI](https://github.com/jotapeeeeeeee/PipelineData-AI-Driven/actions/workflows/ci.yml/badge.svg)](https://github.com/jotapeeeeeeee/PipelineData-AI-Driven/actions/workflows/ci.yml)

Flask API that ingests economic indicators, cleans them, flags anomalies (z-score + IQR), writes CSV/Markdown/HTML reports and summarizes them with a local LLM. Daily rate limiting, Docker Compose, n8n scheduling and offline unit tests.

`Python` `Pandas` `Flask` `Ollama` `n8n` `Docker`

### 🏦 [Home Credit Default Risk · GCI World 2026](https://github.com/jotapeeeeeeee/Competition-GCI-WORLD-2026)
[![CI](https://github.com/jotapeeeeeeee/Competition-GCI-WORLD-2026/actions/workflows/ci.yml/badge.svg)](https://github.com/jotapeeeeeeee/Competition-GCI-WORLD-2026/actions/workflows/ci.yml)

Credit default model for the University of Tokyo (Matsuo-Iwasawa Lab) competition: leakage-free feature engineering, stratified 5-fold validation and a weighted LightGBM/XGBoost/CatBoost ensemble reaching **0.762 ROC AUC** (out-of-fold).

`scikit-learn` `LightGBM` `XGBoost` `CatBoost`

### 🏠 [Room Occupancy Classification · GCI World 2026](https://github.com/jotapeeeeeeee/GCI-World-2026)
[![CI](https://github.com/jotapeeeeeeee/GCI-World-2026/actions/workflows/ci.yml/badge.svg)](https://github.com/jotapeeeeeeee/GCI-World-2026/actions/workflows/ci.yml)

KNN, decision tree and logistic regression compared on UCI sensor data with stratified cross-validation; tuned KNN reached **99.27% test accuracy**.

`Python` `scikit-learn`

### 🎬 [Movie Data Pipeline](https://github.com/jotapeeeeeeee/MOVIE-ANALISIS-DATA-PROJECT)
Medallion ETL over 1M+ records, with fact and dimension tables in Delta Lake and Power BI dashboards.

`Databricks` `PySpark` `Delta Lake` `Power BI`

<details>
<summary>More projects</summary>

- 🛠️ [PromptCraft CLI](https://github.com/jotapeeeeeeee/Generador-de-Scripts-y-Posts): command-line generator for commit messages, LinkedIn posts, scripts and emails on a local model (`Python` `Click` `Ollama`).
- 🌐 [Addiction Policy Secretariat · website rework](https://github.com/jotapeeeeeeee/Secretaria-Adicciones): personal, unofficial rework of a government page with responsive design, accessibility modes and a validated, rate-limited contact form (`HTML` `CSS` `JavaScript` `Node.js`).

</details>

---

## 🧰 Tech stack

| Area | Tools |
| :--- | :--- |
| **Languages** | Python · SQL · Java · JavaScript / TypeScript |
| **Data engineering** | Databricks · PySpark · Delta Lake · Medallion architecture · ETL/ELT · n8n |
| **Analytics** | Pandas · Power BI |
| **AI / ML** | scikit-learn · PyTorch · ONNX · LightGBM · LLMs · RAG · AI agents · MCP · Ollama |
| **Backend & MLOps** | FastAPI · Flask · Docker · GitHub Actions · pytest · Ruff |
| **Security** | Input validation · SSRF/XSS hardening · Secrets hygiene · Google Cybersecurity cert |
| **Networking** | IPv4 subnetting · Static routing · NAT · DHCP · MikroTik RouterOS |

---

## 🎓 Certifications

- AWS Certified AI Practitioner
- Data Engineering on AWS
- IBM Data Science Professional Certificate
- Google Data Analytics
- Google Cybersecurity
- GCI World 2026, Data & AI *(in progress)*

---

📍 Tucumán, Argentina · 🌎 Open to remote roles · 📫 [jptoledo1302@gmail.com](mailto:jptoledo1302@gmail.com)
