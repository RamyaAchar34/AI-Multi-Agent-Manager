# Multi-Agent Manager – n8n AI Workflow

An n8n workflow that uses a central **Manager Agent** to understand a request, route it to the right specialist, and combine the results when a request spans multiple departments.

## Overview

The workflow contains three specialist agents:

- **Sales Agent** – answers questions about orders, customers, products, quantities, regions, sales trends and performance using Google Sheets.
- **Finance Agent** – analyzes revenue, expenses, costs, profitability and financial KPIs using Google Sheets.
- **Customer Support Agent** – answers warranty, return, refund, replacement and support-policy questions using a Google Docs policy document.
- **Manager Agent** – identifies the user's intent, invokes one or more specialist agents, and returns a consolidated response.

## Workflow architecture

`Chat Trigger → Manager Agent → Sales Agent / Finance Agent / Customer Support Agent`

Each agent has its own chat model and conversation memory. The Sales and Finance agents use Google Sheets tools; the Customer Support agent uses a Google Docs tool.

## Requirements

- An n8n instance with the AI Agent / LangChain nodes used in this workflow
- An OpenAI API credential configured in n8n
- A Google Sheets credential with access to your sales and finance spreadsheets
- A Google Docs credential with access to your company policy document

## Import and configure

1. Download `Multi-Agent-Manager.json` from this repository.
2. In n8n, open **Workflows** and choose **Import from File**.
3. Select the JSON file.
4. Open the chat model nodes and select your own OpenAI credential.
5. Open **Sales Data** and **Finance Data**:
   - Select your own Google Sheets credential.
   - Choose the correct spreadsheet and worksheet for each agent.
   - Confirm the sheet columns and data format match your prompts.
6. Open **get policy document**:
   - Select your Google Docs credential.
   - Replace the placeholder with the URL of your policy document.
7. Save the workflow, then test each department separately through the chat trigger.
8. Test a cross-department question, such as comparing sales performance with profitability.

## Example questions

- **Sales:** "Which product had the highest sales?"
- **Finance:** "What were the total expenses in the available data?"
- **Customer support:** "What is the return policy?"
- **Multi-agent:** "Compare sales performance and profitability."

## Important setup notes

- The exported workflow is **inactive** and has been sanitized for sharing. Credential IDs, the original Google Sheets document reference, the Google Docs URL, and instance-specific identifiers have been removed or replaced with placeholders.
- You must connect your own credentials and select your own documents and sheets before running it.
- The sample prompts expect the relevant sales, finance and policy data to exist in those connected sources. The workflow does not include the underlying spreadsheet or policy document.
- Do not commit API keys, OAuth tokens, private customer data, or confidential company documents to GitHub.
- Review the workflow in your own n8n version after import; node availability and configuration can vary by n8n version.

## Built with

- n8n
- OpenAI Chat Model
- AI Agents and agent tools
- Google Sheets
- Google Docs
