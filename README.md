<p align="center">
  <a href="https://workspace-mcp.sandiasoftwareservices.com/login" target="_blank">
    <img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="300" alt="Agentic Workspace Logo">
  </a>
</p>

<h1 align="center">⚡ Agentic Workspace ⚡</h1>
<p align="center">
  <strong>The Stateful Memory & Spec-Driven Task Orchestration Layer for AI Coding Agents</strong>
</p>

<p align="center">
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-emerald.svg" alt="License MIT"></a>
  <a href="https://php.net"><img src="https://img.shields.io/badge/PHP-8.3%20%7C%208.4-blue.svg" alt="PHP Version"></a>
  <a href="https://laravel.com"><img src="https://img.shields.io/badge/Laravel-13.x-red.svg" alt="Laravel 13"></a>
  <a href="https://postgresql.org"><img src="https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-blue.svg" alt="Postgres pgvector"></a>
</p>

---

## 💡 What is Agentic Workspace?

**Agentic Workspace** is a self-hosted backend engine that tethers local AI coding agents (like Cursor, Codex, Claude Code, and Antigravity) to a **stateful project database** and **cognitive vector memory index**. 

Instead of letting agents drift, over-engineer, or suffer from chat amnesia, Agentic Workspace enforces a strict, **spec-driven development loop** while compiling a persistent database of previous architectural decisions.

```mermaid
graph TD
    A[Raw spec.md] -->|Initialize| B(ProjectInitializerService)
    B -->|AI SpecParserAgent| C[(PostgreSQL Tasks DB)]
    C -->|Next Actionable Task| D[Local Developer Agent]
    D -->|Propose Subtask| E[ReviewSubtaskProposal Job]
    E -->|YAGNI ReviewerAgent| C
    D -->|Execute Code & Complete| F(Task Completed)
    F -->|Azure OpenAI Embeddings| G[(Cognitive Memories pgvector)]
    D -.->|Real-time Sync| H[Premium Glassmorphic Web Dashboard]
```

---

## 🔥 Key Product Features

### 1. Spec-Driven Task Orchestration
Upload any standard specification (`spec.md`). The parser agent recursively parses requirements into hierarchical parent-child tasks and bulk-inserts them under a database transaction with UUID-based dependency tracking.

### 2. The YAGNI Gatekeeper (Queue Daemon)
When a local agent dynamically proposes a subtask, the server dispatches a background queue job. A dedicated **ReviewerAgent** evaluates the proposal against **YAGNI (You Aren't Gonna Need It)** principles, blocking scope creep and over-engineering before code is written.

### 3. Cognitive Memory Index (pgvector + HNSW)
When a task is marked complete, the server automatically generates 1536-dimensional vector embeddings of the contextual changes using Azure OpenAI. These are indexed in PostgreSQL using high-performance **HNSW indexing**, allowing subsequent agent sessions to perform semantic searches over previous decisions.

### 4. Glassmorphic Telemetry Portal
A gorgeous, fully responsive, dark-mode dashboard styled in custom Vanilla HSL CSS. It features:
* **Interactive Project Selector**: Switch between plans dynamically.
* **LLM Connection Sentinel**: Real-time health monitoring of Fireworks (Gemma 2 9b), Azure OpenAI, and other configured providers.
* **Recursive Visual Tree**: Nested task nodes colored dynamically based on their actual state (Completed, Active, Pending, Gate Approval).
* **Audit Change Trail**: Real-time logging of old -> new task status transitions.

---

## 🛠️ Getting Started in 60 Seconds

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/sandiasoftwareservices/agentic-workspace.git
cd agentic-workspace
composer install --no-dev --optimize-autoloader
```

### 2. Configure Environment (`.env`)
Create your database and populate your AI API credentials:
```ini
APP_ENV=production
APP_URL=https://your-domain.com

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=agentic_workspace
DB_USERNAME=your_username
DB_PASSWORD=your_password

AI_DEFAULT=fireworks
AI_EMBEDDINGS_DEFAULT=azure

FIREWORKS_API_KEY=your_fireworks_key
FIREWORKS_MODEL=accounts/fireworks/models/gemma-2-9b-it

AZURE_OPENAI_API_KEY=your_azure_key
AZURE_OPENAI_URL=your_azure_endpoint
```

### 3. Run Migrations & Discover Packages
```bash
php artisan migrate --force
php artisan config:cache
php artisan route:cache
```

### 4. Provision Your Admin Account
Create your secure credentials to unlock the Web Dashboard:
```bash
php artisan workspace:create-user admin@yourdomain.com yourSecurePassword123!
```

### 5. Spawn Queue Workers
Spin up Supervisor (or systemd) to run the background YAGNI and worker queues:
```ini
[program:workspace-worker]
command=php /var/www/agentic-workspace/artisan queue:work database --sleep=3 --tries=3
user=www-data
numprocs=2
autostart=true
autorestart=true
```

---

## 🔌 Hooking Up Your Local Agents (Local Skill)

We package an **open-source client skill** that enables any local agent to interface with this remote VPS backend seamlessly over standard SSH tunnels, consuming **zero continuous prompt tokens** compared to typical MCP JSON-RPC schemas!

### How to Install the Local Skill:
Copy our packaged `skills/agentic-workspace` folder directly into your local agent plugins directory (e.g. `~/.gemini/config/plugins/` or your workspace root).

When working, the local agent reads the simple instructions inside `SKILL.md` once and communicates securely with your VPS database:
```bash
# Renders the live task tree globally
ssh -i ~/.ssh/id_ed25519 -q root@your-vps "php /var/www/workspace-mcp/artisan workspace:dashboard <project_id>"
```

---

## 📄 License
The Agentic Workspace is open-source software licensed under the [MIT license](LICENSE).
