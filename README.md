# ContractGPT: AI Legal Contract Assistant

Upload a contract PDF and ask questions about it in simple English, with page numbers.

## Features
- Chat with your contract, with page references
- Contract summary and risk score
- Contract comparison and clause explanation

## Tech Stack
React, FastAPI, LangChain, ChromaDB, Gemini embeddings, Groq (gpt-oss-120b)

## Run Locally
Backend (Python 3.12):

    cd backend
    pip install -r requirements.txt
    uvicorn app.main:app --reload

Create `backend/.env` with GOOGLE_API_KEY, GROQ_API_KEY and APP_ACCESS_CODE.

Frontend (in a second terminal):

    cd frontend
    npm install
    npm run dev

Create `frontend/.env` with VITE_APP_ACCESS_CODE (same as APP_ACCESS_CODE).

