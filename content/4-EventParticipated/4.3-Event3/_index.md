---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “First Cloud AI Journey: Weekly Meet Up 24/10”

> **Organizer:** AWS First Cloud AI Journey (FCAJ) / AWS Study Group  
> **Date & Time:** 09:00 AM – 12:00 PM, Saturday, October 24, 2026  
> **Location:** AWS Vietnam Office, 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Ho Chi Minh City  
> **Attendance:** In-person attendee

---

### Event Objectives

* Participate in the weekly technical meetup of the **First Cloud AI Journey (FCAJ)** community and AWS student clubs in Ho Chi Minh City.
* Explore five hands-on engineering topics spanning **Vietnamese Voice-AI Contact Centers on AWS**, multi-account resource sharing with **AWS RAM**, AI-driven security testing with **AWS Security Agent**, and production AI agent platforms via **Amazon Bedrock AgentCore** and **Kiro**.
* Exchange practical deployment, security, and cost-optimization lessons directly with industry engineers (Revve AI, Steel Solution, ACB) and AWS Student Club Leaders.

---

### Speakers

* **Kiet Tran** — AI Engineer, Revve AI
* **Long** — Ops / Infrastructure Engineer, Steel Solution (Former FCJ Admin)
* **Thinh** — Engineer, Steel Solution
* **Nguyen Son An** — FCJ Admin, Leader of AWS Student Group
* **Hieu Nghi** — Student Club Leader & **Khoa** — Tech Lead, ACB

---

### Key Highlights

#### 1. Hear, Think, Speak — Building a Vietnamese Voice-AI Contact Center on AWS (Kiet Tran — Revve AI)
* **Conversational Latency Challenge:** Natural human turn-taking pauses average `~200 ms`. High latency (e.g., 5 seconds) causes callers to hang up; Revve AI achieves `~1.8 seconds` end-to-end latency in Vietnam at an average operating cost of `~3,000 VND per call`.
* **Three Voice AI Architectures:**
  * *Cascaded (ASR/STT → LLM → TTS):* Currently the most mature and customizable option for Vietnamese (handling abbreviations, currency normalization like `"500k"`, and domain terms using Amazon Transcribe, Amazon Bedrock, Amazon Polly, or self-hosted models).
  * *Speech-to-Speech (e.g., Amazon Nova Sonic):* Ultra-low latency and natural cadence, though complex reasoning and Vietnamese coverage remain limited.
  * *Full Speech-to-Speech (speech model paired with background reasoning LLM):* Combines low-latency dialogue with deep reasoning for complex tasks.
* **AWS Production Pipeline:** SIP Server → Media Server (**WebRTC over UDP**) → Noise Cancellation → VAD (Voice Activity Detection / Smart Turn-taking) → STT → LLM + Guardrails → TTS; deployed **Multi-AZ** with **GPUs** for fast ASR/TTS inference and **AWS PrivateLink** for private networking. A live demo of an AI recruiter interviewing an AWS Cloud Engineer candidate showcased ~90% intent accuracy.

#### 2. Multi-Account Resource Sharing with AWS Resource Access Manager (AWS RAM) (Long — Steel Solution)
* **Centralized Resource Sharing:** **AWS RAM** shares 40+ AWS resource types (Subnets/VPCs, security configs, unused **EC2 Reserved Instances**, etc.) across AWS Accounts, OUs, or an entire AWS Organization with **zero RAM service fee**.
* **Enterprise & Terraform Best Practices:**
  * Always map **Availability Zone IDs (`AZ ID`)** rather than AZ names when sharing subnets across accounts via Terraform to prevent unexpected cross-AZ data transfer costs.
  * Combine **AWS RAM** with **IAM Policies**, **Organization SCPs** (e.g., blocking `s3:DeleteBucket` organization-wide), **Control Tower / Landing Zone OU structures** (*Infrastructure OU → Security OU → Workload OU*), and continuous auditing via **Amazon EventBridge + AWS CloudTrail**.

#### 3. AI-Driven Security & Automated Penetration Testing with AWS Security Agent (Thinh — Steel Solution)
* **Three Core Capabilities:**
  1. **Design Review:** Audits architectures and Terraform/IaC templates pre-deployment (e.g., flagging an Internet-facing EC2 in a public subnet).
  2. **Security Review:** Integrates into GitHub / GitLab Pull Requests and CI/CD pipelines, analyzing full codebase flow to flag vulnerabilities and post fix suggestions directly on PRs.
  3. **Automated Penetration Testing:** Maps attack graphs against running applications and executes realistic user/login attack flows, producing risk scores, impact analysis, and reproduction steps.
* **Critical Guardrails:** Run automated penetration testing **strictly in SIT/UAT environments—never in Production**. Highlighted why automated security gates are vital in the era of *"vibe coding"* where leaked API keys and misconfigured buckets/ports happen easily.

#### 4. Production AI Agents with Amazon Bedrock AgentCore Runtime & Memory (Nguyen Son An)
* **AgentCore Architecture:** Clarified *AI Agent*, *Agentic AI*, and *Agentic Systems*, introducing the 7 pillars of **Amazon Bedrock AgentCore** (**Runtime, Memory, Gateway, Browser, Code Interpreter, Identity, Observability**) supporting **HTTP, MCP, A2A, and A2U** protocols.
* **AgentCore Runtime:** Serverless per-session **microVM** isolation supporting Docker (ECR) or Zip (CodeBuild) deployments, Git-like versioning, and active-execution-only CPU billing (no charge during idle waits).
* **AgentCore Memory:** Strict per-session isolation (`session_id`), splitting **Short-Term Memory** (with *Git-like Branching* for parallel sub-agents) from asynchronous **Long-Term Memory** using 4 built-in strategies: **Summary**, **User Preference**, **Semantic**, and **Episodic**.

#### 5. Kiro — 24/7 Autonomous AI Agent & Live Automated Code Review Demo (Hieu Nghi & Khoa — ACB)
* **Five Kiro Clients:** Kiro IDE, Kiro CLI, **Kiro R** (persistent 24/7 daemon on VM/EC2), Kiro Web, and Kiro Mobile (Beta); combining **Spec-driven development** (*Plan → Design → Tasks*), persistent memory (*Skills* + *Semantic Knowledge Graph*), and remote control via Telegram / Slack / Discord.
* **Defense Layers & Live Demo:** Tool-level guardrails block destructive AWS actions (such as deleting CloudFormation stacks) pending explicit human approval and redact secrets in logs. The live demo showcased a 24/7 **Telegram-connected Kiro agent** creating GitHub PRs, running 5-minute AWS health-check cron jobs, summarizing daily AI news, and running a **Custom Code Review App** that comments on PRs for security/PII violations against company standards.
* **Context & Token Optimization:** Leveraging **Auto-Compact**, delegating subtasks to smaller **Sub-agents** (e.g., Haiku), and curating auto-loaded **steering files (`.md`)** to avoid unnecessary token burn.

---

### Key Takeaways & Practical Application

* **Security Discipline for Serverless & AI Workloads:** Lessons from **AWS Security Agent** and **AWS RAM** directly reinforce the Least-Privilege patterns applied in **JD Match CV** (dedicated Web vs. Worker IAM Roles, Private S3, company-scoped authorization) and **Blog 2** (Multi-Account IAM Governance).
* **Bridging AI Prototypes to Production:** The **Amazon Bedrock AgentCore** session deepened my understanding of microVM session isolation, Runtime, and Memory—directly complementing **Blog 3** (*Enterprise AgentCore Harness*) and inspiring future voice/AI screening extensions for **JD Match CV**.
* **Engineering Productivity with Spec-Driven Development:** Applying structured *Plan → Design → Tasks* workflows, keeping AI context lean, and enforcing human-in-the-loop approval before any destructive cloud changes.

---

### Event Experience

Attending the **Weekly Meet Up 24/10** in person for over three hours was packed with practical engineering depth—from real production metrics at Revve AI and Steel Solution to live 24/7 Kiro demos from ACB. Engaging directly with experienced cloud engineers and fellow university builders gave me a holistic view spanning multi-account cloud governance, automated security, and production AI agents.
