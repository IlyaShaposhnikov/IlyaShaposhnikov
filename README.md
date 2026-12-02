🇷🇺 **[Russian Version / На русском](README.ru.md)**

# 👋 Hi, I'm Ilya Shaposhnikov

**ML/NLP/LLM Engineer** building production-grade machine learning systems and intelligent language applications. I combine a **linguistics background** with strong software engineering to bridge the gap between research notebooks and real-world deployment.

I focus on building **robust, production-ready ML pipelines** — from text preprocessing and model training to rigorous evaluation, explainability (SHAP), containerization, CI/CD, and deployment. Below are projects I architected and implemented: a **RAG system over linguistic typology databases** with code-verified citations and a held-out evaluation, a **GitHub-issue triage system** comparing fine-tuned transformers, embeddings and TF-IDF and using dense retrieval for duplicate search, a comparative **topic-modeling study** (LDA/NMF/LSA) on 20K arXiv abstracts, an end-to-end **sentiment pipeline** comparing TF-IDF and sentence embeddings with logistic regression and a PyTorch MLP, a local-LLM analytics bot, and a multilingual **extractive summarizer**. Five of them run as **live demos**.

## Why NLP & ML?

My path into ML wasn't traditional — and that's my edge. With a background in **linguistics and Eastern languages**, I spent **12+ years** working with language data at an international corporation: managing NMT workflows, CAT systems, terminology databases, and translation memory. I saw firsthand how language data flows, where linguistic bottlenecks hide, and how automation saves thousands of hours.

This deep understanding of how language works — from morphology to semantics — naturally pulled me into Machine Learning. Today, I combine this linguistic intuition with modern ML engineering to build systems that truly understand human language.


## 🚀 Key Projects

| Category | Project | Key Technologies | Core Concept & Challenges |
| :--- | :--- | :--- | :--- |
| **LLM & RAG** | [🔤 GlottoLens](README.full.md#-glottolens-llm-rag-langchain) | Alice AI (Yandex AI Studio), LangChain, SQLite FTS5 (BM25), embeddings, Streamlit | RAG over three typological databases (Grambank, WALS, Glottolog): ask about a language's grammar in any language and get an answer where every statement cites a database record, with citations checked by code. Hybrid BM25 + embeddings retrieval with reserved slots (beat RRF), LangChain retriever and LCEL chain; on held-out questions 32/32 features found and 23/23 values right, on a second held-out set (33 new languages) 43/44 and 31/32; 25/25 answers in the question's language across 10 languages; 5 LLMs compared. Live demo, 510+ tests. |
| **NLP & Semantic Search** | [🧭 TriageLens](README.full.md#-triagelens-ml-nlp-semantic-search) | Transformers (DistilBERT), Sentence-Transformers, Chroma, BM25, scikit-learn, Streamlit | Issue-type classification and duplicate search on 38K live GitHub issues (uv, pandas): dense retrieval (bge-small) finds the original in the top 10 for 52–58% of duplicates vs 27–33% for BM25; fine-tuned DistilBERT vs TF-IDF vs zero-shot with leakage removal and a time-based split. Live demo with weekly index refresh, 140+ tests. |
| **NLP Research** | [🔎 TopicLens](README.full.md#-topiclens-ml-nlp-topic-modeling) | scikit-learn, NLTK, Plotly, Streamlit, pytest | Comparative study of LDA, NMF and LSA on 20K arXiv abstracts (2018–2026): coherence, topic diversity and agreement with real categories, Hungarian topic matching across models, 8-year topic dynamics. Live demo with monthly auto-refresh, 280+ tests. |
| **NLP Pipeline** | [✈️ Airline Sentiment Analysis](README.full.md#%EF%B8%8F-airline-sentiment-analysis-pipeline-ml-nlp-fastapi-streamlit) | scikit-learn, PyTorch, Sentence-Transformers, FastAPI, Streamlit, SHAP | TF-IDF vs sentence embeddings × logistic regression vs PyTorch MLP over 5 seeds: embeddings add +2–3 pp macro-F1 at ~40× latency. Confidence-weighted training, SHAP explanations, REST API, multi-model dashboard. Live demo, 290+ tests. |
| **LLM Application** | [🤖 Video Analytics Bot](README.full.md#-video-analytics-bot-ai-llm-postgresql) | Aiogram, Ollama (LLM), PostgreSQL, asyncpg | NLP-powered bot: transforms natural language queries into SQL analytics using a local LLM (Mistral 7B) with prompt engineering and few-shot examples. |
| **NLP Application** | [🌍 Polyglot Extractive Summarizer](README.full.md#-polyglot-extractive-summarizer-nlp-textrank-streamlit) | sumy (TextRank), NLTK, Streamlit, wikipedia-api | Multilingual (5 languages) extractive summarizer for Wikipedia articles and local files with flexible length control, Streamlit web UI with live demo, and CLI. |
| **Backend & API** | [💰 Wallet REST API](README.full.md#-wallet-rest-api-fastapi-postgresql) | FastAPI, PostgreSQL, Docker, async | Asynchronous API for financial operations with guaranteed data consistency under concurrent requests (transactions, row-level locks). *Backend groundwork for serving ML models under concurrent load.* |

▶️ **Live Demos:** [🔤 GlottoLens](https://glotto-lens.streamlit.app/) · [🧭 TriageLens](https://triage-lens.streamlit.app/) · [🔎 TopicLens](https://topic-lens.streamlit.app/) · [✈️ Airline Sentiment Analysis](https://airline-sentiment-lab.streamlit.app/) · [🌍 Polyglot Extractive Summarizer](https://polyglot-extractive-summarizer.streamlit.app/)

📚 **[Full Project List](README.full.md)** — all projects with detailed descriptions


## 🛠 Technology Stack

| Category | Technologies |
|----------|--------------|
| **ML, NLP & LLMs** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![Gensim](https://img.shields.io/badge/Gensim-3BB143?logo=python&logoColor=white) ![NLTK](https://img.shields.io/badge/NLTK-3BB143?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![Sentence-Transformers](https://img.shields.io/badge/Sentence--Transformers-FFD21E?logo=huggingface&logoColor=black) ![Transformers](https://img.shields.io/badge/Transformers-FFD21E?logo=huggingface&logoColor=black) ![Hugging Face Hub](https://img.shields.io/badge/Hugging_Face_Hub-FFD21E?logo=huggingface&logoColor=black) ![Ollama](https://img.shields.io/badge/Ollama-3BB143?logo=ollama&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white) ![Yandex AI Studio](https://img.shields.io/badge/Yandex_AI_Studio-5282FF?logo=yandexcloud&logoColor=white) ![SHAP](https://img.shields.io/badge/SHAP-FF8C00?logo=python&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-654FF0?logo=scipy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?logo=python&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) |
| **Backend & MLOps** | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white) ![Django REST Framework](https://img.shields.io/badge/DRF-092E20?logo=django&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![Aiogram](https://img.shields.io/badge/Aiogram-26A5E4?logo=telegram&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=python&logoColor=white) ![Alembic](https://img.shields.io/badge/Alembic-000000?logo=alembic&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?logo=pydantic&logoColor=white) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![asyncpg](https://img.shields.io/badge/asyncpg-000000?logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![Chroma](https://img.shields.io/badge/Chroma_(Vector_DB)-FF6446?logo=python&logoColor=white) |
| **DevOps, Testing & Tools** | ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white) ![Gunicorn](https://img.shields.io/badge/Gunicorn-499848?logo=gunicorn&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnu-bash&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?logo=pytest&logoColor=white) |
| **API & Security** | ![REST API](https://img.shields.io/badge/REST_API-FF6C37?logo=postman&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?logo=json-web-tokens&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white) ![GraphQL](https://img.shields.io/badge/GraphQL-E10098?logo=graphql&logoColor=white) |

## 🗣️ [Natural] Languages
*   🇷🇺  **Russian:** Native
*   🇬🇧  **English:** C2 (Proficient)
*   🇪🇸  **Spanish:** C1 (Advanced)
*   🇫🇷  **French:** B2 (Upper-Intermediate)
*   🇩🇪  **German:** B1 (Intermediate)
*   🇸🇦  **Arabic:** B1 (Intermediate)

*Multilingual proficiency gives me a practical edge in NLP — I understand morphology, syntax, and semantics across language families firsthand.*

## 🎯 Open to Opportunities
I'm looking for an **ML/NLP/LLM Engineer** role in a product-driven team where I can apply my unique blend of **linguistic intuition, ML expertise, and production engineering** to build intelligent systems that solve real-world problems.

**📍 Location:** Saint Petersburg, Russia (open to on-site, remote, and hybrid work)

**📧 Contact:** [ilia.a.shaposhnikov@gmail.com](mailto:ilia.a.shaposhnikov@gmail.com)

**📱 Telegram:** [@iliashaposhnikov](https://t.me/iliashaposhnikov)

**💼 LinkedIn:** [@iliashaposhnikov](https://linkedin.com/in/iliashaposhnikov)

🇷🇺 **[Russian Version / На русском](README.ru.md)**
