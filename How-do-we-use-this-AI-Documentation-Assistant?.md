* Upload docs: `http://localhost:5173/upload` → adds docs into Postgres and generates embeddings (needs `OPENAI_API_KEY`).

* Search: `http://localhost:5173/search` → vector search via `pgvector`.

* Chat: `http://localhost:5173/` → does a search, then sends context + messages to the chat endpoint.

* Analytics: `http://localhost:5173/analytics` → shows recent logged queries.

