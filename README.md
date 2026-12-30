# AI-Powered Data Analytics Automation

Upload an Excel file and receive a dashboard with AI insights by email.

## Workflow
Upload Form → Excel Read → Data Cleaning → Dataset Detection → AI Agent → Dashboard → Gmail

## Tools
n8n, JavaScript, Google Gemini, Gmail

## How to use
1. Import the workflow JSON into n8n.
2. Add your own Gemini and Gmail credentials.
3. Set your email in the Gmail node and upload an .xlsx file.

## Limitations
- Very large files can run out of memory.
- AI insights are based on the first 30 rows only.

## Data
The sample file is a cleaned, random subset of an online retail dataset.
