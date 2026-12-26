\# ContractGPT: AI Legal Contract Assistant



Upload a contract PDF and ask questions about it in simple English, with page numbers.



\## Features

\- Chat with your contract, with page references

\- Contract summary and risk score

\- Contract comparison and clause explanation



\## Tech Stack

React, FastAPI, LangChain, ChromaDB, Gemini embeddings, Groq (gpt-oss-120b)



\## Run Locally

Backend (Python 3.12):



&#x20;   cd backend

&#x20;   pip install -r requirements.txt

&#x20;   uvicorn app.main:app --reload



Create `backend/.env` with GOOGLE\_API\_KEY, GROQ\_API\_KEY and APP\_ACCESS\_CODE.



Frontend (in a second terminal):



&#x20;   cd frontend

&#x20;   npm install

&#x20;   npm run dev



Create `frontend/.env` with VITE\_APP\_ACCESS\_CODE (same as APP\_ACCESS\_CODE).





