# N8N Jira Bug Reporter

An automated n8n workflow that uses AI to analyze QA error logs and automatically creates structured bug reports in Jira.

## Overview

This project streamlines the QA process by taking raw error logs, parsing them with LLMs, and converting them into actionable Jira tickets with defined severity, steps to reproduce, and other vital details.

### Workflow Diagram

![Workflow Diagram](./workflow_diagram.png)

## Features

- **Error Log Input**: Triggered via an AI Chat interface where users can input text/error logs.
- **AI Log Analysis**: Utilizes a powerful Groq-hosted LLM (`llama-3.3-70b-versatile`) acting as a Senior QA Engineer to parse logs.
- **Structured Output**: Forces the LLM to adhere to a structured JSON output containing:
  - Title
  - Severity
  - Environment
  - Steps to Reproduce
  - Expected Result
  - Actual Result
  - Error Message
  - Additional Details
- **Jira Integration**: Automatically creates a "Bug" issue in a configured Jira project using the structured data.

## Setup Instructions

1. **Import Workflow**: Import `My workflow 3.json` into your n8n instance.
2. **Configure Credentials**:
   - Set up your **Groq API** credentials to access the LLM.
   - Set up your **Jira Software Cloud API** credentials to allow ticket creation.
3. **Customize Project Settings**: Ensure the Jira node points to your specific Project ID and Issue Type configuration.

## Requirements
- n8n instance
- Groq API Key
- Jira Software Cloud Account
