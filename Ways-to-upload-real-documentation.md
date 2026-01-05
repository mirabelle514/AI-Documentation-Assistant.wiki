# Upload documentation

## 1) Manual (already built)
Use the UI:
- Go to **`http://localhost:5173/upload`**
- Paste **Title + Content** (URL/category/tags optional)
- Submit

Good for a handful of docs.

## 2) Bulk via SQL seed (fastest for “a lot”)
If your docs are already in text/markdown, you can bulk-insert into Postgres.

- Put your inserts in a file like `backend/testdata/init.sql` (already have this file)
- Then load it:

```bash
docker exec -i postgres-vector-db psql -U admin -d docs_db < backend/testdata/init.sql
```

**Important:** this inserts documents, but embeddings still need to be generated. Right now embeddings are generated when you create documents through the API (`/api/documents`), not from SQL seed.

## 3) Bulk via API (recommended because it generates embeddings)
You can script calls to the same endpoint the UI uses: **`POST /api/documents`**

Example for one doc:

```bash
curl -X POST http://localhost:8080/api/documents \
  -H "Content-Type: application/json" \
  -d '{"title":"Button","content":"...full doc text...","url":"https://...","category":"Components","tags":["button","ui"]}'
```

For bulk, you’d run that in a loop over a folder of `.md` files.

If you tell me where your docs live (e.g. a folder of markdown files, a website, Confluence export, Notion export), I can generate a ready-to-run importer script (Node or Python) that:
- reads each file
- extracts title/url/tags
- calls `/api/documents`
- retries on failures
- shows progress

## 4) Bulk from a website (crawler-style)
If your documentation is a site (like `docs.mycompany.com`), we can build a small crawler that:
- fetches pages
- extracts main content
- uploads to `/api/documents`

This is common, but needs a few details (auth? sitemap? allowed domains?).

---

### Quick question so I can give you the best bulk option
Your docs are currently in which format?
- **A)** a folder of `.md` / `.txt` files  
- **B)** a website (public)  
- **C)** Confluence / Notion / Google Docs export  
- **D)** Figma component descriptions  
- **E)** something else

Pick one and tell me roughly how many pages (10 / 100 / 1000).