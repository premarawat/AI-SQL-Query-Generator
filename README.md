# QueryMind-AI 🤖

### AI-Powered Natural Language to SQL Query Generator

QueryMind-AI is an intelligent, multi-user web application that converts natural language into SQL queries using Artificial Intelligence. Users can describe their database requirements in simple English, and the application generates SQL queries for MySQL, PostgreSQL, and Oracle.

It also explains generated queries, provides multiple query alternatives, and allows users to execute them safely in a virtual SQLite database using dummy data.

## 🌐 Live Demo

**Application:** https://query-mind-ai-sigma.vercel.app/

## ✨ Features

### 1. Natural Language to SQL
- Convert simple English instructions into SQL queries.
- Generate 1–3 alternative SQL queries.
- Highlight the recommended query.

### 2. Multiple Database Support
- Supports MySQL, PostgreSQL, and Oracle SQL dialects.
- Generates queries according to the selected database type.

### 3. AI-Powered Query Explanation
- Explains generated SQL queries in simple English.
- Identifies the tables and columns used.
- Provides warnings and optimization suggestions.

### 4. Virtual SQL Execution
- Executes queries in a temporary SQLite environment.
- Uses dummy data instead of real database records.
- Displays query execution results.

### 5. User Authentication
- Secure signup and login using Supabase Authentication.
- JWT-based authentication.
- Row-Level Security (RLS) for user data protection.

### 6. Project Management
- Create, edit, copy, and delete projects.
- Define database tables and columns.
- Manage data types, foreign keys, and constraints.

### 7. Dummy Data Management
- Add, edit, and delete dummy records.
- Upload CSV files.
- Store dummy data for individual projects.

### 8. Query History
- Automatically saves generated query history.
- Stores original prompts and generated SQL alternatives.
- Allows users to review previous queries.

### 9. AI Provider Support
- Google Gemini 2.5 Flash (default).
- OpenAI GPT-4o-mini.
- Switch AI providers through environment configuration.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, Tailwind CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | Supabase PostgreSQL |
| AI Model | Gemini 2.5 Flash / OpenAI |
| Virtual Database | SQLite (sql.js) |
| Authentication | Supabase Auth, JWT |
| Frontend Hosting | Vercel |
| Backend Hosting | Render |

## 🏗️ System Architecture

The application follows a frontend-backend architecture.

1. The user enters a question in natural language.
2. The frontend sends the request to the backend.
3. The backend processes the request and retrieves the relevant database schema.
4. The AI model generates SQL queries.
5. The application displays the generated queries and explanations.
6. The selected query can be executed in the virtual SQLite database.
7. The output is displayed to the user.
8. Query history and project information are stored in Supabase.

## 📂 Project Structure

```text
QueryMind-AI/
│
├── backend/
│   ├── providers/
│   │   ├── Gemini provider
│   │   └── OpenAI provider
│   │
│   ├── middleware/
│   │   ├── Authentication
│   │   └── Rate limiting
│   │
│   ├── routes/
│   │   └── API routes
│   │
│   ├── utils/
│   │   ├── Virtual database
│   │   └── Schema helpers
│   │
│   ├── aiService.js
│   ├── db.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── frontend/
│   ├── css/
│   ├── js/
│   │   ├── config.js
│   │   └── app.js
│   └── index.html
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js (v18 or above)
- npm
- Git
- Supabase account
- Gemini API key or OpenAI API key

### Step 1: Clone the Repository

```bash
git clone [https://github.com/premarawat/AI-SQL-Query-Generator]
```

Move into the project folder:

```bash
cd QueryMind-AI
```

### Step 2: Install Backend Dependencies

```bash
cd backend
npm install
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend folder.

Add the following configuration:

```env
PORT=3001

SUPABASE_URL=your_supabase_project_url

SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

AI_PROVIDER=gemini

GEMINI_API_KEY=your_gemini_api_key

OPENAI_API_KEY=your_openai_api_key
```

Replace the placeholder values with your actual credentials.

**Important:** Never upload your `.env` file or secret API keys to GitHub.

### Step 4: Configure Supabase

1. Create a new project in Supabase.
2. Open the SQL Editor.
3. Run the database schema SQL provided in the project documentation.
4. Enable Email Authentication.
5. Configure Row-Level Security policies.

The application uses Supabase PostgreSQL to store user information, project details, and query history.

### Step 5: Start the Backend

From the backend folder, run:

```bash
node server.js
```

The backend will run on:

```text
http://localhost:3001
```

### Step 6: Configure the Frontend

Open:

```text
frontend/js/config.js
```

Configure your Supabase and backend details:

```javascript
window.SUPABASE_URL = "your_supabase_project_url";

window.SUPABASE_ANON_KEY = "your_supabase_anon_key";

window.BACKEND_URL = "http://localhost:3001/api";
```

### Step 7: Start the Frontend

Open a new terminal:

```bash
cd frontend
npx serve .
```

Open the local application in your browser:

```text
http://localhost:3000
```

## 📖 How to Use QueryMind-AI

1. **Sign Up / Login:** Create an account or log into the application.
2. **Create a Project:** Select your preferred database type.
3. **Define Schema:** Create tables, columns, data types, and relationships.
4. **Add Dummy Data:** Insert sample records manually or upload CSV files.
5. **Enter Your Prompt:** Describe your database requirement in normal English.
6. **Generate SQL:** Let AI generate multiple SQL alternatives.
7. **Review Explanation:** Understand what each query does.
8. **Execute Query:** Test the selected query using the virtual SQLite database.
9. **View Results:** Check the output of the executed query.
10. **Query History:** Revisit previously generated queries.

## 💡 Example

**User Input:**

```text
Find all employees whose salary is greater than 50000.
```

**Generated SQL Query:**

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

**Explanation:**

This query retrieves all employee records where the salary is greater than 50000.

## 🔐 Security Features

- Supabase Authentication for user verification.
- JWT-based authentication.
- Row-Level Security for user-specific data access.
- Server-side API key management.
- Rate limiting to control excessive API requests.
- Restrictions on dangerous SQL commands.
- Temporary SQLite sandbox for query execution.
- No real database connection is required for virtual execution.

## 🚀 Future Enhancements

- Add conversational AI for follow-up SQL questions.
- Introduce read-only connections to real databases.
- Add support for more AI providers.
- Provide SQL query export functionality.
- Improve dummy data generation.
- Enhance query optimization and performance analysis.

## 🎯 Project Objective

The main objective of QueryMind-AI is to make database querying easier and more accessible by allowing users to communicate with databases using natural language instead of manually writing SQL queries.

It combines Artificial Intelligence, database management, and query execution in a single platform.

## 📜 License

MIT License.

## 👨‍💻 Author

**Prema Rawat**

