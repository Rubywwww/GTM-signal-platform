# GTM Signal Platform

Finds the accounts that are warming up, explains why, and tells Sales and Marketing what to do next.

**[Try the interactive demo](https://rubywwww.github.io/GTM-signal-platform/)** (fictional data)

![Demo walkthrough](demo.gif)

## The problem

A small go-to-market team selling AI into regulated industries. Little budget, no paid intent tools, and a lot of noise. Buying signals were scattered across the news, LinkedIn, the CRM and industry reports. Sales didn't know which accounts to call this week, and Marketing didn't know which themes to build content around.

## What I built

An agentic workflow that collects signals, scores every target account, and turns the result into two outputs:

1. **The Signal Platform**: a live view with rankings, account detail, market signals and insights.
2. **A weekly Slack digest**: a structured summary posted to a team channel. Most people only read this. The platform is there when they want the detail.

```mermaid
flowchart LR
    A[Account signals<br/>hiring, new leaders,<br/>launches, incidents] --> S
    E[CRM engagement<br/>replies, visits,<br/>active contacts] --> S
    M[Market context<br/>regulation, surveys,<br/>trends] --> S
    S[Scoring engine<br/>weights x decay<br/>top 2 per type<br/>market capped] --> R[Ranked accounts<br/>Act now / Nurture / Watch]
    S --> I[Insights<br/>Opportunity / Threat / Watch<br/>next steps for Sales and Marketing]
    R --> P[Signal Platform]
    I --> P
    R --> D[Weekly Slack digest]
    I --> D
```

## How the scoring works

**Three signal families**, each scored separately so you can see what drives a score:

| Family | Examples | Source |
|---|---|---|
| Account signals | New AI leader, public AI failure, AI risk hiring, customer-facing AI launch, rival vendor in place | Web, news, LinkedIn |
| CRM engagement | Active qualified contact, logged reply, webinar or site visit | HubSpot |
| Market context | New regulation, industry surveys, trend clusters | Research, reports |

**Rules that keep the ranking honest:**

- **Weights.** Strong buying moments weigh most.
- **Decay.** Points fade with age: full for 7 days, then 75%, 50%, 25%, then zero. CRM engagement expires after 90 days.
- **No stacking.** Only the top 2 signals of each type count.
- **Market cap.** Market context adds 3 points at most. It nudges, it never decides.
- **Fresh trigger.** A strong signal in the last 7 days moves an account straight to Act now.
- **Per-list tiers.** Fintech, banks, insurers and audit firms each have their own thresholds, because a bank needs more evidence than a fintech.

## What's in the platform

- **Dashboard**: what drives the top scores, biggest moves, latest signals, a heatmap of where activity is building, new areas to explore and competitor moves
- **Rankings**: every list ranked, with the latest signal and a suggested next step
- **Accounts**: each account's score breakdown, signals, score history with reasons, and any competitor in place
- **Competitors**: what each rival does, where they are seen and their latest moves
- **Market**: regulation, surveys and trends, by priority
- **Insights**: Opportunity, Threat or Watch, with next steps for Sales and Marketing

## How it updates

It is not a real-time tool. A scheduled task runs once a week:

1. Claude collects new account signals, market signals and competitor moves.
2. It pulls the latest engagement from HubSpot.
3. It rescores every account and refreshes the insights.
4. It posts the weekly digest to Slack.

Between runs the platform shows last week's picture. Scores still age day by day, because decay is calculated from each signal's date.

## The weekly Slack digest

Every week the platform summarises itself into four sections:

- **Market trends to watch**: new regulation, reports and trends from the last two weeks
- **Hot accounts**: everything in Act now, with the reason
- **Warming up**: the biggest risers that aren't hot yet
- **Insights and next steps**: one action for Sales and one for Marketing per insight

The demo has a "Weekly Slack digest" tab that builds this from the data, with a button to copy it as Slack text.

## Expected outcomes

The platform has only just gone live, so there are no hard results yet. This is what it is built to deliver:

- **Timely news.** Market and account signals arrive while they are still fresh, not weeks later.
- **Clear priorities.** Every account has a score and a tier, so Sales knows who to call this week and who to keep warm.
- **Context for every call.** Each account shows its latest moves and why its score changed, so outreach starts from something real.
- **A plan for the approach.** Insights come with a next step for Sales and one for Marketing, so a signal turns into an action.
- **Less manual research.** The team stops trawling news, LinkedIn and the CRM by hand.
- **Marketing and Sales on the same page.** One weekly digest gives both teams the same view of what matters.
- **Early warning on competitors.** Rival pilots and wins show up before they lock an account in.
- **New areas spotted early.** The heatmap shows where demand is building, including outside the current target lists.

## Tools

Claude (agentic research, scoring and summaries), HubSpot (engagement data), Slack (weekly digest), a single-page HTML front end.

## About this repo

I built the original at UnlikelyAI. This is a rebuilt demo: the companies, people and signals are fictional, and the weights are rounded examples. No company code, data or customer information is included.

To run it, open `index.html` in a browser. No install needed.
