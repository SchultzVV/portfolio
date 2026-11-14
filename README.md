# Vitor Schultz — Portfólio

**Engenheiro de Machine Learning · IA Generativa · MLOps**

📧 [xultezz@gmail.com](mailto:xultezz@gmail.com) · 🐙 [github.com/schultzvv](https://github.com/schultzvv) · 🇺🇸 [English version](_eng/README.md)

> Repositório privado com o histórico real e completo de projetos, gerado por varredura
> integral desta máquina (nov/2026) cruzada com a API do GitHub.

## 📁 Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| [`index.html`](index.html) | Portfólio navegável (tema dark, tabela de bibliotecas com filtros) |
| [`curriculo.html`](curriculo.html) | Currículo pronto para impressão/PDF |
| [`stack_bibliotecas.csv`](stack_bibliotecas.csv) | Tabela completa das 219 bibliotecas |
| [`historico-github.md`](historico-github.md) | Levantamento dos repositórios (clones locais + conta oficial) |
| [`_eng/`](_eng/) | Versões em inglês de tudo |

## 📊 Em números

| Métrica | Valor |
|---|---|
| Arquivos `.py` próprios | **6.818** |
| Dockerfiles | **165** |
| Arquivos docker-compose | **150** |
| Projetos na máquina | **107** |
| Bibliotecas identificadas | **219** (17 categorias) |
| Repositórios GitHub (SchultzVV) | **68** (15 privados) |
| Commits nos clones locais | **421** (33 repos, 2022–2026) |

## 🧭 Trajetória

**Física / computação quântica** (2021–2023: QRNG, Qiskit, VQAs, dissertação de mestrado em sistemas quânticos abertos) → **Data Science / MLOps** (2023–2024: Ipiranga, séries temporais, Databricks) → **Visão computacional & Edge** (YOLO em Jetson Nano, OCR) → **IA Generativa em produção** (2025–2026: plataformas RAG e multi-agente para BRF/TOTVS).

## 🛠️ Áreas de atuação

- 🤖 **IA Generativa & RAG** — LangChain/LangGraph, agentes (Agno, Vanna), bancos vetoriais (Qdrant, ChromaDB, Elasticsearch), OpenAI/Gemini/Watson, avaliação de LLMs
- 📊 **Machine Learning & Data Science** — scikit-learn, PyTorch, XGBoost, Prophet, SHAP, MLflow
- 👁️ **Visão Computacional & Edge** — YOLO, OCR multi-engine, DeepFace, ONNX/TensorRT, Jetson
- 🔧 **Engenharia de Dados** — PySpark, Databricks (medalhão, Asset Bundles), Airflow, Kedro, Pandera
- 🌐 **Backend & APIs** — FastAPI, Flask (JWT/RBAC), Pydantic, async, SQLAlchemy
- 🗄️ **Bancos & Mensageria** — MongoDB, PostgreSQL, Redis, Elasticsearch, MinIO, MQTT
- 🚀 **MLOps & DevOps** — Docker/Compose, GHCR/CI, Prometheus, Grafana, OpenTelemetry, SonarQube
- ☁️ **Cloud** — GCP (Gemini, Vertex AI), AWS (SQS, S3), Azure (Key Vault), IBM Cloud
- ⚛️ **Computação Quântica** — Qiskit, PennyLane, QuTiP

## 🚩 Projetos em destaque

| Projeto | Descrição | Stack principal |
|---|---|---|
| **Seo Pedro** (BRF) | Plataforma RAG conversacional em microsserviços (ingestão, retrieval, avaliação), roteamento multi-collection, reranking por votação, memória de conversa, avaliação ROUGE; releases via GHCR | FastAPI, LangChain/LangGraph, Elasticsearch, Qdrant, Redis, MongoDB, MinIO, OpenTelemetry, Prometheus, Grafana |
| **Iago** (BRF) | Orquestrador de agentes de IA | FastAPI, LLM Agents, Docker |
| **HSmart** | Sistema multi-agente com geração automática de agentes, supervisor, otimização de queries e auditoria | Agno, LangChain, Qdrant, MinIO, Redis |
| **Moon / Contrato** | Extração estruturada de documentos: OCR, extratores determinísticos/iterativos, motor de regras, chain-of-thought com Gemini, SLA | Gemini, OCR, PyMuPDF, Pydantic, Cloud Functions |
| **AgentVanna / Vanna-IoT** | Agentes text-to-SQL multi-banco com suíte de testes | Vanna, LLM, SQL, Flask |
| **Visão computacional & Edge** | YOLO (detecção/pose/segmentação), export ONNX/TensorRT, inferência em Jetson Nano; contador de suínos IoT (oink-guardian) | PyTorch, Ultralytics, OpenCV, TensorRT, MQTT |
| **MLOps Databricks** | Asset Bundles, arquitetura medalhão bronze/silver/gold, MLflow, feature store, testes de qualidade | PySpark, Databricks, MLflow, Pandera, Cookiecutter |
| **Oink API** | Backend Flask com JWT, RBAC e dezenas de rotas de domínio | Flask, SQLAlchemy, PostgreSQL, Swagger |
| **Info Scrap** | Inteligência de e-commerce: scraping + detecção visual + OCR | Playwright, YOLO, OCR, FastAPI |
| **Pipelines Airflow** | DAGs de ETL com integração AWS SQS | Airflow, Boto3 |
| **Echo** | Processamento de voz: autoencoder, vocoder, embeddings | PyTorch, Librosa |
| **Dissertação (mestrado)** | Simulação de sistemas quânticos abertos: mapas de Kraus, dinâmica (não-)markoviana, coerência; validação com VQAs | Qiskit, PennyLane, QuTiP, SymPy |
| **Reconhecimento facial** | Reconhecimento facial e análise de emoções em vídeo | DeepFace, face-recognition, OpenCV |
| **Benchmark séries temporais** | Comparativo de modelos de previsão | Prophet, statsmodels, scikit-learn |
| **SolicitAI / Motor de triagem** (TOTVS) | Serviços de IA para triagem de solicitações | LLM, FastAPI, Docker |


## 🏗️ Infraestrutura já operada

Redis · Qdrant · MongoDB · Elasticsearch + Kibana · MinIO · PostgreSQL · Prometheus · Grafana · OpenTelemetry · Ollama · Mosquitto (MQTT) · nginx · SonarQube · GitHub Container Registry · Databricks · Airflow · Jetson / NVIDIA L4T

Imagens-base mais usadas: `python:3.9→3.13-slim`, `node:20-alpine`, `nginx:1.27-alpine`, `openjdk-8`, `dotnet 8`, `nvcr.io/nvidia/l4t-base` (Jetson), `eclipse-mosquitto`, `miniconda3`.

## 📚 Stack completa

- **IA Generativa & LLMs**: google-generativeai / google-cloud, langsmith, qdrant-client, openai, sentence-transformers, langchain-core, langchain, transformers, langchain-community, langchain-text-splitters, ibm-watson, langchain-openai, vanna, chromadb…
- **Machine Learning**: scikit-learn, torch (PyTorch), joblib, nltk, rouge-score, prophet, xgboost, feast, ortools, shap, statsmodels, mlflow, torch
- **Visão Computacional**: opencv-python, Pillow, ultralytics (YOLO), pytesseract, deepface, easyocr, pycuda, tensorrt, bbox-visualizer, face-recognition, paddleocr, ultralytics
- **Dados & ETL**: numpy, pandas, pyspark, kedro, python-docx, PyPDF2, PyMuPDF, beautifulsoup4, playwright, scipy, pandera, geopandas, camelot-py, earthengine-api…
- **Backend & APIs**: requests, fastapi, pydantic, aiohttp, httpx, flask, uvicorn, flasgger, flask-jwt-extended, pydantic-settings, streamlit, werkzeug, flask-cors, flask-sqlalchemy…
- **Bancos de Dados & Storage**: pymongo, minio, sqlalchemy, beanie, psycopg2, bson, motor, pymysql, elasticsearch, redis
- **Cloud**: boto3 (AWS), ibm-cloud-sdk-core, azure-sdk, ibm-cos-sdk (IBM Cloud), ibm-cos-sdk-core (IBM Cloud), azureml-sdk, botocore (AWS), boto3, ibm-cos-sdk
- **MLOps & Observabilidade**: prometheus-client, tenacity, structlog
- **IoT & Mensageria**: paho-mqtt
- **Computação Quântica**: pennylane, sympy, qiskit, qutip
- **Áudio & Voz**: ffmpeg-python, librosa
- **Visualização**: matplotlib, seaborn, plotly, rich, ipywidgets, matplotlib (toolkits)
- **Testes & Qualidade**: pytest, astroid, pylint, pluggy
- **Frontend (JS/TS)**: @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, axios, clsx, eslint, eslint-plugin-react-hooks, postcss, react, react-dom…
- **Utilitários**: python-dotenv, tqdm, python-slugify, pyyaml, python-dateutil, unidecode, ipython, cookiecutter, pendulum, qrcode

<details>
<summary><b>Tabela completa — 219 bibliotecas</b> (clique para expandir)</summary>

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

## 🗃️ Histórico GitHub

> Levantamento feito em 14/11/2026 a partir dos clones locais desta máquina
> (toda pasta com `.git` cujo remote aponta para `github.com/SchultzVV`).
> **33 repositórios** · **421 commits** nos melhores clones · atividade de **2022 a 2026**.

### Repositórios da conta

| Repositório | Período | Commits | Clones locais | Melhor clone local | Branch | Pendências |
|---|---|---|---|---|---|---|
| **HS** — Clone auxiliar HSmart | — | 0 | 1 | `/home/v/Desktop/HS` | `HEAD` | 4 arq. |
| **HISTORY** — Registro de histórico de projetos | 2026-07 → 2026-07 | 3 | 1 | `/home/v/Documents/HISTORY` | `main` | — |
| **bbbaaack** — Backup de projetos TOTVS | 2026-07 → 2026-07 | 1 | 1 | `/home/v/Documents/totvs` | `main` | — |
| **LS** — Projeto stachelski | 2026-06 → 2026-06 | 2 | 1 | `/home/v/Documents/stachelski` | `main` | — |
| **V** — Projeto pessoal (billy) | 2026-06 → 2026-06 | 9 | 1 | `/home/v/Music/billy` | `main` | — |
| **always-monitoring** — Monitoramento contínuo com proxy Gemini e notebooks de CT | 2025-08 → 2026-06 | 19 | 2 | `/home/v/Desktop/recomendation/always-monitoring` | `dev-notebook-ct` | — |
| **best** — Snapshot de trabalho TOTVS (tot/best) | 2026-06 → 2026-06 | 1 | 1 | `/home/v/Documents/tot/best` | `main` | 31 arq. |
| **bills** — Controle pessoal de contas | 2026-02 → 2026-05 | 15 | 1 | `/dados_frios/arquivos/contas` | `last_version` | — |
| **contrato** — Extração estruturada de contratos com LLM + motor de regras | 2026-05 → 2026-05 | 2 | 1 | `/home/v/Desktop/contrato` | `main` | — |
| **Moon** — Extração de documentos: OCR + Gemini + regras + SLA | 2026-04 → 2026-05 | 26 | 1 | `/home/v/Desktop/Moon` | `dep` | — |
| **V_M** — Plataforma V_M — app full-stack com front e nginx (135 commits) | 2025-05 → 2026-04 | 135 | 3 | `/home/v/Desktop/V_M` | `dev-front` | 45 arq. |
| **hsmart** — Projeto LLM/RAG HSmart | 2025-03 → 2026-04 | 19 | 2 | `/home/v/Desktop/hsmart` | `main` | — |
| **thing** — Experimentos moon_cot (chain-of-thought) | 2026-04 → 2026-04 | 2 | 1 | `/home/v/Desktop/thing` | `main` | — |
| **echo** — Processamento de voz: autoencoder, vocoder, embeddings | 2026-04 → 2026-04 | 1 | 1 | `/home/v/echo` | `main` | 1 arq. |
| **Sun** — Análise de documentos / CV local (sand) | 2026-03 → 2026-03 | 2 | 1 | `/home/v/Desktop/sand` | `main` | — |
| **Info_scrap** — Inteligência de e-commerce: scraping + YOLO + OCR | 2026-03 → 2026-03 | 12 | 1 | `/home/v/Desktop/info_scrap` | `only-looking-once` | 11 arq. |
| **dissemination-study** — Estudo de disseminação | 2026-01 → 2026-01 | 2 | 1 | `/home/v/Desktop/dissemination-study` | `main` | — |
| **hsmart-infra** — Infra do sistema multi-agente HSmart (Qdrant, MinIO, telemetria) | 2025-06 → 2025-10 | 3 | 1 | `/home/v/Desktop/hsmart-infra` | `deploying_right_without_telemetry` | 4 arq. |
| **hsmart_pipeline** — Pipeline HSmart (ingestão/retrieval/avaliação) | 2025-08 → 2025-09 | 23 | 1 | `/home/v/Documents/hsmart_pipeline` | `dev` | 35 arq. |
| **hotrag** — Pipeline RAG (ingestion + retrieval services) | 2025-08 → 2025-08 | 1 | 1 | `/dados_frios/projetos/hotrag` | `main` | 56 arq. |
| **Irisdb** — MLOps Databricks com arquitetura medalhão e testes de qualidade | 2025-07 → 2025-08 | 33 | 1 | `/home/v/Desktop/Irisdb` | `main` | — |
| **Asset_bundle_adapt** — Template cookiecutter de Databricks Asset Bundles | 2025-08 → 2025-08 | 3 | 2 | `/home/v/Desktop/Asset_bundle_adapt` | `main` | — |
| **DS_example** — Exemplo de pipeline medalhão bronze/silver/gold | 2025-08 → 2025-08 | 1 | 2 | `/home/v/Desktop/DS_example` | `main` | — |
| **dbmlops** — Template cookiecutter MLOps para Databricks | 2025-07 → 2025-07 | 1 | 2 | `/home/v/Desktop/dbmlops` | `main` | — |
| **data_scientist** — Estudos e testes de data science (inclui séries temporais) | 2023-10 → 2025-06 | 16 | 1 | `/home/v/Desktop/data_scientist` | `main` | 3 arq. |
| **Project_default** — Gerador de scaffolding de projetos (base Vanna) | 2025-04 → 2025-05 | 5 | 2 | `/home/v/Desktop/Project_default` | `main` | — |
| **Describer** — App de descrição com IA | 2025-05 → 2025-05 | 2 | 1 | `/home/v/Desktop/Describer` | `main` | 3 arq. |
| **wpp** — Automação de wallpapers/WhatsApp — repo mais antigo (2022) | 2022-05 → 2025-03 | 13 | 4 | `/home/v/Desktop/wpp` | `extensao-macwindows` | — |
| **llmops** — Experimentos de LLMOps | 2025-01 → 2025-02 | 8 | 1 | `/home/v/Desktop/llmops` | `ddev` | — |
| **MLOPS** — Estudos de MLOps (época Ipiranga) | 2023-09 → 2024-10 | 3 | 1 | `/home/v/Documents/TEMPO IPP/MLOPS` | `main` | — |
| **comparissonCSV** — Comparação de CSVs (época Ipiranga) | 2024-09 → 2024-10 | 3 | 1 | `/home/v/Documents/TEMPO IPP/comparissonCSV` | `main` | — |
| **Dissertation** — Dissertação de mestrado — sistemas quânticos abertos (Qiskit/PennyLane/QuTiP) | 2023-08 → 2023-10 | 33 | 1 | `/home/v/Dissertation` | `main` | 19 arq. |
| **Fortran** — Códigos Fortran (física computacional, graduação/mestrado) | 2022-11 → 2023-01 | 22 | 1 | `/home/v/Documents/Fortran` | `main` | — |


> "Pendências" = arquivos modificados/não commitados no melhor clone local — trabalho que existe só nesta máquina e ainda não está no GitHub.

### Contexto profissional em outros hosts (não-SchultzVV)

Além da conta pessoal, esta máquina tem clones de repositórios profissionais que compõem o histórico real de trabalho:

| Organização / Host | Repositórios | Contexto |
|---|---|---|
| **brf-sa** (GitHub) | brf-seopedro-chat-integration, brf-bot-curadoria-api, brf-iago-ia-orquestrador | Plataforma RAG Seo Pedro, curadoria e orquestrador Iago (BRF via TOTVS) |
| **TOTVS** (Azure DevOps) | ti-portal-contratos-fornecedores | Portal de contratos de fornecedores |
| **ipiranga-datascience** (Azure DevOps) | nidavellir, model-jetoil, jetoil-preprocess, model-open-to-buy, model-dias-uteis, segmentacao_ppi, segmentacao-classificacao-rodovia, grupos_economicos_expandidos, model-curva-otc, site_location_jetoil, cookiecutter-ml-template, dockers | Modelos de data science e MLOps (Ipiranga) |
| **TARS / Datametria** (Gitea git.tarslabs.io) | oink-api, Vanna-iot, blueprint-mqtt, AgenteApi, oink-guardian-iot, backend-ponto-eletronico | APIs, IoT e agentes (TarsLabs) |
| **porteiro-de-suino** (GitLab) | model-swine-counter | Contador de suínos em Jetson Nano |

### Linha do tempo

- **2022** — `wpp` (primeiro repo, automação) e `Fortran` (física computacional)
- **2023** — `Dissertation` (mestrado), `data_scientist`, `MLOPS`, `comparissonCSV` (época Ipiranga)
- **2024** — continuidade Ipiranga; evolução do `wpp`
- **2025** — virada para IA/LLM: `hsmart*`, `llmops`, `Irisdb`, `dbmlops`, `DS_example`, `Asset_bundle_adapt`, `V_M`, `hotrag`, `Project_default`, `Describer`, `always-monitoring`
- **2026** — produção e consolidação: `Moon`, `contrato`, `Info_scrap`, `echo`, `thing`, `Sun`, `dissemination-study`, `LS`, `V`, `bills`, `HISTORY`, `best`, `bbbaaack` + projetos BRF/TOTVS


---

### Lista oficial da conta (via API GitHub, 14/11/2026)

**68 repositórios** na conta (15 privados, 53 públicos). 32 têm clone nesta máquina; os demais existem só no GitHub — destaque para a fase de **computação quântica (2021–2023)**: QRNG, Qiskit, Runtime-qiskit, qiskit-env, preparation-nqubits, quantum-state-preparation-vqa, bracket-vqa, SOLID-VQA, VAE-select.

| Repositório | Visibilidade | Linguagem | Criado | Último update | Clone local | Descrição |
|---|---|---|---|---|---|---|
| **QRNG** | público | Python | 2018-03 | 2021-09-27 | — |  |
| **Box1** | público | Python | 2021-06 | 2021-06-26 | — |  |
| **Box2** | público | Python | 2021-06 | 2021-06-28 | — |  |
| **D** | público | Jupyter Notebook | 2021-06 | 2021-09-20 | — |  |
| **Getter** | público | — | 2021-10 | 2021-10-05 | — |  |
| **SchultzVV** | público | Jupyter Notebook | 2021-10 | 2026-03-04 | — | Config files for my GitHub profile. |
| **V_test** | público | Python | 2022-03 | 2022-03-30 | — | This repository will keep programs with some test |
| **Biology** | público | Jupyter Notebook | 2022-03 | 2022-04-05 | — | For the knowledge |
| **Qiskit** | público | Jupyter Notebook | 2022-05 | 2022-05-12 | — | Caderno de tópicos em física III |
| **wpp** | público | Python | 2022-05 | 2024-07-16 | ✅ | This is for automate my wallpaper with images obtained from GOES16 at current time.(but 15 or 45 min later, this time were spent in verifying the picture) |
| **Vis-o** | público | Python | 2022-08 | 2022-08-09 | — |  |
| **Master** | público | Jupyter Notebook | 2022-09 | 2022-09-21 | — | Mestrado em física |
| **tutorial** | público | — | 2022-10 | 2022-10-06 | — |  |
| **Fortran** | público | Jupyter Notebook | 2022-11 | 2023-01-11 | ✅ | Docência orientada. |
| **Runtime-qiskit** | público | Jupyter Notebook | 2023-02 | 2023-02-24 | — | Start to use runtime program |
| **quantum-state-preparation-vqa** | público | Jupyter Notebook | 2023-04 | 2023-04-03 | — | Simulating noisy quantum channels via quantum state preparation using variational quantum algorithms |
| **bracket-vqa** | público | Jupyter Notebook | 2023-04 | 2023-04-03 | — |  |
| **cardss** | público | Python | 2023-04 | 2023-04-14 | — |  |
| **preparation-nqubits** | público | Jupyter Notebook | 2023-05 | 2023-05-06 | — |  |
| **learn-airflow** | público | Python | 2023-05 | 2023-05-15 | — |  |
| **LearningRegex** | público | Python | 2023-06 | 2023-06-03 | — |  |
| **Dissertation** | público | Jupyter Notebook | 2023-08 | 2023-08-15 | ✅ |  |
| **MLOPS** | público | Jupyter Notebook | 2023-09 | 2024-10-06 | ✅ |  |
| **data_scientist** | público | Jupyter Notebook | 2023-10 | 2025-06-21 | ✅ | Predictions. Time series |
| **teste-de-visao** | público | Jupyter Notebook | 2023-10 | 2023-10-29 | — | só pelo sucesso! |
| **SOLID-VQA** | público | Jupyter Notebook | 2023-11 | 2023-11-24 | — | Give SOLID to the dissertation implementations |
| **Reports** | público | — | 2023-12 | 2023-12-12 | — |  |
| **qiskit-env** | público | Jupyter Notebook | 2023-12 | 2023-12-14 | — | To set Qiskit env in 12/2023. |
| **cookie** | público | — | 2024-01 | 2024-01-18 | — |  |
| **pySpark-tools** | público | Python | 2024-04 | 2024-04-15 | — |  |
| **toPyspark** | público | — | 2024-06 | 2024-06-27 | — | Esse repositório é um compilado de boas práticas de reescrita de Pandas para Pyspark. |
| **comparissonCSV** | público | Jupyter Notebook | 2024-09 | 2024-10-03 | ✅ | funções de comparação de  CSV's |
| **VAE-select** | público | Python | 2025-01 | 2025-01-24 | — |  |
| **llmops** | público | Jupyter Notebook | 2025-01 | 2025-02-19 | ✅ | O repositório é para aprender, ironicamente, LLMops usando um LLM. |
| **hsmart** | privado | Python | 2025-03 | 2026-04-17 | ✅ |  |
| **Project_default** | público | Python | 2025-04 | 2025-05-26 | ✅ | Este é um gerador de projetos que usarão docker-compose.yaml |
| **HS** | público | — | 2025-04 | 2025-04-07 | ✅ | Head Shot |
| **Describer** | público | Python | 2025-05 | 2025-05-08 | ✅ | For a left GAN model that i dreamed today |
| **V_M** | público | Python | 2025-05 | 2026-08-03 | ✅ | . |
| **hsmart-infra** | privado | Makefile | 2025-06 | 2025-10-10 | ✅ | to orquestrate images and serve |
| **Irisdb** | público | Python | 2025-07 | 2025-08-21 | ✅ | For the knowledge |
| **dbmlops** | público | Python | 2025-07 | 2025-07-27 | ✅ |  |
| **Asset_bundle_adapt** | público | Python | 2025-08 | 2025-08-12 | ✅ |  |
| **always-monitoring** | privado | Python | 2025-08 | 2026-03-04 | ✅ | The telemetry to observe all tracer |
| **hotrag** | privado | Python | 2025-08 | 2025-08-26 | ✅ | limitless |
| **hsmart_pipeline** | privado | Python | 2025-08 | 2025-09-04 | ✅ | The doing part of the plan |
| **dissemination-study** | público | — | 2026-01 | 2026-01-20 | ✅ |  |
| **bills** | público | Jupyter Notebook | 2026-02 | 2026-03-28 | ✅ | bilions and bilions and bíílions of bills. |
| **Info_scrap** | público | Python | 2026-03 | 2026-03-13 | ✅ |  |
| **ASCE** | público | Python | 2026-03 | 2026-03-11 | — | Autonomous Social Commerce Engine. 🚀 |
| **Father** | privado | Python | 2026-03 | 2026-03-19 | — |  |
| **Sun** | privado | Python | 2026-03 | 2026-04-21 | ✅ | O sun |
| **Professor** | privado | Python | 2026-04 | 2026-04-06 | — |  |
| **Moon** | privado | Python | 2026-04 | 2026-08-26 | ✅ |  |
| **aa** | público | — | 2026-04 | 2026-04-10 | — | aa |
| **def** | privado | — | 2026-04 | 2026-04-24 | — | def |
| **thing** | público | Python | 2026-04 | 2026-04-18 | ✅ | quantum |
| **echo** | público | Python | 2026-04 | 2026-04-17 | ✅ |  |
| **contrato** | privado | Python | 2026-05 | 2026-05-15 | ✅ | contra o ato |
| **FAPILANGEM** | público | Python | 2026-05 | 2026-05-20 | — | fast api lang graph gemini |
| **best** | público | Python | 2026-06 | 2026-06-08 | ✅ |  |
| **V** | privado | Python | 2026-06 | 2026-06-27 | ✅ |  |
| **LS** | público | Python | 2026-06 | 2026-06-30 | ✅ |  |
| **mixxx** | público | C++ | 2026-07 | 2026-07-05 | — | Mixxx is Free DJ software that gives you everything you need to perform live mixes. |
| **bbbaaack** | privado | HTML | 2026-07 | 2026-07-29 | ✅ |  |
| **HISTORY** | privado | Jupyter Notebook | 2026-07 | 2026-07-14 | ✅ |  |
| **V__V** | privado | HTML | 2026-07 | 2026-08-10 | — |  |
| **Doc** | público | Python | 2026-07 | 2026-07-28 | — |  |


---

*Gerado automaticamente a partir da varredura completa do histórico de código desta máquina + API GitHub · nov/2026.*
