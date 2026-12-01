<div align="center">

# FinMate — The "Pocket CA"
**A proactive, decision-first personal finance manager built with FastAPI, SQLite, and Chart.js.**


[![Live Demo](https://img.shields.io/badge/Live%20App-finmate--znpp.onrender.com-46E3B7?style=for-the-badge&logo=render&logoColor=0b1020)](https://finmate-znpp.onrender.com)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![Auth](https://img.shields.io/badge/Auth-JWT%20%2B%20Bcrypt-6c8cff?style=for-the-badge)](#)
[![Live Demo](https://img.shields.io/badge/Live%20App-finmate--znpp.onrender.com-46E3B7?style=for-the-badge&logo=render&logoColor=0b1020)](https://finmate-znpp.onrender.com)

*Traditional finance apps tell you **where your money went**.*  
*FinMate helps you decide **how much you can safely spend next**.*

</div>
## What Is FinMate?
Most expense trackers are passive logbooks—you only notice overspending after your balance hits zero. **FinMate** works like a digital **Pocket Chartered Accountant (CA)**: it combines expense tracking, **50/30/20** budgeting, **goal locking**, and **forward-looking cash-flow math** into one lightweight app.

### At a Glance

| Module | What It Does |
| :--- | :--- |
| **Live Dashboard** | Shows available funds, monthly income vs. spending, safe daily spend, and recent transactions in a dark-mode UI (`visual.html`). |
| **50/30/20 Budget Planner** | Splits monthly income into **50% Needs / 30% Wants / 20% Savings**, flags categories (`ok`, `warning` >= 80%, `over`), and computes your safe daily limit. |
| **Goal Locker** | Tracks target savings goals with deadlines, calculates monthly savings needed, and moves contributed funds out of your spendable balance. |
| **Decision & Forecast Engine** | Projects your daily balance 30 days ahead (`forecast`) and checks if a purchase is safe before you buy (`affordability`). |
| **1-Click Demo Mode** | Populates sample salary, category budgets, transactions, and a *Goa trip* goal so you can explore the charts immediately. |
## How the Decision Engine Works

FinMate's analytical core lives in [`logic.py`](backend%20finmate/logic.py) and answers two everyday questions simply:
### 1. "Can I Afford This?" (`affordability`)
```text
Safe To Spend = Available Balance - Upcoming Bills - Locked Goal Reserves
```
| Purchase Price vs. Safe Pool | Verdict | Meaning |
| `<= 50%` of Safe To Spend | `comfortable` | Safe to buy without hurting bills or goals |
| `50% – 100%` of Safe To Spend | `possible_but_tight` | Affordable, but leaves little breathing room |
| `> 100%` of Safe To Spend | `not_recommended` | Cuts into upcoming bills or saved goals |
### 2. "Will I Run Out of Cash?" (`forecast`)
Simulates your balance day-by-day for the next **30 days**:
```text
Balance(day) = Balance(day - 1) - Avg Daily Spend - Bills Due + Expected Income + What-If Events
```
If your projected balance dips below `0`, FinMate flags the **exact `first_negative_date`** so you can adjust spending early.
## Architecture

```mermaid
flowchart 
LR
    
UI
["
Dark Dashboard (visual.html
 + Chart.js
)"]
 -->|REST + JWT Bearer| API["FastAPI Backend"]
   subgraph 
API
 ["FastAPI 
Layer
s
"]
        
Auth
["auth.py (JWT 
& 
Bcrypt
)"]
        
Core
["routes_core.py (Funds, Categories, Dashboard)"]
        
Planner
["routes_planner.py (50/30/20
,
 
Goals
, 
Demo Seed
)"]
        Engine["logic.py (Forecast & Affordability)"]
    end
    
    
Core --> ORM
["models.py 
+ database.py 
(SQLAlchemy
)"]
    Planner --> ORM
    
ORM --> DB
[("SQLite 
(finmate.db)")]
```
---

## Tech Stack
| Layer | Technology |
| :--- | :--- |
| **Backend** | Python 3.10+, FastAPI, Uvicorn |
| **Database & ORM** | SQLite, SQLAlchemy |
| **Validation** | Pydantic |
| **Security** | JWT (`python-jose`), Bcrypt (`passlib`) |
| **Frontend** | HTML5, CSS3, Vanilla JS, Chart.js 4.4 |
---

## Project Structure
```text
finmate/
├── README.md                      # Project documentation
├── requirements.txt               # Python dependencies
├── .gitignore                     # Ignores cache, local DB, and env files
├── FinMate_IEEE_Format-1.docx     # Academic research paper (IEEE format)
├── synopsis                       # Project synopsis (PDF)
└── backend finmate/
   ├── main.py                    # FastAPI app entry point
   ├── auth.py                    # JWT creation, verification &  bcrypt hashing
   ├── database.py                # SQLAlchemy engine & session dependency
   ├── models.py                  # ORM models: User, Transaction, UserCategory, Goal
   ├── routes_core.py             # Profile,onboarding, funds, categories, dashboard
   ├── routes_planner.py          # 50/30/20 budget, goals & demo data seeder
   ├── logic.py                   # Cash-flow forecast & affordability algorithms
   └── visual.html                # Interactive dark-theme Chart.js dashboard
```
---
##  Live Demo & Quick Start
Try FinMate directly in your browser without local setup:
- **Live App:** [https://finmate-znpp.onrender.com](https://finmate-znpp.onrender.com)
- **Live API Docs:** [https://finmate-znpp.onrender.com/docs](https://finmate-znpp.onrender.com/docs)
### Run Locally
#### 1. Install Dependencies
```bash
pip install -r requirements.txt
```
#### 2. Start the Backend Server
```bash
cd "backend finmate"
uvicorn main:app --reload --port 8000
```
 API Base URL: `http://127.0.0.1:8000`
- Interactive Swagger Docs: `http://127.0.0.1:8000/docs`
#### 3. Launch the Visual Dashboard
Open `backend finmate/visual.html` in your browser (or serve it via FastAPI / `python -m http.server 3000`), create an account, and click **"Load demo data"** to populate charts and goals instantly.
> **Security Note:** Before deploying, move `SECRET_KEY` in `auth.py` into an environment variable instead of using the development placeholder.
<details>
<summary><b>Click to expand implemented routes</b></summary>
### Core & Onboarding (`routes_core.py`)
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/me` | Get logged-in user profile & onboarding state |
| `POST` | `/onboarding` | Save monthly income & starting funds |
| `GET` | `/funds` | Get starting funds & calculated available balance |
| `PUT` | `/funds` | Update baseline starting funds |
| `GET` | `/categories/defaults` | List default expense/saving categories |
| `GET` | `/categories` | Get user's active categories & monthly limits |
| `POST` | `/categories` | Save/replace user category limits |
| `GET` | `/dashboard` | Fetch balance, monthly totals, category spend & 5 recent txns |
### Budget, Goals & Demo (`routes_planner.py`)
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/budget/plan` | Calculate 50/30/20 split from monthly income |
| `GET` | `/budget/status` | Per-category usage (`ok`/`warning`/`over`) & `safe_daily_spend` |
| `POST` | `/goals` | Create a new savings goal with optional deadline |
| `GET` | `/goals` | List goals with `%` progress & monthly saving target |
| `POST` | `/goals/{goal_id}/contribute` | Add funds to a goal (locks money from available balance) |
| `POST` | `/demo/seed` | Seed sample income, expenses, budgets & a Goa trip goal |
</details>
---

## Research & Team
conceptualized from the IEEE research paper *"FinMate: An Intelligent Personal Financial Manager — The 'Pocket CA'"*:
- **Authors:** Anvi Gupta, Bhoomi Agrawal, Anvi Singh Chauhan
- **Faculty Advisor:** Ms. Meenakshi Jalandra
- **Domains:** Behavioral Finance (Nudge Theory), Cash-Flow Forecasting, Decision Support Systems (DSS)
