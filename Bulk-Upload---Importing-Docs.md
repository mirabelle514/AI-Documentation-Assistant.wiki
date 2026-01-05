Manual (small batches)
Use: http://localhost:5173/upload
Best for < 20 pages.
API import (recommended for bulk)
Why: it generates embeddings while inserting docs.
Example (single doc):
curl -X POST http://localhost:8080/api/documents \  -H "Content-Type: application/json" \  -d '{"title":"Doc Title","content":"Full content here","url":"","category":"","tags":["tag1"]}'
Bulk approach:
Put docs in a folder (Markdown/text)
Run a small script (Node/Python) to loop files and POST each one
SQL seed (fast insert, but embeddings not auto-generated)
You can insert into documents directly via SQL, but you still need embeddings afterward.
This is useful for initial DB population if you also have an embedding generation job.
Later: crawler/importer scripts
Common next steps:
Markdown folder importer (reads .md, uploads to API)
Website crawler importer (fetches docs site, extracts content, uploads to API)
Confluence/Notion importer
Figma exporter/importer