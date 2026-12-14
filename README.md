QueryMind-AI
QueryMind-AI is an intelligent, multi‑user web application that converts natural language into production‑ready SQL queries. It supports MySQL, PostgreSQL, and Oracle dialects, explains every generated query, and lets you safely execute them on a sandboxed virtual database – without ever touching real data.

TRY IT
App link: https://query-mind-ai-sigma.vercel.app/
✨ Features
🔮 Natural Language to SQL
Describe what you need in plain English – QueryMind generates 1–3 SQL alternatives, with the best option highlighted.

🗄️ Multi‑Dialect Support
Choose MySQL, PostgreSQL, or Oracle when creating a project. The AI generates dialect‑correct SQL every time.

📊 Virtual Execution
Queries run on an in‑memory SQLite sandbox (populated with your own dummy data) – no real database access required.

🔐 Secure Multi‑User System
Email/password authentication via Supabase, Row‑Level Security (RLS), and server‑side token verification. Every user sees only their own projects and history.

📋 Project Management
Create, edit, copy (full / auto‑data / schema‑only), and delete projects. Define tables, columns, types, foreign keys, and constraints with a simple form.

🧪 Dummy Data Manager
Edit dummy rows directly, add/delete rows, or upload CSV files. All dummy data is persisted per project.

🧠 AI‑Powered Query Explanation
Each generated query comes with a plain‑English explanation, involved tables, columns, warnings, and optimization suggestions.

⚡ Rate Limiting & Token Safety
Per‑user rate limiting protects your AI API keys from abuse.

🔄 Switchable AI Provider
Use Gemini 2.5 Flash (default) or swap to OpenAI GPT‑4o‑mini by changing one environment variable.

📜 Query History
Every generation is saved; you can review past prompts and queries.

🏗️ Architecture
┌─────────────┐ ┌──────────────┐ ┌─────────────┐
│ Frontend │────▶│ Backend │────▶│ Supabase │
│ (Vercel) │◀────│ (Render) │◀────│ (PostgreSQL)│
└─────────────┘ └──────────────┘ └─────────────┘
│
▼
┌──────────┐
│ AI API │
│ (Gemini/ │
│ OpenAI) │
└──────────┘
Frontend – Vanilla HTML + Tailwind CSS + Supabase client, deployed on Vercel.
Backend – Node.js + Express, deployed on Render.
Database – Supabase (PostgreSQL) stores user accounts, project schemas, and query history. Row‑Level Security ensures complete data isolation.
AI – Gemini 2.5 Flash (or OpenAI) generates SQL.
Virtual Execution – sql.js (WebAssembly SQLite) creates ephemeral sandbox databases from your dummy data.
🛠️ Tech Stack
Layer	Technology
Frontend	HTML, Tailwind CSS, Vanilla JS
Backend	Node.js, Express
Database	Supabase (PostgreSQL)
AI	Google Gemini 2.5 Flash / OpenAI
Sandbox	sql.js (SQLite compiled to WASM)
Hosting	Vercel (frontend), Render (backend)
🚀 Quick Start (Local)
Prerequisites
Node.js v18+
A Supabase project (free)
A Gemini API key (free from Google AI Studio) or OpenAI key
1. Clone & Install
git clone https://github.com/your-username/QueryMind-AI.git
cd QueryMind-AI/backend
npm install
2. Configure Environment
cp .env.example .env
Edit backend/.env with:

PORT=3001
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOi...
AI_PROVIDER=gemini        # or 'openai'
GEMINI_API_KEY=AIza...    # your key
OPENAI_API_KEY=sk-...     # only if using OpenAI
3. Set Up Supabase
Create a new project on Supabase

Run the SQL from supabase_schema.sql (provided below) to create tables and enable RLS.

Enable Email Auth in Authentication → Providers.

4. Start the Backend
node server.js
5. Configure & Run Frontend
Open frontend/js/config.js and set:

window.SUPABASE_URL = 'https://your-project.supabase.co';
window.SUPABASE_ANON_KEY = 'eyJhbGciOi...';
window.BACKEND_URL = 'http://localhost:3001/api';
Serve the frontend locally:

cd frontend
npx serve .
Open http://localhost:3000 in your browser.
☁️ Deployment (Free Tiers)
Backend – Render
Push the repository to GitHub.

On Render, create a Web Service connected to your repo.

Set build command: cd backend && npm install

Set start command: cd backend && node server.js

Add environment variables from your .env (no .env file needed).

Deploy. Note the backend URL (e.g., https://querymind-api.onrender.com).

Frontend – Vercel
Update frontend/js/config.js with the Render backend URL.

🧩 Supabase SQL Schema
Run this in the Supabase SQL Editor after creating your project:

Enable UUID generation
create extension if not exists "uuid-ossp";
Projects table
create table projects (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users not null,
  name text not null,
  db_type text not null check (db_type in ('mysql','postgresql','oracle')),
  schema_json jsonb not null,
  dummy_data jsonb default '{}'::jsonb,
  created_at timestamptz default now()
);
Query history table
create table query_history (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users not null,
  project_id uuid references projects(id) on delete cascade,
  prompt text not null,
  generated_queries jsonb,
  selected_index integer,
  created_at timestamptz default now()
);
Row Level Security
alter table projects enable row level security;
alter table query_history enable row level security;

create policy "user_projects" on projects for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "user_history" on query_history for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
📖 Usage
Sign up / Login – use any email and password.

Create a Project – choose a database dialect, define tables, columns, types, foreign keys, and constraints.

Add Dummy Data – use the Manage Data button to manually add rows or upload CSV files.

Generate SQL – type a natural language request (e.g., “Find the top 3 highest paid employees in each department”).

Choose a Query – the recommended option is marked with a ⭐; alternative queries are also shown.

Execute – run the query on the virtual database to see the resulting rows.

Edit/Copy/Delete – manage your projects from the dashboard.

🔒 Security
Authentication is handled by Supabase Auth (JWT). Every request to the backend includes a valid token.

Row‑Level Security ensures that a user can never read or modify another user’s data – even if the database is accessed directly.

API keys (Gemini/OpenAI, Supabase service role) are stored only on the backend (environment variables). They are never exposed to the frontend.

No real data reaches the AI. Only table structures (names, types, constraints) are sent in the prompt.

Virtual execution happens in a temporary, isolated SQLite database. No actual database connection is made.

Rate limiting is enforced per user on expensive endpoints (generate, execute, create project).

Dangerous SQL (DROP, ALTER, TRUNCATE, CREATE) is blocked. UPDATE/DELETE without WHERE triggers a warning.

🤖 AI Provider Switching
The system uses Gemini by default. To switch to OpenAI:

Set AI_PROVIDER=openai in your Render/local environment variables.

Add OPENAI_API_KEY=sk-....

The providers are implemented in backend/providers/. Adding a new provider (e.g., Anthropic) requires only a new file in that folder and a single entry in aiService.js.

📁 Project Structure
QueryMind-AI/
├── backend/
│   ├── providers/          # Gemini & OpenAI adapters
│   ├── middleware/         # Auth & rate limiter
│   ├── routes/             # Express routes
│   ├── utils/              # Virtual DB & schema helpers
│   ├── aiService.js        # Prompt builder & AI orchestration
│   ├── db.js               # Supabase admin client
│   ├── server.js           # Entry point
│   ├── package.json
│   └── .env.example
├── frontend/
│   ├── css/                # Custom styles
│   ├── js/                 # config.js & app.js
│   └── index.html
├── .gitignore
└── README.md
🌟 Future Enhancements
Conversation mode (follow‑up queries).

Real database connection (read‑only) as an alternative to virtual execution.

More AI providers (Claude, Cohere).

Export generated SQL to a file.

Improved dummy data generator with realistic names, dates, etc.
📝 License
MIT – feel free to use, modify, and distribute.

Author : PREMA RAWAT
