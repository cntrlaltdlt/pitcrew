# Pitcrew

**Build AI agents you can trace, test and ship in a weekend.**

Pitcrew is a toolkit that helps student teams put together working AI agents quickly, starting with hackathons. You start from a template, add tools, debug with step-by-step traces, and deploy a public demo endpoint on AWS with one command.

Website: https://cntrlaltdtlt.github.io/pitcrew/

> **Status:** early development. The CLI and templates are being built now. Commands below show the planned interface and may change.

## Why

Hackathon teams lose hours to setup: choosing a model, managing keys, defining tool schemas, setting up retrieval and getting a demo online. Pitcrew handles that so teams can spend their time on the idea.

## Planned usage

```bash
pitcrew new study-buddy --template docs-qa   # scaffold from a template
pitcrew add tool web-search                  # add capabilities
pitcrew dev                                  # local playground with tracing
pitcrew deploy                               # deploy to AWS
```

## Templates

| Template | What it does |
|---|---|
| Docs Q&A | Answers questions about notes, PDFs or project docs, with a citation for each answer |
| Research agent | Searches the web, reads pages and writes a sourced brief |
| Team bot | Discord/Slack bot that answers questions and runs commands |
| Code reviewer | Reviews GitHub pull requests and runs the tests |
| Data analyst | Turns a CSV into answers and charts by writing and running Python |
| Multi-agent planner | A planner assigns tasks to specialist agents and checks their output |

## Architecture

- **Models:** Amazon Bedrock
- **Runtime:** API Gateway + AWS Lambda (the agent loop)
- **Memory:** Amazon DynamoDB
- **Documents and vectors:** Amazon S3
- **Traces and metrics:** Amazon CloudWatch

## Roadmap

- **Now:** CLI prototype, first three templates, local trace viewer
- **Next:** one-command AWS deployment, remaining templates, team projects
- **Later:** evaluation suites, replayable traces for judges, workshops with university tech societies

## Contact

anantjain985@gmail.com
