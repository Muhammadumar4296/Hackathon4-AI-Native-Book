# RAG Chatbot Specification for Physical AI Book

## 1. Project Overview

**Goal:** Embed a RAG chatbot in Docusaurus book that answers questions from book content and selected text.

**Tech Stack:**
- Backend: FastAPI (Python)
- Vector DB: Qdrant Cloud (Free Tier)
- Database: Neon Serverless Postgres (Free Tier)
- LLM: Qwen API
- Frontend: React component in Docusaurus

**Project Structure:**
```
Desktop/ai-native-book/
├── my-robotics-book/        # Docusaurus (existing)
└── robotics-chatbot/        # FastAPI backend (new)
    ├── app/
    │   ├── main.py
    │   ├── rag_engine.py
    │   ├── database.py
    │   └── models.py
    ├── .env
    └── requirements.txt
```

---

## 2. Setup Instructions

### Backend Setup
```bash
cd "C:\Users\kk\OneDrive\Desktop\ai-native book"
mkdir robotics-chatbot
cd robotics-chatbot
python -m venv venv
venv\Scripts\activate
pip install fastapi uvicorn python-dotenv httpx qdrant-client psycopg2-binary langchain sentence-transformers
```

### Database Setup

**Qdrant Cloud:**
1. Go to: https://cloud.qdrant.io/
2. Sign up → Create free cluster
3. Copy: Cluster URL + API Key

**Neon Postgres:**
1. Go to: https://neon.tech/
2. Sign up → Create project
3. Copy: Connection string

### Environment Variables (.env)
```env
QWEN_API_KEY=your_qwen_api_key
QWEN_API_BASE=https://dashscope.aliyuncs.com/compatible-mode/v1
QDRANT_URL=your_qdrant_url
QDRANT_API_KEY=your_qdrant_key
DATABASE_URL=postgresql://user:password@host/dbname
```

---

## 3. Backend Components

### 3.1 Main FastAPI App (app/main.py)

**Endpoints:**
- `POST /api/chat` - Answer user questions
- `POST /api/ingest` - Add book content to vector DB
- `GET /health` - Health check

**Requirements:**
- CORS for localhost:3000
- Async endpoints
- Error handling

### 3.2 RAG Engine (app/rag_engine.py)

**Functions:**
1. `ingest_documents()` - Chunk text, create embeddings, store in Qdrant
2. `retrieve_context()` - Search similar chunks (top 3)
3. `generate_answer()` - Use Qwen API with retrieved context

**Settings:**
- Chunk size: 500 tokens
- Overlap: 50 tokens
- Embedding model: all-MiniLM-L6-v2

### 3.3 Database (app/database.py)

**Tables:**
- `conversations`: user_id, query, answer, timestamp, sources
- `sessions`: session_id, created_at

**Functions:**
- `save_conversation()`
- `get_history(session_id)`

### 3.4 Models (app/models.py)

**Pydantic Models:**
```python
ChatRequest:
  - query: str
  - context: str | None
  - session_id: str | None

ChatResponse:
  - answer: str
  - sources: list[dict]
  - confidence: float
```

---

## 4. Implementation Prompts for LLM

### Prompt 1: Create FastAPI App
```
Create app/main.py with FastAPI including:
- CORS middleware for localhost:3000
- POST /api/chat endpoint (accepts query, optional context, optional session_id)
- POST /api/ingest endpoint (accepts content and metadata)
- GET /health endpoint
- Load environment variables from .env
- Import and use RAG engine and database functions
- Return JSON with proper error handling
```

### Prompt 2: Create RAG Engine
```
Create app/rag_engine.py with:
- QdrantClient connection using QDRANT_URL and QDRANT_API_KEY
- SentenceTransformer for embeddings (all-MiniLM-L6-v2)
- Function: ingest_documents(docs) - split into 500 token chunks with 50 overlap, create embeddings, store in Qdrant collection "book_content"
- Function: retrieve_context(query, top_k=3) - search Qdrant for similar chunks
- Function: generate_answer(query, context, selected_text=None) - call Qwen API with system prompt "You are a helpful assistant for a Physical AI & Humanoid Robotics book. Answer based on provided context."
- Handle both general queries and context-specific queries when selected_text is provided
```

### Prompt 3: Create Database Module
```
Create app/database.py with:
- PostgreSQL connection using DATABASE_URL from .env
- Create tables: conversations (id, session_id, user_query, bot_answer, sources_json, created_at) and sessions (id, session_id, created_at, last_updated)
- Function: save_conversation(session_id, query, answer, sources)
- Function: get_conversation_history(session_id, limit=10)
- Function: create_session() returns new session_id
- Use connection pooling
- Include error handling
```

### Prompt 4: Create Models
```
Create app/models.py with Pydantic models:
- ChatRequest: query (str), context (Optional[str]), session_id (Optional[str])
- ChatResponse: answer (str), sources (List[Dict]), confidence (float), session_id (str)
- IngestRequest: content (str), metadata (Dict with chapter, title)
- IngestResponse: status (str), chunks_added (int)
- Include __init__.py in app folder
```

---

## 5. Frontend Integration (Docusaurus)

### React Chat Component

**Location:** `my-robotics-book/src/components/ChatWidget.tsx`

**Features:**
- Floating chat button (bottom right)
- Chat window with message history
- Text selection detection
- "Ask about selected text" button
- API calls to localhost:8000/api/chat
- Session management

**Implementation Prompt:**
```
Create src/components/ChatWidget.tsx React component with:
- Floating chat icon button (bottom right, fixed position)
- Expandable chat window (400px width, 600px height)
- Message list showing user queries and bot responses
- Input field with send button
- Detect text selection on page - show "Ask about this text" button when text is selected
- Fetch API call to http://localhost:8000/api/chat
- Store session_id in localStorage
- Display sources as expandable accordion
- Use Tailwind CSS for styling
- Include loading indicator during API calls
```

### Integration in Docusaurus

**File:** `my-robotics-book/src/theme/Root.tsx`
```tsx
import React from 'react';
import ChatWidget from '@site/src/components/ChatWidget';

export default function Root({children}) {
  return (
    <>
      {children}
      <ChatWidget />
    </>
  );
}
```

---

## 6. Data Ingestion

### Ingest Book Content

**Script:** `robotics-chatbot/ingest_book.py`

```python
import os
import glob
import httpx

# Read all markdown files from docs/
docs_path = "../my-robotics-book/docs/"
files = glob.glob(f"{docs_path}/*.md")

for file in files:
    with open(file, 'r', encoding='utf-8') as f:
        content = f.read()
        filename = os.path.basename(file)
        
        response = httpx.post(
            "http://localhost:8000/api/ingest",
            json={
                "content": content,
                "metadata": {
                    "chapter": filename,
                    "title": filename.replace('.md', '').replace('-', ' ')
                }
            }
        )
        print(f"Ingested: {filename} - {response.status_code}")
```

**Run:**
```bash
python ingest_book.py
```

---

## 7. Testing

### Backend Testing
```bash
# Start FastAPI server
cd robotics-chatbot
venv\Scripts\activate
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Test endpoints
# Health: http://localhost:8000/health
# Docs: http://localhost:8000/docs
```

### Test Chat Request
```bash
curl -X POST http://localhost:8000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"query": "What is Physical AI?"}'
```

### Frontend Testing
```bash
# In separate terminal
cd my-robotics-book
npm start

# Visit: http://localhost:3000
# Click chat button, ask questions
```

---

## 8. Deployment Checklist

- [ ] Backend setup complete
- [ ] Qdrant collection created
- [ ] Neon Postgres tables created
- [ ] Book content ingested
- [ ] Chat widget integrated
- [ ] Text selection feature working
- [ ] API calls successful
- [ ] Error handling tested

---

## 9. Success Criteria

✅ User can ask questions about book content
✅ Chatbot retrieves relevant context from Qdrant
✅ Answers generated using Qwen API
✅ User can select text and ask specific questions
✅ Conversation history saved in Postgres
✅ Chat widget embedded in Docusaurus
✅ Sources displayed with answers

---

## 10. Next Steps After Completion

1. Deploy FastAPI to cloud (Railway/Render)
2. Update frontend API endpoint
3. Deploy Docusaurus to GitHub Pages
4. Test live deployment
5. Submit hackathon

---