# Internship Report Summary

## Student and Internship

**Hoang Quang Nhan** (Student ID: **SE204283**) is an Artificial Intelligence student at FPT University HCMC. This report documents his internship as an **FCJ Cloud Intern** at **Amazon Web Services Vietnam Co., Ltd.**, scheduled from **September 8 to December 31, 2026**.

## Training and Worklog

The 12-week worklog follows a progression from cloud fundamentals to hands-on AWS tasks and team deliverables. Topics include IAM, Amazon S3, Amazon RDS, EC2 Auto Scaling, monitoring, virtual-machine migration, Amazon EKS, and cost optimization. Practical work also covers EC2 administration with IAM roles, AWS Lambda, and Amazon EventBridge; tag-based least-privilege access; and infrastructure deployment with AWS CloudFormation.

The later worklog plan extends into RAG on AWS using Amazon RDS for PostgreSQL, pgvector, and Amazon Bedrock, with Terraform, VPC Flow Logs, Grafana, and Amazon CloudWatch. These are recorded as upcoming or planned activities where indicated in the worklog.

## Project Proposal: LabelVoice

The proposal presents **LabelVoice**, a mobile-first progressive web app intended to help older adults and people who find small print difficult to read. Users can search for products by barcode through Open Food Facts or use on-device Tesseract.js OCR to read a food-label photo. Large text and Vietnamese speech support access to the result. Each field includes source and evidence information so users can recognize missing, conflicting, or unverified data and compare it with the physical package.

The proposed backend uses Amazon API Gateway, AWS Lambda, Amazon DynamoDB, AWS IAM, and Amazon CloudWatch. AWS CDK defines separate trial and production stacks and synthesizes CloudFormation templates. The report includes an AWS architecture diagram, deployment instructions, downloadable infrastructure artifacts, and a COST section. Its budget target is **US$200 for AWS over 90 days**; a separate example estimates about **US$0.23 per month** for request and Lambda compute charges under stated assumptions, excluding other service costs and applicable allowances or taxes.

## Technical Communication and Events

The report includes technical writing on AWS event-driven processing with Amazon SQS and Lambda, direct-to-S3 uploads using presigned URLs, and retrieval-augmented generation with Amazon Bedrock. It also records participation in **Buildrathon Kickoff: Code the Future with CMC Global**, **AWS CLOUD & AI DAY 2026: HCMC WATCH PARTY**, and **Cloud Mastery**. The Workshop documents local setup, AWS trial deployment, infrastructure, backend behavior, validation, and cleanup for LabelVoice.

## Reflection

The self-assessment identifies discipline, teamwork, professional conduct, and contribution as strengths. It rates professional knowledge and skills as an area still developing, alongside learning, initiative, communication, responsibility, and problem-solving. Next steps include repeating IAM, CloudFormation, and EC2 automation labs independently, documenting troubleshooting evidence, and giving clearer technical progress updates.

Feedback in the report recognizes the supportive work environment, mentor guidance, and practical learning opportunities. It also suggests more consistent coordination and information sharing to help interns respond to changes promptly.
