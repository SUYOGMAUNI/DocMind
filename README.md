# DocMind — AI Document Intelligence

> Upload any PDF or DOCX. Ask anything. Get answers grounded in your document with page-level source citations.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react&logoColor=black)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Store-FF6B35?style=flat)
![Groq](https://img.shields.io/badge/Groq-LLaMA_3.1-F55036?style=flat)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

---

## What is DocMind?

DocMind is a **production-grade RAG (Retrieval-Augmented Generation)** pipeline that turns static documents into interactive knowledge bases. Instead of summarizing your entire document upfront, it retrieves only the most semantically relevant chunks at query time — making answers accurate, fast, and fully traceable to their source.

---

## Features

- **Multi-format support** — PDF and DOCX ingestion
- **Semantic chunking** — 512-token overlapping chunks for clean context boundaries
- **Vector search** — ChromaDB with cosine similarity for sub-second retrieval
- **Source-grounded answers** — LLM only uses retrieved context, never hallucinates
- **Page-level citations** — every answer shows which page and chunk it came from
- **Multi-turn memory** — conversation history sent to LLM for follow-up questions
- **Persistent history** — chat history saved per document across sessions
- **Light / Dark mode** — full theme toggle in the UI
- **Multi-document management** — upload, switch between, and delete documents

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + Vite + TailwindCSS |
| Backend | FastAPI (Python 3.11+) |
| Embeddings | sentence-transformers all-MiniLM-L6-v2 (384-dim, local) |
| Vector DB | ChromaDB (persistent local store) |
| LLM | Groq API — LLaMA 3.1 8B Instant |
| PDF Parsing | PyMuPDF (fitz) |
| DOCX Parsing | python-docx |
| Deployment | Docker + Render |

---

## RAG Pipeline

```
PDF / DOCX upload
      |
      v
  Parser        PyMuPDF / python-docx -> pages + page numbers
      |
      v
  Chunker       512 tokens, 64-token overlap
      |
      v
  Embedder      all-MiniLM-L6-v2 -> 384-dim vectors
      |
      v
  ChromaDB      Persistent cosine-similarity vector store
      |
   (query)
      v
  Retriever --> Groq LLaMA 3.1 + chat history --> Answer + Citations
    top-k=10
```

---

## Quick Start

### Prerequisites
- Python 3.11+
- Node.js 18+
- A free Groq API key from https://console.groq.com

### 1. Clone

```bash
git clone https://github.com/SUYOGMAUNI/DocMind.git
cd DocMind
```

### 2. Backend

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
# Add your GROQ_API_KEY to .env
```

### 3. Run backend

```bash
uvicorn main:app --port 8001
```

API docs: http://localhost:8001/docs

### 4. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

---

## Environment Variables

```env
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=llama-3.1-8b-instant
EMBED_MODEL=all-MiniLM-L6-v2
CHROMA_PERSIST_DIR=./chroma_db
UPLOAD_DIR=./uploads
META_FILE=./doc_meta.json
HISTORY_FILE=./chat_history.json
```

---

## Project Structure

```
DocMind/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── .env.example
│   ├── ingestion/
│   │   ├── parser.py
│   │   └── chunker.py
│   ├── embeddings/
│   │   └── embedder.py
│   ├── vectorstore/
│   │   └── chroma_store.py
│   ├── rag/
│   │   ├── retriever.py
│   │   └── generator.py
│   └── models/
│       └── schemas.py
├── frontend/
│   ├── index.html
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       ├── index.css
│       ├── api/client.js
│       └── components/
│           ├── UploadZone.jsx
│           ├── DocSidebar.jsx
│           ├── ChatWindow.jsx
│           ├── MessageBubble.jsx
│           └── SourceCard.jsx
├── docker-compose.yml
└── README.md
```

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /health | Health check |
| POST | /upload | Upload and ingest a document |
| GET | /documents | List all documents |
| DELETE | /documents/{id} | Delete document + embeddings |
| POST | /query | Ask a question |
| GET | /query/history/{id} | Get chat history |
| DELETE | /query/history/{id} | Clear chat history |

---

## Docker

```bash
cp backend/.env.example backend/.env
docker-compose up --build
```

Frontend: http://localhost:3000
Backend: http://localhost:8000

---

## License

MIT - Suyog Mauni — https://github.com/SUYOGMAUNI
