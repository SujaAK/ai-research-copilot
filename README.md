# Research Copilot

Full-stack AI research assistant for uploading, querying, and comparing academic PDFs using Retrieval-Augmented Generation (RAG).

**Live Demo:** [ai-research-copilot-nine.vercel.app](https://ai-research-copilot-nine.vercel.app/)

## Architecture
- **Client (`Client/`):** React 19, Vite, Tailwind CSS v4, React Router, Axios
- **Server (`Server/`):** Node.js, Express 5, MongoDB (Mongoose), JWT auth, Multer
- **RAG Service (`RAG/`):** FastAPI, LangChain, FAISS, Sentence Transformers (`all-MiniLM-L6-v2`), Hugging Face router (`Qwen/Qwen2.5-72B-Instruct`), PyMuPDF

## Local Setup

### 1. RAG Service
```bash
cd RAG
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload --port 8000
2. Backend API
cd Server
npm install
cp .env.example .env
npm run dev
3. Frontend
cd Client
npm install
cp .env.example .env
npm run dev
Features
JWT authentication and protected dashboard routes
PDF upload and streaming ingestion into persisted per-paper FAISS indexes
Conversational Q&A with source citations and similar-paper suggestions
Side-by-side paper comparison modal
Deployment
Frontend: Vercel (Client/vercel.json)
Backend & RAG: Railway via Nixpacks (Server/railway.json, RAG/railway.json)
License

MIT
Then save, commit, and push:

```
