## `docker: command not found`

Install **Docker Desktop** and open it. Restart your terminal and re-check:

```bash
docker --version
docker compose version
```

## `docker-compose: command not found`

Use the newer command syntax (note: no hyphen):

```bash
docker compose -f docker/docker-compose.yml up -d
```

## `go: command not found`

Install Go 1.21+ using your package manager:

```bash
# macOS with Homebrew
brew install go
go version
```

## Database connection errors

**Symptoms:** Backend fails to start, migrations fail, or API returns 500 errors.

**Checklist:**

1. Is Postgres running?

   ```bash
   docker ps | grep postgres-vector-db
   ```

2. Are your `DATABASE_URL` credentials correct in `backend/.env`?

3. Is port 5432 already taken by another Postgres instance?