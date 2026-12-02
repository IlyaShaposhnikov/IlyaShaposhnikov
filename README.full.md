🇷🇺 **[Russian Version / На русском](README.full.ru.md)**

# 📚 Full Project List

🔙 **[Key Projects](README.md#-key-projects)**

## 🚀 All Projects

| Category | Project | Key Technologies | Core Concept & Challenges |
| :--- | :--- | :--- | :--- |
| **LLM & RAG** | [🔤 GlottoLens](#-glottolens-llm-rag-langchain) | Alice AI (Yandex AI Studio), LangChain, SQLite FTS5 (BM25), embeddings, Streamlit | RAG over three typological databases (Grambank, WALS, Glottolog): ask about a language's grammar in any language and get an answer where every statement cites a database record, with citations checked by code. Hybrid BM25 + embeddings retrieval with reserved slots (beat RRF), LangChain retriever and LCEL chain; on held-out questions 32/32 features found and 23/23 values right, on a second held-out set (33 new languages) 43/44 and 31/32; 25/25 answers in the question's language across 10 languages; 5 LLMs compared. Live demo, 510+ tests. |
| **NLP & Semantic Search** | [🧭 TriageLens](#-triagelens-ml-nlp-semantic-search) | Transformers (DistilBERT), Sentence-Transformers, Chroma, BM25, scikit-learn, Streamlit | Issue-type classification and duplicate search on 38K live GitHub issues (uv, pandas): dense retrieval (bge-small) finds the original in the top 10 for 52–58% of duplicates vs 27–33% for BM25; fine-tuned DistilBERT vs TF-IDF vs zero-shot with leakage removal and a time-based split. Live demo with weekly index refresh, 140+ tests. |
| **NLP Research** | [🔎 TopicLens](#-topiclens-ml-nlp-topic-modeling) | scikit-learn, NLTK, Plotly, Streamlit, pytest | Comparative study of LDA, NMF and LSA on 20K arXiv abstracts (2018–2026): coherence, topic diversity and agreement with real categories, Hungarian topic matching across models, 8-year topic dynamics. Live demo with monthly auto-refresh, 280+ tests. |
| **NLP Pipeline** | [✈️ Airline Sentiment Analysis](#%EF%B8%8F-airline-sentiment-analysis-pipeline-ml-nlp-fastapi-streamlit) | scikit-learn, PyTorch, Sentence-Transformers, FastAPI, Streamlit, SHAP | TF-IDF vs sentence embeddings × logistic regression vs PyTorch MLP over 5 seeds: embeddings add +2–3 pp macro-F1 at ~40× latency. Confidence-weighted training, SHAP explanations, REST API, multi-model dashboard. Live demo, 290+ tests. |
| **LLM Application** | [🤖 Video Analytics Bot](#-video-analytics-bot-ai-llm-postgresql) | Aiogram, Ollama (LLM), PostgreSQL, asyncpg | NLP-powered bot: transforms natural language queries into SQL analytics using a local LLM (Mistral 7B) with prompt engineering and few-shot examples. |
| **NLP Research** | [🔬 Embedding Visualizer](#-embedding-visualizer-ml-nlp-visualization) | Gensim, scikit-learn, Matplotlib | Interactive toolkit for semantic analysis of word embeddings with vector-arrow analogy visualization, PCA/t-SNE cluster projection, and Google Analogy Test Set evaluation. |
| **NLP Application** | [🌍 Polyglot Extractive Summarizer](#-polyglot-extractive-summarizer-nlp-textrank-streamlit) | sumy (TextRank), NLTK, Streamlit, wikipedia-api | Multilingual (5 languages) extractive summarizer for Wikipedia articles and local files with flexible length control, Streamlit web UI with live demo, and CLI. |
| **Backend & API** | [💰 Wallet REST API](#-wallet-rest-api-fastapi-postgresql) | FastAPI, PostgreSQL, Docker, async | Asynchronous API for financial operations with guaranteed data consistency under concurrent requests (transactions, row-level locks). |
| **NLP Pipeline** | [🚫 SMS Spam Detector](#-sms-spam-detector-ml-nlp-cli) | scikit-learn, pandas, CLI | Modular pipeline for binary SMS classification using Naive Bayes/Logistic Regression, featuring CLI interface, structured logging, artifact persistence, and interpretability via confusion matrices and word clouds. |
| **Recommender System** | [🎬 Movie Recommendation System](#-movie-recommendation-system-nlp-tf-idf) | scikit-learn, pandas, TF-IDF, Aiogram | End-to-end recommendation engine based on textual features (genres, cast) with dual interfaces: Telegram bot and console app with visualization. |
| **NLP Research** | [📊 CountVectorizer Comparison](#-countvectorizer-comparison-project-nlp) | scikit-learn, NLTK, Matplotlib, Seaborn | Comprehensive comparative analysis of 5 text preprocessing methods (basic, stop-word removal, lemmatization, stemming, simple tokenization) for news classification using CountVectorizer. Includes evaluation by accuracy, speed, and vocabulary size. |
| **NLP Research** | [🔑 Text Keyword Extractor](#-text-keyword-extractor-tf-idf-nlp) | scikit-learn, pandas, NLTK | In-depth TF-IDF analysis: from-scratch algorithm implementation with detailed comparison (formulas, weights, ranking) against scikit-learn's version for keyword extraction. |
| **Tabular ML** | [🔮 Pumpkin Price & Color Forecast](#-pumpkin-price--color-forecast-scikit-learn-pandas-eda) | scikit-learn, pandas, matplotlib, EDA | Dual predictive models for agricultural economics: regression for price forecasting (R² = 0.969) and classification for color prediction (F1 = 0.94) with interpretable outputs. |
| **Backend & API** | [🎗️ Funds Allocation API](#-funds-allocation-api-fastapi) | FastAPI, SQLAlchemy, JWT, Alembic, Pydantic | API for managing charitable projects with automatic donation distribution (FIFO), JWT authentication, and comprehensive documentation. |
| **Backend & API** | [🍳 Recipe Network](#-recipe-network-django-rest-framework) | Django, Django REST Framework, Djoser, PostgreSQL, Docker | Web application for publishing cooking recipes with subscriptions, favorites, and shopping lists. Backend (API) and containerization implemented. |
| **Backend & API** | [👥 Social Network API](#-social-network-api-django-rest-framework) | Django, Django REST Framework, JWT, SQLite | REST API for a social network with posts, comments, subscriptions, and groups. Full JWT-based authentication. |
| **Backend & API** | [🔗 URL Shortener Service](#-url-shortener-service-flask-rest-api) | Flask, SQLAlchemy, REST API, Alembic | Web service with REST API for generating short URLs. Features validation, custom identifier support, and history tracking in a database. |

▶️ **Live Demos:** [🔤 GlottoLens](https://glotto-lens.streamlit.app/) · [🧭 TriageLens](https://triage-lens.streamlit.app/) · [🔎 TopicLens](https://topic-lens.streamlit.app/) · [✈️ Airline Sentiment Analysis](https://airline-sentiment-lab.streamlit.app/) · [🌍 Polyglot Extractive Summarizer](https://polyglot-extractive-summarizer.streamlit.app/)

## 📖 Project Details

### 🔤 GlottoLens [LLM, RAG, LangChain]

**Retrieval-augmented generation over three open linguistic databases — Grambank, WALS and Glottolog: ask about the grammar of a language, in English or another language, and get a short answer in which every statement cites a database record.** The model never answers from its own knowledge: it gets the recorded values and passages, cites them by label and says so when the data is missing; invented labels are detected in code. Live demo with clickable citations and the evidence behind each answer.

**✨ Key Features:**
*   **Cited Answers, Verified in Code:** Every statement links to an exact WALS datapoint or Grambank valueset; a citation check flags labels that are not in the evidence; the answer prompt treats "no value recorded" as missing data, not as absence of the feature.
*   **Language-Aware Retrieval:** An LLM rewrite step maps everyday wording to database terminology ("is there a word like 'the'" → "definite articles") and extracts the language; lookup over Glottolog names, ISO and WALS codes and dialects, with dialect fallback; SQLite FTS5 (BM25) ranks features rather than documents, which fixed most early failures.
*   **Hybrid Search, Measured:** Yandex embeddings (256 dimensions, stored in the same SQLite file) join through reserved slots: BM25 keeps the first 6 places, vectors get 2 for features BM25 missed. Reciprocal rank fusion was tested and lost (38/41 vs 41/41).
*   **Rigorous Evaluation:** 41 tuning questions and two held-out sets (32 and 44 questions) about 87 languages; expected values are read from the database, never written by hand; held-out sets committed before their first run; every report records the git commit, data releases and hashes of prompts, questions and metric code. Tuning set with hybrid search: 41/41 features found, 33/33 values cited correctly, 8/8 honest no-data answers, 0 invalid citations; first held-out set: 32/32 and 23/23; second, written after a line-by-line code review and run once on the final configuration: 43/44 and 31/32.
*   **Honest Limits:** An LLM judge cross-checks the code-based metrics and every disagreement is read by hand; on the second held-out set honesty is reported as 8/12 instead of being tuned away: four answers report a neighbouring feature instead of saying that the one asked about has no value.
*   **Answers in the Question's Language:** A Spanish question about Russian once got a Russian answer; code now detects the question's language for 12 languages by script or function words and falls back to the model — 25/25 on both the tuning and the held-out questions in 10 languages (21/25 on the tuning ones before the fix).
*   **Answer Model Comparison:** Five Yandex AI Studio models (Alice AI, Alice AI Flash, YandexGPT 5.1 Pro, DeepSeek V4.1 Flash, Qwen3.6) on identical evidence land within one answer of each other; reasoning changed no verdict at 2.5× the output tokens.
*   **Engineering:** Pinned CLDF releases built atomically into one SQLite database; disk cache and token log for LLM calls; LangChain `BaseRetriever` and LCEL chain that send the same prompts as the CLI (checked by a test); Streamlit demo in public mode where visitors use their own API key, which is never stored; 510+ network-free tests on small synthetic archives, CI with ruff.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Yandex AI Studio](https://img.shields.io/badge/Yandex_AI_Studio-5282FF?style=for-the-badge&logo=yandexcloud&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite_FTS5-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/glotto-lens) · [**▶️ Live Demo**](https://glotto-lens.streamlit.app/)


### 🧭 TriageLens [ML, NLP, Semantic Search]

**Triage for GitHub issues — what kind of issue is this, and has it been reported before? — built and evaluated on 38K live issues from `astral-sh/uv` and `pandas-dev/pandas`.** Compares classical, embedding-based, fine-tuned and zero-shot classifiers for issue type, and keyword, dense and hybrid retrieval for duplicate search, with a live demo whose index refreshes itself every week.

**✨ Key Features:**
*   **Semantic Duplicate Search:** Each duplicate queries all earlier issues. Dense retrieval with `bge-small` puts the original in the top 10 for 52% (uv) and 58% (pandas) of duplicates, against 27% and 33% for BM25. A retrieval-trained encoder beats MiniLM of the same size by +7.4–7.6 pp recall@10; hybrid RRF with BM25 hurts; Chroma (HNSW) matches exact search within 0.2 pp.
*   **Fairly Scored Classifier Comparison:** Trust-the-form baseline, TF-IDF + LogReg, frozen MiniLM embeddings, fine-tuned DistilBERT (Kaggle T4, class-weighted loss, early stopping) and zero-shot BART-MNLI, all on one time-based split with bootstrap 95% intervals for accuracy and macro-F1. DistilBERT is best, 2–4 pp above TF-IDF; zero-shot falls below the majority class on pandas.
*   **Honest Negative Results:** Issue forms already pick the right type 82–92% of the time and no model beats them; models pay off on issues filed without a form (+34–42 pp accuracy). The same embeddings lose at classification but win at retrieval: they encode the topic, not the author's intent.
*   **Leak-Free Data:** Label traces left by issue forms (title prefixes, section headings, checkboxes, version dumps) are removed; the author's chosen form is kept in a separate column that is never a model input; train/validation/test split by time (70/15/15).
*   **Hand-Validated Ground Truth:** "Duplicate → original" pairs mined from comments and timeline events by ordered rules; precision checked by hand on a stratified sample (93% uv, 99% pandas) with Jeffreys-posterior intervals.
*   **Resilient Data Collection:** GitHub GraphQL API with resumable cursors and rate-limit handling, replacing REST pagination that silently lost almost a quarter of pandas issues.
*   **Live Demo & Automation:** Search index published to Hugging Face Hub; a weekly GitHub Actions workflow fetches new and changed issues, re-encodes only changed texts, smoke-tests the index and publishes it. 140+ tests with no network or GPU, CI on Python 3.11/3.12, pinned lock file for reproducibility.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Sentence-Transformers](https://img.shields.io/badge/Sentence--Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Chroma](https://img.shields.io/badge/Chroma-FF6446?style=for-the-badge&logo=python&logoColor=white)
![Hugging Face Hub](https://img.shields.io/badge/Hugging_Face_Hub-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/triage-lens) · [**▶️ Live Demo**](https://triage-lens.streamlit.app/) · [**🤗 Dataset**](https://huggingface.co/datasets/IlyaShaposhnikov/triage-lens-demo)


### 🔎 TopicLens [ML, NLP, Topic Modeling]

**Comparative topic-modeling study: LDA, NMF and LSA fitted on the same corpus of 20K arXiv abstracts (2018–2026) and compared on coherence, topic diversity and agreement with real category labels — not on how plausible their top words look.** Comes with an interactive Streamlit app and a live demo that refreshes itself every month.

**✨ Key Features:**
*   **Rigorous Model Comparison:** NPMI and UMass coherence (implemented directly, without gensim), topic diversity, pairwise overlap, and agreement with arXiv categories (NMI, ARI, purity). NMF wins every quality metric (NPMI 0.196, purity 0.816); LSA's near-random purity is analyzed as an informative failure, and LSA is repurposed as a similarity search engine.
*   **Cross-Model Topic Matching:** Topic vectors matched with the Hungarian algorithm — LDA and NMF independently recovered the same structure (mean similarity 0.68, up to 0.91 for individual topics).
*   **Topic Dynamics over 8 Years:** Quarterly topic shares show the LLM topic growing from 4% to 25% of the corpus with a break in 2023 — a shift in research focus, not in volume, confirmed independently of the models.
*   **Measurement-Driven Decisions:** Every parameter chosen by experiment: topic-count sweep with seed-noise estimation, vocabulary capping that improved coherence and purity, data-driven domain stopwords, LDA convergence vs. fit-time trade-off.
*   **Resilient Data Pipeline:** arXiv API client with resumable checkpoints, dedicated HTTP 429 handling with `Retry-After`, self-invalidating parquet cache; bring your own data via CSV.
*   **Clean Architecture:** One `TopicModel` contract for three algorithms, a model bundle that keeps training and inference preprocessing identical, pydantic-validated YAML config with environment overrides.
*   **Testing & Automation:** 280+ network-free tests, CI on Python 3.11/3.12 with linting and dependency audit, and a scheduled workflow that fetches new months, retrains and updates the demo only after the tests pass.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-3BB143?style=for-the-badge&logo=python&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/topic-lens) · [**▶️ Live Demo**](https://topic-lens.streamlit.app/)


### ✈️ Airline Sentiment Analysis Pipeline [ML, NLP, FastAPI, Streamlit]

**End-to-end ML/NLP pipeline for airline tweet sentiment that compares TF-IDF and sentence embeddings with logistic regression and a PyTorch MLP over five seeds** — with confidence-aware training, explainable predictions, a REST API, and a multi-model dashboard running as a live demo.

**✨ Key Features:**
*   **Reproducible Approach Comparison:** 2 feature extractors × 2 classifiers on 5 stratified splits (each seed shares one split and the same confidence weights across all four configurations). Sentence embeddings (`all-MiniLM-L6-v2`) beat TF-IDF with either classifier: macro-F1 0.805 vs 0.785 for 3 classes and 0.916 vs 0.888 for binary — two to three standard deviations, consistent across seeds.
*   **Trade-off Analysis, Not Just a Leaderboard:** The MLP adds nothing over logistic regression once features are good; embeddings cost ~40× latency per request (≈15 ms vs 0.4 ms), need torch plus a 90 MB model, and lose word-level explanations. Result: TF-IDF + LogReg stays the fast, explainable default; embeddings are the pick when accuracy outweighs latency.
*   **Confidence-Aware Training:** Sample weights from annotator confidence scores, also in the PyTorch MLP with early stopping.
*   **Leak-Free by Design:** Vectorizer fitted on the training split only; text cleaning lives inside the vectorizer, so training and inference process text identically — guarded by regression tests for data leakage and train/serve skew.
*   **Explainable Predictions:** Top contributing words per class and per prediction via model weights or SHAP (lazy import with fallback); automatically disabled for embedding and MLP models.
*   **Production REST API:** Async-safe FastAPI service with Pydantic v2 validation, thread-safe model serving, CORS and timeouts; `/health` reports the served model and whether it can explain, `MODEL_PATH` selects the bundle.
*   **Multi-Model Dashboard & Live Demo:** Streamlit UI switches between six trained models; the *Compare Models* tab runs one text through all of them (prediction, confidence, latency) — on a mixed tweet, TF-IDF models answer negative and embedding models positive, so the split follows the representation, not the classifier. Hosted on Streamlit Community Cloud.
*   **Testing & CI:** 290+ unit and integration tests (a fake sentence encoder, so CI downloads no models), GitHub Actions on Python 3.10–3.12, `pip-audit` security checks, Codecov.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Sentence-Transformers](https://img.shields.io/badge/Sentence--Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![SHAP](https://img.shields.io/badge/SHAP-FF8C00?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-3BB143?style=for-the-badge&logo=python&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/airline-sentiment-analysis) · [**▶️ Live Demo**](https://airline-sentiment-lab.streamlit.app/)


### 🤖 Video Analytics Bot [AI, LLM, PostgreSQL]

**Intelligent Telegram bot converting natural language queries into analytical SQL queries** for a video statistics database. Uses a local LLM (Ollama + Mistral 7B) for prompt engineering and code generation.

**✨ Key Features:**
*   **NLP Interface:** Users ask questions in natural language ("How many videos have >100K views?"), the bot returns a precise numerical answer.
*   **Local LLM:** **Mistral 7B model via Ollama** ensures complete data privacy, offline operation, and no limits/fees.
*   **Prompt Engineering:** Detailed system prompt with database schema description, strict rules, and few-shot examples for stable SQL query generation.
*   **Production Architecture:** Asynchronous bot on **Aiogram 3.7+**, optimized **PostgreSQL** with indexes, connection pooling via **asyncpg**.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Aiogram](https://img.shields.io/badge/Aiogram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-3BB143?style=for-the-badge&logo=ollama&logoColor=white)
![asyncpg](https://img.shields.io/badge/asyncpg-000000?style=for-the-badge&logo=postgresql&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/video_analytics_bot)


### 🔬 Embedding Visualizer [ML, NLP, Visualization]

**Interactive research toolkit for deep semantic analysis of word embeddings with vector-arrow visualizations of semantic relationships.** Built with a robust, modular architecture for enhanced stability and maintainability. Enables intuitive exploration of semantic structure in Word2Vec and GloVe models through analogy visualization with directional arrows, semantic cluster projection, and quality evaluation.

**✨ Key Features:**
*   **Semantic Cluster Projection:** Automatic 2D mapping of seed words and their nearest neighbors with color-coded clusters using PCA (global structure) and t-SNE (local neighborhoods).
*   **Vector-Arrow Analogy Visualization:** Unique 2D plots showing semantic relationships as directional arrows (`man → king` and `woman → queen`), visually demonstrating parallelism in vector arithmetic (`king - man + woman ≈ queen`).
*   **Smart Model Management:** Automatic download with integrity checks, mirror fallback, and binary caching for instant subsequent loads.
*   **Lazy Model Loading**: Models load on demand via Model Manager, improving startup speed and memory efficiency.
*   **Robust Modular Architecture**: Separated concerns across `services`, `presentation`, `visualization`, and `data` layers for clean, testable code. Centralized configuration and enhanced logging.
*   **Quality Evaluation:** Testing on Google Analogy Test Set (19,544 questions) with accuracy breakdown by semantic/syntactic categories and vocabulary coverage analysis.
*   **Zero-Code Exploration:** Intuitive command-line interface with contextual help, demo mode, and persistent session — no programming required for deep semantic analysis.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Gensim](https://img.shields.io/badge/Gensim-3BB143?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/embedding-visualizer)


### 🌍 Polyglot Extractive Summarizer [NLP, TextRank, Streamlit]

**Lightweight multilingual extractive summarization tool powered by the TextRank algorithm.** Summarizes Wikipedia articles (by URL or title) and local `.txt` files, with a web UI and a command-line interface.

**✨ Key Features:**
*   **Multilingual Support:** English, Russian, German, French and Spanish out of the box; a new language is added via a single mapping plus the matching NLTK resources.
*   **Dual Input Sources:** Clean plain text fetched from Wikipedia via the MediaWiki API, or uploaded UTF-8 `.txt` files.
*   **Flexible Length Control:** Summary size set as an absolute number of sentences or as a share of the original text.
*   **Original Order Preservation:** Extracted sentences are restored to their source order, so the summary reads naturally.
*   **Dual Interface:** Interactive Streamlit web app (deployed as a live demo) and a CLI for scripted use.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![sumy](https://img.shields.io/badge/sumy_%28TextRank%29-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-3BB143?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Wikipedia API](https://img.shields.io/badge/Wikipedia_API-000000?style=for-the-badge&logo=wikipedia&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/polyglot-extractive-summarizer) · [**▶️ Live Demo**](https://polyglot-extractive-summarizer.streamlit.app/)


### 💰 Wallet REST API [FastAPI, PostgreSQL]

**Asynchronous REST API for managing financial balances.** The service ensures data consistency during concurrent deposit/withdrawal operations, implementing an e-wallet pattern. *This project demonstrates my ability to write production-grade, concurrent backend code — essential for deploying ML models at scale and handling high-throughput inference workloads.*

**✨ Key Features:**
*   **Concurrency Safety:** Guarantees data integrity through `READ COMMITTED` transactions and `SELECT ... FOR UPDATE` row-level locks.
*   **Production-Grade Stack:** Full cycle from asynchronous backend to containerization.
*   **Deployment Ready:** Fully configured for Docker with orchestration (`docker-compose`).
*   **Comprehensive Documentation:** Auto-generated interactive OpenAPI (Swagger) documentation at `/docs`.

**🛠 Tech Stack:**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=python&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-000000?style=for-the-badge&logo=alembic&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/wallet-api)


### 🚫 SMS Spam Detector [ML, NLP, CLI]

**Modular pipeline for binary SMS classification using scikit-learn vectorizers and probabilistic models** with an intuitive command-line interface.

**✨ Key Features:**
*   **Flexible Model Selection**: Support for **Naive Bayes** (fast baseline) and **Logistic Regression** (higher accuracy) via `--model` CLI argument.
*   **Adaptive Vectorization**: Switch between **CountVectorizer** and **TfidfVectorizer** with configurable n-grams, max features, and stop-word handling.
*   **Comprehensive Evaluation**: Automated calculation of accuracy, F1, precision, recall, and ROC-AUC with JSON export for experiment tracking.
*   **Interpretability Tools**: Confusion matrix visualization via sklearn's `ConfusionMatrixDisplay`, word clouds for spam/ham analysis, and misclassification inspection with probability scores.
*   **CLI-Driven Workflow**: Full pipeline execution via `python scripts/train.py` with argparse validation, reproducibility via `--random-state`, and optional plot generation.
*   **Production Patterns**: Structured logging to console + file, graceful error handling with exit codes, and artifact persistence (models, metrics, plots) with timestamps.
*   **Modular Architecture**: Clean separation of concerns across `data`, `features`, `models`, `evaluation`, and `visualization` modules for maintainable, testable code.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/sms-spam-detector)


### 🎬 Movie Recommendation System [NLP, TF-IDF]

**Film recommendation engine with dual UI: Telegram bot and console application.** The system analyzes descriptions and cast using NLP and ML techniques.

**✨ Key Features:**
*   **Two Algorithms:** Recommendations based on **genres/keywords** and **weighted cast analysis**.
*   **Two Interfaces:** Convenient **Telegram bot** and a visual **console interface** with charts.
*   **End-to-End Pipeline:** From data preprocessing (TF-IDF) to a Telegram bot and a console app with charts.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Telegram Bot API](https://img.shields.io/badge/Telegram_Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/film-recommendation-tfidf)


### 📊 CountVectorizer Comparison Project [NLP]

**Research project comparing the effectiveness of 5 text preprocessing methods** (basic, stop-word removal, lemmatization, stemming, simple tokenization) when vectorizing with `CountVectorizer` on the BBC News dataset. **Built with a modular architecture** for enhanced readability and maintainability.

**✨ Key Features:**
*   **Comparative Analysis:** Direct comparison of 5 text processing approaches by accuracy, vocabulary size, execution time, and matrix density.
*   **Deep NLP Focus:** Implementation and evaluation of linguistic methods (lemmatization, stemming).
*   **Clear Conclusions:** Identification of the optimal method that achieved a balance of accuracy and speed.
*   **Full Visualization & Reporting:** Auto-generated comparative charts, tables, and detailed CSV reports.
*   **Modular Design**: Code structured into dedicated modules (`methods`, `utils`) following DRY principles.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-3BB143?style=for-the-badge&logo=python&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/count-vectorizer)


### 🔑 Text Keyword Extractor [TF-IDF, NLP]

**Research project conducting in-depth analysis of the TF-IDF algorithm: from-scratch implementation with detailed comparison against scikit-learn's version** for extracting keywords from text documents (BBC News dataset).

**✨ Key Features:**
*   **TF-IDF from Zero:** Clean, documented pure-Python implementation without using third-party libraries for vector representation.
*   **Algorithm Comparison:** Step-by-step comparison of manual TF-IDF (`idf = log(N / df)`) vs. scikit-learn's optimized TF-IDF (`idf = log((1 + N) / (1 + df)) + 1` with L2 normalization).
*   **Analytical CLI:** Interactive console interface for comprehensive exploration: document search by terms, top-N keyword extraction with weights, TF-IDF comparison, and random document analysis.
*   **Industry Practices:** `NLTK` for stop-word processing, result pagination, modular architecture, and real-world dataset usage.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-3BB143?style=for-the-badge&logo=python&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/text-keyword-extractor)


### 🔮 Pumpkin Price & Color Forecast [scikit-learn, pandas, EDA]

**Dual predictive modeling project for US agricultural market data: regression for pumpkin price forecasting and classification for color prediction, with emphasis on interpretability.**

**✨ Key Features:**
*   **Interpretable Regression Models:** From simple linear (`y = kx + b`) to multivariate polynomial models achieving **R² = 0.969**, with clear formulas and performance metrics (MSE, RMSE).
*   **High-Accuracy Classification:** Logistic regression classifier predicting pumpkin color with **F1 = 0.94** and **AUC = 0.975**, including threshold optimization and confusion matrix analysis.
*   **Comprehensive EDA Pipeline:** Automated exploratory analysis with visualizations of seasonality, correlations, and feature distributions saved to structured output directories.
*   **Architecture:** Modular code structure (`src/`, `scripts/`, `utils/`), reusable components, and demo script for end-to-end pipeline execution.
*   **Practical Agricultural Economics Focus:** Real-world dataset (US pumpkin market) with actionable insights on price drivers (variety, location, packaging) and color predictors.

**🛠 Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/pumpkin-price-color-forecast)


### 🎗️ Funds Allocation API [FastAPI, SQLAlchemy]

**An API application for managing charitable projects and automatically distributing donations.** The system implements a FIFO (First In, First Out) algorithm for fair distribution of funds among projects.

**✨ Key Features:**
*   **Automatic Donation Distribution:** Implemented FIFO algorithm for distributing incoming donations among open projects, ensuring transparency and predictability.
*   **Comprehensive Authentication System:** Using JWT tokens to protect API endpoints, with support for superusers and a role model.
*   **Professional Project Structure:** Clear separation into modules (API, CRUD, models, schemas, services) using asynchronous SQLAlchemy 2.0.
*   **Full Documentation:** Auto-generated interactive OpenAPI documentation (Swagger UI and ReDoc) at `/docs` and `/redoc`.
*   **Development Ready:** Configured migration system via Alembic, configuration via environment variables, data validation via Pydantic.

**🛠 Tech Stack:**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=python&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-000000?style=for-the-badge&logo=alembic&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/funds_allocation_system)


### 🍳 Recipe Network [Django, Django REST Framework]

**A web application for publishing cooking recipes with subscriptions, favorites, and shopping lists.** The project involved implementing the backend (API), containerization (Docker), and CI/CD setup.

**✨ Key Features:**
*   **Full-Featured API:** All necessary endpoints implemented for registration, authentication, working with recipes, subscriptions, favorites, and shopping lists.
*   **Authentication & Authorization:** Using Djoser for user management, JWT tokens.
*   **Data Management:** Ability to load ingredients from a JSON file, filtering by tags, pagination.
*   **Deployment Ready:** Configured containerization with Docker and Docker Compose, prepared a CI/CD pipeline (GitHub Actions) for automatic deployment.

**🛠 Tech Stack (Backend):**
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/DRF-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/recipe_network)


### 👥 Social Network API [Django, Django REST Framework]

**A REST API for a social network with functionality for publishing posts, comments, subscriptions, and group management.** Provides a complete set of endpoints for interacting with the platform, using modern JWT token authentication.

**✨ Key Features:**
*   **Full-Featured Social Network API:** All necessary CRUD operations implemented for working with posts, comments, groups, and subscriptions.
*   **Modern Authentication:** Using JWT tokens (Simple JWT) with separation of access and refresh tokens for secure API interaction.
*   **Clear Endpoint Structure:** RESTful architecture with logical URL hierarchy (e.g., `/api/v1/posts/{id}/comments/` for comments on a specific post).
*   **Comprehensive Documentation:** All available API methods are described in the project README with request and response examples, simplifying integration for third-party developers.

**🛠 Tech Stack:**
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/DRF-092E20?style=for-the-badge&logo=django&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/social_network_api)


### 🔗 URL Shortener Service [Flask, REST API]

**Web service for generating short URLs with a full-featured REST API and web interface.** Supports both auto-generated short links and custom identifiers, with validation and storage in a database.

**✨ Key Features:**
*   **Dual Interface:** User-friendly **web interface** for manual link creation and **REST API** for automated integration with other services.
*   **Creation Flexibility:** Both auto-generated short IDs (6 characters) and **custom short identifiers**.
*   **Full Data Lifecycle:** **Flask-Migrate (Alembic)** for database schema versioning, ensuring reliable storage of link history.
*   **Robust Validation:** Built-in validation of source URLs and custom identifiers via **Flask-WTF** and **WTForms**.

**🛠 Tech Stack:**
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=python&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-000000?style=for-the-badge&logo=alembic&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Jinja2](https://img.shields.io/badge/Jinja2-B41717?style=for-the-badge&logo=jinja&logoColor=white)

[**📂 Project Repository**](https://github.com/IlyaShaposhnikov/shortlink_generator)

🔙 **[Key Projects](README.md#-key-projects)**

🇷🇺 **[Russian Version / На русском](README.full.ru.md)**
