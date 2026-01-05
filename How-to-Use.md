<html><head></head><body>
<h2>Chat</h2>
<p><strong>URL:</strong> http://localhost:5173/</p>
<p>The UI retrieves relevant docs, then sends context + your messages to the backend chat endpoint. This is the core RAG experience.</p>
<h2>Search</h2>
<p><strong>URL:</strong> http://localhost:5173/search</p>
<p>Semantic/vector search powered by pgvector. Enter a natural language query to find relevant documentation.</p>
<h2>Upload</h2>
<p><strong>URL:</strong> http://localhost:5173/upload</p>
<p>Add real documentation text here. Uploading via the UI/API ensures embeddings are generated automatically.</p>
<h2>Analytics</h2>
<p><strong>URL:</strong> http://localhost:5173/analytics</p>
<p>View recent logged user queries and responses. Useful for understanding usage patterns.</p>
<h2>Data storage</h2>
<h3>Postgres tables</h3>

Table | Contents
-- | --
documents | title, content, url, category, tags
embeddings | vector embeddings for each document
user_queries | logged queries (used for analytics)


<h3>OpenAI</h3>
<p>Used at runtime to generate embeddings and chat responses. No persistent storage by default.</p></body></html>