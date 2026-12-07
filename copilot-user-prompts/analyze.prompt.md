---
agent: agent
description: First-pass code impact analysis for a Jira ticket (Jira + Bitbucket MCP)
argument-hint: PROJ-1234, several keys, a sprint, or "backtest PROJ-1234"
---
Use the **jira-ticket-analysis** skill. Follow its ground rules: read-only, no terminal
commands, and file + line evidence for every claim about code.

Ticket: ${input:ticket:Jira key, several keys, a sprint, or backtest KEY}

Read the ticket with the Jira MCP, find the code with the Bitbucket MCP, and give me the
analysis in the skill's template. Ask me before posting anything to Jira.
