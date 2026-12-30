# ATDS

**A threat-detection platform for small businesses with 5 to 20 Windows computers.**

![The Problems page: six open problems on the left, and on the right one of them explained, with whom to ask and three steps to follow](images/problems.png)

*Made-up data.*

## What it does

An agent on each Windows PC records security-relevant activity, such as programs starting and people signing in. It sends this over an encrypted connection to a server, where 30 rules look for attack patterns. When a rule matches, the business owner sees a problem in plain language: what happened, why it matters, whom to ask and what to do next.

## Results

| Result | Exact figures |
|---|---|
| **One-week pilot on a real office PC, 7 million events** | 7,048,648 recorded by the agent, 5,637,077 stored after filtering (November 2026) |
| **False-alarm rate under 0.02%** (target: under 5%) | 871 alerts from 5,637,077 stored events, or 0.0155% |
| **Alerts then cut by 86%** | From 871 to 126 for the same week, or from 131 to 19 a day, measured by replaying the recorded week |
| **Agent uses under 0.1% of the PC's processor** (limit: 1%) | 0.047%, 0.075% and 0.089% in three short tests on my own laptop |
| **30 detection rules** | Mapped to MITRE ATT&CK |
| **About 7,500 automated tests** | Covering the agent, the server and the installer |

**How the false-alarm rate is counted:** alerts divided by stored events. No attack was run on that PC, so every alert counts as false. One alert can group many events: 10,931 events matched a rule. The rate was measured before the 86% cut.

**The limit of these figures:** the pilot was one PC for one week.

## How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/architecture-dark.svg">
  <img alt="An agent on each Windows PC sends events over an encrypted connection to a server. The server receives them, cleans and filters them, checks them against 30 rules, and stores alerts with their evidence for the dashboard. An anomaly model is planned." src="images/architecture-light.svg">
</picture>

The agent only records and sends; all detection runs on the server. Each alert keeps the events that caused it, so a person can check the evidence. The anomaly model is planned and not built yet.

## More screenshots

**One problem, with the next steps.** *Made-up data.*

<img alt="A problem titled Someone became an administrator, with what ATDS saw, a question to ask first, and four steps to follow if nobody can explain it" src="images/one-problem.png" width="520">

**The same page in dark mode.** *Made-up data.*

![The Problems page in dark mode, with the problem The security record of a computer was emptied open](images/problems-dark.png)

## Case studies

Both describe the project as of October 2026, so their totals are older than the ones above.

- [Security hardening case studies](docs/ATDS_Security_Hardening_Case_Studies.pdf) (PDF, 8 pages): eight security findings, how each was fixed and how each fix was proven.
- [Selected bug reports](docs/ATDS_Selected_Bug_Reports.pdf) (PDF, 8 pages): eight defects, why the tests missed them, and the fix.

## How it was built

I am the sole developer. I use an AI-assisted workflow: one model plans, another builds, and nothing starts or merges without my approval.

## Status

- **Works today:** the agent, the server, the 30 rules, and the dashboard's sign-in and Problems page.
- **Being built:** the rest of the dashboard, including an overview, a page for the health of each computer, and answering and closing problems.
- **Planned:** the anomaly model. Detection today uses rules only.

ATDS has had a one-week pilot. It is not in production use.

## Source code

The source is private because ATDS is intended as a commercial product. I'm happy to walk through it live: [linkedin.com/in/ali-hamami](https://linkedin.com/in/ali-hamami)

© 2026 Ali Hamami. All rights reserved.
