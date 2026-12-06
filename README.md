# 🤖 AI-Powered Multi-Agent Manager

An AI-powered business assistant built with **n8n, OpenAI, Google Sheets, and Google Docs**. It uses a manager-and-specialist-agent architecture to understand user questions, route them to the appropriate agent, retrieve relevant business information, and return clear, consolidated responses.

## 🚀 Live Demo

[Try the AI Business Assistant](https://kittykattz45.app.n8n.cloud/webhook/995f9ec2-e7ac-4b8b-88fe-59afa5e92b7f/chat)

> The live chatbot is hosted on an n8n instance. Availability depends on the workflow being active and the instance remaining accessible. Do not enter confidential or personal information.

## 📌 Project Overview

Businesses often need to answer questions across different functions, such as sales performance, financial results, and customer support policies. Finding the right information can involve switching between spreadsheets and policy documents.

This project brings those tasks into one conversational interface. A **Manager Agent** interprets each user question and decides which specialist agent should handle it:

- **Sales Agent** retrieves and analyses sales information from Google Sheets.
- **Finance Agent** retrieves and analyses financial information from Google Sheets.
- **Customer Support Agent** retrieves company policy information from a connected Google Docs document.

When a question involves more than one department, the Manager Agent can call multiple relevant agents, combine their findings, and provide one response.

## 🏗️ Architecture

```text
                         User
                           |
                           v
                    n8n Chat Trigger
                           |
                           v
                     Manager Agent
                           |
             Understands intent and routes query
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
     Sales Agent      Finance Agent   Customer Support
          |                |                |
          v                v                v
    Google Sheets    Google Sheets      Google Docs
    (Sales data)    (Finance data)    (Policy document)
          |                |                |
          +----------------+----------------+
                           |
                           v
                Manager consolidates results
                           |
                           v
                    Chat response
```

## 🧠 Agents and Responsibilities

### 1. Manager Agent — Central Orchestrator

The Manager Agent acts as the main entry point and coordinator.

**What it does:**
- Understands the user's intent and identifies the relevant business area.
- Routes sales questions to the Sales Agent.
- Routes finance questions to the Finance Agent.
- Routes policy and customer-support questions to the Customer Support Agent.
- Calls more than one agent when a question requires cross-department information.
- Combines specialist responses into a clear answer.
- Handles general conversational questions directly when business-data retrieval is not required.

**Example:** For a question about the relationship between sales performance and profitability, it can request sales information from the Sales Agent and financial information from the Finance Agent, then combine the results.

### 2. Sales Agent — Sales Data Analysis

**Data source:** Google Sheets (`Sales` worksheet)

The Sales Agent retrieves relevant sales records and analyses information such as:

- Total sales value and sales volume.
- Number of orders and units sold.
- Average order value, where the required fields are available.
- Best-selling and lowest-performing products.
- Product-wise revenue and quantities.
- Customer purchases and repeat-purchase information, where available.
- Regional and sales-representative performance, where available.
- Sales trends and period-over-period comparisons.

**Data-handling instructions include:**
- Retrieve spreadsheet data before answering sales questions.
- Filter by relevant dates, products, customers, or regions.
- Check order status and exclude cancelled or returned orders from completed-sales metrics when status information is available.
- Avoid double-counting and do not invent missing figures.
- State limitations when the required data is unavailable.

### 3. Finance Agent — Financial Data Analysis

**Data source:** Google Sheets (`Finance` worksheet)

The Finance Agent retrieves financial records and supports analysis of:

- Revenue and revenue trends.
- Operating expenses and expense categories.
- Gross profit and net profit.
- Gross and net profit margins.
- Expense-to-revenue ratio.
- Budget versus actual performance, where available.
- Outstanding receivables and payables, where available.
- Monthly, quarterly, and yearly comparisons.

**Configured calculation definitions:**

- Gross Profit = Revenue − Cost of Goods Sold
- Net Profit = Revenue − All Applicable Expenses
- Net Profit Margin (%) = (Net Profit / Revenue) × 100
- Expense Ratio (%) = (Applicable Expenses / Revenue) × 100
- Revenue Growth (%) = ((Current Revenue − Previous Revenue) / Previous Revenue) × 100

The agent is instructed to calculate metrics only when the underlying data supports them, distinguish sales orders from collected revenue, avoid double-counting, and explain assumptions or missing information.

### 4. Customer Support Agent — Policy-Based Assistance

**Knowledge source:** Connected Google Docs policy document through the `get policy document` tool.

The Customer Support Agent retrieves relevant policy information to answer questions about:

- Warranty coverage and duration.
- Product defects.
- Returns and replacements.
- Refund eligibility.
- Accidental damage.
- Customer-support procedures.

**Policy-grounding instructions include:**
- Retrieve the policy document for policy-related questions.
- Answer using the retrieved company information.
- Do not invent warranty periods, refund conditions, exceptions, or timelines.
- Do not promise refunds or replacements without documented eligibility.
- Explain when the available policy information is insufficient and recommend human verification where needed.

## 🔀 Intelligent Routing Examples

| Example user question | Agent expected to handle it |
|---|---|
| Which product sold the most units? | Sales Agent |
| Who are our top customers? | Sales Agent |
| What were the total revenue and expenses? | Finance Agent |
| What is the net profit margin? | Finance Agent |
| What is the company's return policy? | Customer Support Agent |
| What is the warranty on our best-selling product? | Sales Agent, then Customer Support Agent |
| Compare sales performance with profitability. | Sales Agent + Finance Agent |

## ✨ Key Features

- **Multi-agent architecture:** One Manager Agent coordinates three specialist agents.
- **Intent-based routing:** Questions are directed to the relevant business specialist.
- **Cross-department analysis:** Multiple agents can contribute to a single response.
- **Business-data integration:** Sales and finance information is retrieved from Google Sheets.
- **Policy-document retrieval:** Customer-support answers are grounded in a connected Google Docs policy document.
- **Conversational memory:** Separate memory nodes are configured for the Manager, Sales, Finance, and Customer Support agents.
- **Prompt engineering:** Each agent has role-specific instructions, tool-use rules, accuracy requirements, and response expectations.
- **Grounded responses:** Agents are instructed not to fabricate business figures or company policies.

## 🛠️ Technology Stack

| Technology | Role in the project |
|---|---|
| n8n | Visual workflow automation and agent orchestration |
| OpenAI GPT-5-mini | Language model configured for the Manager and specialist agents |
| n8n AI Agent nodes | Agent reasoning and task handling |
| Google Sheets | Sales and finance data sources |
| Google Docs | Customer-support policy source |
| n8n Chat Trigger | Conversational entry point |
| Agent Memory nodes | Context retention for agent conversations |

## 💬 Example User Journey

**User:** “What is the warranty on our best-selling product?”

1. The Chat Trigger receives the question.
2. The Manager Agent identifies that the question needs both sales and policy information.
3. The Sales Agent checks the Sales worksheet and identifies the best-selling product.
4. The Manager passes the product context to the Customer Support Agent.
5. The Customer Support Agent retrieves the relevant warranty information from the connected policy document.
6. The Manager combines the findings and responds to the user.

The exact answer depends on the records and policy content available in the connected sources.

## 📂 Repository Structure

```text
AI-Multi-Agent-Manager/
├── README.md
├── AI-Multi-Agent-Manager.json
└── .gitignore
```

## ⚙️ Setup and Import

1. Download `AI-Multi-Agent-Manager.json` from this repository.
2. Open your n8n workspace and import the workflow from the file.
3. Configure your own OpenAI credentials for the chat-model nodes.
4. Connect your own Google account and select the spreadsheet containing the `Sales` and `Finance` worksheets.
5. Configure the `get policy document` node with your own Google Docs policy document.
6. Verify the sheet names, document access, agent tools, and memory settings.
7. Activate the workflow and test it with sales, finance, customer-support, and cross-department questions.

**Important:** The public workflow export has account-specific credential references and original spreadsheet/document identifiers removed. Replace the placeholders and reconnect your own accounts and data sources before running it.

## 🔐 Data and Usage Notes

- The workflow requires access to the connected Google Sheets and Google Docs sources.
- The sample business data referenced in the original workflow is described as fictional.
- Do not upload private customer records, API keys, credentials, or confidential company documents to a public repository.
- The chatbot is a demonstration of business-information retrieval and agent orchestration; validate results before using them for operational or financial decisions.

## 🎯 Project Objective

To explore how multiple specialized AI agents can collaborate through workflow automation to make business information easier to access. The project demonstrates intelligent task routing, spreadsheet-based sales and financial analysis, policy-grounded customer support, conversational memory, and consolidated responses through a single chat interface.

## 👩‍💻 Developed By

**Ramya Achar**

Interested in Data Analytics, Business Analytics, Artificial Intelligence, AI Agents, and Workflow Automation.

---

⭐ If you find this project interesting, feel free to explore the workflow and its implementation.
