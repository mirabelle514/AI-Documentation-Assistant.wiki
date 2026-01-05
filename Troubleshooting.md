# `docker: command not found`
- Install **Docker Desktop** and open it.

- Restart your terminal and re-check:

```bash
docker --version
docker compose version
```

## `docker-compose: command not found`Use the newer command:

```bash
docker compose -f docker/docker-compose.yml up -d
```

## `go: command not found`Install Go 1.21+ (Homebrew example):

```bash
brew install go
go version
```

## DB connection errorsSymptoms: backend fails to start, migrations fail, or API 500s.Checklist:- Is Postgres running?docker ps | grep postgres-vector-db

Are your DATABASE_URL credentials correct in backend/.env?
Is port 5432 already taken by another Postgres?
---## `Bulk Upload - Importing Docs.md`
markdown