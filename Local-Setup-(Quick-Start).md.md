# Local Setup (Quick Start)

## Prereqs
Install these on your machine:
- **Docker Desktop** (must be running)
- **Go 1.21+**
- **Node 18+** and **npm**

Check:
```bash
docker --version
docker compose version
go version
node --version
npm --version
```


## Environment setup
Create your env files:

### Backend (`backend/.env`)

```tsx
DATABASE_URL=postgres://admin:secretpassword@localhost:5432/docs_db?sslmode=disable
OPENAI_API_KEY=your_openai_key_here
JWT_SECRET=your_jwt_secret_key_here
PORT=8080
ENVIRONMENT=development
CORS_ORIGINS=http://localhost:5173
```

## `How to Use the App.md`

# How to Use the App

## Chat
- URL: http://localhost:5173/
- Behavior: the UI retrieves relevant docs, then sends context + your messages to the backend chat endpoint.

## Search
- URL: http://localhost:5173/search
- Behavior: semantic/vector search via pgvector.

## Upload
- URL: http://localhost:5173/upload
- Use this to add real documentation text. Uploading via the UI/API ensures embeddings are generated.

## Analytics
- URL: http://localhost:5173/analytics
- Shows recent logged user queries and responses.

## What data gets stored where

### Postgres
- `documents`: title/content/url/category/tags
- `embeddings`: vector embeddings for each document
- `user_queries`: logged queries (used for analytics)

### OpenAI
Used at runtime to generate embeddings and chat responses (no persistent storage by default).

