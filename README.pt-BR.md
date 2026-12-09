# Vitor Schultz

**Engenheiro de Machine Learning · IA Generativa · MLOps**

📧 [xultezz@gmail.com](mailto:xultezz@gmail.com) · 🐙 [github.com/schultzvv](https://github.com/schultzvv) · 📄 [Currículo (PDF)](curriculo/tex/last.pdf) · 📐 [Fontes LaTeX](curriculo/) · 🌐 [Site do portfólio](index.html) · 🇺🇸 [English version](README.md)

Sou um físico que virou engenheiro de machine learning. Construo **sistemas de ML em produção desde 2021** e hoje trabalho principalmente com **IA Generativa em produção**: RAG, sistemas multiagente e LLMOps em GCP, AWS e Azure.

- **Física e informação quântica (2015–2023).** Bacharelado e mestrado em Física na UFSM. Minha dissertação de mestrado simulou canais quânticos com preparação variacional de estados quânticos, usando Qiskit, PennyLane e PyTorch.
- **Visão computacional (2021–2022).** Entrei na indústria durante o mestrado, construindo pipelines de visão computacional para Indústria 4.0 com PyTorch e OpenCV e depois treinando modelos YOLOv5 para detectar campos em documentos de identificação.
- **Ciência de dados e MLOps (2022–2025).** Modelos de churn e previsão na AWS (SageMaker), depois pipelines PySpark e Kedro em Databricks e Azure, onde refatorei e coloquei em produção 7 modelos legados com CI/CD.
- **IA Generativa em produção (2025–hoje).** Um chatbot RAG atendendo cerca de 150 usuários simultâneos na Azure, templates de MLOps e migrações para Databricks em GCP, uma plataforma de gestão de contratos com microsserviços de RAG agêntico e, agora, processamento de documentos com multiagentes e RAG com fontes rastreáveis para licenciamento ambiental.

Tudo abaixo foi extraído do **histórico real de código**: varredura completa desta máquina (6.818 arquivos Python, 165 Dockerfiles, 150 compose, 254 manifestos de dependências, 107 projetos) cruzada com a API do GitHub (68 repositórios, 2021–2026).

---

## 🧭 Trajetória

| Período | Foco | Evidências |
|---|---|---|
| 2021–2023 | **Computação quântica & física** | QRNG, Qiskit, Runtime-qiskit, VQAs (SOLID-VQA, bracket-vqa, quantum-state-preparation), Dissertação de mestrado, Fortran |
| 2023–2024 | **Data Science & MLOps clássico** | Ipiranga (Azure DevOps): modelos de demanda/previsão, segmentação, templates cookiecutter de ML; benchmarks de séries temporais |
| 2024–2025 | **Visão computacional & Edge AI** | Treino/export YOLO, ONNX/TensorRT, contador de suínos em Jetson Nano, pipelines de OCR, reconhecimento facial |
| 2025–2026 | **IA Generativa em produção** | Plataforma RAG da BRF (Seo Pedro), orquestrador de agentes (Iago), multi-agente HSmart, agentes text-to-SQL, extração de documentos com LLM |

---

## 🛠️ Stack tecnológica

### Linguagens
**Python** (avançado — 6.818 arquivos registrados) · **SQL** · **Bash** · **Fortran** (física numérica) · **JavaScript/TypeScript + React** (básico) · **YAML/Make** em toda parte

### IA Generativa & LLMs
- **Frameworks**: LangChain (core/community/text-splitters), **LangGraph**, LangSmith, **Agno**, Vanna (text-to-SQL), LlamaIndex, Instructor
- **Provedores de modelo**: OpenAI, **Google Gemini / Vertex AI**, IBM watsonx, Ollama (self-hosted)
- **Vetores & retrieval**: **Qdrant**, ChromaDB, **Elasticsearch**, sentence-transformers, reranking por votação, roteamento multi-collection
- **Padrões**: microsserviços RAG (ingestão/retrieval/avaliação), orquestração multi-agente com supervisor, memória de conversa (Redis/Mongo), extração com chain-of-thought, geração automática de agentes, avaliação de LLM com ROUGE + suítes de queries auto-geradas
- **Document AI**: OCR (Tesseract, EasyOCR, PaddleOCR), PyMuPDF, Docling, extratores determinísticos + iterativos com motores de regras, saída estruturada (Pydantic)

### Machine Learning & Data Science
scikit-learn · PyTorch · Hugging Face Transformers · XGBoost · Prophet · statsmodels · SHAP (interpretabilidade) · seleção de features (RFE, L1/L2) · **MLflow** (tracking + registry) · Feast (feature store) · NLTK · OR-Tools

### Visão Computacional & Edge
Ultralytics **YOLO** (detecção, pose, segmentação, classificação) · OpenCV · **export ONNX → TensorRT** · **NVIDIA Jetson Nano** (imagens L4T, PyCUDA) · DeepFace / face-recognition · análise de emoções em vídeo

### Engenharia de Dados
**PySpark** · **Databricks** (Asset Bundles, arquitetura medalhão **bronze → silver → gold**) · **Apache Airflow** (DAGs, integração AWS SQS) · Kedro · Pandera (contratos de qualidade de dados) · scraping (Playwright + stealth, BeautifulSoup) · MinIO (storage S3-compatível)

### Backend & APIs
**FastAPI** (250 arquivos) + Uvicorn/Starlette · **Flask** (+ JWT, CORS, SQLAlchemy, Flasgger/Swagger) · **Pydantic** (230 arquivos) + pydantic-settings · stack async (asyncio, httpx, aiohttp, uvloop) · Streamlit · CLIs com Typer/Click · RBAC (grupos, papéis, permissões)

### Bancos & Mensageria
**MongoDB** (pymongo, beanie, motor — ODMs sync e async) · **PostgreSQL** / MySQL · **Redis** (cache + memória de conversa) · **Elasticsearch + Kibana** · MinIO · **MQTT** (paho / Eclipse Mosquitto) para IoT

### Cloud
- **GCP**: API Gemini, Vertex AI, Cloud Functions, Earth Engine
- **Azure**: Container Registry (ACR), Key Vault, Identity, Azure DevOps Pipelines, Databricks no Azure
- **AWS**: boto3, SQS, S3
- **IBM Cloud**: watsonx, COS

### Computação Quântica
Qiskit (+ Runtime) · PennyLane · SymPy — mapas de Kraus, dinâmica markoviana/não-markoviana, coerência e distâncias quânticas, algoritmos quânticos variacionais

---

## 🏗️ Infraestrutura, DevOps & CI/CD

### Containerização — 165 Dockerfiles
- Builds multi-stage (estágios `build` → `runtime`), imagens slim (`python:3.9→3.13-slim`)
- Bases especializadas: `nvcr.io/nvidia/l4t-base` (Jetson/ARM), `eclipse-mosquitto`, `node:20-alpine`, `nginx:1.27-alpine`, `miniconda3`, .NET 8, OpenJDK 8
- Dockerfiles por ambiente (`Dockerfile`, `Dockerfile.prod`, `Dockerfile.ingestion`, `Dockerfile.fastapi`)

### Ambientes locais e implantados — 150 docker-compose
Composições full-stack ligando APIs a **Redis, Qdrant, MongoDB, Elasticsearch + Kibana, MinIO, PostgreSQL, Prometheus, Grafana, Ollama, Mosquitto, nginx, mongo-express** — parametrizadas por env vars (`${DOCKER_IMAGE}`, `${REGISTRY}`) para reuso em dev/test/prod.

### Pipelines de CI/CD (GitHub Actions, Azure DevOps)
- **BRF Seo Pedro / Iago / Curadoria**: fluxo branch-por-ambiente (`dev` → `qas` → `main`/`master` = DEV/QAS/PRD), job rápido de testes (pytest + smoke de dependências) travando o job de build-and-push que chama o **workflow reutilizável da organização** `brf-devops-templates/genimagedeployacr.yml` para publicar no **Azure Container Registry** — um workflow por ambiente, mais análise de segurança com **CodeQL**
- **MLOps Databricks (Irisdb, Asset Bundles, templates cookiecutter)**: lint/format → testes unitários → **validação do bundle** → `databricks bundle deploy` → execução do pipeline completo — tanto em GitHub Actions quanto em **Azure DevOps Pipelines** (prj-mlops da Ipiranga)
- **Projetos self-hosted (hsmart, hotrag, V_M, info_scrap, always-monitoring)**: `ci.yml`/`cd.yml` separados, build & push Docker para o **GHCR** (`ghcr.io/schultzvv/*`), workflows de deploy
- **Quality gates**: SonarQube (imagens sonar-scanner nos pipelines TOTVS), black/flake8/mypy/pylint, pytest com coverage/xdist/timeout/asyncio, mongomock para isolamento de banco
- **Automação**: 50 Makefiles como interface operacional (`make up`, `make ingest-all`, `make auto-agents`)

### Observabilidade
**OpenTelemetry** (API/SDK + instrumentação FastAPI & requests, exporter Prometheus) · dashboards **Prometheus + Grafana** · métricas custom com prometheus-client · logs estruturados (structlog / python-json-logger) · endpoints de health-check · telemetria de LLM (LangSmith)

---

## 🔄 Ciclos de vida que domino ponta a ponta

### Ciclo de vida de aplicação RAG / LLM
```
documentos → serviço de ingestão → chunking + embeddings → banco vetorial (Qdrant/Elasticsearch)
→ roteador multi-collection → retrieval + reranker por votação → geração LLM (Gemini/OpenAI)
→ serviço de avaliação ROUGE → telemetria (OTel/LangSmith) → API de curadoria → re-ingestão
```
Microsserviços com memória de conversa, agentes supervisores, agentes especializados auto-gerados e loop de avaliação alimentando a curadoria de volta na base de conhecimento.

### Ciclo de vida de ML (medalhão Databricks)
```
raw → bronze (ingestão) → silver (transformação) → gold (agregação) → feature store
→ treino (MLflow tracking) → model registry → inferência batch → testes de qualidade (Pandera)
→ monitoramento → redeploy via CI/CD com Asset Bundles
```

### Ciclo de vida de CV embarcada
```
preparo do dataset → treino YOLO (det/pose/seg) → export ONNX → engine TensorRT
→ container Jetson Nano (L4T) → telemetria MQTT → integração com plataforma IoT
```

### Ciclo de vida de entrega de APIs
```
feature branch → checks de PR (lint, testes, CodeQL) → merge em dev/qas/main
→ build Docker (multi-stage) → registry (ACR/GHCR) → deploy por ambiente
→ monitoramento Prometheus/Grafana + OTel → logs estruturados
```

---

## 🚩 Projetos em destaque

| Projeto | O que é | Stack principal |
|---|---|---|
| **Seo Pedro** (BRF) | Plataforma RAG conversacional: microsserviços de ingestão/retrieval/avaliação, roteamento multi-collection, reranker por votação, memória de conversa, avaliação ROUGE automática, releases DEV/QAS/PRD no ACR | FastAPI, LangChain/LangGraph, Elasticsearch, Qdrant, Redis, MongoDB, MinIO, OTel, Prometheus, Grafana |
| **Iago** (BRF) | Orquestrador de agentes de IA com pipelines ACR por ambiente | FastAPI, agentes LLM, GitHub Actions, ACR |
| **HSmart** | Sistema multi-agente: agentes auto-gerados, supervisor com contexto, otimizador de queries, auditoria e relatórios de cobertura | Agno, LangChain, Qdrant, MinIO, Redis |
| **Moon / Contrato** | Extração estruturada de documentos: OCR + extratores determinísticos/iterativos + motor de regras + chain-of-thought com Gemini, controle de SLA | Gemini, OCR, PyMuPDF, Pydantic, Cloud Functions |
| **AgentVanna / Vanna-IoT** | Agentes text-to-SQL multi-banco com suítes de testes de perguntas | Vanna, Flask, SQL |
| **Oink Guardian / generic-modeling** | Treino YOLO → ONNX/TensorRT → contador de suínos em Jetson Nano com MQTT | PyTorch, Ultralytics, TensorRT, Jetson, MQTT |
| **Irisdb / mlops_asset_bundle / dbmlops** | MLOps Databricks: medalhão, MLflow, feature store, CI/CD de bundles, template cookiecutter | PySpark, Databricks, MLflow, Pandera |
| **Oink API** | Backend Flask: auth JWT, RBAC, dezenas de rotas de domínio, seeds | Flask, SQLAlchemy, PostgreSQL, Swagger |
| **Info Scrap** | Inteligência de e-commerce: scraping Playwright + detecção YOLO + OCR atrás de uma API | Playwright, YOLO, OCR, FastAPI |
| **hotrag / hsmart_pipeline** | Pipelines RAG self-hosted publicados no GHCR | FastAPI, Qdrant, GHCR |
| **Echo** | Processamento de voz: captura, filtros, embeddings, autoencoder, vocoder | PyTorch, Librosa |
| **Dissertação** | Sistemas quânticos abertos: mapas de Kraus, dinâmica (não-)markoviana, coerência; validação com VQAs | Qiskit, PennyLane |
| **SolicitAI / Motor de triagem** (TOTVS) | Serviços de IA para triagem de solicitações | LLM, FastAPI, Docker |
| **Modelos Ipiranga** | Modelos de demanda/previsão/segmentação com CI no Azure DevOps | PySpark, sklearn, Azure DevOps |
| **V_M** | Plataforma full-stack (135 commits): API + front + nginx, CI | FastAPI, React, nginx, Docker |

---

## 📚 Todas as bibliotecas encontradas no código — 219

Visão compacta por categoria, depois a tabela completa.

- **IA Generativa & LLMs**: google-generativeai / google-cloud, langsmith, qdrant-client, openai, sentence-transformers, langchain-core, langchain, transformers, langchain-community, langchain-text-splitters, ibm-watson, langchain-openai, vanna, chromadb, langchain-google-genai, llama-index…
- **Machine Learning**: scikit-learn, torch (PyTorch), joblib, nltk, rouge-score, prophet, xgboost, feast, ortools, shap, statsmodels, mlflow, torch
- **Visão Computacional**: opencv-python, Pillow, ultralytics (YOLO), pytesseract, deepface, easyocr, pycuda, tensorrt, bbox-visualizer, face-recognition, paddleocr, ultralytics
- **Dados & ETL**: numpy, pandas, pyspark, kedro, python-docx, PyPDF2, PyMuPDF, beautifulsoup4, playwright, scipy, pandera, geopandas, camelot-py, earthengine-api, instagrapi, odfpy…
- **Backend & APIs**: requests, fastapi, pydantic, aiohttp, httpx, flask, uvicorn, flasgger, flask-jwt-extended, pydantic-settings, streamlit, werkzeug, flask-cors, flask-sqlalchemy, uvloop, click…
- **Bancos de Dados & Storage**: pymongo, minio, sqlalchemy, beanie, psycopg2, bson, motor, pymysql, elasticsearch, redis
- **Cloud**: boto3 (AWS), ibm-cloud-sdk-core, azure-sdk, ibm-cos-sdk (IBM Cloud), ibm-cos-sdk-core (IBM Cloud), azureml-sdk, botocore (AWS), boto3, ibm-cos-sdk
- **MLOps & Observabilidade**: prometheus-client, tenacity, structlog
- **IoT & Mensageria**: paho-mqtt
- **Computação Quântica**: pennylane, sympy, qiskit, qutip
- **Áudio & Voz**: ffmpeg-python, librosa
- **Visualização**: matplotlib, seaborn, plotly, rich, ipywidgets, matplotlib (toolkits)
- **Testes & Qualidade**: pytest, astroid, pylint, pluggy
- **Frontend (JS/TS)**: @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, axios, clsx, eslint, eslint-plugin-react-hooks, postcss, react, react-dom, react-router-dom, tailwindcss…
- **Utilitários**: python-dotenv, tqdm, python-slugify, pyyaml, python-dateutil, unidecode, ipython, cookiecutter, pendulum, qrcode

<details>
<summary><b>Tabela completa — 219 bibliotecas com contagem de uso</b> (clique para expandir)</summary>

| Biblioteca | Linguagem | Categoria | Arquivos | Projetos |
|---|---|---|---:|---:|
| google-generativeai / google-cloud | Python | IA Generativa & LLMs | 320 | 17 |
| langsmith | Python | IA Generativa & LLMs | 101 | 6 |
| qdrant-client | Python | IA Generativa & LLMs | 60 | 14 |
| openai | Python | IA Generativa & LLMs | 57 | 7 |
| sentence-transformers | Python | IA Generativa & LLMs | 51 | 13 |
| langchain-core | Python | IA Generativa & LLMs | 45 | 10 |
| langchain | Python | IA Generativa & LLMs | 38 | 13 |
| transformers | Python | IA Generativa & LLMs | 24 | 8 |
| langchain-community | Python | IA Generativa & LLMs | 18 | 7 |
| langchain-text-splitters | Python | IA Generativa & LLMs | 12 | 4 |
| ibm-watson | Python | IA Generativa & LLMs | 10 | 4 |
| langchain-openai | Python | IA Generativa & LLMs | 10 | 4 |
| vanna | Python | IA Generativa & LLMs | 10 | 4 |
| chromadb | Python | IA Generativa & LLMs | 6 | 1 |
| langchain-google-genai | Python | IA Generativa & LLMs | 4 | 4 |
| llama-index | Python | IA Generativa & LLMs | 3 | 2 |
| codeinterpreter-api | Python | IA Generativa & LLMs | 2 | 1 |
| docling | Python | IA Generativa & LLMs | 2 | 1 |
| google-cloud-aiplatform (Vertex AI) | Python | IA Generativa & LLMs | 2 | 1 |
| langchain-huggingface | Python | IA Generativa & LLMs | 2 | 1 |
| agno | Python | IA Generativa & LLMs | — | 10 |
| google-generativeai | Python | IA Generativa & LLMs | — | 11 |
| langgraph | Python | IA Generativa & LLMs | — | 11 |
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
| opencv-python | Python | Visão Computacional | 65 | 18 |
| Pillow | Python | Visão Computacional | 49 | 10 |
| ultralytics (YOLO) | Python | Visão Computacional | 41 | 13 |
| pytesseract | Python | Visão Computacional | 17 | 6 |
| deepface | Python | Visão Computacional | 4 | 2 |
| easyocr | Python | Visão Computacional | 3 | 2 |
| pycuda | Python | Visão Computacional | 3 | 2 |
| tensorrt | Python | Visão Computacional | 3 | 2 |
| bbox-visualizer | Python | Visão Computacional | 2 | 1 |
| face-recognition | Python | Visão Computacional | 2 | 1 |
| paddleocr | Python | Visão Computacional | 2 | 2 |
| ultralytics | Python | Visão Computacional | — | 5 |
| numpy | Python | Dados & ETL | 427 | 46 |
| pandas | Python | Dados & ETL | 371 | 34 |
| pyspark | Python | Dados & ETL | 143 | 9 |
| kedro | Python | Dados & ETL | 94 | 3 |
| python-docx | Python | Dados & ETL | 64 | 11 |
| PyPDF2 | Python | Dados & ETL | 57 | 11 |
| PyMuPDF | Python | Dados & ETL | 31 | 5 |
| beautifulsoup4 | Python | Dados & ETL | 29 | 8 |
| playwright | Python | Dados & ETL | 24 | 2 |
| scipy | Python | Dados & ETL | 23 | 10 |
| pandera | Python | Dados & ETL | 17 | 2 |
| geopandas | Python | Dados & ETL | 6 | 2 |
| camelot-py | Python | Dados & ETL | 2 | 1 |
| earthengine-api | Python | Dados & ETL | 2 | 1 |
| instagrapi | Python | Dados & ETL | 2 | 1 |
| odfpy | Python | Dados & ETL | 2 | 2 |
| openpyxl | Python | Dados & ETL | 2 | 2 |
| playwright-stealth | Python | Dados & ETL | 2 | 1 |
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
| pymongo | Python | Bancos de Dados & Storage | 435 | 14 |
| minio | Python | Bancos de Dados & Storage | 51 | 13 |
| sqlalchemy | Python | Bancos de Dados & Storage | 40 | 5 |
| beanie | Python | Bancos de Dados & Storage | 36 | 1 |
| psycopg2 | Python | Bancos de Dados & Storage | 15 | 5 |
| bson | Python | Bancos de Dados & Storage | 13 | 8 |
| motor | Python | Bancos de Dados & Storage | 4 | 2 |
| pymysql | Python | Bancos de Dados & Storage | 2 | 1 |
| elasticsearch | Python | Bancos de Dados & Storage | — | 8 |
| redis | Python | Bancos de Dados & Storage | — | 15 |
| boto3 (AWS) | Python | Cloud | 10 | 6 |
| ibm-cloud-sdk-core | Python | Cloud | 10 | 4 |
| azure-sdk | Python | Cloud | 4 | 3 |
| ibm-cos-sdk (IBM Cloud) | Python | Cloud | 4 | 3 |
| ibm-cos-sdk-core (IBM Cloud) | Python | Cloud | 4 | 3 |
| azureml-sdk | Python | Cloud | 3 | 2 |
| botocore (AWS) | Python | Cloud | 3 | 2 |
| boto3 | Python | Cloud | — | 10 |
| ibm-cos-sdk | Python | Cloud | — | 4 |
| prometheus-client | Python | MLOps & Observabilidade | 14 | 9 |
| tenacity | Python | MLOps & Observabilidade | 13 | 4 |
| structlog | Python | MLOps & Observabilidade | 11 | 1 |
| paho-mqtt | Python | IoT & Mensageria | 6 | 3 |
| pennylane | Python | Computação Quântica | 9 | 2 |
| sympy | Python | Computação Quântica | 7 | 1 |
| qiskit | Python | Computação Quântica | 5 | 1 |
| qutip | Python | Computação Quântica | 2 | 1 |
| ffmpeg-python | Python | Áudio & Voz | 8 | 7 |
| librosa | Python | Áudio & Voz | 3 | 1 |
| matplotlib | Python | Visualização | 129 | 25 |
| seaborn | Python | Visualização | 19 | 11 |
| plotly | Python | Visualização | 7 | 5 |
| rich | Python | Visualização | 4 | 1 |
| ipywidgets | Python | Visualização | 3 | 1 |
| matplotlib (toolkits) | Python | Visualização | 2 | 1 |
| pytest | Python | Testes & Qualidade | 236 | 27 |
| astroid | Python | Testes & Qualidade | 7 | 1 |
| pylint | Python | Testes & Qualidade | 6 | 1 |
| pluggy | Python | Testes & Qualidade | 3 | 2 |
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
| python-dotenv | Python | Utilitários | 221 | 26 |
| tqdm | Python | Utilitários | 103 | 7 |
| python-slugify | Python | Utilitários | 26 | 2 |
| pyyaml | Python | Utilitários | 22 | 9 |
| python-dateutil | Python | Utilitários | 11 | 5 |
| unidecode | Python | Utilitários | 11 | 4 |
| ipython | Python | Utilitários | 3 | 1 |
| cookiecutter | Python | Utilitários | 2 | 1 |
| pendulum | Python | Utilitários | 2 | 1 |
| qrcode | Python | Utilitários | 2 | 1 |
| anthropic | Python | Outras (Python) | 2 | 1 |
| asyncpg | Python | Outras (Python) | 2 | 2 |
| flask_opencv_streamer | Python | Outras (Python) | 2 | 1 |
| mcp | Python | Outras (Python) | 2 | 1 |
| onnx | Python | Outras (Python) | 2 | 1 |
| onnxruntime | Python | Outras (Python) | 2 | 1 |
| orjson | Python | Outras (Python) | 2 | 2 |
| pptx | Python | Outras (Python) | 2 | 2 |
| pytz | Python | Outras (Python) | 2 | 2 |
| shapely | Python | Outras (Python) | 2 | 1 |
| sqlglot | Python | Outras (Python) | 2 | 1 |
| striprtf | Python | Outras (Python) | 2 | 2 |
| aiofiles | Python | Outras (requirements) | — | 8 |
| azure-identity | Python | Outras (requirements) | — | 8 |
| azure-keyvault-secrets | Python | Outras (requirements) | — | 11 |
| black | Python | Outras (requirements) | — | 17 |
| cloudpickle | Python | Outras (requirements) | — | 3 |
| contourpy | Python | Outras (requirements) | — | 3 |
| coverage | Python | Outras (requirements) | — | 8 |
| cycler | Python | Outras (requirements) | — | 3 |
| databricks-connect | Python | Outras (requirements) | — | 4 |
| debugpy | Python | Outras (requirements) | — | 4 |
| elasticsearch-dsl | Python | Outras (requirements) | — | 7 |
| flake8 | Python | Outras (requirements) | — | 13 |
| fonttools | Python | Outras (requirements) | — | 3 |
| fsspec | Python | Outras (requirements) | — | 3 |
| git+https://github.com/projetaai/kedro-projetaai.git@develop | Python | Outras (requirements) | — | 4 |
| git+https://github.com/projetaai/projetaai-azure.git@removing_not_necessary_function | Python | Outras (requirements) | — | 4 |
| hdfs | Python | Outras (requirements) | — | 4 |
| ipdb | Python | Outras (requirements) | — | 8 |
| ipykernel | Python | Outras (requirements) | — | 3 |
| isort | Python | Outras (requirements) | — | 4 |
| jinja2 | Python | Outras (requirements) | — | 5 |
| jsonlines | Python | Outras (requirements) | — | 7 |
| jsonschema | Python | Outras (requirements) | — | 6 |
| jupyter | Python | Outras (requirements) | — | 3 |
| jupyterlab | Python | Outras (requirements) | — | 4 |
| kedro-viz | Python | Outras (requirements) | — | 3 |
| kiwisolver | Python | Outras (requirements) | — | 3 |
| mongomock | Python | Outras (requirements) | — | 6 |
| mypy | Python | Outras (requirements) | — | 9 |
| opentelemetry-api | Python | Outras (requirements) | — | 9 |
| opentelemetry-exporter-prometheus | Python | Outras (requirements) | — | 9 |
| opentelemetry-instrumentation-fastapi | Python | Outras (requirements) | — | 7 |
| opentelemetry-instrumentation-requests | Python | Outras (requirements) | — | 7 |
| opentelemetry-sdk | Python | Outras (requirements) | — | 9 |
| pre-commit | Python | Outras (requirements) | — | 4 |
| psutil | Python | Outras (requirements) | — | 5 |
| psycopg2-binary | Python | Outras (requirements) | — | 4 |
| pyarrow | Python | Outras (requirements) | — | 3 |
| pygments | Python | Outras (requirements) | — | 3 |
| pyjwt | Python | Outras (requirements) | — | 4 |
| pyparsing | Python | Outras (requirements) | — | 3 |
| pytest-asyncio | Python | Outras (requirements) | — | 10 |
| pytest-cov | Python | Outras (requirements) | — | 15 |
| pytest-json-report | Python | Outras (requirements) | — | 6 |
| pytest-mock | Python | Outras (requirements) | — | 10 |
| pytest-timeout | Python | Outras (requirements) | — | 6 |
| pytest-xdist | Python | Outras (requirements) | — | 6 |
| python-json-logger | Python | Outras (requirements) | — | 8 |
| python-multipart | Python | Outras (requirements) | — | 16 |
| python-pptx | Python | Outras (requirements) | — | 6 |
| ragas | Python | Outras (requirements) | — | 3 |
| s3fs | Python | Outras (requirements) | — | 4 |
| torchvision | Python | Outras (requirements) | — | 3 |
| unstructured | Python | Outras (requirements) | — | 5 |

> "Arquivos" = nº de arquivos .py que importam a biblioteca (— quando aparece só em requirements/package.json).
</details>

---

## 🗃️ Histórico da conta GitHub

**68 repositórios** (15 privados) de 2021 a 2026 — 33 deles com clones locais somando **421 commits**. Levantamento completo com períodos, commits, branches e pendências por repo: [`historico-github.md`](historico-github.md) · [EN](_eng/github-history.md).

O trabalho profissional também vive em **brf-sa** (GitHub), **TOTVS** e **ipiranga-datascience** (Azure DevOps), **TarsLabs** (Gitea) e GitLab — mais de 20 repos adicionais mapeados no levantamento.

---

*Gerado a partir da varredura completa do histórico de código desta máquina + API do GitHub · nov/2026. Versão navegável: [`index.html`](index.html).*
