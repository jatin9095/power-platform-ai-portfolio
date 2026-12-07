# Jatin Arya - ITSM, Finance Automation, AI Agents and Power Platform Portfolio

## Recruiter Start Here

Open [`00-START-HERE/portfolio-index.pdf`](00-START-HERE/portfolio-index.pdf) first. The portfolio is organized into a quick-reading PDF layer and a deeper implementation-artifacts layer:

- [`00-START-HERE`](00-START-HERE/) - one-page navigation index for HR and recruiters.
- [`01-PDF-CASE-STUDIES`](01-PDF-CASE-STUDIES/) - detailed PDF case studies explaining the actual business workflows.
- [`02-IMPLEMENTATION-ARTIFACTS`](02-IMPLEMENTATION-ARTIFACTS/) - sanitized workflow definitions, sample payloads, data models, tests, and runbooks.

The detailed case studies cover ITSM Copilot support automation, handwritten finance REM-card capture and reconciliation, and finance document extraction and reporting.

This repository contains redacted portfolio case studies based on enterprise automation, conversational AI, Copilot Studio, Power Platform, Azure AI, and reporting work.

The projects are written as implementation case studies rather than client source-code dumps. They avoid proprietary data while showing architecture, responsibilities, integrations, sample payloads, and delivery approach.

## Focus Areas

- Microsoft Copilot Studio agents
- Conversational AI and chatbot workflows
- Azure AI Foundry and Azure OpenAI patterns
- AI Builder document extraction and confidence-aware review
- Azure Functions for custom parsing, transformation, and API integration
- CLU-style intent routing and response grounding
- Power Apps and Power Automate automation
- Dataverse, SharePoint, SQL, and API integration
- Power BI, Microsoft Fabric-style reporting, and telemetry
- Application Insights, CI/CD, C#/.NET, JavaScript/TypeScript, and Adaptive Cards
- L2/L3 support, troubleshooting, release handover, and adoption

## Case Studies

| Project | Summary | Skills |
| --- | --- | --- |
| [Copilot Studio Service Desk Agent](projects/copilot-studio-service-desk-agent/README.md) | Internal support agent for employee FAQs, ticket guidance, and workflow handoff. | Copilot Studio, Power Automate, Adaptive Cards, Dataverse, Teams |
| [Azure AI Intent Routing Bot](projects/azure-ai-intent-routing-bot/README.md) | Hybrid bot pattern using intent classification, dialog routing, and fallback handling. | Azure OpenAI, CLU concepts, Bot Framework SDK v4, C#/.NET, JSON |
| [Power Platform Finance Automation](projects/power-platform-finance-automation/README.md) | OCR and reconciliation automation for invoice and REM-card workflows. | Power Automate, Python, OCR, Excel, SQL, Power BI |
| [Copilot Support Workflow Hub](projects/copilot-support-workflow-hub/README.md) | Sanitized Copilot Studio and Power Automate support hub with intent routing, case creation, and human handoff. | Copilot Studio, Power Automate, Dataverse, Adaptive Cards, Azure OpenAI, Power BI |
| [AI Invoice-to-Accounting Agent](01-PDF-CASE-STUDIES/04-AI-INVOICE-AGENT/README.md) | Self-hosted LLM agent that reads invoices, runs eight approval checks and routes exceptions to a human reviewer. | Python, FastAPI, SQLite, OCR, self-hosted LLM |

## PDF One Pagers

PDF summaries are available in [`pdf-case-studies`](pdf-case-studies/).

## Note

All content is sanitized and uses sample data. No proprietary client code, credentials, production datasets, or confidential business records are included.

