# Analytics: Cost

![The Cost analytics tab on its Spend view, with Weekly Costs, Monthly Costs, and Total Costs cards and the Cost per Day chart, beside the Usage & latency and Traces tabs](../images/analytics/costs.webp)

## Overview

The Cost tab (listed as **Costs** in the left rail) shows what the AI agents cost to run, how fast they respond, and the individual model calls behind each request. It has three inner tabs: **Spend**, **Usage & latency**, and **Traces**. See also [OS Analytics: Costs](../../os/analytics/costs.md).

## Target Audience

**Administrator** | **Analytics viewers**

Users without permission to see LLM usage get "You do not have permission to view LLM usage analytics."

## Features

#### Spend
**Weekly Costs**, **Monthly Costs**, and **Total Costs**; charts of **Cost per Day**, **Cost by Provider**, and **Cost by LLM**; and a **Cost per User** table (**User Email**, **Total Cost**, **Sessions**, **Last Active**) with a **Traces →** link for each user.

Each cost card carries a sparkline.

**Cost by Provider** is a ring chart of how spend splits across model providers, for example OpenAI, Anthropic, and Other. **Cost by LLM** ranks models from most to least expensive.

**Cost per User** is paged, and **Traces →** opens **Traces** filtered to that user.

#### Usage & latency
**LLM spend**, **Tokens**, **LLM calls**, and **Latency p95**, with charts of **Spend over time**, **Spend by model**, and **Latency by model**.

**Tokens** splits input and output, and **Latency p95** shows the average beside it. **Spend over time** stacks the daily cost of every traced call by the service that made it (chat, embeddings, memory, and so on), with a legend naming each service.

**Spend by model** ranks each model's cost and number of calls. **Latency by model** shows each model's median (p50) and 95th-percentile (p95) response time.

Per-agent figures only count calls traced since agent tagging was introduced. Earlier calls have no agent tag, so filtering by agent leaves them out.

#### Traces
Every request, with **Started**, **Service**, **User**, **Latency**, and **Cost**, filterable by service and user. Click one to see its steps (**Observations**) and **Open transcript** to read the conversation.

Traces are listed newest first, with the total number of traces, and the list is paged.

Filter by service (**All services**) and by user (**All users**); **Clear** appears when either filter is set and resets both. Services include, for example, _retrieval_, _chat_, and _memory_extraction_. Calls with no user attached show **Anonymous**.

#### Trace detail
![The Traces tab with a chat trace open beside the list, showing its trace ID, latency, cost, and 17 observations, the user, session, environment, and start time, and a timeline of observations with time, tokens, and cost](../images/analytics/cost_trace_detail.webp)

Clicking a row opens the trace detail beside the list; click **×** to close it. The detail shows:

- the service and the trace ID
- latency, cost, and the number of observations
- the user, session, environment, and start time
- **Observations**: every step of the call (middleware, model calls, tools) on a timeline, with the time, tokens, and cost of each

## How to Use

#### Step 1: Check spend
Open **Spend** to see this week's and this month's costs.

#### Step 2: Find what drives it
Use **Cost by LLM** and **Cost per User** to find the expensive models and heaviest users.

#### Step 3: Investigate slow or costly requests
Open **Traces**, filter to a user, and click a request.
