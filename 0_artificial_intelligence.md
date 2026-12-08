# AI Engineering Learning Roadmap

A structured roadmap covering software engineering, machine learning, generative AI, LLM application development, and retrieval-augmented generation.

## 01. Programming and Software Engineering

### 1. Python (Core Language)

- **Fundamentals and OOP:** Master core syntax, data structures, and Object-Oriented Programming principles to write clean, modular code.
- **Async Python:** Write non-blocking, concurrent code with `asyncio` to handle I/O-bound tasks efficiently without slowing down the application.
- **Type Hints:** Add static type annotations to improve code readability, catch bugs early, and support modern Python frameworks.
- **Error Handling and Testing:** Use `try`/`except` blocks for graceful failure recovery and write automated unit and integration tests with tools such as `pytest`.

### 2. Backend (Servers and APIs)

- **REST APIs and API Design:** Structure endpoints, HTTP methods, and status codes so client applications can communicate reliably with a server.
- **FastAPI and Pydantic:** Use FastAPI to build high-performance Python web APIs, paired with Pydantic for automatic data validation and parsing based on Python type hints.
- **Authentication:** Secure endpoints and manage user identity using standards such as JWT (JSON Web Tokens) or OAuth2.
- **WebSockets:** Enable real-time, two-way communication between the client and server for live chat or streaming responses.

### 3. Data (Storage and Modeling)

- **SQL and PostgreSQL:** Query and manage structured relational databases with PostgreSQL.
- **Redis:** Implement fast, in-memory data storage for caching, session management, or message brokering.
- **JSON and Data Modeling:** Structure API payloads and design database schemas that accurately represent business logic.

### 4. Dev Engineering (Operations and Deployment)

- **Git and GitHub:** Track code changes, manage branches, and collaborate through version control.
- **Linux and Environment Management:** Navigate the command line, manage dependencies, and isolate project environments with `venv`, `uv`, or Conda.
- **Docker:** Package applications and their dependencies into portable containers so they run consistently across machines.
- **Logging and Cloud Fundamentals:** Monitor application health through structured logs and deploy services to cloud infrastructure such as AWS, GCP, or Azure.

## 02. AI and ML Foundation

### 1. Machine Learning (Classical ML)

- **Supervised and Unsupervised ML:** Know when not to use an expensive LLM. Use lightweight models such as XGBoost or clustering algorithms for tabular predictions, fraud detection, or grouping unlabeled data.
- **Features and Evaluation:** Select the right input signals through feature engineering and measure accuracy with precision, recall, F1-score, or RMSE.
- **Model Serving:** Expose a trained model through an API, connecting it to FastAPI and Docker concepts from Module 01.

### 2. Deep Learning (Neural Networks)

- **Neural Networks, Backpropagation, and Optimizers:** Understand how layers of weights learn from errors using gradient descent and optimizers such as AdamW.
- **PyTorch:** Use the dominant deep-learning framework for loading open-source weights from Hugging Face, running custom inference, or fine-tuning models.
- **GPU Basics:** Understand how VRAM, batch size, and quantization (`FP16`, `INT8`, `INT4`) affect whether a model fits on available hardware and how quickly it runs.

### 3. NLP (Natural Language Processing)

- **Tokenization:** Understand how text is divided into subwords or tokens, because LLM context limits, latency, and API pricing are calculated per token.
- **Embeddings:** Convert text into dense numerical vectors that capture semantic meaning, forming the foundation of RAG and semantic search.
- **Attention and NLP Basics:** Understand how models assign importance to words relative to one another in a sentence.

### 4. Transformers (The Engine Behind Modern LLMs)

- **Self-Attention and Multi-Head Attention:** Understand the mechanism that lets models evaluate all words in a sequence simultaneously to capture context and nuance.
- **Positional Encoding and Encoder/Decoder Architecture:** Learn how transformers track word order and how understanding models such as BERT differ from generative models such as GPT, Claude, and Llama.
- **Pretraining, Fine-Tuning, and Inference:** Understand the full lifecycle: train a base model on large text datasets (pretraining), adapt it to instructions or domains (fine-tuning or LoRA), and run it in production to generate outputs (inference).

## 03. Generative AI and Foundation Models

### 1. LLMs (Large Language Models)

- **GPT, Gemini, and Claude versus Open Models:** Know when to use frontier proprietary APIs for reasoning and speed and when to use open-weight models such as Llama, Qwen, Mistral, or DeepSeek for privacy, custom fine-tuning, or self-hosting.
- **Tokens and Context Window:** Manage input and output token limits, balance cost against latency, and understand how model behavior changes as prompts grow larger, including "lost in the middle" effects.
- **Inference:** Configure generation parameters such as `temperature`, `top_p`, `max_tokens`, and reasoning or thinking budgets, and run inference locally or through cloud engines such as vLLM or Ollama.

### 2. Model Engineering (Adapting and Optimizing Models)

- **API Usage and Model Selection:** Use SDKs reliably by handling rate limits, retries, and fallbacks, and route tasks to model sizes appropriate for their complexity.
- **Quantization:** Compress model weights, for example from 16-bit to 4-bit, so large open models run faster on less expensive GPUs with minimal quality loss.
- **Fine-Tuning and LoRA/PEFT:** Adapt a base model's style, tone, or domain accuracy using Parameter-Efficient Fine-Tuning (PEFT) and Low-Rank Adaptation (LoRA), which update only a small fraction of the model weights.

### 3. Multimodal (Beyond Plain Text)

- **Vision and Documents:** Process images, screenshots, charts, and complex PDFs natively with multimodal models for OCR, invoice parsing, and UI understanding.
- **Audio and Speech:** Build voice-enabled applications with Speech-to-Text (STT), such as Whisper, Text-to-Speech (TTS), or native real-time audio-to-audio models.

### 4. Context Engineering (The Highest-Leverage Skill)

The "Better Context, Better Results" principle reflects the evolution of context engineering beyond prompt tweaking. Modern AI engineering requires architecting everything the model sees at inference time:

- **Prompt Engineering, System Prompts, and Few-Shot Learning:** Define clear roles, constraints, and concrete input-output examples to guide model behavior reliably.
- **Structured Context:** Format inputs cleanly with XML tags, Markdown, or JSON schemas, and enforce structured outputs.
- **Dynamic Context, Selection, and Compression:** Inject only the most relevant user history, tool outputs, or retrieved facts while removing noise to reduce token usage and maintain accuracy.
- **Long-Context Strategies:** Decide whether to place documents directly in a large context window or summarize them, cache prefixes with prompt caching, or index them for retrieval.

## 04. LLM Application Engineering

### Core App Capabilities (01-04)

- **01 and 02. Structured Outputs and JSON Schemas:** Force the LLM to return a strict, predictable data format, validated with Pydantic or JSON Schema, instead of free-form prose.
- **03. Function and Tool Calling:** Give the LLM a set of external functions, such as database queries, weather API calls, or email actions, so it can request real-time data or trigger actions in software.
- **04. Streaming:** Send tokens to the user interface as soon as they are generated through Server-Sent Events or WebSockets instead of waiting for the complete response.

### Production Reliability and Scale (05-11)

- **05. Async Execution:** Run independent LLM calls or tool lookups concurrently with `asyncio` so multi-step workflows do not create bottlenecks.
- **06. Retry and Fallback:** Retry failed API requests with exponential backoff for transient errors and fall back to a backup provider or model when the primary service is unavailable.
- **07. Model Routing:** Dynamically send simple queries to fast, inexpensive models such as Gemini Flash, GPT-4o-mini, or Claude Haiku, and route complex reasoning queries to frontier models.
- **08. Semantic Caching:** Store previous LLM answers in a vector or Redis cache and return an existing answer when a user submits a semantically similar question.
- **09. Rate Limiting:** Protect backend services and API quotas by throttling requests per user or tenant, for example with token-bucket rate limiters in Redis.
- **10. LLM Gateways:** Use a unified proxy layer such as LiteLLM, Portkey, or Cloudflare AI Gateway to manage API keys, enforce rate limits, log usage, and switch providers without rewriting application code.
- **11. Cost Optimization:** Combine prompt caching, concise system prompts, model routing, and token limits to keep unit economics profitable as traffic scales.

## 05. RAG Engineering (Retrieval-Augmented Generation)

### 1. Ingestion (Preparing the Data)

- **Parsing and OCR:** Extract clean text, tables, and structure from PDFs, Word documents, HTML, or scanned images with tools such as Docling, Unstructured, or vision LLMs.
- **Chunking:** Split long documents into smaller, meaningful pieces, such as fixed-size, recursive, or semantic chunks, so each piece fits retrieval constraints and preserves context.
- **Metadata and Indexing:** Attach tags such as date, author, department, or page number to each chunk and store embeddings in an index for fast lookup.

### 2. Retrieval (Finding the Right Information)

- **Embeddings and Vector Databases:** Convert user queries and document chunks into numerical vectors and store them in databases such as Qdrant, Pinecone, Weaviate, Chroma, or PostgreSQL with `pgvector`.
- **Vector and Similarity Search:** Find chunks whose vectors are closest in meaning to the user's question by using cosine similarity or dot product.
- **Metadata Filters:** Narrow results before or during vector lookup, for example by filtering for `year == 2026` or `user_id == 123`.

### 3. Generation (Synthesizing the Answer)

- **Context Building:** Assemble the top retrieved chunks into a structured prompt for the LLM.
- **Grounding and Citations:** Instruct the model to answer strictly from the supplied context, say "I don't know" when the answer is unavailable, and attach verifiable source links or page numbers to each claim.

### 4. Advanced RAG (Production-Grade Accuracy)

Basic vector search often misses exact keywords or retrieves fragmented context. Advanced RAG addresses these limitations:

- **Hybrid Search and Reranking:** Combine semantic vector search with exact keyword search such as BM25, then pass the top 20-50 results through a cross-encoder reranker such as Cohere Rerank or BGE-Reranker to select the top 5.
- **Query Expansion, Rewriting, and Multi-Query RAG:** Use an LLM to clarify vague questions, add synonyms, or generate multiple query variants so relevant documents are not missed.
- **Parent-Child Retrieval:** Search small, precise chunks for high retrieval accuracy, then provide the larger surrounding parent paragraph to the LLM so context is preserved.
- **Graph RAG and Multimodal RAG:** Use knowledge graphs to answer multi-hop relationship questions across documents and retrieve images, charts, or PDF pages directly without losing visual layout.
- **Corrective RAG, Self-RAG, and Agentic RAG:** Add feedback loops that grade retrieved chunks for relevance, trigger web searches or re-queries when context is weak, and let an AI agent decide when and how to search iteratively.
