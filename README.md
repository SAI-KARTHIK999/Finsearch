# FinSearch — Financial RAG Search Engine

FinSearch is an AI-powered financial document search application. It allows users to ask questions in natural language and retrieve relevant information from financial reports. The system combines document processing, semantic search, keyword search, result ranking, and large language model (LLM) response generation.

## Key Features

- **Financial document ingestion:** Upload and process financial reports and text-based documents.
- **Context-aware chunking:** Split documents into smaller sections while retaining headings and table context.
- **Semantic search:** Convert document sections and user queries into embeddings to find meaning-related content.
- **Keyword search:** Find exact terms, company names, financial metrics, and phrases.
- **Hybrid retrieval:** Combine semantic and keyword search results using Reciprocal Rank Fusion (RRF).
- **Cross-encoder reranking:** Reorder retrieved passages based on their relevance to the user's query.
- **RAG-based answers:** Generate responses using the retrieved document passages as context.
- **Redis caching:** Reuse results for similar queries to reduce repeated search work.
- **Real-time response streaming:** Stream answer text and search progress to the client using Server-Sent Events (SSE).
- **Cloud document storage:** Use AWS S3 to store uploaded source documents.

## Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Backend API | Python, FastAPI | Handles uploads, search requests, and response streaming |
| Database | PostgreSQL with the `pgvector` extension | Stores document metadata, text chunks, embeddings, and keyword-search data |
| Cache | Redis | Caches query embeddings or search results |
| Embedding model | `BAAI/bge-base-en-v1.5` | Converts text into vector embeddings |
| Reranking model | `cross-encoder/ms-marco-MiniLM-L-6-v2` | Ranks retrieved passages by query relevance |
| LLM | Gemini or OpenAI (configurable) | Generates answers from retrieved context |
| Object storage | AWS S3 | Stores uploaded financial documents |
| Containerization | Docker, Docker Compose | Runs the application and supporting services |

> The PostgreSQL `pgvector` extension is used for vector similarity search. It is a database extension, not a separate database.

## System Architecture

FinSearch follows two main workflows:

1. **Document ingestion workflow:** Upload, store, process, split, embed, and index documents.
2. **Question-answering workflow:** Understand the query, retrieve relevant passages, rerank them, and generate a grounded answer.

```text
                 DOCUMENT INGESTION WORKFLOW

       User uploads a financial document
                     |
                     v
             FastAPI Upload API
                     |
           +---------+---------+
           |                   |
           v                   v
      AWS S3 Storage      Document Processing
                               |
                               v
                       Text Extraction
                               |
                               v
                    Context-Aware Chunking
                               |
                               v
                     Generate Embeddings
                               |
                               v
                 PostgreSQL + pgvector
                 (chunks, metadata, vectors)
                               |
                               v
                     Update Redis Cache


                 QUESTION-ANSWERING WORKFLOW

       User submits a natural-language question
                     |
                     v
                 FastAPI API
                     |
                     v
              Generate Query Embedding
                     |
                     v
                Redis Cache Check
                     |
             Cache hit? ---- Yes ----> Return cached result
                     |
                    No
                     |
                     v
             Hybrid Retrieval
          /                    \
         v                      v
   Vector Search           Keyword Search
         \                      /
          \                    /
           v                  v
             Reciprocal Rank Fusion
                     |
                     v
             Cross-Encoder Reranking
                     |
                     v
              Select Relevant Chunks
                     |
                     v
              Build LLM Context
                     |
                     v
              LLM Answer Generation
                     |
                     v
             Stream Response using SSE
                     |
                     v
                  User
```

## End-to-End Workflow

### 1. Document Upload

1. The user uploads a financial document through the application.
2. FastAPI validates the request and accepts the document.
3. The original file is stored in AWS S3.
4. The backend starts the document processing workflow.

Supported formats depend on the configured document parser. Common formats for the project may include PDF, Markdown, and plain text.

### 2. Document Processing and Chunking

1. The backend extracts text from the uploaded document.
2. The text is divided into smaller chunks.
3. Headings and section information are retained as metadata.
4. Tables are kept together where possible so that financial values remain connected to their row and column labels.

Chunking makes large documents easier to search and helps the answer-generation step receive focused context.

### 3. Embedding Generation and Storage

1. Each text chunk is passed to the BGE embedding model.
2. The model converts the text into a numerical vector.
3. The backend stores the chunk, its metadata, and its embedding in PostgreSQL.
4. PostgreSQL with `pgvector` supports similarity search over the stored embeddings.
5. Keyword-search data is also maintained for exact-term retrieval.

### 4. Query Processing

1. The user submits a question, such as: `What was Apple's iPhone revenue in 2024?`
2. FastAPI validates the query.
3. The embedding model converts the question into a vector.
4. Redis checks whether a reusable result exists for the same or a sufficiently similar query.
5. If there is no suitable cache result, the search process continues.

### 5. Hybrid Search and Result Ranking

1. **Vector search** finds document chunks with meaning similar to the user's question.
2. **Keyword search** finds chunks containing matching words and phrases.
3. **Reciprocal Rank Fusion (RRF)** combines the two ranked result lists.
4. The cross-encoder compares the query with the retrieved chunks and reranks them by relevance.
5. The highest-ranked chunks are selected as context for answer generation.

### 6. Answer Generation and Streaming

1. The backend combines the user's question with the selected document passages.
2. The LLM generates an answer based on the supplied context.
3. FastAPI streams the generated answer to the client using Server-Sent Events (SSE).
4. The client displays the answer as it arrives.

The response should be grounded in retrieved document content. If the documents do not contain enough information, the application should communicate that limitation instead of inventing financial facts.

### 7. Caching

1. The backend stores eligible query results or query representations in Redis.
2. When a similar query is received, the cache is checked before running the full retrieval pipeline.
3. Cache entries are invalidated or refreshed when related documents are updated.

## Project Structure

A suggested Python-focused structure is shown below. Adapt it to the files in the actual repository.

```text
FinSearch/
├── app/
│   ├── main.py                 # FastAPI application and routes
│   ├── config.py               # Environment and application settings
│   ├── database.py             # PostgreSQL connection and queries
│   ├── cache.py                # Redis cache operations
│   ├── document_loader.py      # Document text extraction
│   ├── chunker.py              # Context-aware document chunking
│   ├── embeddings.py            # Embedding generation
│   ├── hybrid_search.py        # Vector search, keyword search, and RRF
│   ├── reranker.py              # Cross-encoder reranking
│   ├── llm.py                   # LLM integration and answer generation
│   └── storage.py               # AWS S3 upload and download operations
├── sql/
│   └── schema.sql               # Database tables and indexes
├── static/                      # Optional frontend files
├── tests/                       # Automated tests
├── .env.example                 # Example environment variables
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## Local Setup

### Prerequisites

- Python 3.10 or later
- Docker and Docker Compose
- AWS account and S3 bucket (if using cloud document storage)
- LLM API key for the selected provider

### 1. Clone the Repository

```bash
git clone [https://github.com/SAI-KARTHIK999/Finsearch.git](https://github.com/SAI-KARTHIK999/Finsearch.git)
cd Finsearch
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

```env
APP_ENV=development

DATABASE_URL=postgresql://postgres:postgres@localhost:5432/finsearch
REDIS_URL=redis://localhost:6379/0

AWS_REGION=your-aws-region
AWS_S3_BUCKET=your-s3-bucket-name
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key

EMBEDDING_MODEL_NAME=BAAI/bge-base-en-v1.5
CROSS_ENCODER_MODEL_NAME=cross-encoder/ms-marco-MiniLM-L-6-v2

LLM_PROVIDER=gemini
GEMINI_API_KEY=your-api-key
# OPENAI_API_KEY=your-api-key
```

Use IAM roles or another secure AWS credential provider where possible instead of storing long-lived access keys. Never commit `.env` or real credentials to Git.

### 5. Start Supporting Services

If PostgreSQL and Redis are configured in Docker Compose:

```bash
docker compose up -d postgres redis
```

Ensure the PostgreSQL `vector` extension is installed and enabled in the database before running vector-search queries:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### 6. Start the FastAPI Application

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Open the FastAPI interactive API documentation at:

```text
http://localhost:8000/docs
```

> The commands above assume the suggested module names and Docker Compose service names. Adjust them to match the actual repository.

## Configuration and Security

- Keep API keys, database passwords, and AWS credentials in environment variables.
- Add `.env` to `.gitignore`.
- Validate uploaded file types and sizes.
- Use parameterized SQL queries.
- Apply access controls before returning document chunks to users.
- Avoid logging sensitive financial or user data.
- Restrict LLM context to retrieved content and validate the generated response where appropriate.

## Future Improvements

- Add authentication and role-based access control.
- Support more financial document formats.
- Add document version tracking and safe re-indexing.
- Evaluate retrieval quality using a labelled financial question-and-answer dataset.
- Add automated tests and monitoring for ingestion, retrieval, and response generation.
