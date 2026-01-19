# Week 6: N-Tier Architecture - Task Board Application

## 📋 Project Overview
This project demonstrates a complete **N-Tier Architecture** implementation for a Task Board application. The system is decoupled into three distinct tiers, ensuring separation of concerns, scalability, and security.

### 🏗️ Architecture Design
1.  **Web Tier (Presentation):**
    * **Technology:** Nginx
    * **Role:** Serves static files (HTML, CSS, JS) and acts as a Reverse Proxy with HTTPS (SSL).
    * **Access:** `https://taskboard.local`

2.  **Application Tier (Logic):**
    * **Technology:** Node.js + Express
    * **Role:** Handles business logic, API endpoints, and data processing.
    * **Access:** Internal port 3000 (Not exposed directly to users).

3.  **Data Tier (Storage):**
    * **Technology:** PostgreSQL
    * **Role:** Persists task data, status, and priorities.

## 🚀 Features
* **Kanban Board:** Organize tasks into To Do, In Progress, and Done.
* **CRUD Operations:** Create, Read, Update, and Delete tasks.
* **Status Management:** Strict logic flow for moving tasks (To Do -> In Progress -> Done).
* **Secure Access:** Served over HTTPS using self-signed certificates.

## 🛠️ Installation & Setup

### 1. Prerequisites
* Node.js & npm
* PostgreSQL
* Nginx
* PM2 (Process Manager)

### 2. Database Setup
```bash
# Create database and table
psql -U taskboard -d taskboard_db -f src/config/init.sql
3. Application Setup
Bash
# Install dependencies
npm install

# Configure Environment Variables
cp .env.example .env
# (Edit .env with your DB credentials)
4. Start the Application
Bash
# Start Backend with PM2
pm2 start src/app.js --name taskboard-api

# Start/Restart Nginx
sudo systemctl restart nginx
🔍 Verification
Open browser at: https://taskboard.local

Verify API Health: https://taskboard.local/api/health