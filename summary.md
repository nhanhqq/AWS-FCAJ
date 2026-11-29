# Internship Report Summary

## Internship Background

**Hoang Quang Nhan** (Student ID: **SE204283**) studies Artificial Intelligence at FPT University HCMC. This report covers his FCJ Cloud Intern placement at Amazon Web Services Vietnam Co., Ltd., scheduled from September 8 to December 31, 2026. The 12-week worklog records training, labs, team work, technical writing, events, and a proposed cloud application.

## Problem Statement

Small print on packaged food can make ingredient, nutrition, and allergen information difficult to access, especially for older adults and people who have difficulty reading fine print. Barcode lookup can help, but online product records may be incomplete, outdated, or mismatched with the package. Users need a readable way to inspect label details and understand which information is sourced, missing, conflicting, or not verified.

## Proposed Solution

The proposal introduces **LabelVoice**, an installable, mobile-first progressive web app (PWA) that presents food-label information in large text and Vietnamese speech. It combines barcode lookup through Open Food Facts with on-device Tesseract.js OCR, so a user can still read a package photo when an online record is unavailable or incomplete. Each field displays its source and evidence state. OCR text remains separate from product data and is marked unverified until the user checks it against the package.

The serverless backend uses Amazon API Gateway, AWS Lambda, Amazon DynamoDB, AWS IAM, and Amazon CloudWatch. AWS CDK defines separate trial and production stacks and synthesizes CloudFormation templates.

## End-to-End Workflow

1. The user scans a barcode with the camera or enters the GTIN manually.
2. The PWA sends the GTIN to the API. The Product Lambda validates it, checks the DynamoDB cache, and queries Open Food Facts when required.
3. The interface presents available fields with source and evidence states. If details are missing, inconsistent, or unavailable, the user selects or captures a label photo.
4. Tesseract.js processes the cropped photo on the device. The user reviews and may edit the transcript; the app keeps it labeled as unverified.
5. The user reads large-text results or listens to individual fields with Vietnamese device speech. If configured, optional cloud playback sends the selected text through the Speech Lambda to Google Cloud Text-to-Speech.

## Additional (Optional)

Optional PWA features include side-by-side product comparison, locally stored recent-barcode history, phrase checking, and TXT export. Cloud speech is optional and requires a configured Google Cloud project and an AWS Secrets Manager secret. The report also includes a hands-on Workshop for local setup, trial deployment, infrastructure review, validation, and cleanup; technical articles on SQS/Lambda processing, S3 presigned uploads, and Bedrock RAG; and participation in Buildrathon Kickoff, AWS CLOUD & AI DAY 2026, and Cloud Mastery.

## COST Estimation

The proposal sets an AWS spending target of **US$200 for 90 days before credits**. Its reproducible example uses **100,000 HTTP API requests per month**, one Lambda invocation per request, **256 MiB** memory, and **250 ms** average billed duration in **Asia Pacific (Singapore), `ap-southeast-1`**:

| Component | Example monthly calculation | Estimated cost |
| --- | --- | ---: |
| Amazon API Gateway HTTP API | 100,000 / 1,000,000 × US$1.25 | US$0.125 |
| AWS Lambda requests | 100,000 / 1,000,000 × US$0.20 | US$0.020 |
| AWS Lambda compute | 6,250 GB-seconds × US$0.0000133334 | US$0.0833 |
| **Partial subtotal** | Request and compute charges only | **About US$0.23/month** |

For three similar months, this subtotal is about **US$0.69**, before free allowances, credits, and taxes. It is not the full production bill. The final estimate must also include measured DynamoDB reads, writes and storage; CloudWatch log ingestion and retention; Internet data transfer; and S3 deployment assets. The proposal supplies Singapore unit rates and sizing guidance for these services. A local gzip test measured 2,204,518 bytes for the OCR engine and Vietnamese model; 1,000 downloads would add approximately US$0.25 at the first paid data-transfer tier.

Optional cloud speech adds AWS Secrets Manager at **US$0.40 per secret-month** and **US$0.05 per 10,000 API calls**, plus Google Cloud Text-to-Speech at a published **US$16 per million billable characters** for the selected Neural2 voice. Device, network, participant-session, and paid-labor expenses are separate from the AWS estimate. Pilot traffic and actual billing data are needed to confirm whether the 90-day target is sufficient.

## Learning Outcomes and Reflection

The worklog progresses through AWS fundamentals and services, IAM, S3, RDS, EC2 Auto Scaling, monitoring, VM migration, Amazon EKS, cost optimization, and CloudFormation. Week 5 records Proposal architecture work, VM migration practice, and EC2 automation with IAM Role, Lambda, and EventBridge. Week 8 records tag-based least-privilege exercises, CloudFormation, and Workshop implementation and testing. Later worklog entries include planned RAG, Terraform, and advanced monitoring activities; they are identified as planned where applicable.

The self-assessment identifies discipline, teamwork, professional conduct, and project contribution as strengths. It also recognizes that AWS technical knowledge, independent troubleshooting, and clear technical updates need further practice. Feedback highlights mentor support and practical learning while recommending more consistent coordination and information sharing.
