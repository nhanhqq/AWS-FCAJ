---
title: "Week 12 Worklog"
weight: 2
chapter: false
pre: " <b> 1.12. </b> "
---

### OBJECTIVES IN WEEK 12

- Design a migration path for RAG on AWS using Amazon RDS for PostgreSQL, pgvector, and Amazon Bedrock.
- Describe reusable infrastructure with Terraform and exercise IAM-based AWS resource controls.
- Configure network and application observation through VPC Flow Logs, Grafana, and CloudWatch.

### TASKS OF WEEK 12

| Day | Task | Start Date | Completion Date | References |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Prepare the RAG migration to AWS<br>- Plan the transfer of documents, embeddings, and text search to PostgreSQL with pgvector.<br>- Identify which components will call the language model through Amazon Bedrock. | 07/12/2026 | 07/12/2026 | [Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/)<br>[pgvector](https://github.com/pgvector/pgvector)<br>[Amazon Bedrock](https://aws.amazon.com/bedrock/) |
| 3 | Labs 30–32 — IAM, network logs, and Grafana<br>- Set IAM boundaries for region, EC2 instance type, and EBS volume configuration.<br>- Enable VPC Flow Logs for traffic analysis and create a sample Grafana dashboard for AWS metrics. | 08/12/2026 | 09/12/2026 | [Lab 30 — IAM governance](https://000064.awsfcaj.com/vi/1-preparation/)<br>[Lab 31 — VPC Flow Logs](https://000074.awsfcaj.com/vi/1-introduce/)<br>[Lab 32 — Grafana](https://000029.awsfcaj.com/vi/1-introduce/) |
| 5 | Planned — Terraform deployment<br>- Represent the RAG resources in Terraform and inspect the plan before applying it.<br>- Verify networking, retrieval, and model calls in AWS. | 10/12/2026 | 10/12/2026 | [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)<br>[Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/) |
| 6 | Planned — Lab 33 on CloudWatch<br>- Review metric expressions, Logs Insights, and metric filters.<br>- Configure alarms and a dashboard to investigate issues after deployment. | 11/12/2026 | 11/12/2026 | [Lab 33 — CloudWatch](https://000036.awsfcaj.com/vi/1-introduce/) |
| 7 | Planned supplementary review — Governance<br>- Review which IAM controls can limit resource creation during testing. | 12/12/2026 | 12/12/2026 | [Lab 30](https://000064.awsfcaj.com/vi/1-preparation/) |
| 7 | Planned supplementary review — Migration readiness<br>- Inspect Terraform updates, compare sample RAG responses, and review monitoring data before deciding whether migration is ready. | 12/12/2026 | 12/12/2026 | [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)<br>[Lab 33](https://000036.awsfcaj.com/vi/1-introduce/) |

### LEARNING OUTCOMES IN WEEK 12

1. Check the AWS RAG design, using PostgreSQL and pgvector for retrieval and Bedrock for generation.
2. Explain how Terraform supports repeatable deployments and IAM limits resource creation.
3. Identify what information to inspect in VPC Flow Logs, Grafana, and CloudWatch.
