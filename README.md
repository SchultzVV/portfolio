# Vitor Schultz

**Machine Learning Engineer · Generative AI · MLOps**

📧 [xultezz@gmail.com](mailto:xultezz@gmail.com) · 🐙 [github.com/schultzvv](https://github.com/schultzvv) · 📄 [Resume (PDF)](curriculo/tex/last.pdf) · 📐 [LaTeX sources](curriculo/) · 🌐 [Portfolio site](_eng/index.html) · 🇧🇷 [Versão em português](README.pt-BR.md)

I am a physicist who became a machine learning engineer. I have been building **production ML systems since 2021**, and today I work mostly on **GenAI in production**: RAG, multi-agent systems and LLMOps on GCP, AWS and Azure.

- **Physics and quantum information (2015–2023).** B.Sc. and M.Sc. in Physics at UFSM. My M.Sc. dissertation simulated quantum channels with variational quantum state preparation, using Qiskit, PennyLane and PyTorch.
- **Computer vision (2021–2022).** I started in industry during the M.Sc., building computer vision pipelines for Industry 4.0 with PyTorch and OpenCV, then training YOLOv5 models to detect fields in ID documents.
- **Data science and MLOps (2022–2025).** Churn and forecasting models on AWS (SageMaker), then PySpark and Kedro pipelines on Databricks and Azure, where I refactored and productionized 7 legacy models with CI/CD.
- **GenAI in production (2025–now).** A RAG chatbot serving around 150 concurrent users on Azure, MLOps templates and Databricks migrations on GCP, a contract lifecycle platform with agentic RAG microservices, and now multi-agent document processing and source-grounded RAG for environmental licensing.

Everything below was extracted from the **real code history**: a full scan of this machine (6,818 Python files, 165 Dockerfiles, 150 compose files, 254 dependency manifests, 107 projects) cross-referenced with the GitHub API (68 repositories, 2021–2026).

---

## 🧭 Trajectory

| Period | Focus | Evidence |
|---|---|---|
| 2021–2023 | **Quantum computing & physics** | QRNG, Qiskit, Runtime-qiskit, VQAs (SOLID-VQA, bracket-vqa, quantum-state-preparation), MSc Dissertation, Fortran |
| 2023–2024 | **Data Science & classic MLOps** | Ipiranga (Azure DevOps): demand/forecast models, segmentation, cookiecutter ML templates; time-series benchmarks |
| 2024–2025 | **Computer vision & Edge AI** | YOLO training/export, ONNX/TensorRT, Jetson Nano swine counter, OCR pipelines, face recognition |
| 2025–2026 | **Generative AI in production** | BRF RAG platform (Seo Pedro), agent orchestrator (Iago), multi-agent HSmart, text-to-SQL agents, document-extraction LLM pipelines |

---

## 🛠️ Technology stack

### Languages
**Python** (advanced — 6,818 files on record) · **SQL** · **Bash** · **Fortran** (numerical physics) · **JavaScript/TypeScript + React** (basic) · **YAML/Make** everywhere

### Generative AI & LLMs
- **Frameworks**: LangChain (core/community/text-splitters), **LangGraph**, LangSmith, **Agno**, Vanna (text-to-SQL), LlamaIndex, Instructor
- **Model providers**: OpenAI, **Google Gemini / Vertex AI**, IBM watsonx, Ollama (self-hosted)
- **Vector & retrieval**: **Qdrant**, ChromaDB, **Elasticsearch**, sentence-transformers, voting-based reranking, multi-collection routing
- **Patterns**: RAG microservices (ingestion/retrieval/evaluation), multi-agent orchestration with supervisor, conversation memory (Redis/Mongo), chain-of-thought extraction, automatic agent generation, LLM evaluation with ROUGE + auto-generated query suites
- **Document AI**: OCR (Tesseract, EasyOCR, PaddleOCR), PyMuPDF, Docling, deterministic + iterative extractors with rules engines, structured output (Pydantic)

### Machine Learning & Data Science
scikit-learn · PyTorch · Hugging Face Transformers · XGBoost · Prophet · statsmodels · SHAP (interpretability) · feature selection (RFE, L1/L2) · **MLflow** (tracking + registry) · Feast (feature store) · NLTK · OR-Tools

### Computer Vision & Edge
Ultralytics **YOLO** (detection, pose, segmentation, classification) · OpenCV · **ONNX export → TensorRT** optimization · **NVIDIA Jetson Nano** (L4T base images, PyCUDA) · DeepFace / face-recognition · video emotion analysis

### Data Engineering
**PySpark** · **Databricks** (Asset Bundles, Unity-style medallion **bronze → silver → gold**) · **Apache Airflow** (DAGs, AWS SQS integration) · Kedro · Pandera (data-quality contracts) · web scraping (Playwright + stealth, BeautifulSoup) · MinIO (S3-compatible object storage)

### Backend & APIs
**FastAPI** (250 files) + Uvicorn/Starlette · **Flask** (+ JWT, CORS, SQLAlchemy, Flasgger/Swagger) · **Pydantic** (230 files) + pydantic-settings · async stack (asyncio, httpx, aiohttp, uvloop) · Streamlit · Typer/Click CLIs · RBAC (groups, roles, permissions)

### Databases & Messaging
**MongoDB** (pymongo, beanie, motor — sync and async ODMs) · **PostgreSQL** / MySQL · **Redis** (cache + conversation memory) · **Elasticsearch + Kibana** · MinIO · **MQTT** (paho / Eclipse Mosquitto) for IoT

### Cloud
- **GCP**: Gemini API, Vertex AI, Cloud Functions, Earth Engine
- **Azure**: Container Registry (ACR), Key Vault, Identity, Azure DevOps Pipelines, Databricks on Azure
- **AWS**: boto3, SQS, S3
- **IBM Cloud**: watsonx, COS

### Quantum Computing
Qiskit (+ Runtime) · PennyLane · SymPy — Kraus maps, Markovian/non-Markovian dynamics, quantum coherence and distance measures, variational quantum algorithms

---

## 🏗️ Infrastructure, DevOps & CI/CD

### Containerization — 165 Dockerfiles
- Multi-stage builds (`build` → `runtime` stages), slim images (`python:3.9→3.13-slim`)
- Specialized bases: `nvcr.io/nvidia/l4t-base` (Jetson/ARM), `eclipse-mosquitto`, `node:20-alpine`, `nginx:1.27-alpine`, `miniconda3`, .NET 8, OpenJDK 8
- Per-environment Dockerfiles (`Dockerfile`, `Dockerfile.prod`, `Dockerfile.ingestion`, `Dockerfile.fastapi`)

### Local & deployed environments — 150 docker-compose files
Full-stack compositions wiring APIs with **Redis, Qdrant, MongoDB, Elasticsearch + Kibana, MinIO, PostgreSQL, Prometheus, Grafana, Ollama, Mosquitto, nginx, mongo-express** — parameterized by env vars (`${DOCKER_IMAGE}`, `${REGISTRY}`) for dev/test/prod reuse.

### CI/CD pipelines (GitHub Actions, Azure DevOps)
- **BRF Seo Pedro / Iago / Curadoria**: branch-per-environment flow (`dev` → `qas` → `main`/`master` = DEV/QAS/PRD), fast test job (pytest + dependency smoke tests) gating a build-and-push job that calls the **reusable org workflow** `brf-devops-templates/genimagedeployacr.yml` to publish to **Azure Container Registry** — one workflow per environment, plus **CodeQL** security scanning
- **Databricks MLOps (Irisdb, Asset Bundles, cookiecutter templates)**: lint/format check → unit tests → **bundle validation** → `databricks bundle deploy` → full pipeline execution — both as GitHub Actions and **Azure DevOps Pipelines** (Ipiranga's prj-mlops)
- **Self-hosted projects (hsmart, hotrag, V_M, info_scrap, always-monitoring)**: separated `ci.yml`/`cd.yml`, Docker build & push to **GHCR** (`ghcr.io/schultzvv/*`), deploy workflows
- **Quality gates**: SonarQube (sonar-scanner images in TOTVS pipelines), black/flake8/mypy/pylint, pytest with coverage/xdist/timeout/asyncio, mongomock for DB isolation
- **Automation**: 50 Makefiles as the operational interface (`make up`, `make ingest-all`, `make auto-agents`)

### Observability
**OpenTelemetry** (API/SDK + FastAPI & requests instrumentation, Prometheus exporter) · **Prometheus + Grafana** dashboards · prometheus-client custom metrics · structlog / python-json-logger structured logging · health-check endpoints · LLM telemetry (LangSmith)

---

## 🔄 Lifecycles I own end-to-end

### RAG / LLM application lifecycle
```
documents → ingestion service → chunking + embeddings → vector store (Qdrant/Elasticsearch)
→ multi-collection router → retrieval + voting reranker → LLM generation (Gemini/OpenAI)
→ ROUGE evaluation service → telemetry (OTel/LangSmith) → curation API → re-ingestion
```
Microservices with conversation memory, supervisor agents, auto-generated specialized agents, and an evaluation loop feeding curation back into the knowledge base.

### ML lifecycle (Databricks medallion)
```
raw → bronze (ingest) → silver (transform) → gold (aggregate) → feature store
→ training (MLflow tracking) → model registry → batch inference → data-quality tests (Pandera)
→ monitoring → CI/CD redeploy via Asset Bundles
```

### Edge CV lifecycle
```
dataset prep → YOLO training (det/pose/seg) → ONNX export → TensorRT engine
→ Jetson Nano container (L4T) → MQTT telemetry → IoT platform integration
```

### API delivery lifecycle
```
feature branch → PR checks (lint, tests, CodeQL) → merge to dev/qas/main
→ Docker build (multi-stage) → registry (ACR/GHCR) → environment deploy
→ Prometheus/Grafana + OTel monitoring → structured logs
```

---

## 🚩 Featured projects

| Project | What it is | Core stack |
|---|---|---|
| **Seo Pedro** (BRF) | Conversational RAG platform: ingestion/retrieval/evaluation microservices, multi-collection routing, voting reranker, conversation memory, ROUGE auto-evaluation, DEV/QAS/PRD releases to ACR | FastAPI, LangChain/LangGraph, Elasticsearch, Qdrant, Redis, MongoDB, MinIO, OTel, Prometheus, Grafana |
| **Iago** (BRF) | AI agent orchestrator with per-environment ACR pipelines | FastAPI, LLM agents, GitHub Actions, ACR |
| **HSmart** | Multi-agent system: auto-generated agents, supervisor with context, query optimizer, audit & coverage reports | Agno, LangChain, Qdrant, MinIO, Redis |
| **Moon / Contrato** | Structured document extraction: OCR + deterministic/iterative extractors + rules engine + Gemini chain-of-thought, SLA control | Gemini, OCR, PyMuPDF, Pydantic, Cloud Functions |
| **AgentVanna / Vanna-IoT** | Multi-database text-to-SQL agents with question test suites | Vanna, Flask, SQL |
| **Oink Guardian / generic-modeling** | YOLO training → ONNX/TensorRT → Jetson Nano swine counter with MQTT | PyTorch, Ultralytics, TensorRT, Jetson, MQTT |
| **Irisdb / mlops_asset_bundle / dbmlops** | Databricks MLOps: medallion, MLflow, feature store, bundle CI/CD, cookiecutter template | PySpark, Databricks, MLflow, Pandera |
| **Oink API** | Flask backend: JWT auth, RBAC, dozens of domain routes, seeds | Flask, SQLAlchemy, PostgreSQL, Swagger |
| **Info Scrap** | E-commerce intelligence: Playwright scraping + YOLO detection + OCR behind an API | Playwright, YOLO, OCR, FastAPI |
| **hotrag / hsmart_pipeline** | Self-hosted RAG pipelines shipped to GHCR | FastAPI, Qdrant, GHCR |
| **Echo** | Voice processing: capture, filters, embeddings, autoencoder, vocoder | PyTorch, Librosa |
| **Dissertation** | Open quantum systems: Kraus maps, (non-)Markovian dynamics, coherence; VQA validation | Qiskit, PennyLane |
| **SolicitAI / Triage engine** (TOTVS) | AI services for request triage | LLM, FastAPI, Docker |
| **Ipiranga models** | Demand/forecast/segmentation models with Azure DevOps CI | PySpark, sklearn, Azure DevOps |
| **V_M** | Full-stack platform (135 commits): API + front + nginx, CI | FastAPI, React, nginx, Docker |

---

## 📚 All libraries found in the code — 219

Compact view by category, then the full table.

- **Generative AI & LLMs**: google-generativeai / google-cloud, langsmith, qdrant-client, openai, sentence-transformers, langchain-core, langchain, transformers, langchain-community, langchain-text-splitters, ibm-watson, langchain-openai, vanna, chromadb, langchain-google-genai, llama-index…
- **Machine Learning**: scikit-learn, torch (PyTorch), joblib, nltk, rouge-score, prophet, xgboost, feast, ortools, shap, statsmodels, mlflow, torch
- **Computer Vision**: opencv-python, Pillow, ultralytics (YOLO), pytesseract, deepface, easyocr, pycuda, tensorrt, bbox-visualizer, face-recognition, paddleocr, ultralytics
- **Data & ETL**: numpy, pandas, pyspark, kedro, python-docx, PyPDF2, PyMuPDF, beautifulsoup4, playwright, scipy, pandera, geopandas, camelot-py, earthengine-api, instagrapi, odfpy…
- **Backend & APIs**: requests, fastapi, pydantic, aiohttp, httpx, flask, uvicorn, flasgger, flask-jwt-extended, pydantic-settings, streamlit, werkzeug, flask-cors, flask-sqlalchemy, uvloop, click…
- **Databases & Storage**: pymongo, minio, sqlalchemy, beanie, psycopg2, bson, motor, pymysql, elasticsearch, redis
- **Cloud**: boto3 (AWS), ibm-cloud-sdk-core, azure-sdk, ibm-cos-sdk (IBM Cloud), ibm-cos-sdk-core (IBM Cloud), azureml-sdk, botocore (AWS), boto3, ibm-cos-sdk
- **MLOps & Observability**: prometheus-client, tenacity, structlog
- **IoT & Messaging**: paho-mqtt
- **Quantum Computing**: pennylane, sympy, qiskit, qutip
- **Audio & Voice**: ffmpeg-python, librosa
- **Visualization**: matplotlib, seaborn, plotly, rich, ipywidgets, matplotlib (toolkits)
- **Testing & Quality**: pytest, astroid, pylint, pluggy
- **Frontend (JS/TS)**: @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, axios, clsx, eslint, eslint-plugin-react-hooks, postcss, react, react-dom, react-router-dom, tailwindcss…
- **Utilities**: python-dotenv, tqdm, python-slugify, pyyaml, python-dateutil, unidecode, ipython, cookiecutter, pendulum, qrcode

<details>
<summary><b>Full table — 219 libraries with usage counts</b> (click to expand)</summary>

| Library | Language | Category | Files | Projects |
|---|---|---|---:|---:|
| google-generativeai / google-cloud | Python | Generative AI & LLMs | 320 | 17 |
| langsmith | Python | Generative AI & LLMs | 101 | 6 |
| qdrant-client | Python | Generative AI & LLMs | 60 | 14 |
| openai | Python | Generative AI & LLMs | 57 | 7 |
| sentence-transformers | Python | Generative AI & LLMs | 51 | 13 |
| langchain-core | Python | Generative AI & LLMs | 45 | 10 |
| langchain | Python | Generative AI & LLMs | 38 | 13 |
| transformers | Python | Generative AI & LLMs | 24 | 8 |
| langchain-community | Python | Generative AI & LLMs | 18 | 7 |
| langchain-text-splitters | Python | Generative AI & LLMs | 12 | 4 |
| ibm-watson | Python | Generative AI & LLMs | 10 | 4 |
| langchain-openai | Python | Generative AI & LLMs | 10 | 4 |
| vanna | Python | Generative AI & LLMs | 10 | 4 |
| chromadb | Python | Generative AI & LLMs | 6 | 1 |
| langchain-google-genai | Python | Generative AI & LLMs | 4 | 4 |
| llama-index | Python | Generative AI & LLMs | 3 | 2 |
| codeinterpreter-api | Python | Generative AI & LLMs | 2 | 1 |
| docling | Python | Generative AI & LLMs | 2 | 1 |
| google-cloud-aiplatform (Vertex AI) | Python | Generative AI & LLMs | 2 | 1 |
| langchain-huggingface | Python | Generative AI & LLMs | 2 | 1 |
| agno | Python | Generative AI & LLMs | — | 10 |
| google-generativeai | Python | Generative AI & LLMs | — | 11 |
| langgraph | Python | Generative AI & LLMs | — | 11 |
| scikit-learn | Python | Machine Learning | 138 | 28 |
| torch (PyTorch) | Python | Machine Learning | 45 | 12 |
| joblib | Python | Machine Learning | 28 | 17 |
| nltk | Python | Machine Learning | 24 | 10 |
| rouge-score | Python | Machine Learning | 8 | 7 |
| prophet | Python | Machine Learning | 5 | 2 |
| xgboost | Python | Machine Learning | 5 | 2 |
| feast | Python | Machine Learning | 4 | 2 |
| ortools | Python | Machine Learning | 2 | 1 |
| shap | Python | Machine Learning | 2 | 1 |
| statsmodels | Python | Machine Learning | 2 | 1 |
| mlflow | Python | Machine Learning | — | 8 |
| torch | Python | Machine Learning | — | 7 |
| opencv-python | Python | Computer Vision | 65 | 18 |
| Pillow | Python | Computer Vision | 49 | 10 |
| ultralytics (YOLO) | Python | Computer Vision | 41 | 13 |
| pytesseract | Python | Computer Vision | 17 | 6 |
| deepface | Python | Computer Vision | 4 | 2 |
| easyocr | Python | Computer Vision | 3 | 2 |
| pycuda | Python | Computer Vision | 3 | 2 |
| tensorrt | Python | Computer Vision | 3 | 2 |
| bbox-visualizer | Python | Computer Vision | 2 | 1 |
| face-recognition | Python | Computer Vision | 2 | 1 |
| paddleocr | Python | Computer Vision | 2 | 2 |
| ultralytics | Python | Computer Vision | — | 5 |
| numpy | Python | Data & ETL | 427 | 46 |
| pandas | Python | Data & ETL | 371 | 34 |
| pyspark | Python | Data & ETL | 143 | 9 |
| kedro | Python | Data & ETL | 94 | 3 |
| python-docx | Python | Data & ETL | 64 | 11 |
| PyPDF2 | Python | Data & ETL | 57 | 11 |
| PyMuPDF | Python | Data & ETL | 31 | 5 |
| beautifulsoup4 | Python | Data & ETL | 29 | 8 |
| playwright | Python | Data & ETL | 24 | 2 |
| scipy | Python | Data & ETL | 23 | 10 |
| pandera | Python | Data & ETL | 17 | 2 |
| geopandas | Python | Data & ETL | 6 | 2 |
| camelot-py | Python | Data & ETL | 2 | 1 |
| earthengine-api | Python | Data & ETL | 2 | 1 |
| instagrapi | Python | Data & ETL | 2 | 1 |
| odfpy | Python | Data & ETL | 2 | 2 |
| openpyxl | Python | Data & ETL | 2 | 2 |
| playwright-stealth | Python | Data & ETL | 2 | 1 |
| requests | Python | Backend & APIs | 323 | 41 |
| fastapi | Python | Backend & APIs | 250 | 24 |
| pydantic | Python | Backend & APIs | 230 | 23 |
| aiohttp | Python | Backend & APIs | 152 | 7 |
| httpx | Python | Backend & APIs | 152 | 14 |
| flask | Python | Backend & APIs | 97 | 19 |
| uvicorn | Python | Backend & APIs | 54 | 19 |
| flasgger | Python | Backend & APIs | 20 | 1 |
| flask-jwt-extended | Python | Backend & APIs | 19 | 2 |
| pydantic-settings | Python | Backend & APIs | 14 | 7 |
| streamlit | Python | Backend & APIs | 11 | 3 |
| werkzeug | Python | Backend & APIs | 11 | 6 |
| flask-cors | Python | Backend & APIs | 8 | 6 |
| flask-sqlalchemy | Python | Backend & APIs | 8 | 4 |
| uvloop | Python | Backend & APIs | 7 | 2 |
| click | Python | Backend & APIs | 5 | 2 |
| typer | Python | Backend & APIs | 5 | 1 |
| python-jose | Python | Backend & APIs | 3 | 1 |
| starlette | Python | Backend & APIs | 2 | 1 |
| pymongo | Python | Databases & Storage | 435 | 14 |
| minio | Python | Databases & Storage | 51 | 13 |
| sqlalchemy | Python | Databases & Storage | 40 | 5 |
| beanie | Python | Databases & Storage | 36 | 1 |
| psycopg2 | Python | Databases & Storage | 15 | 5 |
| bson | Python | Databases & Storage | 13 | 8 |
| motor | Python | Databases & Storage | 4 | 2 |
| pymysql | Python | Databases & Storage | 2 | 1 |
| elasticsearch | Python | Databases & Storage | — | 8 |
| redis | Python | Databases & Storage | — | 15 |
| boto3 (AWS) | Python | Cloud | 10 | 6 |
| ibm-cloud-sdk-core | Python | Cloud | 10 | 4 |
| azure-sdk | Python | Cloud | 4 | 3 |
| ibm-cos-sdk (IBM Cloud) | Python | Cloud | 4 | 3 |
| ibm-cos-sdk-core (IBM Cloud) | Python | Cloud | 4 | 3 |
| azureml-sdk | Python | Cloud | 3 | 2 |
| botocore (AWS) | Python | Cloud | 3 | 2 |
| boto3 | Python | Cloud | — | 10 |
| ibm-cos-sdk | Python | Cloud | — | 4 |
| prometheus-client | Python | MLOps & Observability | 14 | 9 |
| tenacity | Python | MLOps & Observability | 13 | 4 |
| structlog | Python | MLOps & Observability | 11 | 1 |
| paho-mqtt | Python | IoT & Messaging | 6 | 3 |
| pennylane | Python | Quantum Computing | 9 | 2 |
| sympy | Python | Quantum Computing | 7 | 1 |
| qiskit | Python | Quantum Computing | 5 | 1 |
| qutip | Python | Quantum Computing | 2 | 1 |
| ffmpeg-python | Python | Audio & Voice | 8 | 7 |
| librosa | Python | Audio & Voice | 3 | 1 |
| matplotlib | Python | Visualization | 129 | 25 |
| seaborn | Python | Visualization | 19 | 11 |
| plotly | Python | Visualization | 7 | 5 |
| rich | Python | Visualization | 4 | 1 |
| ipywidgets | Python | Visualization | 3 | 1 |
| matplotlib (toolkits) | Python | Visualization | 2 | 1 |
| pytest | Python | Testing & Quality | 236 | 27 |
| astroid | Python | Testing & Quality | 7 | 1 |
| pylint | Python | Testing & Quality | 6 | 1 |
| pluggy | Python | Testing & Quality | 3 | 2 |
| @testing-library/jest-dom | JavaScript/TypeScript | Frontend (JS/TS) | — | 3 |
| @testing-library/react | JavaScript/TypeScript | Frontend (JS/TS) | — | 3 |
| @types/node | JavaScript/TypeScript | Frontend (JS/TS) | — | 4 |
| @types/react | JavaScript/TypeScript | Frontend (JS/TS) | — | 5 |
| @types/react-dom | JavaScript/TypeScript | Frontend (JS/TS) | — | 4 |
| @vitejs/plugin-react | JavaScript/TypeScript | Frontend (JS/TS) | — | 4 |
| autoprefixer | JavaScript/TypeScript | Frontend (JS/TS) | — | 4 |
| axios | JavaScript/TypeScript | Frontend (JS/TS) | — | 3 |
| clsx | JavaScript/TypeScript | Frontend (JS/TS) | — | 3 |
| eslint | JavaScript/TypeScript | Frontend (JS/TS) | — | 3 |
| eslint-plugin-react-hooks | JavaScript/TypeScript | Frontend (JS/TS) | — | 3 |
| postcss | JavaScript/TypeScript | Frontend (JS/TS) | — | 4 |
| react | JavaScript/TypeScript | Frontend (JS/TS) | — | 5 |
| react-dom | JavaScript/TypeScript | Frontend (JS/TS) | — | 4 |
| react-router-dom | JavaScript/TypeScript | Frontend (JS/TS) | — | 4 |
| tailwindcss | JavaScript/TypeScript | Frontend (JS/TS) | — | 4 |
| typescript | JavaScript/TypeScript | Frontend (JS/TS) | — | 5 |
| vite | JavaScript/TypeScript | Frontend (JS/TS) | — | 4 |
| vitest | JavaScript/TypeScript | Frontend (JS/TS) | — | 3 |
| python-dotenv | Python | Utilities | 221 | 26 |
| tqdm | Python | Utilities | 103 | 7 |
| python-slugify | Python | Utilities | 26 | 2 |
| pyyaml | Python | Utilities | 22 | 9 |
| python-dateutil | Python | Utilities | 11 | 5 |
| unidecode | Python | Utilities | 11 | 4 |
| ipython | Python | Utilities | 3 | 1 |
| cookiecutter | Python | Utilities | 2 | 1 |
| pendulum | Python | Utilities | 2 | 1 |
| qrcode | Python | Utilities | 2 | 1 |
| anthropic | Python | Other (Python) | 2 | 1 |
| asyncpg | Python | Other (Python) | 2 | 2 |
| flask_opencv_streamer | Python | Other (Python) | 2 | 1 |
| mcp | Python | Other (Python) | 2 | 1 |
| onnx | Python | Other (Python) | 2 | 1 |
| onnxruntime | Python | Other (Python) | 2 | 1 |
| orjson | Python | Other (Python) | 2 | 2 |
| pptx | Python | Other (Python) | 2 | 2 |
| pytz | Python | Other (Python) | 2 | 2 |
| shapely | Python | Other (Python) | 2 | 1 |
| sqlglot | Python | Other (Python) | 2 | 1 |
| striprtf | Python | Other (Python) | 2 | 2 |
| aiofiles | Python | Other (requirements) | — | 8 |
| azure-identity | Python | Other (requirements) | — | 8 |
| azure-keyvault-secrets | Python | Other (requirements) | — | 11 |
| black | Python | Other (requirements) | — | 17 |
| cloudpickle | Python | Other (requirements) | — | 3 |
| contourpy | Python | Other (requirements) | — | 3 |
| coverage | Python | Other (requirements) | — | 8 |
| cycler | Python | Other (requirements) | — | 3 |
| databricks-connect | Python | Other (requirements) | — | 4 |
| debugpy | Python | Other (requirements) | — | 4 |
| elasticsearch-dsl | Python | Other (requirements) | — | 7 |
| flake8 | Python | Other (requirements) | — | 13 |
| fonttools | Python | Other (requirements) | — | 3 |
| fsspec | Python | Other (requirements) | — | 3 |
| git+https://github.com/projetaai/kedro-projetaai.git@develop | Python | Other (requirements) | — | 4 |
| git+https://github.com/projetaai/projetaai-azure.git@removing_not_necessary_function | Python | Other (requirements) | — | 4 |
| hdfs | Python | Other (requirements) | — | 4 |
| ipdb | Python | Other (requirements) | — | 8 |
| ipykernel | Python | Other (requirements) | — | 3 |
| isort | Python | Other (requirements) | — | 4 |
| jinja2 | Python | Other (requirements) | — | 5 |
| jsonlines | Python | Other (requirements) | — | 7 |
| jsonschema | Python | Other (requirements) | — | 6 |
| jupyter | Python | Other (requirements) | — | 3 |
| jupyterlab | Python | Other (requirements) | — | 4 |
| kedro-viz | Python | Other (requirements) | — | 3 |
| kiwisolver | Python | Other (requirements) | — | 3 |
| mongomock | Python | Other (requirements) | — | 6 |
| mypy | Python | Other (requirements) | — | 9 |
| opentelemetry-api | Python | Other (requirements) | — | 9 |
| opentelemetry-exporter-prometheus | Python | Other (requirements) | — | 9 |
| opentelemetry-instrumentation-fastapi | Python | Other (requirements) | — | 7 |
| opentelemetry-instrumentation-requests | Python | Other (requirements) | — | 7 |
| opentelemetry-sdk | Python | Other (requirements) | — | 9 |
| pre-commit | Python | Other (requirements) | — | 4 |
| psutil | Python | Other (requirements) | — | 5 |
| psycopg2-binary | Python | Other (requirements) | — | 4 |
| pyarrow | Python | Other (requirements) | — | 3 |
| pygments | Python | Other (requirements) | — | 3 |
| pyjwt | Python | Other (requirements) | — | 4 |
| pyparsing | Python | Other (requirements) | — | 3 |
| pytest-asyncio | Python | Other (requirements) | — | 10 |
| pytest-cov | Python | Other (requirements) | — | 15 |
| pytest-json-report | Python | Other (requirements) | — | 6 |
| pytest-mock | Python | Other (requirements) | — | 10 |
| pytest-timeout | Python | Other (requirements) | — | 6 |
| pytest-xdist | Python | Other (requirements) | — | 6 |
| python-json-logger | Python | Other (requirements) | — | 8 |
| python-multipart | Python | Other (requirements) | — | 16 |
| python-pptx | Python | Other (requirements) | — | 6 |
| ragas | Python | Other (requirements) | — | 3 |
| s3fs | Python | Other (requirements) | — | 4 |
| torchvision | Python | Other (requirements) | — | 3 |
| unstructured | Python | Other (requirements) | — | 5 |

> "Files" = number of .py files importing the library (— when it only appears in requirements/package.json).
</details>

---

## 🗃️ GitHub account history

**68 repositories** (15 private) from 2021 to 2026 — 33 of them with local clones holding **421 commits**. Full survey with per-repo periods, commit counts, branches and pending work: [`historico-github.md`](historico-github.md) · [EN](_eng/github-history.md).

Professional work also lives on **brf-sa** (GitHub), **TOTVS** and **ipiranga-datascience** (Azure DevOps), **TarsLabs** (Gitea) and GitLab — 20+ additional repos mapped in the survey.

---

## 📐 Resume — LaTeX sources

The `.tex` sources and compiled PDFs live in [`curriculo/`](curriculo/). Two
current versions (9 Dec 2026):

- [`curriculo/tex/last.pdf`](curriculo/tex/last.pdf): the main resume, focused
  on ML/software engineering (GenAI, LLMOps, MLOps, Kubernetes on AKS).
- [`curriculo/tex/last_quantum_information.pdf`](curriculo/tex/last_quantum_information.pdf):
  the Quantum ML variant, *Senior Machine Learning Engineer | M.Sc. in Quantum
  Information Theory*, where the dissertation and the quantum stack (Qiskit,
  PennyLane + PyTorch) lead.

Sources are the matching `.tex` files (XeLaTeX, `make -C curriculo`). The folder
also keeps the PT-BR variant, a short agent-focused variant, the long-form
version and older snapshots.

---

*Generated from a full scan of this machine's code history + the GitHub API · Nov 2026. Browsable version: [`_eng/index.html`](_eng/index.html).*
