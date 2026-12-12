# Analytics: Transcripts

![The Transcripts analytics tab with average messages, average cost, and average rating cards, the Topics, user, and Clear All filters, a conversation summary line, and the first conversation card](../images/analytics/transcripts.webp)

## Overview

The Transcripts tab lets you read the conversations people have had with the AI agents, including what the agent retrieved to answer them. See also [OS Analytics: Transcripts](../../os/analytics/transcripts.md), which uses the same viewer.

## Target Audience

**Administrator** | **Analytics viewers** | **Watchers**

## Features

#### Transcript cards
**Average number of messages per conversation**, **Average cost per conversation**, and **Average rating**.

#### Filters
**Topics** (choose several), a user filter (**All users** by default), and **Clear All**.

#### Summary
A line above the list totals the filtered conversations: conversations, user queries, assistant responses, and the average sentiment score.

#### Conversation list
Each conversation shows its message count, estimated cost, creation date, and sentiment (**Positive**, **Neutral**, or **Negative**), paged as "Page X of Y • N total records". Each card also shows:

- the conversation title and topic tag
- **Documents · N** when the agent retrieved documents to answer, and **Tools · N** when it used tools
- the user (their full name, or their username if they have no name), their email, the agent, and the model

#### Conversation Transcript
Click a conversation to read it, with the agent and model named at the top. **Show Details** on a turn reveals its metadata, request context, and **Retrieved Documents**. Before you choose one: "Select a conversation to view its transcript".

The header also repeats the user and their email. Under an agent reply that carries extra context, a row shows **Show Details**, plus **Retrieved Documents** when the agent retrieved documents and a **Tools · N** chip when it used tools.

#### Show Details
![An agent reply in a transcript with Hide Details open, showing the model under Metadata and the flow name, tenant, username, and a Redacted token under Request Context](../images/analytics/transcript_message_details.webp)

**Show Details** expands a panel with:

- **Used N tools**, when the agent called tools: expand it to see each tool call and what it returned
- the model
- the request context: flow, tenant, and username
- the prompt and the session
- the token type; the token itself is shown as _Redacted_
- whether it was a preview, whether it was a proactive prompt, whether the caller was verified, and whether canvas was used

#### Retrieved Documents
![The Retrieved Documents dialog listing three documents, each with its title, a Relevance 70% score, an Open Page button, and the excerpt the agent used](../images/analytics/transcript_documents.webp)

**Retrieved Documents** lists each document with its title and relevance score, an **Open Page** link to the source, and the excerpt the agent used.

#### What is recorded
Whether a user's conversations are recorded depends on their privacy setting and the organization's chat-privacy setting. See [Privacy](../profile/profile-dialog.md#privacy) and [Advanced](../organization-settings/advanced.md).

## How to Use

#### Step 1: Filter
Choose a topic or user to narrow the list.

#### Step 2: Read
Click a conversation and read the transcript. Check **Retrieved Documents** when an answer looks wrong, to see what the agent was working from.
