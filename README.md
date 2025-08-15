# QueryGenie_AI

QueryGenie_AI is an intelligent Natural Language to SQL converter that allows users to interact with relational databases using plain English queries. It eliminates the need for writing SQL manually and helps both technical and non-technical users retrieve data insights faster.

---

## 🌟 Features

- 🔄 Converts English questions into optimized SQL queries using OpenAI GPT models
- 🧠 Supports multi-database execution (PostgreSQL, SQLite)
- ⚙️ Microservices-based backend architecture using Golang
- 🖥️ Frontend with clean UI built in TypeScript & Clojure to enter queries and view JSON results
- 🐳 Dockerized services for backend and database for easy development & deployment

---

## 🧩 System Architecture

Frontend (TypeScript, Clojure) --> Backend (Golang API)
|
+--> OpenAI GPT (English → SQL)
|
+--> Database (PostgreSQL/SQLite)


## 🛠️ Tech Stack

| Layer                | Technology                     |
|---------------------|--------------------------------|
| Frontend             | TypeScript, Clojure            |
| Backend              | Golang                         |
| AI Integration       | OpenAI GPT-3.5 / GPT-4         |
| Database             | PostgreSQL, SQLite (extensible)|
| Containerization     | Docker                         |

---

## ✅ How it Works

1. User submits an English query via the frontend interface.
2. Backend builds a prompt containing the database schema + user query.
3. GPT model returns an SQL query.
4. Backend executes SQL on the database.
5. Results are returned as JSON to the frontend.

---

## 🚀 Getting Started

### Prerequisites
- Golang
- Node.js / npm (if frontend needed)
- Docker
- OpenAI API key

---

### Backend Setup

```bash
git clone https://github.com/Aashana101/Querygenie_AI.git
cd Querygenie_AI/backend

# Set your OpenAI key as environment variable
export OPENAI_API_KEY=your_key_here

go run main.go
Docker Setup (Recommended)
docker-compose up --build
This spins up:

Golang Backend Service

PostgreSQL Database Service

Frontend 
cd ../frontend
npm install
npm start
📄 Example Query
Input:
Show me the total revenue from orders in March 2024

Output SQL (generated):
SELECT SUM(amount) FROM orders WHERE DATE_TRUNC('month', date) = '2024-03-01';


📦 Future Improvements
Role-based access & authentication
Fine-tuned GPT model with domain-specific datasets
UI enhancements for visual SQL result display
