
# AI Market Intelligence Engine

An AI-powered competitive intelligence and growth strategy workflow that transforms public website data into structured, actionable strategic reports with human-in-the-loop approval.

**Built by Abdulkadir Aiyelabegan | AI Growth Lab — Project 01**

[Watch Live Demo](https://www.loom.com/share/674bfc110ab54d02a6e4720cee0fab46) · [Portfolio Case Study](./portfolio-case-study.pdf) · [Sample Report](./sample-intelligence-report.md)

## Project Overview

Growth teams spend significant effort researching competitors, evaluating market positioning and translating fragmented information into actionable strategies.

I built this workflow to automate the research and synthesis process while retaining human oversight over the final output.

## System Architecture

![Workflow Architecture](./workflow-architecture.png)

## Key Features

- Structured research intake
- Automated competitor website extraction
- AI-powered competitive analysis
- Source attribution and research gap identification
- Automated validation of 15 report sections
- Human review and approval
- Conditional decision routing
- Markdown report export

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Firecrawl | Website content extraction |
| Anthropic Claude | Strategic analysis |
| JavaScript | Data transformation and validation |
| REST APIs | Service integration |
| Markdown | Report generation |

## Demonstration Results

The workflow was tested using cAItable, Peec AI and Profound as a competitive intelligence research example.

- 12 connected workflow nodes
- 3 public website sources analyzed
- 15 required report sections validated
- Approximately 2,964 words in the final sample report
- Approval and revision-request paths tested
- Successful Markdown export

These results demonstrate workflow functionality, not measured commercial performance or ROI.

## Human-in-the-Loop Governance

The workflow pauses for a human reviewer before releasing the final report.

- **Approve:** Prepare and export the report.
- **Request Revision:** Record feedback without exporting.
- **Reject:** Record the rejection without exporting.

## Getting Started

1. Download `market-intelligence-workflow.json`.
2. Import the file into your n8n instance.
3. Configure your Firecrawl and Anthropic API credentials.
4. Select an available compatible Claude model.
5. Execute the workflow and complete the research intake form.
6. Review the generated report before approving its export.

API credentials are not included in this repository.

## Repository Contents

| File | Description |
|---|---|
| `market-intelligence-workflow.json` | Sanitized n8n workflow |
| `workflow-architecture.png` | System architecture diagram |
| `sample-intelligence-report.md` | Example generated report |
| `portfolio-case-study.pdf` | Professional project case study |

## Limitations and Future Improvements

This project is an independent working MVP.

Structural validation does not guarantee factual accuracy. Source coverage depends on the supplied URLs, and revision requests are recorded rather than automatically regenerated.

Future improvements include:

- Expanded research source discovery
- Independent factual verification
- Automated revision loops
- Scheduled competitor monitoring
- Persistent research and review records
- Integration with content production workflows

## Author

**Abdulkadir Aiyelabegan**

AI-Native Growth Strategy | GTM | Marketing Automation | Partnerships

[Personal Website](https://abdulkadiraiyelabegan.online/)
