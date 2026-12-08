<div align="center">

# 🤖 AI Freelance Platform 💼

**A Full-Stack AI-Powered Freelance Marketplace Connecting Clients with Top Talent**

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

</div>

---

## 📖 Overview

**AI Freelance Platform** is a full-stack web application designed to streamline the hiring and project management lifecycle for AI-focused freelance services. Built with a clean, responsive Vanilla JavaScript frontend, a modular Node.js & Express REST API backend, and a normalized 12-table MySQL relational database, the platform handles everything from posting projects and submitting proposals to managing assignments, payments, and client reviews.

---

## ✨ Key Features

* 👥 **Role-Based Ecosystem:** Distinct workflows and profiles for **Clients** and **Freelancers**, built on a unified user management architecture.
* 🧠 **AI Skills & Services Catalog:** Categorized marketplace allowing freelancers to showcase specialized AI skills and offer tailored services.
* 📋 **End-to-End Project Lifecycle:** Clients can post projects, review incoming freelancer proposals, assign contracts, and track project progress.
* 💳 **Payments & Reviews System:** Integrated tracking for project milestones, completed payments, and post-assignment client/freelancer ratings.
* 🗄️ **Advanced Database Programmability:** Enforces data integrity and automates business logic at the database level using custom **SQL Triggers, Stored Procedures, Functions, and Views** (`03_programmability.sql`).
* ⚡ **Fast & Lightweight UI:** Built with pure HTML5, custom CSS3, and modular Vanilla JavaScript (`app.js`) for snappy, zero-bloat performance.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **🎨 Frontend** | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| **⚙️ Backend** | Node.js, Express.js, RESTful APIs |
| **🗄️ Database** | MySQL (`mysql2`), Relational Schema, Triggers, Views & Stored Procedures |
| **🔧 Dev & Config** | `dotenv`, `cors`, `nodemon`, Git |

---

## 🗄️ Database Architecture (`ai_freelance_db`)

The relational database (`ai_freelance_db`) is structured across **12 normalized tables** to ensure referential integrity and scalability:

* **Core Entities:** `users`, `clients`, `freelancers`
* **Skills & Offerings:** `ai_skills`, `freelancer_skills`, `services`
* **Marketplace Workflow:** `projects`, `project_skills`, `proposals`, `assignments`
* **Transactions & Feedback:** `payments`, `reviews`

### SQL Scripts (`database/`)
1. `01_schema.sql` — Defines all 12 tables, primary/foreign keys, indexes, and constraints.
2. `02_seed.sql` — Populates the database with realistic sample users, AI skills, projects, and proposals for immediate testing.
3. `03_programmability.sql` — Implements automated SQL triggers, stored procedures, user-defined functions, and reporting views.

---

## 📂 Project Structure

```text
ai_freelance_platform/
├── 🎨 client/                      # Frontend Application
│   ├── index.html                  # Main application markup
│   ├── styles.css                  # Custom responsive styling
│   └── app.js                      # Client-side logic & API integration
├── 🗄️ database/                    # MySQL Database Scripts
│   ├── 01_schema.sql               # Table schemas & constraints
│   ├── 02_seed.sql                 # Sample seed data
│   └── 03_programmability.sql      # Triggers, procedures, functions & views
├── ⚙️ server/                      # Backend Express API
│   ├── config/
│   │   └── db.js                   # MySQL connection pool setup
│   ├── app.js                      # Express server & API routes
│   ├── package.json                # Node.js dependencies & scripts
│   ├── .env.example                # Environment variables template
│   └── .gitignore                  # Server ignore rules
└── 📖 README.md                    # Project documentation
