## Manual upload (small batches)

**URL:** http://localhost:5173/upload

Best for < 20 pages. Simple drag-and-drop interface.

## API import (recommended for bulk)

The API **generates embeddings** while inserting docs, making this the preferred method for bulk imports.

### Single document example

```bash
curl -X POST http://localhost:8080/api/documents \
  -H "Content-Type: application/json" \
  -d '{"title":"Doc Title","content":"Full content here","url":"","category":"","tags":["tag1"]}'
```

### Bulk approach

1. Put docs in a folder (Markdown/text files)
2. Run a small script (Node/Python) to loop through files and POST each one

## SQL seed (advanced)

You can insert directly into the `documents` table via SQL, but embeddings are **not auto-generated**.

This approach is useful for initial DB population only if you also have an embedding generation job to run afterward.

## Future importer options

Common next steps to consider:

- **Markdown folder importer** — reads `.md` files, uploads to API
- **Website crawler importer** — fetches docs site, extracts content, uploads to API
- **Confluence/Notion exporter importer** — converts exports and uploads to API