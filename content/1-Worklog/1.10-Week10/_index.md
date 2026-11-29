---
title: "Week 10 Worklog"
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### OBJECTIVES IN WEEK 10

- Plan a backend that uses both keyword matching and semantic retrieval.
- Connect Amazon S3, AWS Lambda, DynamoDB, and API Gateway in practice.
- Use AWS CodePipeline for serverless deployment automation, and investigate issues with CloudWatch and X-Ray.

### TASKS OF WEEK 10

| Day | Task | Start Date | Completion Date | References |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Hybrid Search planning<br>- Compare keyword-based and vector retrieval.<br>- Describe how each retriever creates candidate results and how the backend combines them. | 23/11/2026 | 24/11/2026 | [Hybrid search paper](https://arxiv.org/pdf/2408.09236)<br>[OpenSearch hybrid search](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 3 | Lab 22 — Lambda, S3, and DynamoDB<br>- Make Lambda resize images when an S3 event occurs.<br>- Write Lambda records to DynamoDB, inspect its execution role, and remove lab resources after the test. | 24/11/2026 | 24/11/2026 | [Lab 22](https://000078.awsfcaj.com/en/1-introduce/) |
| 4 | Lab 23 — Connect the frontend to API Gateway<br>- Configure the sample frontend and expose Lambda-backed API calls for reading, writing, and deleting DynamoDB records.<br>- Configure CORS, then test API requests from Postman and the frontend. | 25/11/2026 | 25/11/2026 | [Lab 23](https://000079.awsfcaj.com/en/1-introduce/) |
| 5 | Team meeting and Workshop review<br>- Review Workshop requirements with the team and settle on the primary workflow.<br>- Look over the initial results and raise blockers.<br>- Review the implementation, architecture, and practical instructions before finalizing.<br>- Demonstrate the main workflow, collect feedback, and make final adjustments. | 26/11/2026 | 26/11/2026 | [Workshop guide]({{< relref "/5-Workshop" >}}) |
| 6 | Labs 24–25 — CI/CD and serverless observability<br>- Build pipelines from the source repository for the AWS SAM backend and frontend, then verify a deployment.<br>- Use CloudWatch logs, metrics, alarms, and X-Ray traces to investigate failures. | 27/11/2026 | 27/11/2026 | [Lab 24 — CodePipeline](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25 — CloudWatch and X-Ray](https://000085.awsfcaj.com/en/1-preparation/) |
| 7 | Supplementary review — Retrieval results<br>- Compare an exact-keyword query with a paraphrased query to see where each retrieval approach is useful. | 28/11/2026 | 28/11/2026 | [OpenSearch hybrid search](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 7 | Supplementary review — Deployment and tracing<br>- Re-examine the pipeline run and identify which logs and traces could help diagnose a failed request. | 28/11/2026 | 28/11/2026 | [Lab 24](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25](https://000085.awsfcaj.com/en/1-preparation/) |

### LEARNING OUTCOMES IN WEEK 10

1. Describe the roles of keyword and semantic retrieval in a Hybrid Search prototype.
2. Integrate a serverless frontend and backend and configure CORS in API Gateway.
3. Explain the path of a commit through CodePipeline and the use of CloudWatch and X-Ray when diagnosing application issues.
4. Finish the Workshop.
