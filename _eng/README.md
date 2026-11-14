# Vitor Schultz — Portfolio

**Machine Learning Engineer · Generative AI · MLOps**

📧 [xultezz@gmail.com](mailto:xultezz@gmail.com) · 🐙 [github.com/schultzvv](https://github.com/schultzvv) · 🇧🇷 [Versão em português](../README.md)

> Private repository with the real, complete project history, generated from a full scan
> of this machine (Nov 2026) cross-referenced with the GitHub API.

## 📁 Repository contents

| File | Description |
|---|---|
| [`index.html`](index.html) | Browsable portfolio (dark theme, filterable library table) |
| [`resume.html`](resume.html) | Print/PDF-ready resume |
| [`stack_libraries.csv`](stack_libraries.csv) | Full table of the 219 libraries |
| [`github-history.md`](github-history.md) | Repository survey (local clones + official account) |
| [`../`](../README.md) | Portuguese versions of everything |

## 📊 By the numbers

| Metric | Value |
|---|---|
| Own `.py` files | **6,818** |
| Dockerfiles | **165** |
| docker-compose files | **150** |
| Projects on the machine | **107** |
| Libraries identified | **219** (17 categories) |
| GitHub repositories (SchultzVV) | **68** (15 private) |
| Commits in local clones | **421** (33 repos, 2022–2026) |

## 🧭 Trajectory

**Physics / quantum computing** (2021–2023: QRNG, Qiskit, VQAs, MSc dissertation on open quantum systems) → **Data Science / MLOps** (2023–2024: Ipiranga, time series, Databricks) → **Computer vision & Edge** (YOLO on Jetson Nano, OCR) → **Generative AI in production** (2025–2026: RAG and multi-agent platforms for BRF/TOTVS).

## 🛠️ Areas of expertise

- 🤖 **Generative AI & RAG** — LangChain/LangGraph, agents (Agno, Vanna), vector DBs (Qdrant, ChromaDB, Elasticsearch), OpenAI/Gemini/Watson, LLM evaluation
- 📊 **Machine Learning & Data Science** — scikit-learn, PyTorch, XGBoost, Prophet, SHAP, MLflow
- 👁️ **Computer Vision & Edge** — YOLO, multi-engine OCR, DeepFace, ONNX/TensorRT, Jetson
- 🔧 **Data Engineering** — PySpark, Databricks (medallion, Asset Bundles), Airflow, Kedro, Pandera
- 🌐 **Backend & APIs** — FastAPI, Flask (JWT/RBAC), Pydantic, async, SQLAlchemy
- 🗄️ **Databases & Messaging** — MongoDB, PostgreSQL, Redis, Elasticsearch, MinIO, MQTT
- 🚀 **MLOps & DevOps** — Docker/Compose, GHCR/CI, Prometheus, Grafana, OpenTelemetry, SonarQube
- ☁️ **Cloud** — GCP (Gemini, Vertex AI), AWS (SQS, S3), Azure (Key Vault), IBM Cloud
- ⚛️ **Quantum Computing** — Qiskit, PennyLane, QuTiP

## 🚩 Featured projects

| Project | Description | Core stack |
|---|---|---|
| **Seo Pedro** (BRF) | Conversational RAG platform as microservices (ingestion, retrieval, evaluation), multi-collection routing, voting reranking, conversation memory, ROUGE evaluation; releases via GHCR | FastAPI, LangChain/LangGraph, Elasticsearch, Qdrant, Redis, MongoDB, MinIO, OpenTelemetry, Prometheus, Grafana |
| **Iago** (BRF) | AI agent orchestrator | FastAPI, LLM Agents, Docker |
| **HSmart** | Multi-agent system with automatic agent generation, supervisor, query optimization and auditing | Agno, LangChain, Qdrant, MinIO, Redis |
| **Moon / Contrato** | Structured document extraction: OCR, deterministic/iterative extractors, rules engine, chain-of-thought with Gemini, SLA | Gemini, OCR, PyMuPDF, Pydantic, Cloud Functions |
| **AgentVanna / Vanna-IoT** | Multi-database text-to-SQL agents with test suite | Vanna, LLM, SQL, Flask |
| **Computer vision & Edge** | YOLO (detection/pose/segmentation), ONNX/TensorRT export, Jetson Nano inference; IoT swine counter (oink-guardian) | PyTorch, Ultralytics, OpenCV, TensorRT, MQTT |
| **Databricks MLOps** | Asset Bundles, bronze/silver/gold medallion architecture, MLflow, feature store, data-quality tests | PySpark, Databricks, MLflow, Pandera, Cookiecutter |
| **Oink API** | Flask backend with JWT, RBAC and dozens of domain routes | Flask, SQLAlchemy, PostgreSQL, Swagger |
| **Info Scrap** | E-commerce intelligence: scraping + visual detection + OCR | Playwright, YOLO, OCR, FastAPI |
| **Airflow pipelines** | ETL DAGs with AWS SQS integration | Airflow, Boto3 |
| **Echo** | Voice processing: autoencoder, vocoder, embeddings | PyTorch, Librosa |
| **MSc Dissertation** | Open quantum systems simulation: Kraus maps, (non-)Markovian dynamics, coherence; VQA validation | Qiskit, PennyLane, QuTiP, SymPy |
| **Face recognition** | Facial recognition and video emotion analysis | DeepFace, face-recognition, OpenCV |
| **Time-series benchmark** | Forecasting model comparison | Prophet, statsmodels, scikit-learn |
| **SolicitAI / Triage engine** (TOTVS) | AI services for request triage | LLM, FastAPI, Docker |


## 🏗️ Infrastructure operated

Redis · Qdrant · MongoDB · Elasticsearch + Kibana · MinIO · PostgreSQL · Prometheus · Grafana · OpenTelemetry · Ollama · Mosquitto (MQTT) · nginx · SonarQube · GitHub Container Registry · Databricks · Airflow · Jetson / NVIDIA L4T

Most used base images: `python:3.9→3.13-slim`, `node:20-alpine`, `nginx:1.27-alpine`, `openjdk-8`, `dotnet 8`, `nvcr.io/nvidia/l4t-base` (Jetson), `eclipse-mosquitto`, `miniconda3`.

## 📚 Full stack

- **Generative AI & LLMs**: google-generativeai / google-cloud, langsmith, qdrant-client, openai, sentence-transformers, langchain-core, langchain, transformers, langchain-community, langchain-text-splitters, ibm-watson, langchain-openai, vanna, chromadb…
- **Machine Learning**: scikit-learn, torch (PyTorch), joblib, nltk, rouge-score, prophet, xgboost, feast, ortools, shap, statsmodels, mlflow, torch
- **Computer Vision**: opencv-python, Pillow, ultralytics (YOLO), pytesseract, deepface, easyocr, pycuda, tensorrt, bbox-visualizer, face-recognition, paddleocr, ultralytics
- **Data & ETL**: numpy, pandas, pyspark, kedro, python-docx, PyPDF2, PyMuPDF, beautifulsoup4, playwright, scipy, pandera, geopandas, camelot-py, earthengine-api…
- **Backend & APIs**: requests, fastapi, pydantic, aiohttp, httpx, flask, uvicorn, flasgger, flask-jwt-extended, pydantic-settings, streamlit, werkzeug, flask-cors, flask-sqlalchemy…
- **Databases & Storage**: pymongo, minio, sqlalchemy, beanie, psycopg2, bson, motor, pymysql, elasticsearch, redis
- **Cloud**: boto3 (AWS), ibm-cloud-sdk-core, azure-sdk, ibm-cos-sdk (IBM Cloud), ibm-cos-sdk-core (IBM Cloud), azureml-sdk, botocore (AWS), boto3, ibm-cos-sdk
- **MLOps & Observability**: prometheus-client, tenacity, structlog
- **IoT & Messaging**: paho-mqtt
- **Quantum Computing**: pennylane, sympy, qiskit, qutip
- **Audio & Voice**: ffmpeg-python, librosa
- **Visualization**: matplotlib, seaborn, plotly, rich, ipywidgets, matplotlib (toolkits)
- **Testing & Quality**: pytest, astroid, pylint, pluggy
- **Frontend (JS/TS)**: @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, axios, clsx, eslint, eslint-plugin-react-hooks, postcss, react, react-dom…
- **Utilities**: python-dotenv, tqdm, python-slugify, pyyaml, python-dateutil, unidecode, ipython, cookiecutter, pendulum, qrcode

<details>
<summary><b>Full table — 219 libraries</b> (click to expand)</summary>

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

## 🗃️ GitHub history

> Survey performed on 2026-11-14 from this machine's local clones
> (every `.git` folder whose remote points to `github.com/SchultzVV`).
> **33 repositories** · **421 commits** across best clones · activity from **2022 to 2026**.

### Account repositories

| Repository | Period | Commits | Local clones | Best local clone | Branch | Uncommitted |
|---|---|---|---|---|---|---|
| **HS** — HSmart auxiliary clone | — | 0 | 1 | `/home/v/Desktop/HS` | `HEAD` | 4 files |
| **HISTORY** — Project history log | 2026-07 → 2026-07 | 3 | 1 | `/home/v/Documents/HISTORY` | `main` | — |
| **bbbaaack** — Backup of TOTVS projects | 2026-07 → 2026-07 | 1 | 1 | `/home/v/Documents/totvs` | `main` | — |
| **LS** — Stachelski project | 2026-06 → 2026-06 | 2 | 1 | `/home/v/Documents/stachelski` | `main` | — |
| **V** — Personal project (billy) | 2026-06 → 2026-06 | 9 | 1 | `/home/v/Music/billy` | `main` | — |
| **always-monitoring** — Continuous monitoring with Gemini proxy and CT notebooks | 2025-08 → 2026-06 | 19 | 2 | `/home/v/Desktop/recomendation/always-monitoring` | `dev-notebook-ct` | — |
| **best** — TOTVS work snapshot (tot/best) | 2026-06 → 2026-06 | 1 | 1 | `/home/v/Documents/tot/best` | `main` | 31 files |
| **bills** — Personal bills tracking | 2026-02 → 2026-05 | 15 | 1 | `/dados_frios/arquivos/contas` | `last_version` | — |
| **contrato** — Structured contract extraction with LLM + rules engine | 2026-05 → 2026-05 | 2 | 1 | `/home/v/Desktop/contrato` | `main` | — |
| **Moon** — Document extraction: OCR + Gemini + rules + SLA | 2026-04 → 2026-05 | 26 | 1 | `/home/v/Desktop/Moon` | `dep` | — |
| **V_M** — V_M platform — full-stack app with front-end and nginx (135 commits) | 2025-05 → 2026-04 | 135 | 3 | `/home/v/Desktop/V_M` | `dev-front` | 45 files |
| **hsmart** — HSmart LLM/RAG project | 2025-03 → 2026-04 | 19 | 2 | `/home/v/Desktop/hsmart` | `main` | — |
| **thing** — moon_cot experiments (chain-of-thought) | 2026-04 → 2026-04 | 2 | 1 | `/home/v/Desktop/thing` | `main` | — |
| **echo** — Voice processing: autoencoder, vocoder, embeddings | 2026-04 → 2026-04 | 1 | 1 | `/home/v/echo` | `main` | 1 files |
| **Sun** — Document analysis / local CV (sand) | 2026-03 → 2026-03 | 2 | 1 | `/home/v/Desktop/sand` | `main` | — |
| **Info_scrap** — E-commerce intelligence: scraping + YOLO + OCR | 2026-03 → 2026-03 | 12 | 1 | `/home/v/Desktop/info_scrap` | `only-looking-once` | 11 files |
| **dissemination-study** — Dissemination study | 2026-01 → 2026-01 | 2 | 1 | `/home/v/Desktop/dissemination-study` | `main` | — |
| **hsmart-infra** — HSmart multi-agent system infra (Qdrant, MinIO, telemetry) | 2025-06 → 2025-10 | 3 | 1 | `/home/v/Desktop/hsmart-infra` | `deploying_right_without_telemetry` | 4 files |
| **hsmart_pipeline** — HSmart pipeline (ingestion/retrieval/evaluation) | 2025-08 → 2025-09 | 23 | 1 | `/home/v/Documents/hsmart_pipeline` | `dev` | 35 files |
| **hotrag** — RAG pipeline (ingestion + retrieval services) | 2025-08 → 2025-08 | 1 | 1 | `/dados_frios/projetos/hotrag` | `main` | 56 files |
| **Irisdb** — Databricks MLOps with medallion architecture and quality tests | 2025-07 → 2025-08 | 33 | 1 | `/home/v/Desktop/Irisdb` | `main` | — |
| **Asset_bundle_adapt** — Cookiecutter template for Databricks Asset Bundles | 2025-08 → 2025-08 | 3 | 2 | `/home/v/Desktop/Asset_bundle_adapt` | `main` | — |
| **DS_example** — Medallion bronze/silver/gold pipeline example | 2025-08 → 2025-08 | 1 | 2 | `/home/v/Desktop/DS_example` | `main` | — |
| **dbmlops** — MLOps cookiecutter template for Databricks | 2025-07 → 2025-07 | 1 | 2 | `/home/v/Desktop/dbmlops` | `main` | — |
| **data_scientist** — Data science studies and tests (incl. time series) | 2023-10 → 2025-06 | 16 | 1 | `/home/v/Desktop/data_scientist` | `main` | 3 files |
| **Project_default** — Project scaffolding generator (Vanna base) | 2025-04 → 2025-05 | 5 | 2 | `/home/v/Desktop/Project_default` | `main` | — |
| **Describer** — AI description app | 2025-05 → 2025-05 | 2 | 1 | `/home/v/Desktop/Describer` | `main` | 3 files |
| **wpp** — Wallpaper/WhatsApp automation — oldest repo (2022) | 2022-05 → 2025-03 | 13 | 4 | `/home/v/Desktop/wpp` | `extensao-macwindows` | — |
| **llmops** — LLMOps experiments | 2025-01 → 2025-02 | 8 | 1 | `/home/v/Desktop/llmops` | `ddev` | — |
| **MLOPS** — MLOps studies (Ipiranga period) | 2023-09 → 2024-10 | 3 | 1 | `/home/v/Documents/TEMPO IPP/MLOPS` | `main` | — |
| **comparissonCSV** — CSV comparison (Ipiranga period) | 2024-09 → 2024-10 | 3 | 1 | `/home/v/Documents/TEMPO IPP/comparissonCSV` | `main` | — |
| **Dissertation** — MSc dissertation — open quantum systems (Qiskit/PennyLane/QuTiP) | 2023-08 → 2023-10 | 33 | 1 | `/home/v/Dissertation` | `main` | 19 files |
| **Fortran** — Fortran code (computational physics, undergrad/MSc) | 2022-11 → 2023-01 | 22 | 1 | `/home/v/Documents/Fortran` | `main` | — |


> "Uncommitted" = modified/untracked files in the best local clone — work that only exists on this machine and is not on GitHub yet.

### Professional context on other hosts (non-SchultzVV)

| Organization / Host | Repositories | Context |
|---|---|---|
| **brf-sa** (GitHub) | brf-seopedro-chat-integration, brf-bot-curadoria-api, brf-iago-ia-orquestrador | Seo Pedro RAG platform, curation and Iago orchestrator (BRF via TOTVS) |
| **TOTVS** (Azure DevOps) | ti-portal-contratos-fornecedores | Supplier contracts portal |
| **ipiranga-datascience** (Azure DevOps) | nidavellir, model-jetoil, jetoil-preprocess, model-open-to-buy, model-dias-uteis, segmentacao_ppi, segmentacao-classificacao-rodovia, grupos_economicos_expandidos, model-curva-otc, site_location_jetoil, cookiecutter-ml-template, dockers | Data science & MLOps models (Ipiranga) |
| **TARS / Datametria** (Gitea git.tarslabs.io) | oink-api, Vanna-iot, blueprint-mqtt, AgenteApi, oink-guardian-iot, backend-ponto-eletronico | APIs, IoT and agents (TarsLabs) |
| **porteiro-de-suino** (GitLab) | model-swine-counter | Swine counter on Jetson Nano |

### Timeline

- **2022** — `wpp` (first repo, automation) and `Fortran` (computational physics)
- **2023** — `Dissertation` (MSc), `data_scientist`, `MLOPS`, `comparissonCSV` (Ipiranga period)
- **2024** — Ipiranga continuity; `wpp` evolution
- **2025** — pivot to AI/LLM: `hsmart*`, `llmops`, `Irisdb`, `dbmlops`, `DS_example`, `Asset_bundle_adapt`, `V_M`, `hotrag`, `Project_default`, `Describer`, `always-monitoring`
- **2026** — production & consolidation: `Moon`, `contrato`, `Info_scrap`, `echo`, `thing`, `Sun`, `dissemination-study`, `LS`, `V`, `bills`, `HISTORY`, `best`, `bbbaaack` + BRF/TOTVS projects


---

### Official account listing (via GitHub API, 2026-11-14)

**68 repositories** on the account (15 private, 53 public). 32 have a clone on this machine; the rest exist only on GitHub — notably the **quantum computing phase (2021–2023)**: QRNG, Qiskit, Runtime-qiskit, qiskit-env, preparation-nqubits, quantum-state-preparation-vqa, bracket-vqa, SOLID-VQA, VAE-select.

| Repository | Visibility | Language | Created | Last update | Local clone | Description |
|---|---|---|---|---|---|---|
| **QRNG** | public | Python | 2018-03 | 2021-09-27 | — |  |
| **Box1** | public | Python | 2021-06 | 2021-06-26 | — |  |
| **Box2** | public | Python | 2021-06 | 2021-06-28 | — |  |
| **D** | public | Jupyter Notebook | 2021-06 | 2021-09-20 | — |  |
| **Getter** | public | — | 2021-10 | 2021-10-05 | — |  |
| **SchultzVV** | public | Jupyter Notebook | 2021-10 | 2026-03-04 | — | Config files for my GitHub profile. |
| **V_test** | public | Python | 2022-03 | 2022-03-30 | — | This repository will keep programs with some test |
| **Biology** | public | Jupyter Notebook | 2022-03 | 2022-04-05 | — | For the knowledge |
| **Qiskit** | public | Jupyter Notebook | 2022-05 | 2022-05-12 | — | Caderno de tópicos em física III |
| **wpp** | public | Python | 2022-05 | 2024-07-16 | ✅ | This is for automate my wallpaper with images obtained from GOES16 at current time.(but 15 or 45 min later, this time were spent in verifying the picture) |
| **Vis-o** | public | Python | 2022-08 | 2022-08-09 | — |  |
| **Master** | public | Jupyter Notebook | 2022-09 | 2022-09-21 | — | Mestrado em física |
| **tutorial** | public | — | 2022-10 | 2022-10-06 | — |  |
| **Fortran** | public | Jupyter Notebook | 2022-11 | 2023-01-11 | ✅ | Docência orientada. |
| **Runtime-qiskit** | public | Jupyter Notebook | 2023-02 | 2023-02-24 | — | Start to use runtime program |
| **quantum-state-preparation-vqa** | public | Jupyter Notebook | 2023-04 | 2023-04-03 | — | Simulating noisy quantum channels via quantum state preparation using variational quantum algorithms |
| **bracket-vqa** | public | Jupyter Notebook | 2023-04 | 2023-04-03 | — |  |
| **cardss** | public | Python | 2023-04 | 2023-04-14 | — |  |
| **preparation-nqubits** | public | Jupyter Notebook | 2023-05 | 2023-05-06 | — |  |
| **learn-airflow** | public | Python | 2023-05 | 2023-05-15 | — |  |
| **LearningRegex** | public | Python | 2023-06 | 2023-06-03 | — |  |
| **Dissertation** | public | Jupyter Notebook | 2023-08 | 2023-08-15 | ✅ |  |
| **MLOPS** | public | Jupyter Notebook | 2023-09 | 2024-10-06 | ✅ |  |
| **data_scientist** | public | Jupyter Notebook | 2023-10 | 2025-06-21 | ✅ | Predictions. Time series |
| **teste-de-visao** | public | Jupyter Notebook | 2023-10 | 2023-10-29 | — | só pelo sucesso! |
| **SOLID-VQA** | public | Jupyter Notebook | 2023-11 | 2023-11-24 | — | Give SOLID to the dissertation implementations |
| **Reports** | public | — | 2023-12 | 2023-12-12 | — |  |
| **qiskit-env** | public | Jupyter Notebook | 2023-12 | 2023-12-14 | — | To set Qiskit env in 12/2023. |
| **cookie** | public | — | 2024-01 | 2024-01-18 | — |  |
| **pySpark-tools** | public | Python | 2024-04 | 2024-04-15 | — |  |
| **toPyspark** | public | — | 2024-06 | 2024-06-27 | — | Esse repositório é um compilado de boas práticas de reescrita de Pandas para Pyspark. |
| **comparissonCSV** | public | Jupyter Notebook | 2024-09 | 2024-10-03 | ✅ | funções de comparação de  CSV's |
| **VAE-select** | public | Python | 2025-01 | 2025-01-24 | — |  |
| **llmops** | public | Jupyter Notebook | 2025-01 | 2025-02-19 | ✅ | O repositório é para aprender, ironicamente, LLMops usando um LLM. |
| **hsmart** | private | Python | 2025-03 | 2026-04-17 | ✅ |  |
| **Project_default** | public | Python | 2025-04 | 2025-05-26 | ✅ | Este é um gerador de projetos que usarão docker-compose.yaml |
| **HS** | public | — | 2025-04 | 2025-04-07 | ✅ | Head Shot |
| **Describer** | public | Python | 2025-05 | 2025-05-08 | ✅ | For a left GAN model that i dreamed today |
| **V_M** | public | Python | 2025-05 | 2026-08-03 | ✅ | . |
| **hsmart-infra** | private | Makefile | 2025-06 | 2025-10-10 | ✅ | to orquestrate images and serve |
| **Irisdb** | public | Python | 2025-07 | 2025-08-21 | ✅ | For the knowledge |
| **dbmlops** | public | Python | 2025-07 | 2025-07-27 | ✅ |  |
| **Asset_bundle_adapt** | public | Python | 2025-08 | 2025-08-12 | ✅ |  |
| **always-monitoring** | private | Python | 2025-08 | 2026-03-04 | ✅ | The telemetry to observe all tracer |
| **hotrag** | private | Python | 2025-08 | 2025-08-26 | ✅ | limitless |
| **hsmart_pipeline** | private | Python | 2025-08 | 2025-09-04 | ✅ | The doing part of the plan |
| **dissemination-study** | public | — | 2026-01 | 2026-01-20 | ✅ |  |
| **bills** | public | Jupyter Notebook | 2026-02 | 2026-03-28 | ✅ | bilions and bilions and bíílions of bills. |
| **Info_scrap** | public | Python | 2026-03 | 2026-03-13 | ✅ |  |
| **ASCE** | public | Python | 2026-03 | 2026-03-11 | — | Autonomous Social Commerce Engine. 🚀 |
| **Father** | private | Python | 2026-03 | 2026-03-19 | — |  |
| **Sun** | private | Python | 2026-03 | 2026-04-21 | ✅ | O sun |
| **Professor** | private | Python | 2026-04 | 2026-04-06 | — |  |
| **Moon** | private | Python | 2026-04 | 2026-08-26 | ✅ |  |
| **aa** | public | — | 2026-04 | 2026-04-10 | — | aa |
| **def** | private | — | 2026-04 | 2026-04-24 | — | def |
| **thing** | public | Python | 2026-04 | 2026-04-18 | ✅ | quantum |
| **echo** | public | Python | 2026-04 | 2026-04-17 | ✅ |  |
| **contrato** | private | Python | 2026-05 | 2026-05-15 | ✅ | contra o ato |
| **FAPILANGEM** | public | Python | 2026-05 | 2026-05-20 | — | fast api lang graph gemini |
| **best** | public | Python | 2026-06 | 2026-06-08 | ✅ |  |
| **V** | private | Python | 2026-06 | 2026-06-27 | ✅ |  |
| **LS** | public | Python | 2026-06 | 2026-06-30 | ✅ |  |
| **mixxx** | public | C++ | 2026-07 | 2026-07-05 | — | Mixxx is Free DJ software that gives you everything you need to perform live mixes. |
| **bbbaaack** | private | HTML | 2026-07 | 2026-07-29 | ✅ |  |
| **HISTORY** | private | Jupyter Notebook | 2026-07 | 2026-07-14 | ✅ |  |
| **V__V** | private | HTML | 2026-07 | 2026-08-10 | — |  |
| **Doc** | public | Python | 2026-07 | 2026-07-28 | — |  |


---

*Automatically generated from a full scan of this machine's code history + the GitHub API · Nov 2026.*
