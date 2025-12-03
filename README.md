# Billing API Chatbot (Local RAG)

This project provides a fully local billing API copilot built with the requested stack:

- **Frontend**: React + Vite + Tailwind + Axios
- **Backend**: Node.js + Express + Axios + dotenv
- **AI/RAG**: Ollama (Llama3/Mistral/Phi-3 GGUF), `nomic-embed-text` embeddings, ChromaDB (local server), Mammoth for DOCX parsing

Everything runs on localhost; no external APIs are required once Ollama and ChromaDB are available on your machine.

## Prerequisites

1. **Ollama** installed with the required models:
   ```bash
   ollama pull llama3
   ollama pull mistral
   ollama pull phi3
   ollama pull nomic-embed-text
   ```
2. **ChromaDB** running locally:
   ```bash
   chromadb serve --host 0.0.0.0 --port 8000 --path .chromadb
   ```
3. **Node.js** 18+ and npm.

## Project structure

```
frontend/  # React + Vite UI
backend/   # Express RAG API
```

## Environment variables

Create `backend/.env` (values shown are defaults):

```
PORT=4000
HOST=0.0.0.0
OLLAMA_URL=http://localhost:11434
CHAT_MODEL=llama3
EMBEDDING_MODEL=nomic-embed-text
CHROMA_URL=http://localhost:8000
CHROMA_COLLECTION=billing-knowledge-base
MAX_CHUNK_SIZE=800
CHUNK_OVERLAP=80
```

Create `frontend/.env` if you want to override defaults:

```
VITE_BACKEND_URL=http://localhost:4000
VITE_DEV_SERVER_PORT=5173
```

## Installation & usage

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend (new terminal)
cd ../frontend
npm install
npm run dev
```

- The backend automatically seeds `backend/data/seed_documents.json` into ChromaDB if the collection is empty.
- Upload additional DOCX files from the sidebar; they are parsed with Mammoth, chunked, embedded via `nomic-embed-text`, and stored in ChromaDB.
- Ask billing questions in the chat composer. The backend performs retrieval-augmented generation with Ollama, returning cited sources for transparency.

## Testing the stack

1. Ensure Ollama is running (`ollama serve`) and the requested models are downloaded.
2. Ensure ChromaDB server is running locally (`chromadb serve ...`).
3. Start backend then frontend.
4. Visit `http://localhost:5173` and interact with the chatbot.

## Notes

- All AI inferences and embeddings stay on your machine; no SaaS services are involved.
- If you need to reset the vector store, stop the backend, clear the Chroma path you passed to `chromadb serve`, and restart the services.

