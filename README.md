# 🤖 AI-Powered Multi-Agent Manager Using n8n

An intelligent AI-powered business assistant built using n8n, OpenAI, Google Sheets, and Google Docs. The system uses a multi-agent architecture to understand user queries, delegate tasks to specialized AI agents, retrieve relevant business information, and generate consolidated responses.

## 🚀 Live Demo

**[Try the Live AI Chatbot](https://kittykattz45.app.n8n.cloud/webhook/995f9ec2-e7ac-4b8b-88fe-59afa5e92b7f/chat)**

## 📌 Project Overview

Businesses handle different types of queries related to sales, finance, and customer support. Managing these queries through separate systems can be time-consuming.

This project introduces an AI-powered Multi-Agent Manager that acts as a central intelligence layer.

The Manager Agent understands user requests and delegates them to three specialized AI agents:

- Sales Agent
- Finance Agent
- Customer Support Agent

Each agent accesses its respective data source, processes the request, and returns relevant information. The Manager Agent combines the responses and delivers a clear, contextual answer.

## 🏗️ System Architecture

**User → Chat Trigger → Manager Agent → Specialized AI Agents → Data Sources → Consolidated Response**

### 1. Manager Agent
- Understands user intent.
- Identifies the relevant business department.
- Routes queries to appropriate specialized agents.
- Coordinates multiple agents when required.
- Consolidates responses into meaningful insights.

### 2. Sales Agent
**Data Source: Google Sheets**

Handles:
- Sales performance analysis.
- Product and customer information.
- Order and quantity analysis.
- Best-selling and lowest-selling products.
- Regional sales trends.
- Sales comparisons.

### 3. Finance Agent
**Data Source: Google Sheets**

Handles:
- Revenue and expense analysis.
- Gross and net profit calculations.
- Profit margin analysis.
- Revenue growth.
- Financial KPIs.
- Period-over-period comparisons.

### 4. Customer Support Agent
**Data Source: Google Docs**

Handles:
- Warranty-related queries.
- Refund and return policies.
- Product replacements.
- Product defects.
- Customer support procedures.
- Policy-based customer assistance.

## 🛠️ Technology Stack

- n8n – Workflow automation and orchestration.
- OpenAI – AI models and intelligent responses.
- AI Agents – Specialized task delegation.
- Google Sheets – Business data integration.
- Google Docs – Policy document integration.
- AI Memory – Conversational context management.
- Webhook – Chatbot accessibility.

## ⭐ Key Features

- Multi-agent architecture.
- Intelligent query classification and routing.
- Specialized sales, finance, and customer support agents.
- Google Sheets and Google Docs integration.
- Multi-agent coordination for cross-functional questions.
- Conversational memory.
- Context-aware responses.
- Data-grounded financial analysis.
- Policy-based customer support.

## 💡 Example Use Cases

| User Query | Responsible Agent |
|---|---|
| Which product has the highest sales? | Sales Agent |
| What is the total revenue? | Finance Agent |
| Calculate the net profit margin. | Finance Agent |
| What is the company's warranty policy? | Customer Support Agent |
| Compare sales performance with profitability. | Sales + Finance Agents |

## ⚙️ Workflow Configuration

The workflow consists of:
- One Chat Trigger.
- One Manager AI Agent.
- Three specialized AI Agent tools.
- Four OpenAI Chat Model nodes.
- Four Memory nodes.
- Two Google Sheets tools.
- One Google Docs tool.

## 📂 Repository Structure

```text
AI-Multi-Agent-Manager/
│
├── README.md
├── Multi-Agent-Manager.json
└── .gitignore
```

## 🔧 Setup Instructions

1. Download the workflow JSON file.
2. Import it into your n8n instance.
3. Configure your OpenAI credentials.
4. Connect your Google Sheets account.
5. Select the relevant Sales and Finance spreadsheets.
6. Connect your Google Docs account.
7. Configure the company policy document.
8. Test the workflow using different business queries.

Note: Credentials and access to the original Google Drive documents are not included in the exported workflow. Configure your own accounts and data sources before running it.

## 🎯 Project Objective

To demonstrate how multiple specialized AI agents can work together through workflow automation to simplify business information retrieval, financial analysis, sales insights, and customer support.

---

**Developed by Ramya Achar**

*Exploring AI Agents, Business Analytics and Intelligent Automation.*
