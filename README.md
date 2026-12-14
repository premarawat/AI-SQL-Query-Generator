# QueryMind-AI

QueryMind-AI is an intelligent, multi-user web application that converts natural language into production-ready SQL queries. It supports MySQL, PostgreSQL, and Oracle dialects, explains every generated query, and lets you safely execute them on a sandboxed virtual database — without ever touching real data.

## TRY IT

**App link:** https://query-mind-ai-sigma.vercel.app/

## Features

* **Natural Language to SQL**
  Describe what you need in plain English – QueryMind generates 1–3 SQL alternatives, with the best option highlighted.

* **Multi-Dialect Support**
  Choose MySQL, PostgreSQL, or Oracle when creating a project. The AI generates dialect-correct SQL every time.

* **Virtual Execution**
  Queries run on an in-memory SQLite sandbox (populated with your own dummy data) – no real database access required.

* **Secure Multi-User System**
  Email/password authentication via Supabase, Row-Level Security (RLS), and server-side token verification. Every user sees only their own projects and history.
