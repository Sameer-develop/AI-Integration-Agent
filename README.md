# AI-Integration-Agent
Chat Agent | Summary Agent | Research Agent | Extensible Framework

This project is a mini AI-powered system built with FastAPI
 that combines three simple but powerful agents:

💬 Chat Agent – Answers basic Q&A from a predefined knowledge base.

📝 Summary Agent – Summarizes any given text into a short concise version.

🔍 Research Agent – Analyzes multiple documents and highlights key themes.

⚙️ Custom Agent Framework – Add your own agents easily for future tasks.

The goal is to give you a modular AI playground where you can interact with multiple "specialist" agents in a single API.

🚀 Features

✅ Ask questions with the chat agent (like a mini chatbot).
✅ Summarize text (articles, notes, documents).
✅ Research multiple docs by combining insights.
✅ Interactive API docs via Swagger & ReDoc.
✅ Lightweight: runs on your laptop with FastAPI + Python.
✅ Easily extensible: add new agent classes without rewriting the whole system.

Server will start at: http://127.0.0.1:8000
Auto-reload is enabled (changes apply instantly).
📖 API Documentation
FastAPI auto-generates docs:
Swagger UI (interactive) → http://127.0.0.1:8000/docs
ReDoc (clean docs) → http://127.0.0.1:8000/redoc
OpenAPI schema (JSON) → http://127.0.0.1:8000/openapi.json

Requirements
Python 3.8+
FastAPI
Uvicorn

Name your file as just.py
