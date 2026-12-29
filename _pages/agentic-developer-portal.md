---
permalink: /agentic-developer-portal/
title: "Agentic Developer Portal"
author_profile: true
excerpt: "A developer portal without the portal: describe your application, and an agent sets up the infrastructure across AWS accounts, with a human approving the plan and production."
---

This is my main project right now. Instead of clicking through a portal's forms, developers describe their application, and an agent sets up the infrastructure across AWS accounts, following best practices that were written down once.

The reference implementation takes a web application from description to production across three AWS accounts. That used to be a two-week exercise with a runbook. With the agent it takes **under an hour**, for about 150 resources and 6 Terraform modules.

## How it works

1. **The rules are written once.** Architecture decisions, security constraints, and deployment steps live in machine-readable runbooks, built on the open-source [Strands Agents SOPs](https://github.com/strands-agents/agent-sop). They use RFC 2119 keywords, so MUST, SHOULD, and MAY each have a defined meaning, and they take parameters, so the same runbook can be reused.
2. **A person sets the parameters.** The developer describes the application and fills in what the runbook asks for.
3. **The agent proposes, a person reviews.** The agent lays out what it intends to do, and someone reviews the plan before it goes ahead.
4. **The agent does the work.** It generates the Terraform and application code, monitors the deployments, and adapts when something fails. Progress is tracked step by step.
5. **A person opens the gate to production.** Dev and staging deploy through the pipeline. Production waits for a manual approval.

## What it builds

![Architecture: three-tier Django application on AWS ECS Fargate with a cross-account CI/CD pipeline. CodePipeline and Terraform in the dev account deploy CloudFront, ALB, ECS Fargate, RDS PostgreSQL, and Cognito to dev, staging, and production accounts, with a manual approval gate before production](/images/talks/aisdlc-architecture.png)

*A three-tier web application, deployed by a single CI/CD pipeline to dev, staging, and production accounts.*

The six Terraform modules cover the VPC, load balancer, CloudFront, ECS, RDS, and Cognito.

## See it presented

I demonstrated it live at the [AWS AI SDLC Workshop in Vienna](/talks/2026-aws-ai-sdlc-vienna) in June 2026. If you're working on something similar, [I'd like to hear about it](/#get-in-touch).
