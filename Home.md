<html><head></head><body><h1>AI Documentation Assistant</h1>
<h2>What this is</h2>
<p>The <strong>AI Documentation Assistant</strong> is a local-first web app that lets you:</p>
<ul>
<li><strong>Upload documentation</strong></li>
<li><strong>Search</strong> it semantically (vector search)</li>
<li><strong>Chat</strong> with an assistant that uses retrieved docs as context (RAG)</li>
<li>View <strong>Analytics</strong> of recent queries</li>
</ul>
<h2>High-level architecture</h2>

Component | Tech Stack | Purpose
-- | -- | --
Frontend | React + Vite | UI for chat, search, upload, analytics
Backend | Go + Gin | API endpoints; calls OpenAI; queries Postgres/pgvector
Database | Postgres + pgvector | Stores documents + embeddings + query analytics
AI | OpenAI API | Generates embeddings and chat completions

</body></html>