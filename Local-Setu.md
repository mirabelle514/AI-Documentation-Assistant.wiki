<html><head></head><body><h1>Local Setup (Quick Start)</h1>
<h2>Prerequisites</h2>
<p>Install these on your machine:</p>
<ul>
<li><strong>Docker Desktop</strong> (must be running)</li>
<li><strong>Go 1.21+</strong></li>
<li><strong>Node 18+</strong> and <strong>npm</strong></li>
</ul>
<p>Verify your installations:</p>
<pre><code class="language-bash">docker --version
docker compose version
go version
node --version
npm --version
</code></pre>
<h2>Environment setup</h2>
<p>Create your env files:</p>
<h3>Backend: <code>backend/.env</code></h3>
<pre><code class="language-env">DATABASE_URL=postgres://admin:secretpassword@localhost:5432/docs_db?sslmode=disable
OPENAI_API_KEY=your_openai_key_here
JWT_SECRET=your_jwt_secret_key_here
PORT=8080
ENVIRONMENT=development
CORS_ORIGINS=http://localhost:5173
</code></pre>
<h3>Frontend: <code>frontend/.env.local</code></h3>
<pre><code class="language-env">VITE_API_URL=http://localhost:8080/api
VITE_WS_URL=ws://localhost:8080/ws
</code></pre>
<h2>Start the stack</h2>
<p>Run each command in a separate terminal:</p>
<h3>Terminal A — Database</h3>
<pre><code class="language-bash">cd /path/to/AI-Documentation-Assistant
docker compose -f docker/docker-compose.yml up -d
</code></pre>
<h3>Terminal B — Backend</h3>
<pre><code class="language-bash">cd backend
go mod tidy
go run cmd/migrate/main.go
go run cmd/server/main.go
</code></pre>
<h3>Terminal C — Frontend</h3>
<pre><code class="language-bash">cd frontend
npm install
npm run dev
</code></pre>
<h2>URLs &amp; health checks</h2>

Service | URL
-- | --
Frontend | http://localhost:5173
Backend health | http://localhost:8080/health
API health | http://localhost:8080/api/health


<p>Verify the backend is running:</p>
<pre><code class="language-bash">curl http://localhost:8080/health
curl http://localhost:8080/api/health
</code></pre></body></html>