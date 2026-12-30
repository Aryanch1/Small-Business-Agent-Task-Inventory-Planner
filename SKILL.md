---
name: Small Business Agent Task Inventory Planner
description: "Inventories every repetitive task in a small business and ranks which ones an AI agent should take first by time saved, risk, and ease of checking. Trigger with /small-business-agent-task-inventory-planner, or in plain words such as use Small Business Agent Task Inventory Planner for this. Help trigger: /small-business-agent-task-inventory-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Small Business Agent Task Inventory Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations

Inventories every repetitive task in a small business and ranks which ones an AI agent should take first by time saved, risk, and ease of checking.

## How to trigger this skill

**Command style**

- `/small-business-agent-task-inventory-planner`
- `/small-business-agent-task-inventory-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Small Business Agent Task Inventory Planner for this"
- "Inventories every repetitive task in a small business and ranks which ones an AI agent should take first by time saved, risk, and ease of checking."
- "Run /small-business-agent-task-inventory-planner on my details"

**Help style** - hear what this skill does without running it:

- `/small-business-agent-task-inventory-planner help`
- "What does /small-business-agent-task-inventory-planner do?"
- "What does this skill do?"
- "Explain the Small Business Agent Task Inventory Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. task list with weekly frequency
2. minutes per task
3. error cost notes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score each task on time saved, error cost, and checkability.
2. Rank agent candidates and mark human only tasks.
3. Pick a first pilot task with a two week trial and a success measure.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SMALL BUSINESS AGENT TASK INVENTORY PLANNER RESULT
Ranked agent candidates: <...>
Human only tasks: <...>
First pilot: <...>
Success measure: <...>
```

## Honesty rules

- Never automate a task whose errors cannot be detected before they reach a customer.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Bakery: order confirmations 40 per week at 5 minutes, supplier emails 10 at 10 minutes, custom cake design talks 6 at 30 minutes.

Output:

```
SMALL BUSINESS AGENT TASK INVENTORY PLANNER RESULT
Ranked agent candidates: Order confirmations rank first, supplier emails second.
Human only tasks: Custom cake design talks stay human only.
First pilot: Pilot: order confirmations for two weeks.
Success measure: Success: under 1 minute of owner review per order, zero wrong dates.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
