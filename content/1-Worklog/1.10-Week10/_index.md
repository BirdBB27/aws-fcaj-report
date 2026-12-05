---
title: "Week 10 Worklog"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Acting as **System Architecture** owner (`feat/worker-matching-comm`), provision and validate the **AWS SAM / CloudFormation (`infra/template.yaml`)** IaC setup in `ap-southeast-1`, the asynchronous stream pipeline (`DynamoDB Streams → ReviewWorker → SQS`), CI/packaging scripts, CloudWatch monitoring, and rollback plan.
* Complete the bilingual (VI & EN) hands-on workshop **5. Workshop (`5-Workshop`)** for **JD Match CV** aligned with architecture diagrams **D01–D05**, publish **Blog 1** on AWS Study Group, and sync **Blog 1–3** (`3-BlogsPosted`) plus attended events (`4-EventParticipated`).

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Provision and validate the **AWS SAM / CloudFormation (`infra/template.yaml`)** infrastructure in `ap-southeast-1` (Web/Worker IAM Roles, S3, DynamoDB, AWS Lambda Function URL, `ReviewWorker`) and seed the sample dataset (54 job listings across 8 companies) | 11/23/2026 | 11/23/2026 | <https://000078.awsfcaj.com/>, <https://000022.awsfcaj.com/> |
| 3 | Finalize the asynchronous pipeline architecture (`DynamoDB Streams → ReviewWorker → SQS`), CI/packaging checks (`npm run package:aws`, `check:security`), CloudWatch alarms, rollback procedure, and sync branch `feat/worker-matching-comm` (**PR #2**, merged to `main` via **PR #6**) | 11/24/2026 | 11/24/2026 | <https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/>, <https://github.com/HauTrungThanh/Match-JD-CV/pull/6> |
| 5 | Reproduce the full **JD Match CV** AWS deployment step by step, verify architecture diagrams **D01–D05** against provisioned resources, and complete authoring the bilingual section **5. Workshop (`5-Workshop`)** including verification and cleanup | 11/26/2026 | 11/26/2026 | <https://workshop-sample.awsfcaj.com/5-workshop/>, <https://workshop-sample.awsfcaj.com/5-workshop/5.1-workshop-overview/> |
| 6 | Publish **Blog 1** on AWS Study Group (*"Handling Flash Sales on AWS with SQS FIFO + Step Functions"*), sync **Blog 1–3** into `3-BlogsPosted`, update `4-EventParticipated`, and verify completion of the **JD Match CV** Workshop | 11/27/2026 | 11/27/2026 | <https://www.facebook.com/groups/awsstudygroupfcj/permalink/2352575125507446/>, <https://workshop-sample.awsfcaj.com/3-blogsposted/> |

### Week 10 Achievements:

* Finalized the **JD Match CV** system architecture on **AWS (`ap-southeast-1`)** via SAM/CloudFormation (`infra/template.yaml`), IAM Least Privilege roles, CloudWatch/Budgets monitoring, and merged branch `feat/worker-matching-comm` into `main` (**PR #2**, **PR #6**).
* Completed 100% of the bilingual (VI & EN) hands-on workshop **5. Workshop (`5-Workshop`)** aligned with diagrams **D01–D05**, annotated screenshots, cost/operations verification, and cleanup instructions.
* Published **Blog 1** to AWS Study Group and synced **Blog 1–3** along with attended AWS/FCAJ events onto the Hugo report site.
