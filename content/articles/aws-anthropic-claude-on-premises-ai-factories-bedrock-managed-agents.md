title: AWS and Anthropic Bring Claude Into Customers' Own Data Centers Through AI Factories
dek: Claude models on Amazon Bedrock can now run inference on-premises in AWS AI Factories, and Claude Managed Agents for Bedrock enters preview.
priority: 5
date: 2026-12-02
category: Cloud & Infrastructure
company: Amazon
source: About Amazon|https://aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents
image: /img/news/aws-anthropic-claude-on-premises-ai-factories-bedrock-managed-agents.jpg
image_credit: Tedder / CC BY-SA 4.0 via Wikimedia Commons|https://commons.wikimedia.org/wiki/File:Amazon_AWS_us-west-2_beach_AZ.jpg
---
Amazon Web Services and Anthropic announced on December 2 that Claude models are now available on premises through Amazon Bedrock in AWS AI Factories, with inference running inside a customer's own data center. Amazon described it as a first. The companies also introduced Claude Managed Agents for Amazon Bedrock, which is available in preview.

## How the on-premises option works

AWS AI Factories are dedicated, fully managed blocks of infrastructure that AWS deploys and operates inside a customer's facility. The customer supplies the physical space and power. According to Amazon, each factory includes:

- AWS Trainium chips and Nvidia GPUs
- High-speed, low-latency networking
- High-performance storage and databases

Claude Opus, Sonnet, Haiku and Fable models are accessible through Bedrock in the factories. Claude Code, Claude Cowork and the Claude chat experience can also be configured to use Claude through Bedrock, with inference running in the customer's AI Factory.

On security, Amazon said AWS Nitro v7 provides Zero Operator Access for both Trainium and Nvidia GPUs, and that Bedrock supports Zero Operator Access during inference. It said model providers cannot see customer content and that neither AWS nor model providers use it to train models.

## Customers named

Amazon listed three organizations exploring the offering. Akbank, a private bank in Türkiye, is looking to run Claude in its own data centers. Forlex, a Brazilian legal-technology company, is pursuing AI Factories for its software. Petrobras, the Brazilian energy company, is evaluating them for high-performance computing and AI workloads. Akbank executive vice president Gökhan Gökçay said the bank sees "significant potential" in running Claude on AWS in its data centers.

## Managed Agents in preview

Claude Managed Agents for Amazon Bedrock delivers Anthropic's agent harness as a managed AWS service. Developers define an agent, and Claude plans, writes and runs code, calls tools and works through long-running tasks. Memory stores let it carry what it learns between sessions.

Bedrock runs the agent and stores its memory and session history, while the agent's tools and code run in the customer's own AWS account. Access is controlled through AWS Identity and Access Management. Amazon said customer data is not shared with Anthropic and AWS operators cannot access session data.

## What was not disclosed

The announcement did not give a general-availability date for AI Factories or pricing for either offering.
