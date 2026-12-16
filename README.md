<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-dark.png">
  <img alt="VYRON AgentOS: AI agents that do back-office work and ask before they act" src="assets/cover-light.png" width="100%">
</picture>

# VYRON AgentOS

A panel for running AI agents on everyday office work. Each task shows which model did it and what it cost, and a person approves anything that can't be undone.

**Status: demo you can try.** Open [demo.ironvisiontools.com/panel](https://demo.ironvisiontools.com/panel) and choose "Try the demo". There is no sign-up. The company and the tasks in it are made up. On screen the product appears as VyroN Agents OS.

This repository holds pictures and a description of how it works.

## Demo

![An agent sorts three emails, drafts replies and stops for approval](assets/run-demo.gif)

You approve a price ceiling, the agent sorts three sample emails and drafts replies, then it stops and asks. Recorded in test mode. The online demo runs on live Claude models.

## Screens

The task panel replays a scripted day. The runs in the Workspace are live.

| Waiting for the owner | One task, step by step |
| --- | --- |
| ![Four tasks waiting for approval](assets/panel-approvals.png) | ![A payment reminder waiting for approval, with its tool calls](assets/task-approval.png) |
| **A run that stopped to ask** | **Who does what** |
| ![Inbox run waiting for approval](assets/run-approval.png) | ![Org chart of the agents](assets/org-chart.png) |

## How it works

```mermaid
flowchart LR
  A[Request] --> B[Small model<br>judges how hard it is]
  B --> C[Cheapest model<br>that can do the job]
  C --> D[Tools<br>read, sort, draft]
  D --> E{Can it be undone?}
  E -- yes --> F[Done]
  E -- no --> G[Person approves<br>or rejects]
  G --> F
```

## Details worth a look

- **A ceiling before the start.** You see the most a run can cost and approve it. The agent stops and asks before going over.
- **Work goes to the cheapest model that can do it.** A small Claude model sorts the request, and a larger one is used only when the task needs it.
- **Drafts stay drafts.** In the demo nothing is sent, scheduled or paid, even after you approve.
- **Text in an email is treated as data.** An instruction hidden in a message isn't an order to the agent.
- **Every step is logged,** with the model, the time it took and its cost.

## Four live flows in the demo

Inbox triage, invoice reading, appointment drafts and a weekly report. Use made-up text when you try them: what you paste is sent to the AI model provider.

## Built with

React, Node.js and Claude models through the Anthropic API.

## Contact

[ironvisiontools.com](https://ironvisiontools.com) or founder@ironvisiontools.com

<sub>© 2026 IronVision Tools. All rights reserved. This repository is published for viewing only.</sub>
