---
title: "Event 2"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

> **Organizer:** AWS First Cloud AI Journey x Amazon (AWS Study Group)  
> **Date & Time:** 08:30 AM – 12:00 PM, Friday, October 2, 2026  
> **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Ho Chi Minh City  
> **Attendance:** In-person attendee

---

### Event Objectives

* Hear directly from **Dr. Werner Vogels (VP & CTO at Amazon)** on the origins of AWS, engineering distributed systems at global scale, and the future of Cloud & AI in Vietnam.
* Explore the blueprint of **The Renaissance Developer** in the AI era for students, AWS Community Builders, and AWS Heroes.
* Learn practical lessons on AI-accelerated prototyping (*Prototype-First Working Backwards*), risk-based code review, and cultivating engineering pride.

---

### Featured Speaker

* **Dr. Werner Vogels** — Vice President & Chief Technology Officer (VP & CTO) at Amazon.
* Joined by **AWS Heroes**, **AWS Community Builders**, and members of the **AWS Study Group Vietnam** community.

---

### Key Highlights

#### 1. The Origins of AWS & Amazon DynamoDB
* **From Cornell Academia to Amazon:** Reflecting on over 22 years at Amazon, Dr. Vogels recalled initially viewing Amazon as "just a bookshop" until he saw its custom distributed infrastructure operating far beyond commercial software limits.
* **Commercial Database Outage at Scale:** On December 12 (the peak pre-Christmas shipping cutoff), a scale-triggered bug in a commercial shared-disk relational database cluster caused a full-day outage costing millions of dollars.
* **Birth of Dynamo / Amazon DynamoDB:** Alongside his intern at the time, **Swami Sivasubramanian** (now VP of AI at AWS), Dr. Vogels audited Amazon's database access patterns and found that **70% were pure key-value lookups** (e.g., shopping carts by `customer_id`), **20% were single-table queries without joins**, and only **10% were truly relational**. This insight led to **Dynamo**, which later evolved into **Amazon DynamoDB**.

#### 2. Engineering at Scale
* **Observability & Tail Latency (`p99.9`):** Operating without metrics means "flying blind." Median latency (e.g., 1.5s) masks poor experiences for half of all users; teams must measure and pull in the **99.9th percentile** up to the point of diminishing engineering returns.
* **Eliminating Single Points of Failure & Game Days:** Amazon required systems to survive losing an entire data center (Availability Zone) seamlessly and stay functional even with two lost. Running **Game Days** (intentionally severing network links to a data center) exposed hidden manual failover steps and highlighted a critical, often overlooked challenge: **reconciling data when a failed data center comes back online** (*"Everything fails, plan for failure"*).
* **Flipping the IT Economic Model:** Beyond packaging internal infrastructure into **Amazon S3** and **Amazon EC2**, AWS disrupted IT economics by replacing 5–10 year upfront vendor lock-in contracts with **pay-as-you-go**—forcing AWS to earn customer trust every single day.

#### 3. The Renaissance Developer in the AI Era
Building on his **AWS re:Invent 2025 keynote**, Dr. Vogels highlighted **five core qualities** that keep engineers indispensable in the age of AI:
1. **Curiosity & Lifelong Learning:** Languages, databases, and IDEs constantly evolve (from `vi` and Visual Studio to VS Code, Cursor, and Kiro; modern databases like Aurora DSQL). Quoting Grace Hopper: *"The most dangerous phrase in the language is 'we've always done it this way.'"*
2. **Systems Thinking:** Understanding how components interact end-to-end rather than optimizing a single module in isolation.
3. **Ownership:** If AI generates buggy or vulnerable code—or an AI agent escapes its sandbox—**the engineer is accountable**, never the tool, especially in regulated domains like finance, healthcare, or PII handling.
4. **Polymath (T-shaped vs. I-shaped):** Moving beyond narrow "I-shaped" specialization to become **T-shaped** engineers—maintaining deep expertise in one domain while understanding adjacent layers (UI, business logic, query behavior, and emerging practices like *Automated Reasoning & Formal Verification* for proving AI agent guardrails), working within nimble **Two-Pizza Teams** (~10–12 people).
5. **Communication (The Most Underrated Quality):** Practicing clear writing (without outsourcing all writing to AI), translating vague customer asks (*"we need AI"*) into the real underlying problem, choosing fit-for-purpose cost-effective services (e.g., Amazon Rekognition or smaller models over costly frontier models), and articulating business trade-offs like **availability SLAs** (four-nines multi-AZ replication for core checkout/search vs. lower SLAs for recommendations).

#### 4. AI, Prototyping, and Professional Pride
* **Prototype-First "Working Backwards":** While Amazon's classic **Working Backwards** process starts with PR/FAQ documents, AI compresses prototyping from weeks to minutes—so Dr. Vogels encourages **prototyping earlier** to validate ideas before finalizing PR/FAQ documents (noting **Kiro** and **Amazon Q** started as internal prototypes).
* **AI as an Imprecise Compiler & Risk-Based Code Review:** Unlike traditional compilers with structured inputs, AI operates on ambiguous natural language and can hallucinate instead of saying *"I don't know."* Rather than reviewing every output at the same manual speed, **review rigor should match risk**: lightweight checks for meeting summaries, human sign-off for marketing copy, and strict verification for PII, financial, or healthcare code.
* **Professional Pride & Human-Centric Technology:** Much of an engineer's best work runs invisibly behind the scenes (demand forecasting, fraud detection, removing 275 million fake reviews, coordinating 30,000 fulfillment-center robots). Engineers should cultivate internal **professional pride** and remember that **technology is built for people**—AI should amplify uniquely human strengths: *judgment, insight, creativity, and empathy*.

---

### Key Takeaways & Practical Application

* **Purpose-Built Databases:** The *70% key-value / 10% relational* lesson from DynamoDB directly reinforces choosing the right database per access pattern—for instance, using **Amazon DynamoDB** for atomic stock deduction in my Flash Sale architecture (**Blog 1**) alongside **Amazon RDS PostgreSQL** for relational order records.
* **"Everything Fails, Plan for Failure" & Observability:** Applied directly to my serverless workflows by configuring SQS Dead-Letter Queues, Saga Pattern rollbacks in AWS Step Functions, and centralized monitoring in **Amazon CloudWatch**.
* **Responsible & Explainable AI in JD Match CV:** Inspired by Dr. Vogels' emphasis on *Ownership* and *Risk-Based Review*, my **JD Match CV** project avoids black-box candidate rejection—instead, it scores resumes against transparent, locked HR criteria and surfaces **evidence snippets** so human recruiters verify and own the final hiring decision.
* **T-shaped Mindset & Prototype-First Execution:** Deploying an early working prototype of **JD Match CV** on **AWS Lambda Function URL** helped validate real Candidate/HR workflows before finalizing the Workshop documentation, while publishing technical blogs sharpened my communication skills.

---

### Event Experience

Attending the fireside chat with **Dr. Werner Vogels** was one of the most inspiring highlights of my FCAJ internship. Rather than focusing on surface-level AI hype, his candid stories from Amazon's real scaling incidents and the **Renaissance Developer** framework reshaped how I approach my career: focusing on strong systems thinking, taking full ownership of AI-assisted work, and always building technology that genuinely serves people.

### Event Participation Photo

![Group photo at Fireside Chat with Dr. Werner Vogels at AWS Vietnam Office](/images/4-EventParticipated/event2-fireside-dr-werner.jpg)
