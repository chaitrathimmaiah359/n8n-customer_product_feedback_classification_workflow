# 🤖 n8n Customer Product Feedback Classification Workflow

## Overview

This project demonstrates how to automate customer product feedback analysis using **n8n** and a Large Language Model (LLM).

The workflow analyzes customer feedback, determines sentiment, categorizes the issue, assigns a priority level, recommends the responsible team, and generates a professional response. This helps organizations reduce manual effort, improve response times, and ensure customer issues are routed to the right teams.

---

## Business Problem

Customer feedback is received through multiple channels such as emails, surveys, support portals, and websites. Manually reviewing every feedback item is time-consuming and can lead to delayed responses or missed critical issues.

Businesses need an automated solution that can:

- Understand customer sentiment
- Identify the type of issue
- Prioritize urgent requests
- Route issues to the correct department
- Improve customer experience

---

## Solution

This workflow leverages AI to automatically process customer feedback and generate structured insights.

The workflow performs the following steps:

1. Accept customer feedback.
2. Analyze the feedback using an LLM.
3. Determine customer sentiment.
4. Classify the issue category.
5. Assign a priority level.
6. Recommend the responsible team.
7. Generate a professional response.

---

## Workflow

Manual Trigger
      │
      ▼
Set Node (Customer Feedback)
      │
      ▼
Basic LLM Chain
      │
      ▼
AI Analysis
      │
      ▼
Markdown Output


---

## Sample Input


The application crashes every time I upload a PDF after the latest update.
This issue is affecting my daily work.


---

## Sample Output

Sentiment: Negative

Category: Bug

Priority: High

Recommended Team: Engineering

Root Cause:
Application crashes while uploading PDF files after the latest release.

Suggested Response:
Thank you for reporting this issue. We apologize for the inconvenience. Our engineering team has been notified and is currently investigating the problem.


---

## Features

- AI-powered sentiment analysis
- Customer issue classification
- Automatic priority assignment
- Team recommendation
- Professional response generation
- Structured output
- Easy integration with ticketing systems

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **n8n** | Workflow automation |
| **Ollama** | Local Large Language Model (LLM) |
| **Llama 3.2** *(or your selected model)* | Natural language understanding |
| **Docker** | Self-hosted n8n deployment |
| **JavaScript Expressions** | Dynamic data transformation |
| **csv** | Report generation |

---

## Business Benefits

- Reduces manual effort for support teams
- Speeds up customer issue triaging
- Ensures consistent issue classification
- Improves response time
- Enables AI-assisted customer support
- Easy to extend with enterprise tools

---

## Future Enhancements

- Read customer feedback directly from Gmail
- Create Jira tickets automatically
- Send Slack or Microsoft Teams notifications
- Store feedback in Google Sheets or a database
- Generate weekly sentiment dashboards
- Multi-language customer feedback support
- AI-powered trend analysis

---

## Repository Structure

.
├── workflow.json
├── README.md
├── screenshot


---

## Learning Outcomes

This project helped me gain hands-on experience with:

- AI workflow orchestration using n8n
- Prompt engineering
- LLM integration with Ollama
- Workflow automation
- Structured AI outputs
- Business process automation

---

## Author

**Chaitra T**

Technical Lead | AI Automation | Workflow Automation | Python | n8n | Generative AI | LLM Applications

---
