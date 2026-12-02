🇬🇧 **[English Version / На английском](README.full.md)**

# 📚 Полный список проектов

🔙 **[Ключевые проекты](README.ru.md#-ключевые-проекты)**

## 🚀 Все проекты

| Категория | Проект | Ключевые технологии | Суть и ключевые задачи |
| :--- | :--- | :--- | :--- |
| **LLM и RAG** | [🔤 GlottoLens](#-glottolens-llm-rag-langchain) | Алиса AI (Yandex AI Studio), LangChain, SQLite FTS5 (BM25), эмбеддинги, Streamlit | RAG по трем типологическим базам (Grambank, WALS, Glottolog): на вопрос о грамматике языка, заданный на любом языке, приходит ответ, где каждое утверждение ссылается на запись в базе, а ссылки проверяет код. Гибридный поиск BM25 + эмбеддинги с зарезервированными местами (обошел RRF), ретривер и LCEL-цепочка LangChain; на отложенных вопросах найдены все 32 признака и верны все 23 значения, на втором отложенном наборе (33 новых языка) — 43/44 и 31/32; все 25 ответов — на языке вопроса (10 языков); сравнение пяти LLM. Онлайн-демо, 510+ тестов. |
| **NLP и семантический поиск** | [🧭 TriageLens](#-triagelens-ml-nlp-semantic-search) | Transformers (DistilBERT), Sentence-Transformers, Chroma, BM25, scikit-learn, Streamlit | Классификация типа и поиск дубликатов на 38 тыс. реальных GitHub issues (uv, pandas): векторный поиск (bge-small) находит оригинал в топ-10 для 52–58% дубликатов против 27–33% у BM25; сравнение дообученного DistilBERT, TF-IDF и zero-shot без утечки метки и с разбиением по времени. Онлайн-демо с еженедельным обновлением индекса, 140+ тестов. |
| **NLP-исследование** | [🔎 TopicLens](#-topiclens-ml-nlp-topic-modeling) | scikit-learn, NLTK, Plotly, Streamlit, pytest | Сравнение LDA, NMF и LSA на 20 тыс. аннотаций arXiv (2018–2026): когерентность, разнообразие тем и согласие с реальными категориями, сопоставление тем между моделями венгерским алгоритмом, динамика тем за 8 лет. Онлайн-демо с ежемесячным автообновлением, 280+ тестов. |
| **NLP-пайплайн** | [✈️ Airline Sentiment Analysis](#%EF%B8%8F-airline-sentiment-analysis-pipeline-ml-nlp-fastapi-streamlit) | scikit-learn, PyTorch, Sentence-Transformers, FastAPI, Streamlit, SHAP | TF-IDF против sentence-эмбеддингов × логистическая регрессия против MLP на PyTorch на 5 случайных разбиениях: эмбеддинги дают +2–3 п.п. macro-F1 ценой ~40× задержки. Взвешивание примеров по уверенности разметчиков, SHAP-объяснения, REST API, дашборд для сравнения моделей. Онлайн-демо, 290+ тестов. |
| **LLM-приложение** | [🤖 Video Analytics Bot](#-video-analytics-bot-ai-llm-postgresql) | Aiogram, Ollama (LLM), PostgreSQL, asyncpg | Бот, который переводит вопросы на естественном языке в SQL-запросы для аналитики с помощью локальной LLM (Mistral 7B), промпт-инжиниринга и few-shot примеров. |
| **NLP-исследование** | [🔬 Embedding Visualizer](#-embedding-visualizer-ml-nlp-visualization) | Gensim, scikit-learn, Matplotlib | Интерактивный инструмент для семантического анализа эмбеддингов с визуализацией аналогий через векторные стрелки, проекцией кластеров (PCA/t-SNE) и оценкой качества на Google Analogy Test Set. |
| **NLP-приложение** | [🌍 Polyglot Extractive Summarizer](#-polyglot-extractive-summarizer-nlp-textrank-streamlit) | sumy (TextRank), NLTK, Streamlit, wikipedia-api | Мультиязычный (5 языков) экстрактивный суммаризатор статей Википедии и локальных файлов с гибкой настройкой длины, веб-интерфейсом на Streamlit с демо и CLI. |
| **Backend и API** | [💰 Wallet REST API](#-wallet-rest-api-fastapi-postgresql) | FastAPI, PostgreSQL, Docker, async | Асинхронный API для финансовых операций с гарантией консистентности данных при конкурентных запросах (транзакции, строковые блокировки). |
| **NLP-пайплайн** | [🚫 SMS Spam Detector](#-sms-spam-detector-ml-nlp-cli) | scikit-learn, pandas, CLI | Модульный пайплайн бинарной классификации SMS (наивный Байес и логистическая регрессия) с CLI, структурированным логированием, сохранением артефактов и интерпретацией результатов через матрицу ошибок и облака слов. |
| **Рекомендательная система** | [🎬 Movie Recommendation System](#-movie-recommendation-system-nlp-tf-idf) | scikit-learn, pandas, TF-IDF, Aiogram | Сквозная система рекомендаций на основе текстовых признаков (жанры, актеры) с двумя интерфейсами: Telegram-бот и консольное приложение с визуализацией. |
| **NLP-исследование** | [📊 CountVectorizer Comparison](#-countvectorizer-comparison-project-nlp) | scikit-learn, NLTK, Matplotlib, Seaborn | Систематическое сравнение 5 методов предобработки текста (базовый, удаление стоп-слов, лемматизация, стемминг, простая токенизация) для задачи классификации новостей с использованием CountVectorizer. Включает оценку по точности, скорости и размеру словаря. |
| **NLP-исследование** | [🔑 Text Keyword Extractor](#-text-keyword-extractor-tf-idf-nlp) | scikit-learn, pandas, NLTK | Глубокий анализ TF-IDF: реализация алгоритма с нуля и детальное сравнение (формулы, веса, ранжирование) с библиотечной версией scikit-learn для извлечения ключевых слов из текстов. |
| **ML на табличных данных** | [🔮 Pumpkin Price & Color Forecast](#-pumpkin-price--color-forecast-scikit-learn-pandas-eda) | scikit-learn, pandas, matplotlib, EDA | Две прогнозные модели на данных агрорынка: регрессия для прогноза цены (R² = 0,969) и классификация для определения цвета (F1 = 0,94) с интерпретируемыми результатами. |
| **Backend и API** | [🎗️ Funds Allocation API](#-funds-allocation-api-fastapi) | FastAPI, SQLAlchemy, JWT, Alembic, Pydantic | API для управления благотворительными проектами с автоматическим распределением пожертвований (FIFO), JWT-аутентификацией и полной документацией. |
| **Backend и API** | [🍳 Recipe Network](#-recipe-network-django-rest-framework) | Django, Django REST Framework, Djoser, PostgreSQL, Docker | Веб-приложение для публикации кулинарных рецептов с подписками, избранным и списком покупок. Реализованы бэкенд (API) и контейнеризация. |
| **Backend и API** | [👥 Social Network API](#-social-network-api-django-rest-framework) | Django, Django REST Framework, JWT, SQLite | REST API для социальной сети с постами, комментариями, подписками и группами. Полная аутентификация через JWT. |
| **Backend и API** | [🔗 URL Shortener Service](#-url-shortener-service-flask-rest-api) | Flask, SQLAlchemy, REST API, Alembic | Веб-сервис с REST API для генерации коротких ссылок. Валидация, пользовательские идентификаторы и хранение истории в БД. |

▶️ **Онлайн-демо:** [🔤 GlottoLens](https://glotto-lens.streamlit.app/) · [🧭 TriageLens](https://triage-lens.streamlit.app/) · [🔎 TopicLens](https://topic-lens.streamlit.app/) · [✈️ Airline Sentiment Analysis](https://airline-sentiment-lab.streamlit.app/) · [🌍 Polyglot Extractive Summarizer](https://polyglot-extractive-summarizer.streamlit.app/)

## 📖 Подробное описание проектов

### 🔤 GlottoLens [LLM, RAG, LangChain]

**Генерация, дополненная поиском (RAG), по трем открытым лингвистическим базам — Grambank, WALS и Glottolog: задайте вопрос о грамматике языка на английском, русском или другом языке и получите короткий ответ, в котором каждое утверждение ссылается на запись в базе.** Модель не отвечает из собственных знаний: она получает записанные значения и фрагменты текста, ссылается на них по меткам и прямо говорит, если данных нет; выдуманные метки обнаруживает код. Демо с кликабельными ссылками и доказательствами, на которые опирается ответ.

**✨ Ключевые особенности:**
*   **Ответы со ссылками, проверенными кодом:** Каждое утверждение ведет на конкретную запись WALS (datapoint) или Grambank (valueset); проверка ссылок помечает метки, которых нет в доказательствах; промпт ответа объясняет, что «no value recorded» означает отсутствие данных, а не отсутствие явления в языке.
*   **Поиск с учетом языка:** Шаг переписывания (LLM) переводит бытовые формулировки в терминологию баз («есть ли слово вроде 'the'» → «definite articles») и выделяет язык; поиск языка по названиям Glottolog, кодам ISO и WALS, а также по диалектам — с подстановкой значения диалекта; SQLite FTS5 (BM25) ранжирует признаки, а не документы — это исправило большинство ранних провалов.
*   **Гибридный поиск, проверенный измерениями:** Эмбеддинги Яндекса (256 измерений, в том же файле SQLite) добавляются через зарезервированные места: первые 6 остаются за BM25, 2 получают признаки, которые BM25 пропустил. Reciprocal rank fusion проверен и проиграл (38/41 против 41/41).
*   **Строгая оценка качества:** 41 вопрос для настройки и два отложенных набора (32 и 44 вопроса) о 87 языках; ожидаемые значения берутся из базы, а не пишутся вручную; отложенные наборы закоммичены до первого прогона; каждый отчет записывает git-коммит, релизы данных и хеши промптов, вопросов и кода метрик. На наборе для настройки с гибридным поиском: найдено 41/41 признака, верно 33/33 значения, 8/8 честных ответов без данных, 0 неверных ссылок; на первом отложенном наборе — 32/32 и 23/23; на втором (он написан после построчного разбора кода и прогнан один раз на итоговой конфигурации) — 43/44 и 31/32.
*   **Ограничения без прикрас:** LLM-судья перепроверяет метрики кода, каждое расхождение прочитано вручную; на втором отложенном наборе честность указана как 8/12, а не подогнана: четыре ответа сообщают значение соседнего признака вместо того, чтобы сказать, что у признака из вопроса значения нет.
*   **Ответ на языке вопроса:** Вопрос на испанском о русском однажды получил ответ на русском; теперь код определяет язык вопроса для 12 языков по письменности или служебным словам, а иначе полагается на модель — 25/25 и на вопросах для настройки, и на отложенных вопросах на 10 языках (на вопросах для настройки до исправления было 21/25).
*   **Сравнение моделей-ответчиков:** Пять моделей Yandex AI Studio (Алиса AI, Алиса AI Flash, YandexGPT 5.1 Pro, DeepSeek V4.1 Flash, Qwen3.6) на одних и тех же доказательствах различаются не больше чем на один ответ; рассуждение не изменило ни одного вердикта, но потребовало в 2,5 раза больше выходных токенов.
*   **Инженерия:** Закрепленные релизы CLDF атомарно собираются в одну базу SQLite; кеш на диске и журнал токенов для вызовов LLM; `BaseRetriever` и LCEL-цепочка LangChain отправляют те же промпты, что CLI (это проверяет тест); Streamlit-демо в публичном режиме, где посетители используют свой API-ключ, который нигде не сохраняется; 510+ тестов на небольших синтетических архивах без сети и API-ключа, CI с ruff.

**🛠 Стек технологий:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Yandex AI Studio](https://img.shields.io/badge/Yandex_AI_Studio-5282FF?style=for-the-badge&logo=yandexcloud&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite_FTS5-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/glotto-lens) · [**▶️ Демо**](https://glotto-lens.streamlit.app/)


### 🧭 TriageLens [ML, NLP, Semantic Search]

**Система триажа GitHub issues: определяет тип issue и проверяет, не сообщалось ли о той же проблеме раньше. Построена и проверена на 38 тыс. реальных issues проектов `astral-sh/uv` и `pandas-dev/pandas`.** Сравнивает классические, эмбеддинговые, дообученные и zero-shot классификаторы типа issue, а также поиск дубликатов по ключевым словам, векторный и гибридный. Демо с еженедельным автоматическим обновлением индекса.

**✨ Ключевые особенности:**
*   **Семантический поиск дубликатов:** Каждый дубликат — запрос ко всем более ранним issues. Векторный поиск на `bge-small` находит оригинал в топ-10 для 52% (uv) и 58% (pandas) дубликатов против 27% и 33% у BM25. Кодировщик того же размера, обученный специально для поиска, обходит MiniLM на +7,4–7,6 п.п. recall@10; гибрид RRF с BM25 ухудшает результат; Chroma (HNSW) совпадает с точным поиском в пределах 0,2 п.п.
*   **Честное сравнение классификаторов:** Бейзлайн «доверять форме», TF-IDF + LogReg, замороженные эмбеддинги MiniLM, дообученный DistilBERT (Kaggle T4, взвешивание классов, ранняя остановка) и zero-shot BART-MNLI — на одном разбиении по времени, с 95% бутстрэп-интервалами для accuracy и macro-F1. DistilBERT лучший, на 2–4 п.п. выше TF-IDF; zero-shot на pandas хуже самого частого класса.
*   **Отрицательные результаты без прикрас:** Формы issues уже дают верный тип в 82–92% случаев, и ни одна модель их не превосходит; модели окупаются на issues без формы (+34–42 п.п. точности). Одни и те же эмбеддинги проигрывают в классификации, но выигрывают в поиске: они кодируют тему, а не намерение автора.
*   **Данные без утечек:** Следы форм issues (префиксы заголовков, заголовки разделов, чекбоксы, вывод версий) удаляются; выбранная автором форма хранится в отдельной колонке и никогда не подается модели; разбиение train/validation/test по времени (70/15/15).
*   **Эталон, проверенный вручную:** Пары «дубликат → оригинал» извлекаются из комментариев и событий истории упорядоченными правилами; их точность проверена вручную на стратифицированной выборке (93% uv, 99% pandas) с интервалами Джеффриса по апостериорному распределению.
*   **Надежный сбор данных:** GitHub GraphQL API с докачкой по курсору и обработкой лимитов — вместо пагинации REST, которая молча теряла почти четверть issues pandas.
*   **Демо и автоматизация:** Поисковый индекс публикуется на Hugging Face Hub; еженедельный воркфлоу GitHub Actions догружает новые и измененные issues, перекодирует только изменившиеся тексты, проверяет индекс и публикует его. 140+ тестов без сети и GPU, CI на Python 3.11/3.12, lock-файл для воспроизводимости.

**🛠 Стек технологий:**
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

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/triage-lens) · [**▶️ Демо**](https://triage-lens.streamlit.app/) · [**🤗 Датасет**](https://huggingface.co/datasets/IlyaShaposhnikov/triage-lens-demo)


### 🔎 TopicLens [ML, NLP, Topic Modeling]

**Сравнительное исследование тематического моделирования: LDA, NMF и LSA обучены на одном корпусе из 20 тыс. аннотаций arXiv (2018–2026) и сравниваются по когерентности, разнообразию тем и согласию с реальными категориями — а не по тому, насколько правдоподобно выглядят их топ-слова.** Включает интерактивное приложение на Streamlit и демо, которое само обновляется каждый месяц.

**✨ Ключевые особенности:**
*   **Строгое сравнение моделей:** Когерентность NPMI и UMass (реализована напрямую, без gensim), разнообразие и попарное пересечение тем, согласие с категориями arXiv (NMI, ARI, purity). NMF лидирует по всем метрикам качества (NPMI 0,196, purity 0,816); близкая к случайной purity у LSA разобрана как показательная неудача, а сама LSA используется для поиска похожих документов.
*   **Сопоставление тем между моделями:** Векторы тем сопоставляются венгерским алгоритмом — LDA и NMF независимо нашли одну и ту же структуру (средняя близость 0,68, до 0,91 для отдельных тем).
*   **Динамика тем за 8 лет:** По поквартальным долям тем видно, как доля темы LLM выросла с 4 до 25% корпуса с изломом тренда в 2023 году. Это смещение фокуса исследований, а не рост числа публикаций, и оно подтверждается анализом, не зависящим от моделей.
*   **Решения на основе измерений:** Каждый параметр выбран экспериментально: перебор числа тем с оценкой разброса между случайными запусками (random seed), ограничение словаря, повысившее когерентность и purity, предметные стоп-слова, отобранные по данным, баланс сходимости LDA и времени обучения.
*   **Надежный конвейер данных:** Клиент arXiv API с возобновляемыми чекпоинтами, отдельная обработка HTTP 429 с учетом `Retry-After`, самоинвалидирующийся parquet-кэш; поддержка собственных данных через CSV.
*   **Чистая архитектура:** Единый контракт `TopicModel` для трех алгоритмов, бандл модели, гарантирующий идентичную предобработку при обучении и инференсе, YAML-конфиг с валидацией через pydantic и переопределением из переменных окружения.
*   **Тестирование и автоматизация:** 280+ тестов без обращения к сети, CI на Python 3.11/3.12 с линтером и аудитом зависимостей, а также плановый воркфлоу, который загружает новые месяцы, переобучает модели и обновляет демо только после прохождения тестов.

**🛠 Стек технологий:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-3BB143?style=for-the-badge&logo=python&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/topic-lens) · [**▶️ Демо**](https://topic-lens.streamlit.app/)


### ✈️ Airline Sentiment Analysis Pipeline [ML, NLP, FastAPI, Streamlit]

**Сквозной ML/NLP-пайплайн классификации тональности твитов об авиакомпаниях, в котором TF-IDF и sentence-эмбеддинги сравниваются в связке с логистической регрессией и MLP на PyTorch на пяти случайных разбиениях (random seed).** Включает взвешивание примеров по уверенности разметчиков, объяснимые предсказания, REST API и дашборд для сравнения моделей в виде онлайн-демо.

**✨ Ключевые особенности:**
*   **Воспроизводимое сравнение подходов:** 2 способа представления текста × 2 классификатора на 5 стратифицированных разбиениях (в каждом сиде все четыре конфигурации используют одно и то же разбиение и одни и те же веса). Sentence-эмбеддинги (`all-MiniLM-L6-v2`) превосходят TF-IDF с любым классификатором: macro-F1 0,805 против 0,785 для 3 классов и 0,916 против 0,888 для бинарной задачи — разрыв в два-три стандартных отклонения, стабильный по всем сидам.
*   **Анализ компромиссов, а не просто таблица лидеров:** При хороших признаках MLP ничего не добавляет к логистической регрессии; эмбеддинги стоят ~40× задержки на запрос (≈15 мс против 0,4 мс), требуют torch и модель на 90 МБ и лишают пословных объяснений. Итог: TF-IDF + LogReg остается быстрым и объяснимым вариантом по умолчанию, эмбеддинги — выбор, когда точность важнее задержки.
*   **Взвешивание по уверенности разметчиков:** Вес каждого примера зависит от оценки уверенности разметчика, в том числе при обучении MLP на PyTorch с ранней остановкой.
*   **Защита от утечек на уровне архитектуры:** Векторизатор обучается только на обучающей выборке; очистка текста встроена в векторизатор, поэтому при обучении и инференсе текст обрабатывается одинаково — это закреплено регрессионными тестами на утечку данных и расхождение train/serve.
*   **Объяснимые предсказания:** Топ-слова с наибольшим вкладом по классам и для отдельных предсказаний через веса модели или SHAP (ленивый импорт с запасным вариантом); для моделей на эмбеддингах и MLP автоматически отключаются.
*   **REST API для продакшена:** Сервис на FastAPI, безопасный при конкурентном доступе, с валидацией через Pydantic v2, потокобезопасным обслуживанием модели, CORS и таймаутами; `/health` сообщает, какая модель обслуживается и умеет ли она объяснять, `MODEL_PATH` задает бандл.
*   **Дашборд для сравнения моделей и демо:** Интерфейс на Streamlit переключается между шестью обученными моделями; вкладка *Compare Models* прогоняет один текст через все модели (предсказание, уверенность, задержка) — на смешанном твите модели на TF-IDF отвечают «негатив», а модели на эмбеддингах — «позитив», то есть разделение идет по представлению текста, а не по классификатору. Развернут на Streamlit Community Cloud.
*   **Тестирование и CI:** 290+ юнит- и интеграционных тестов (фейковый sentence-энкодер, поэтому CI не скачивает модели), GitHub Actions на Python 3.10–3.12, аудит безопасности через `pip-audit`, Codecov.

**🛠 Стек технологий:**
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

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/airline-sentiment-analysis) · [**▶️ Демо**](https://airline-sentiment-lab.streamlit.app/)


### 🤖 Video Analytics Bot [AI, LLM, PostgreSQL]

**Интеллектуальный Telegram-бот, преобразующий запросы на естественном языке в аналитические SQL-запросы** к базе данных статистики видео. Использует локальную LLM (Ollama + Mistral 7B) для промпт-инжиниринга и генерации кода.

**✨ Ключевые особенности:**
*   **NLP-интерфейс:** Пользователь задает вопросы на естественном языке («Сколько видео набрало больше 100 тыс. просмотров?»), бот возвращает точный числовой ответ.
*   **Локальная LLM:** Использование модели **Mistral 7B через Ollama** обеспечивает полную конфиденциальность данных, работу офлайн, без лимитов и без оплаты.
*   **Промпт-инжиниринг:** Детальный системный промпт с описанием схемы БД, строгими правилами и few-shot примерами для стабильной генерации SQL-запросов.
*   **Архитектура для продакшена:** Асинхронный бот на **Aiogram 3.7+**, оптимизированная **PostgreSQL** с индексами, пул соединений **asyncpg**.

**🛠 Стек технологий:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Aiogram](https://img.shields.io/badge/Aiogram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-3BB143?style=for-the-badge&logo=ollama&logoColor=white)
![asyncpg](https://img.shields.io/badge/asyncpg-000000?style=for-the-badge&logo=postgresql&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/video_analytics_bot)


### 🔬 Embedding Visualizer [ML, NLP, Visualization]

**Интерактивный исследовательский инструмент для глубокого семантического анализа эмбеддингов (векторных представлений) слов с визуализацией семантических отношений через векторные стрелки.** Разработан с использованием модульной архитектуры для повышения стабильности и удобства сопровождения. Позволяет интуитивно исследовать семантическую структуру моделей Word2Vec и GloVe через визуализацию аналогий с направленными стрелками, визуализацию семантических кластеров и оценку качества моделей.

**✨ Ключевые особенности:**
*   **Визуализация семантических кластеров:** Автоматическое 2D-отображение опорных слов и их ближайших соседей с цветовой кодировкой кластеров с использованием PCA (глобальная структура) и t-SNE (локальные окрестности).
*   **Визуализация аналогий через векторные стрелки:** Уникальные 2D-графики, отображающие семантические отношения как направленные стрелки (`man → king` и `woman → queen`), наглядно демонстрирующие параллелизм в векторной арифметике (`king - man + woman ≈ queen`).
*   **Оптимизированное управление моделями:** Автоматическая загрузка с проверкой целостности, использованием резервных зеркал и бинарным кэшированием для мгновенной загрузки при повторных запусках.
*   **Ленивая загрузка моделей**: Модели загружаются по требованию через менеджер моделей, что улучшает скорость запуска и эффективность использования памяти.
*   **Модульная архитектура**: Разделение ответственностей по слоям `services`, `presentation`, `visualization`, `data` для чистого и тестируемого кода. Централизованная конфигурация и улучшенное логирование.
*   **Оценка качества моделей:** Тестирование на наборе Google Analogy Test Set (19 544 задачи) с разбивкой по семантическим/синтаксическим категориям и анализом покрытия словаря.
*   **Исследование без программирования:** Интуитивная командная оболочка с контекстной справкой и демо-режимом — для глубокого семантического анализа не требуется писать код.

**🛠 Стек технологий:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Gensim](https://img.shields.io/badge/Gensim-3BB143?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/embedding-visualizer)


### 🌍 Polyglot Extractive Summarizer [NLP, TextRank, Streamlit]

**Легкий мультиязычный инструмент экстрактивной суммаризации текстов на основе алгоритма TextRank.** Обрабатывает статьи Википедии (по URL или названию) и локальные `.txt`-файлы, работает через веб-интерфейс и командную строку.

**✨ Ключевые особенности:**
*   **Мультиязычность:** Английский, русский, немецкий, французский и испанский «из коробки»; новый язык добавляется одной записью в словаре и соответствующими ресурсами NLTK.
*   **Два источника данных:** Чистый текст из Википедии через MediaWiki API или загрузка локальных `.txt`-файлов в кодировке UTF-8.
*   **Гибкая настройка длины:** Размер резюме задается абсолютным числом предложений или долей от исходного текста.
*   **Сохранение исходного порядка:** Извлеченные предложения выстраиваются в порядке их следования в тексте, поэтому резюме читается связно.
*   **Два интерфейса:** Интерактивное веб-приложение на Streamlit (развернуто в виде онлайн-демо) и CLI для использования в скриптах.

**🛠 Стек технологий:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![sumy](https://img.shields.io/badge/sumy_%28TextRank%29-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-3BB143?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Wikipedia API](https://img.shields.io/badge/Wikipedia_API-000000?style=for-the-badge&logo=wikipedia&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/polyglot-extractive-summarizer) · [**▶️ Демо**](https://polyglot-extractive-summarizer.streamlit.app/)


### 💰 Wallet REST API [FastAPI, PostgreSQL]

**Асинхронный REST API для управления финансовыми балансами.** Сервис гарантирует консистентность данных при конкурентных операциях пополнения и списания, реализуя паттерн электронного кошелька. *Этот проект показывает, что я умею писать асинхронный бэкенд промышленного уровня, который корректно работает под конкурентной нагрузкой, — это критично для деплоя ML-моделей и обработки большого потока запросов к инференсу.*

**✨ Ключевые особенности:**
*   **Безопасность при конкурентном доступе:** Целостность данных гарантируют транзакции `READ COMMITTED` и строковые блокировки `SELECT ... FOR UPDATE`.
*   **Стек промышленного уровня:** Полный цикл от асинхронного бэкенда до контейнеризации.
*   **Готовый к деплою:** Проект полностью настроен для запуска в Docker с оркестрацией (`docker-compose`).
*   **Полная документация:** Автоматическая генерация интерактивной документации OpenAPI (Swagger) по адресу `/docs`.

**🛠 Стек технологий:**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=python&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-000000?style=for-the-badge&logo=alembic&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/wallet-api)


### 🚫 SMS Spam Detector [ML, NLP, CLI]

**Модульный пайплайн для бинарной классификации SMS с использованием векторизаторов и вероятностных моделей scikit-learn** с интуитивным интерфейсом командной строки.

**✨ Ключевые особенности:**
*   **Гибкий выбор модели**: Поддержка **наивного байесовского классификатора** (быстрый базовый вариант) и **логистической регрессии** (более высокая точность) через аргумент `--model` в CLI.
*   **Адаптивная векторизация**: Переключение между **CountVectorizer** и **TfidfVectorizer** с настраиваемыми n-граммами, максимальным количеством признаков и обработкой стоп-слов.
*   **Полная оценка качества**: Автоматический расчет accuracy, F1, precision, recall и ROC-AUC с экспортом в JSON для отслеживания экспериментов.
*   **Инструменты интерпретируемости**: Визуализация матрицы ошибок через встроенный `ConfusionMatrixDisplay` из sklearn, облака слов для спама и обычных сообщений и просмотр ошибочно классифицированных примеров с вероятностями.
*   **CLI-управляемый пайплайн**: Запуск полного цикла через `python scripts/train.py` с валидацией аргументов через argparse, воспроизводимость через `--random-state` и опциональная генерация графиков.
*   **Промышленные практики**: Структурированное логирование (вывод в консоль и сохранение в файл), корректная обработка ошибок с кодами выхода, сохранение артефактов (модели, метрики, графики) с таймстемпами.
*   **Модульная архитектура**: Четкое разделение ответственности между модулями `data`, `features`, `models`, `evaluation` и `visualization` для поддерживаемого и тестируемого кода.

**🛠 Стек технологий:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/sms-spam-detector)


### 🎬 Movie Recommendation System [NLP, TF-IDF]

**Проект для рекомендации фильмов с двумя интерфейсами: Telegram-бот и консольное приложение.** Система анализирует описания и актерский состав, используя методы обработки естественного языка и машинного обучения.

**✨ Ключевые особенности:**
*   **Два алгоритма:** Рекомендации на основе **жанров и ключевых слов** и **взвешенного актерского состава**.
*   **Два интерфейса:** Удобный **Telegram-бот** и наглядный **консольный интерфейс** с графиками.
*   **Полный цикл:** От предобработки данных (TF-IDF) до Telegram-бота и консольного приложения с графиками.

**🛠 Стек технологий:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Telegram Bot API](https://img.shields.io/badge/Telegram_Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/film-recommendation-tfidf)


### 📊 CountVectorizer Comparison Project [NLP]

**Проект для сравнения эффективности 5 методов предобработки текста** (базовый, удаление стоп-слов, лемматизация, стемминг, простая токенизация) при векторизации через `CountVectorizer` на датасете BBC News. **Разработан с использованием модульной архитектуры** для обеспечения лучшей читаемости и сопровождаемости кода.

**✨ Ключевые особенности:**
*   **Сравнительный анализ:** Прямое сравнение 5 подходов к обработке текста по точности, размеру словаря, времени работы и плотности матрицы.
*   **Глубокий фокус на NLP:** Реализация и оценка лингвистических методов (лемматизация, стемминг).
*   **Четкие выводы:** Выявление оптимального метода, обеспечившего баланс точности и скорости.
*   **Визуализация и подробные отчеты:** Автоматическая генерация сравнительных графиков, таблиц и подробных CSV-отчетов.
*   **Модульная структура**: Код разбит на модули (`methods`, `utils`) по принципу DRY.

**🛠 Стек технологий:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-3BB143?style=for-the-badge&logo=python&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/count-vectorizer)


### 🔑 Text Keyword Extractor [TF-IDF, NLP]

**Исследовательский проект по глубокому анализу алгоритма TF-IDF: реализация с нуля и детальное сравнение с библиотечной реализацией scikit-learn** для задачи извлечения ключевых слов из текстовых документов (датасет BBC News).

**✨ Ключевые особенности:**
*   **TF-IDF с нуля:** Чистая, документированная реализация алгоритма TF-IDF на Python без использования сторонних библиотек для векторного представления.
*   **Сравнительный анализ алгоритмов:** Прямое, пошаговое сравнение результатов и формул собственной реализации (`idf = log(N / df)`) и оптимизированной версии scikit-learn (`idf = log((1 + N) / (1 + df)) + 1` с L2-нормализацией).
*   **Аналитический CLI:** Интерактивный консольный интерфейс для полноценного исследования: поиск документов по словам, извлечение топ-N ключевых слов с весами, сравнение реализаций TF-IDF и анализ случайных документов.
*   **Промышленные практики:** Использование `NLTK` для обработки стоп-слов, пагинация результатов, модульная архитектура и работа с реальным датасетом.

**🛠 Стек технологий:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-3BB143?style=for-the-badge&logo=python&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/text-keyword-extractor)


### 🔮 Pumpkin Price & Color Forecast [scikit-learn, pandas, EDA]

**Две прогнозные модели на данных рынка тыкв в США: регрессия для прогноза цены и классификация для определения цвета с акцентом на интерпретируемость.**

**✨ Ключевые особенности:**
*   **Интерпретируемые регрессионные модели:** От простой линейной (`y = kx + b`) до многомерных полиномиальных моделей с **R² = 0,969**, с понятными формулами и метриками качества (MSE, RMSE).
*   **Высокоточная классификация:** Классификатор на логистической регрессии для прогнозирования цвета тыквы с **F1 = 0,94** и **AUC = 0,975**, включая оптимизацию порога и анализ матрицы ошибок.
*   **EDA-пайплайн:** Автоматизированный разведочный анализ с визуализацией сезонности, корреляций и распределений признаков, сохраняемый в структурированные директории.
*   **Архитектура:** Модульная структура кода (`src/`, `scripts/`, `utils/`), переиспользуемые компоненты и демо-скрипт для запуска полного пайплайна.
*   **Практический фокус на агроэкономике:** Реальный датасет (рынок тыкв США) с практическими выводами о ключевых факторах цены (сорт, регион, упаковка) и значимых признаках, влияющих на цвет.

**🛠 Стек технологий:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/pumpkin-price-color-forecast)


### 🎗️ Funds Allocation API [FastAPI, SQLAlchemy]

**API-приложение для управления благотворительными проектами и автоматического распределения пожертвований.** Реализована система с алгоритмом FIFO (First In, First Out) для справедливого распределения средств между проектами.

**✨ Ключевые особенности:**
*   **Автоматическое распределение пожертвований:** Реализован алгоритм FIFO для распределения входящих пожертвований между открытыми проектами, гарантирующий прозрачность и предсказуемость.
*   **Полноценная система аутентификации:** Использование JWT-токенов для защиты API-эндпоинтов, с поддержкой суперпользователей и ролевой моделью.
*   **Профессиональная структура проекта:** Четкое разделение на модули (API, CRUD, модели, схемы, сервисы) с использованием асинхронного SQLAlchemy 2.0.
*   **Полная документация:** Автоматическая генерация интерактивной документации OpenAPI (Swagger UI и ReDoc) по адресам `/docs` и `/redoc`.
*   **Удобство разработки:** Настроена система миграций через Alembic, конфигурация через переменные окружения, валидация данных через Pydantic.

**🛠 Стек технологий:**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=python&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-000000?style=for-the-badge&logo=alembic&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/funds_allocation_system)


### 🍳 Recipe Network [Django, Django REST Framework]

**Веб-приложение для публикации кулинарных рецептов с подписками, избранным и списком покупок.** В рамках проекта была реализована бэкенд-часть (API), настроена контейнеризация (Docker) и CI/CD.

**✨ Ключевые особенности:**
*   **Полнофункциональный API:** Реализованы все необходимые эндпоинты для регистрации, аутентификации, работы с рецептами, подписками, избранным и списком покупок.
*   **Аутентификация и авторизация:** Использование Djoser для управления пользователями, JWT-токены.
*   **Работа с данными:** Возможность загрузки ингредиентов из JSON-файла, фильтрация по тегам, пагинация.
*   **Готовность к деплою:** Настроена контейнеризация с помощью Docker и Docker Compose, подготовлен CI/CD пайплайн (GitHub Actions) для автоматического развертывания.

**🛠 Стек технологий (Backend):**
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/DRF-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/recipe_network)


### 👥 Social Network API [Django, Django REST Framework]

**REST API для социальной сети с функционалом публикации постов, комментариев, подписок и управления группами.** Предоставляет полный набор эндпоинтов для взаимодействия с платформой, используя современную аутентификацию по JWT-токенам.

**✨ Ключевые особенности:**
*   **Полнофункциональный API для социальной сети:** Реализованы все необходимые CRUD-операции для работы с постами, комментариями, группами и подписками.
*   **Современная аутентификация:** Использование JWT-токенов (Simple JWT) с разделением на access и refresh токены для безопасной работы с API.
*   **Четкая структура эндпоинтов:** RESTful архитектура с логичной иерархией URL (например, `/api/v1/posts/{id}/comments/` для комментариев к конкретному посту).
*   **Полная документация:** Все доступные методы API описаны в README проекта с примерами запросов и ответов, что упрощает интеграцию для сторонних разработчиков.

**🛠 Стек технологий:**
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/DRF-092E20?style=for-the-badge&logo=django&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/social_network_api)


### 🔗 URL Shortener Service [Flask, REST API]

**Веб-сервис для генерации коротких ссылок с полноценным REST API и веб-интерфейсом.** Создает короткие ссылки с автоматически сгенерированными или пользовательскими идентификаторами, проверяет входные данные и хранит историю в БД.

**✨ Ключевые особенности:**
*   **Двойной интерфейс:** Удобный **веб-интерфейс** для ручного создания ссылок и **REST API** для автоматической интеграции с другими сервисами.
*   **Гибкость создания:** Поддерживает и автоматическую генерацию коротких ID (6 символов), и ручной ввод **пользовательских идентификаторов**.
*   **Полный цикл работы с данными:** **Flask-Migrate (Alembic)** управляет миграциями схемы БД и обеспечивает сохранность истории ссылок.
*   **Надежная валидация:** Встроенная проверка корректности исходных URL и пользовательских идентификаторов через **Flask-WTF** и **WTForms**.

**🛠 Стек технологий:**
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=python&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-000000?style=for-the-badge&logo=alembic&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Jinja2](https://img.shields.io/badge/Jinja2-B41717?style=for-the-badge&logo=jinja&logoColor=white)

[**📂 Репозиторий проекта**](https://github.com/IlyaShaposhnikov/shortlink_generator)


🔙 **[Ключевые проекты](README.ru.md#-ключевые-проекты)**

🇬🇧 **[English Version / На английском](README.full.md)**
