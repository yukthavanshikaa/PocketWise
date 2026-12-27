# 💰 PocketWise – AI-Powered Student Expense Tracker

PocketWise is an AI-powered personal expense tracking application designed especially for students. It helps users record daily expenses, categorize spending, analyze financial habits, and receive personalized savings and basic investment suggestions.

The project combines a simple web interface with AI-powered agents to make expense management easier, smarter, and more personalised.

## 🎯 Objectives

Track daily expenses easily.

Automatically categorise expenses using AI.

Analyse spending patterns.

Calculate total spending and savings percentage.

Provide personalised savings suggestions.

Provide basic investment suggestions for educational purposes.

Help students develop better financial habits.

## ✨ Features

### 📝 Expense Tracking

Users can add expenses with:

Description

Amount

Category

Date

### 🤖 AI Expense Categorisation

The AI agent analyses an expense description and assigns an appropriate category.

Examples:

Lunch at restaurant → Food

Bought a new shirt → Shopping

Uber to college → Transportation

### 📊 Expense Analysis

PocketWise analyses spending and provides:

Total expenses

Category-wise spending

Spending patterns

Savings percentage

### 💡 Savings Suggestions

The system provides suggestions based on spending behaviour to help users reduce unnecessary expenses and improve savings.

### 📈 Investment Suggestions

PocketWise provides basic, educational investment suggestions based on the user's spending and savings information.

Investment suggestions are for educational purposes only and are not professional financial advice.

## 🧠 AI Agents

The project uses AI-powered components for:

Expense categorization

Expense analysis

Savings recommendations

Investment suggestions

## 🛠️ Technology Stack

Frontend

HTML

CSS

JavaScript

Jinja2 Templates

Backend

Python

Flask

Database

SQLite

AI

Google Gemini API

Google GenAI Python SDK

Tools

VS Code

Git

GitHub

Deployment

Not currently deployed. A platform such as Render could be used;
see the Deployment section for requirements and limitations.

## 🏗️ Application Workflow

User enters an expense
        ↓
Flask receives the expense
        ↓
AI categorises the expense
        ↓
Expense is stored in SQLite
        ↓
Spending data is analysed
        ↓
Savings/investment suggestions are generated
        ↓
Results are displayed to the user

### Verified architecture (from the source code)

- **Flask routes (`app.py`):**
  - `GET /` — lists stored expenses and renders the home page.
  - `POST /add-expense` — receives a description and amount, categorises the
    expense with the expense agent, and saves it.
  - `GET /analyze?monthly_income=<amount>` — runs the multi-agent workflow
    over all stored expenses and returns the analysis as JSON.
- **Agents (`agents/`):** `expense_agent.py` (AI categorisation using the
  Google Gemini API), `analysis_agent.py`, `savings_agent.py`,
  `investment_agent.py`, and `workflow.py`, which orchestrates the
  multi-agent analysis.
- **Database (`database/database.py`):** SQLite file `pocketwise.db`,
  created automatically on startup. The `expenses` table stores `id`,
  `description`, `amount`, `category`, and `date`. The database file is
  excluded from Git via `.gitignore`.

## 📁 Project Structure

PocketWise/
│
├── agents/
│   └── AI agent modules
│
├── database/
│   └── database.py
│
├── static/
│   └── CSS / JavaScript / static assets
│
├── templates/
│   └── HTML templates
│
├── app.py
├── requirements.txt
├── .gitignore
└── README.md

## ⚙️ Installation

1. Clone the repository

git clone https://github.com/yukthavanshikaa/PocketWise.git
cd PocketWise

2. Create a virtual environment

macOS / Linux:

python3 -m venv venv
source venv/bin/activate

Windows:

python -m venv venv
venv\Scripts\activate

3. Install dependencies

pip install -r requirements.txt

## 🔑 API Key Configuration

PocketWise uses the Google Gemini API for AI-powered functionality.

The application reads the key from the `GEMINI_API_KEY` environment variable
(see `agents/expense_agent.py`, which loads a local `.env` file with
python-dotenv).

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_api_key_here
```

Replace `your_api_key_here` with your own Google Gemini API key. The `.env`
file is listed in `.gitignore` and must never be committed. Alternatively,
set `GEMINI_API_KEY` directly as an environment variable in your shell or in
your hosting platform's environment settings.

Never upload API keys, passwords, or other secrets to GitHub.

## ▶️ Run the Application

Start the Flask application:

python app.py

Then open:

http://127.0.0.1:5000

in your browser.

> **Development only:** `app.py` currently starts Flask with `debug=True`.
> Debug mode is for local development only and must be disabled in
> production. For production, run the app behind a WSGI server such as
> Gunicorn (see Deployment below) with debug mode off.

## 🚀 Deployment

PocketWise is a Flask web application and can be hosted on a platform such
as Render. It is an academic project and is not claimed to be
production-ready.

Gunicorn is not currently included in `requirements.txt`. Before using it as
the production server, install it and add it to `requirements.txt`:

```bash
pip install gunicorn
```

Then the start command would be:

```bash
gunicorn app:app
```

Set `GEMINI_API_KEY` in the hosting platform's environment settings; do not
commit a `.env` file.

Note on data persistence: expenses are stored in a local SQLite file
(`pocketwise.db`). On hosting platforms with ephemeral filesystems, this
file will not persist across restarts or redeploys, so stored expenses would
be lost. A managed database would be needed for durable production storage.

## 🧪 Example

Input

Description: Lunch at restaurant
Amount: ₹250

AI Categorization

Category: Food

Analysis

Total Expenses: ₹2,500
Savings Percentage: 25%

The application can then generate suggestions based on the user's spending behavior.

## 🔮 Future Enhancements

User authentication and profiles

Interactive financial dashboards

Monthly and yearly reports

Budget planning

Financial goal tracking

Expense prediction

PostgreSQL support for persistent production data

Mobile application

Personalized notifications

Advanced financial analytics

## 🎓 Project Information

Project Name: PocketWise – AI-Powered Student Expense Tracker

Domain: Artificial Intelligence / Agentic AI / FinTech

Technologies: Python, Flask, SQLite, Google Gemini, HTML, CSS, JavaScript

## 👨‍💻 Contributors

PocketWise is a collaborative academic project demonstrating the use of
AI-powered agents for personal expense management and financial awareness.

- **M V Rahul** — original code contribution (initial multi-agent project
  commit).
- **Yuktha Vanshika** — project documentation (README).

Original commit authorship is preserved in the repository history.

## 📄 License

This project was developed for educational and academic purposes.
No formal licence is currently specified, and there is no LICENSE
file in this repository.
