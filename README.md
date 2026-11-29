# Serverless Financial Control & Shopping Management System (contas-a-pagar)

A full-stack, enterprise-oriented web application engineered to manage recurring accounts payable, track financial liabilities, and optimize daily grocery/resource planning. 

🔗 **Live Demo:** [Deploy on Vercel](https://vercel.app)

## 💼 Business Context & Value Proposition
Personal and small business financial management often suffers from fragmented data, leading to missed due dates, unoptimized cash flow, and poor budget forecasting. 

This system was designed from a Financial Product Management perspective to centralize accounts payable and daily procurement logistics into a single, cohesive dashboard—improving budget predictability and driving data-driven spending habits.

## 🚀 Key Features & Business Logic
- **Accounts Payable Ledger:** Comprehensive CRUD system to log bills, tracking due dates, values, and payment statuses (Pending / Paid).
- **Automated Balance Calculation:** Real-time metrics analyzing total liabilities versus paid amounts to provide instant financial health status.
- **Integrated Procurement List:** A dynamic grocery/resource planning tool mapped to assist with operational supply chain control for daily routines.
- **Data Integrity:** Strict input validation to prevent financial discrepancies or orphaned database records.

## 🛠️ Architecture & Modern Tech Stack
Built using high-performance engineering paradigms to deliver a secure, serverless runtime environment:
- **Language:** **TypeScript**, ensuring strict type-safety, robust component interfaces, and scalable backend logic.
- **Database:** **Neon PostgreSQL**, leveraging a fully managed, serverless relational database schema to guarantee ACID compliance and data persistence.
- **Deployment & Hosting:** **Vercel Platform**, utilized for edge hosting and continuous integration (CI/CD) pipelines triggered directly via version control hooks.
- **AI-Driven Engineering:** Developed in collaboration with **Generative AI systems** to optimize complex SQL queries, refine TypeScript interfaces, and accelerate the architectural design sprint.

## 🗂️ Product & Project Management Framework
- **Domain-Driven Design (DDD) Approach:** Designed the database entity relationship (ER) model focused strictly on the core business domains (Finance and Procurement).
- **MVP Iteration:** Focused first on delivering a bulletproof relational schema for financial entries before scaling the frontend UI features.

## ⚙️ How to Run the Project Locally
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Navigate to the directory:
   ```bash
   cd contas-a-pagar-lista-mercado
   ```
3. Set up your `.env` variables containing your Neon PostgreSQL connection string.
4. Install dependencies and run the local development server:
   ```bash
   npm install
   ```

## 🔮 Future Roadmap
- [ ] **AI-Powered Expense Insights:** Integrate an LLM agent to analyze monthly spending patterns and recommend budget-cutting strategies.
- [ ] **Push Notification Alerts:** Implement automated web push notifications to alert users 48 hours before an account reaches its due date.
