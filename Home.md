# AI Documentation Assistant

## What this is
The **AI Documentation Assistant** is a local-first web app that helps you:
- **Upload documentation**
- **Search** it semantically (vector search)
- **Chat** with an assistant that uses retrieved docs as context (RAG)
- View **Analytics** of recent queries

## High-level architecture
- **Frontend (React + Vite)**: UI for chat, search, upload, analytics
- **Backend (Go + Gin)**: API endpoints; calls OpenAI; queries Postgres/pgvector
- **Database (Postgres + pgvector)**: stores documents + embeddings + query analytics
- **OpenAI API**: generates embeddings and chat completions