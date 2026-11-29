---
title: "Week 11 Worklog"
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### OBJECTIVES IN WEEK 11

- Use Hybrid Search results as context for language-model answers in a RAG workflow.
- Deploy a serverless application with AWS SAM as a hands-on exercise.
- Prepare data and deploy XGBoost in SageMaker, then explore AI coding tools in VS Code.

### TASKS OF WEEK 11

| Day | Task | Start Date | Completion Date | References |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Add Hybrid Search to a RAG workflow<br>- Map how relevant passages travel from the retriever to the model.<br>- Build a chat flow that uses those passages to answer questions written in natural language. | 30/11/2026 | 30/11/2026 | [RAG paper](https://arxiv.org/pdf/2005.11401)<br>[AWS RAG overview](https://aws.amazon.com/what-is/retrieval-augmented-generation/) |
| 3 | Labs 26–27 — API Gateway and AWS SAM<br>- Deploy the sample frontend and inspect API requests with Postman.<br>- Create the Lambda and API Gateway backend using AWS SAM, exercise the sample ride-time and photo-processing functions, and remove resources afterward. | 01/12/2026 | 01/12/2026 | [Lab 26 — Frontend and API Gateway](https://000135.awsfcaj.com/en/1-front-end-deployment/)<br>[Lab 27 — AWS SAM](https://000066.awsfcaj.com/vi/1-introduce/) |
| 4 |  Immersion Day<br>- Transform features in SageMaker Data Wrangler and export the resulting dataset.<br>- Practice training, tuning, deploying, and evaluating an XGBoost model. | 02/12/2026 | 02/12/2026 | []() |
| 5 | RAG testing and refinement<br>- Test the collected documents and compare model responses with the retrieved passages.<br>- Review examples where retrieval produces incomplete or unrelated results. | 03/12/2026 | 03/12/2026 | [AWS RAG overview](https://aws.amazon.com/what-is/retrieval-augmented-generation/)<br>[RAG paper](https://arxiv.org/pdf/2005.11401) |
| 6 | Lab 29 — AWS Toolkit and AI coding tools<br>- Learn to install AWS Toolkit and sign in from VS Code.<br>- Explore coding assistance from Amazon Q and the lab's CodeWhisperer material. | 04/12/2026 | 04/12/2026 | [Lab 29 — AWS Toolkit](https://000087.awsfcaj.com/vi/1-introduce/) |
| 7 | Supplementary review — RAG and SageMaker<br>- Review the RAG evaluation examples and separate checks for retrieval, response generation, and model assessment. | 05/12/2026 | 05/12/2026 | [AWS RAG overview](https://aws.amazon.com/what-is/retrieval-augmented-generation/)<br>[]() |

### LEARNING OUTCOMES IN WEEK 11

1. Describe how a chat interface can use Hybrid Search results to provide model answers.
2. Run and verify a sample serverless deployment using AWS SAM.
3. Prepare features and assess an XGBoost model deployment in SageMaker.
4. Explain how AWS Toolkit and AI coding assistance are used in VS Code.
