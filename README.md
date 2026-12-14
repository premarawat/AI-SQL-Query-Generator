# QueryMind-AI

QueryMind-AI is an intelligent, multi-user web application that converts natural language into production-ready SQL queries. It supports MySQL, PostgreSQL, and Oracle dialects, explains every generated query, and lets you safely execute them on a sandboxed virtual database – without ever touching real data.

## TRY IT

**App link:** https://query-mind-ai-sigma.vercel.app/

## ✨ Features

* **🔮 Natural Language to SQL**  
  Describe what you need in plain English – QueryMind generates 1–3 SQL alternatives, with the best option highlighted.

* **🗄️ Multi-Dialect Support**  
  Choose MySQL, PostgreSQL, or Oracle when creating a project. The AI generates dialect-correct SQL every time.

* **📊 Virtual Execution**  
  Queries run on an in-memory SQLite sandbox (populated with your own dummy data) – no real database access required.

* **🔐 Secure Multi-User System**  
  Email/password authentication via Supabase, Row-Level Security (RLS), and server-side token verification. Every user sees only their own projects and history.

* **📋 Project Management**  
  Create, edit, copy (full / auto-data / schema-only), and delete projects. Define tables, columns, types, foreign keys, and constraints with a simple form.

* **🧪 Dummy Data Manager**  
  Edit dummy rows directly, add/delete rows, or upload CSV files. All dummy data is persisted per project.

* **🧠 AI-Powered Query Explanation**  
  Each generated query comes with a plain-English explanation, involved tables, columns, warnings, and optimization suggestions.

* **⚡ Rate Limiting & Token Safety**  
  Per-user rate limiting protects your AI API keys from abuse.

* **🔄 Switchable AI Provider**  
  Use Gemini 2.5 Flash (default) or swap to OpenAI GPT-4o-mini by changing one environment variable.

* **📜 Query History**  
  Every generation is saved; you can review past prompts and queries.

---

## 🏗️ Architecture

```text
┌─────────────┐      ┌──────────────┐      ┌──────────────┐
│  Frontend   │─────▶│   Backend    │─────▶│   Supabase   │
│  (Vercel)   │◀─────│   (Render)   │◀─────│ (PostgreSQL) │
└─────────────┘      └──────────────┘      └──────────────┘
                            │
                            ▼
                     ┌──────────────┐
                     │    AI API    │
                     │   (Gemini/   │
                     │   OpenAI)    │
                     └──────────────┘
