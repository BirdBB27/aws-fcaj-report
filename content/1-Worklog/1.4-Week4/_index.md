---
title: "Week 4 Worklog"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Understand the differences and use cases between Relational Databases (Amazon RDS PostgreSQL/MySQL) and NoSQL Databases (Amazon DynamoDB, ElastiCache) in data architectures.
* Practice database provisioning, query optimization, and data migration/replication using AWS DMS and SCT.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Study Amazon RDS (Multi-AZ, Read Replicas, AWS Secrets Manager); **Practice:** Provision, configure, and operate PostgreSQL workloads on Amazon RDS | 10/12/2026 | 10/12/2026 | <https://000005.awsfcaj.com/>, <https://000096.awsfcaj.com/>, <https://000115.awsfcaj.com/>, <https://000116.awsfcaj.com/> |
| 4 | Explore NoSQL Amazon DynamoDB (PK/SK, GSI/LSI, Streams) and Amazon ElastiCache; **Practice:** Ingest and query DynamoDB data using Python (`boto3`) | 10/14/2026 | 10/14/2026 | <https://000060.awsfcaj.com/>, <https://000061.awsfcaj.com/>, <https://000039.awsfcaj.com/> |
| 6 | **Practice:** Migrate and replicate databases using AWS Database Migration Service (DMS) and Schema Conversion Tool (SCT) | 10/16/2026 | 10/16/2026 | <https://000043.awsfcaj.com/>, <https://cloudjourney.awsfcaj.com/2-migrate/> |

### Week 4 Achievements:

* Provisioned, secured (using AWS Secrets Manager), and operated Amazon RDS PostgreSQL instances within Private Subnets.
* Designed NoSQL tables on Amazon DynamoDB with Secondary Indexes (GSI/LSI) and developed Python (`boto3`) scripts for automated data ingestion and querying.
* Practiced using AWS DMS and SCT to extract and replicate data (Full Load & Change Data Capture) from transactional databases to AWS.
