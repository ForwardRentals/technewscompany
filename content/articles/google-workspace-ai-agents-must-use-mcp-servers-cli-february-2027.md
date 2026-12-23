title: Google Will Require External AI Agents to Use Workspace MCP Servers or CLI From February 1, 2027
dek: The company says direct REST API calls by AI agents will be blocked, and paid usage tiers for Gmail, Drive and Calendar begin April 1, 2027.
priority: 5
date: 2026-12-22
category: Cloud & Infrastructure
company: Google
source: Google Workspace Updates blog|https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html
---
Google has said that from February 1, 2027, AI agents that reach Google Workspace data must do so through Google's Workspace MCP servers or its Workspace command-line interface, rather than by calling Workspace REST APIs directly. The requirement was set out in a November 24 post on the Workspace Updates blog, and coverage on December 22 by TechStartups pointed to a revised Workspace AI Tools Addendum.

## What Google is changing

Google made two tools generally available alongside the policy:

- **Workspace MCP servers:** Google-hosted servers built on the open Model Context Protocol, giving cloud and web agents prebuilt tools for Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat and Tasks. Google says Keep is coming later.
- **Workspace CLI:** A tool for local environments such as terminals, virtual machines and containers, with agent skills, command discovery and scoped sign-in.

Developers whose OAuth clients serve agents are asked to mark them as "Use this client for an AI-powered agent" and keep non-agent features on a separate client. Google says this lets administrators manage agents like other connected apps.

## Usage tiers and dates

Google is also introducing two usage tiers, beginning with Gmail, Drive and Calendar:

- **Standard:** No cost, with published rate limits. Google says more than 99% of active developers already operate within it.
- **Scaled:** Higher limits. From April 1, 2027, customers pay only for usage above daily free allowances.

Projects that exceed Standard limits can be marked internal by a Workspace admin if they are used only inside an organization, or linked to a billing account to move to the Scaled tier. Otherwise Google says they will be throttled to Standard limits.

## Admin controls and restrictions

Administrators get controls under Security > API Controls in the Admin console to manage agent access, require human confirmation for sensitive actions and view agent audit logs. Existing data loss prevention rules apply automatically to agent use.

According to TechStartups, the addendum bars using covered data to "develop a product or service that is similar to a GWS Service," and limits data retention, model training and fine-tuning on data obtained through Workspace integrations. The Google post says the addendum also prohibits activities such as long-term storage of API-derived data and scraping Workspace APIs.

## Why it matters

The change affects startups and enterprise tools that built agents on direct Workspace API access, which will need to migrate before February 1. It also gives Google a single, metered route for agent traffic into some of its most widely used products. Google has not said how many third-party agents currently rely on direct REST access.
