# 💰 AI-Powered Expense Approval System Using LangGraph and HITL

## 📌 Project Overview

The AI-Powered Expense Approval System is an intelligent expense management application developed using Python, LangGraph, LangChain, and Ollama.

The system analyzes employee expense requests using an AI language model and manages the approval process through an automated workflow.

It automatically approves expenses within a predefined limit and sends higher-value expenses for human approval using Human-in-the-Loop (HITL).

## 🎯 Project Objectives

- Automate employee expense analysis.
- Reduce manual expense verification.
- Implement AI-powered expense recommendations.
- Support human approval for high-value expenses.
- Manage approval workflows using LangGraph.
- Monitor AI execution using LangSmith.

## ✨ Key Features

- **AI Expense Analysis:** Uses Llama 3.2 to analyze expense descriptions.
- **Automatic Approval:** Automatically approves expenses of ₹500 or below.
- **Human-in-the-Loop:** Requests human approval for expenses above ₹500.
- **Approval and Rejection:** Supports human decisions to approve or reject expenses.
- **Workflow Management:** Uses LangGraph to manage application execution.
- **Execution Monitoring:** Uses LangSmith for tracing and debugging.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| LangGraph | AI workflow orchestration |
| LangChain | LLM integration |
| Ollama | Local AI model execution |
| Llama 3.2 1B | Expense analysis |
| LangSmith | Monitoring and tracing |

## ⚙️ System Workflow

1. Employee submits an expense request.
2. The application receives employee name, expense description, and amount.
3. Llama 3.2 analyzes the expense using Ollama.
4. LangGraph checks the expense amount.
5. Expenses up to ₹500 are automatically approved.
6. Expenses above ₹500 are paused for human approval.
7. The human provides an approval or rejection decision.
8. The workflow resumes and updates the final expense status.

## 🏗️ Project Architecture

```text
Employee Expense Input
         |
         v
   LangGraph Workflow
         |
         v
   AI Expense Analysis
    (Ollama + Llama 3.2)
         |
         v
   Conditional Routing
         |
    +----+----+
    |         |
 Amount <=500 Amount >500
    |         |
    v         v
Auto Approval Human Approval
    |         |
    |    interrupt()
    |         |
    |    Human Decision
    |         |
    |    Command(resume)
    |         |
    +----+----+
         |
         v
    Final Status
  Approved / Rejected
```

## 📂 Project Structure

```text
AI-Expense-Approval-System/
│
├── expense.py
├── requirements.txt
├── README.md
└── .gitignore
```

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Expense-Approval-System.git
```

### 2. Navigate to the Project Folder

```bash
cd AI-Expense-Approval-System
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Install Ollama

Download Ollama from:

https://ollama.com/download

### 5. Download the AI Model

```bash
ollama pull llama3.2:1b
```

### 6. Configure LangSmith

Set the following environment variables in PowerShell:

```powershell
$env:LANGSMITH_API_KEY="YOUR_API_KEY"
$env:LANGSMITH_TRACING="true"
$env:LANGSMITH_PROJECT="Expense-Approval-System"
```

Replace `YOUR_API_KEY` with your own LangSmith API key.

### 7. Run the Application

```bash
python expense.py
```

## 🧪 Example Execution

**Input:**

```text
Employee Name: Muthu Raj
Expense Description: Laptop Repair
Expense Amount: 5000
```

**AI Analysis:**

The AI model analyzes the expense and generates a recommendation.

**Human Approval:**

```text
Enter approved or rejected: approved
```

**Final Output:**

```text
Expense Status: APPROVED
```

## 🔄 Human-in-the-Loop Implementation

The project uses LangGraph's `interrupt()` function to pause the workflow and request human intervention.

The `Command(resume=...)` functionality resumes the workflow after receiving the human decision.

This approach combines AI-based analysis with human supervision.

## 📊 Monitoring with LangSmith

LangSmith is integrated to monitor and trace the AI workflow execution.

It helps inspect LLM calls, workflow execution, and errors during development.

## 🚀 Future Enhancements

- Develop a Streamlit-based interactive dashboard.
- Add employee and administrator login.
- Store expense records using SQLite or PostgreSQL.
- Generate expense reports.
- Add email notifications for approval requests.
- Implement role-based access control.
- Add configurable approval limits.

## 🎓 Learning Outcomes

- Understanding LangGraph workflow orchestration.
- Integrating local LLMs using Ollama.
- Implementing Human-in-the-Loop AI applications.
- Working with conditional routing and state management.
- Monitoring AI applications using LangSmith.

## 👨‍💻 Author

**Muthu Raj**

GitHub: https://github.com/muthuraj9345

---

⭐ If you find this project useful, consider giving the repository a star!
