---
title: "Proposal"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LabelVoice – Vietnamese Food Label Reader

## A mobile-first label reader with an AWS serverless backend

### 1. Executive Summary

Small lettering on food packages can be hard to read, particularly for older adults and people who have difficulty with fine print. LabelVoice is an installable, mobile-first progressive web app (PWA) that enlarges label details and reads them aloud in Vietnamese.

Users can scan or type a barcode to search Open Food Facts, or take a label photo and recognize its text on the device. If the search has gaps or finds no product, users can rely on the package itself and review or edit the OCR result. LabelVoice identifies the source and evidence state for every field, including absent or conflicting information and photo text that has not been verified. Supporting both lookup and photo reading makes the app less dependent on one database's coverage.

The app runs through Amazon API Gateway and AWS Lambda, which provide product lookup and optional cloud speech. Amazon DynamoDB stores cached results and quota counts. AWS IAM limits execution access, Amazon CloudWatch gathers logs, and AWS CDK with CloudFormation define and deploy the resources. The serverless setup can adjust to demand, and caching helps avoid repeated calls to outside services.

---

### 2. Problem and Solution

#### The Problem

Ingredient details, nutrition facts, and warnings often appear in small print or on curved, shiny packaging. Barcode search can help locate details, but an online record may leave fields blank or not match the product at hand. Users need to know the source of each detail and which information should be checked against the physical label.

#### The Solution

1. **Look up a barcode.** A user may scan the code or type it in. If Open Food Facts is enabled, LabelVoice displays the available label fields, including ingredients, nutrition, and allergen details.
2. **Read the package itself.** If the lookup does not provide enough information, users can take or choose a photo, crop it, and check or edit the Vietnamese OCR result. Processing stays on the device. The app labels the text as unverified and keeps it separate from the database record.
3. **Check the source and listen.** The display starts with large text and slower speech. Missing or inconsistent fields are flagged, and users may listen to each field and change playback speed.

Users can compare products side by side with a source shown for each field, optionally keep a local history of recent barcodes, and export the visible details as a text summary. They can also search label text for phrases they want to watch. This is a text match only. When details are missing, uncertain, or inconsistent, users should verify them on the actual package, particularly allergens and possible traces. The current deliverable is a PWA. [PWA feature scope](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)

#### Benefits and Evaluation

- **Accessibility.** Large lettering and spoken Vietnamese are intended to help people read important label information on their own. In user sessions, record completion, duration, and the support participants need.
- **Coverage when online records are incomplete.** Track the share of barcode searches that find the right product and whether users can get needed details from label photos when lookup falls short.
- **Clarity of information.** Assess whether users can tell where a field came from and spot unverified or inconsistent data. Record lookup delay and OCR processing time separately on test phones.

---

### 3. Solution Architecture

LabelVoice distributes work between the browser and a serverless backend. The diagram covers production, a separate trial environment, and local development, where Spoonacular provides recipe data.

![LabelVoice architecture](/images/2-Proposal/labelvoice-architecture.jpg)

The diagram uses AWS Architecture Icons and separates the AWS Cloud/Region boundaries, production and trial resources, local processing, and external providers. The attached bundle includes a synthesized trial CloudFormation template, the CDK production/trial definitions, a deployment script and cost-estimation inputs. [Download infrastructure and deployment files (ZIP)](/attachments/LabelVoiceInfrastructure.zip) · [CloudFormation trial template](/attachments/LabelVoiceInfrastructure/cloudformation/LabelVoiceTrial.template.json) · [Bundle guide](/attachments/LabelVoiceInfrastructure/README.md) · [Production stack source](/attachments/LabelVoiceInfrastructure/infra/cdk/lib/labelvoice-production-stack.js) · [Trial deployment script](/attachments/LabelVoiceInfrastructure/scripts/aws_trial.sh)

#### AWS Services Used

| Service | Function |
| --- | --- |
| Amazon API Gateway | Provides a public HTTP API over HTTPS, routes web and API requests to Lambda, and applies request throttling in production and trial. |
| AWS Lambda | Runs Site for the PWA and health checks, Product for barcode lookup, and Speech for cloud speech in production. The trial uses one Lambda with synthetic data. |
| Amazon DynamoDB | Stores cached lookup results, quota counters and short-lived GTIN locks in on-demand tables. TTL expires temporary records. |
| AWS Identity and Access Management (IAM) | Defines Lambda execution roles and scopes permissions for logs, DynamoDB and the optional speech secret as needed. |
| Amazon CloudWatch | Collects API access logs and Lambda logs in CloudWatch Logs for monitoring and troubleshooting. |
| Amazon Simple Storage Service (Amazon S3) | Stores deployment packages in the CDK bootstrap bucket for production and stages the trial Lambda ZIP in a temporary bucket. |
| AWS CloudFormation | Deploys and manages the production and trial stacks generated by AWS CDK. |
| AWS Secrets Manager (optional) | Provides the existing server-side Google Cloud Text-to-Speech API key to the Speech Lambda when a secret ARN is configured. |

AWS CDK describes the infrastructure. The listed services and optional integration match the repository's deployment definitions. [LabelVoice AWS service inventory](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)

#### Component Design

- **Browser.** BarcodeDetector or ZXing handles barcode decoding in the PWA, and Tesseract.js reads Vietnamese text. The service worker saves the app shell and downloaded OCR assets for offline reuse. Product search remains online. Camera frames and label photos remain in the browser. If history is enabled, only the barcode and its timestamp are stored locally.
- **API and data.** The API Gateway HTTP API directs web files and health checks to Site, GTIN requests to Product, and audio requests to Speech. Before reaching Open Food Facts, Product checks the DynamoDB cache. One on-demand table contains cache entries for both matches and misses, quota counters, and temporary locks. Defaults allow 100 product lookups per day, plus upstream limits of 10 per minute and 25 per day. The API is public and does not require accounts.
- **Speech.** Device-based Vietnamese speech is used when cloud speech is off and to play back text recognized from photos. If cloud speech is configured, product-result playback can send text to Google Cloud Text-to-Speech through `POST /v1/speech`. The Speech Lambda enforces quotas before retrieving its key from Secrets Manager. Show the disclosure for every reading route, including a photo that triggers product lookup.
- **Access and monitoring.** Each Lambda receives its own IAM role. CloudWatch stores API and Lambda logs for 14 days in production. The health route returns the handler mode, version, and speech settings. External providers require separate checks.
- **Deployment.** AWS CDK generates distinct CloudFormation stacks for production and the temporary trial. The trial returns synthetic data and puts its Lambda ZIP in a temporary S3 bucket. Production publishes code assets through CDK bootstrap. Although the repository defines the stacks, deployment in the target AWS account still needs to be confirmed. [Production stack](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-production-stack.js)

---

### 4. Technical Implementation

#### Implementation Workstreams

- **On-device reading.** Center the PWA on barcode scanning and photo-based text reading. Retain manual entry for cases when camera access is refused or scanning does not work.
- **Lookup and evidence display.** Validate GTINs, connect Open Food Facts, cache responses, and show each field's source and evidence state. If both are available, distinguish declared allergens from possible traces.
- **OCR and speech.** Support selecting text, reviewing OCR, listening to individual fields, and adjusting speed. Confirm that device speech is available as a fallback when cloud speech cannot be used.
- **Infrastructure and testing.** Review CDK, API routing, IAM access, and quotas. First use synthetic data in trial, then test camera, OCR, Vietnamese speech, and PWA installation on real phones.

#### Technical Requirements

- Run phone trials over HTTPS. On target browsers, check camera permissions, PWA installation, and availability of Vietnamese speech.
- Before production, validate the AWS account and region, official Open Food Facts endpoint, a real provider contact address in the User-Agent, attribution requirements, and data-use terms. Record the provider review before deploying the stack. [Open Food Facts API](https://openfoodfacts.github.io/openfoodfacts-server/api/)
- Keep the optional Google Cloud Text-to-Speech key in the existing Secrets Manager secret and give access only to the Speech role. Make sure users see a disclosure before any reading action that sends text, and verify device speech fallback where supported.

#### Evidence and pilot acceptance

The repository documents local backend, CDK, and browser checks. Acceptance still requires physical-phone trials, observing whether participants can read labels independently, checking provider behavior, and collecting the budget inputs in Section 6. Start device validation with an HTTPS trial using synthetic data. [Local test audit](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/FEATURE_TEST_AUDIT.md) · [Phone and product validation plan](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)

| Acceptance item | Evidence to record |
| --- | --- |
| Barcode and fallback | On each target phone, test camera permission, manual entry, a known barcode, a missing record and an interrupted connection. Record device, browser, task completion and errors. |
| OCR and accessibility | Compare recognized text with clear and difficult physical labels. Test first download and cached offline OCR, large text, keyboard or assistive navigation, and Vietnamese speech controls. Record latency, corrections and assistance needed. |
| Data and operating readiness | Verify source labels, handling of unknown or conflicting fields, opt-in local storage, speech disclosure and quotas. Record pilot resource use, cleanup evidence and decisions before approving longer operation. |

---

### 5. Planned Timeline and Milestones

The plan spans **12 weeks** across six phases. Each phase should be considered complete once its implementation or validation evidence is reviewed.

| Period | Milestone |
| --- | --- |
| Weeks 1–2 | Define the target users, core label-reading flow, and accessibility evaluation criteria. |
| Weeks 3–4 | Build the PWA and implement manual and camera-based barcode lookup. |
| Weeks 5–6 | Integrate Open Food Facts and display the source and evidence state of individual fields. |
| Weeks 7–8 | Complete the label-photo flow, OCR review, speech playback, and options for incomplete lookups. |
| Weeks 9–10 | Check the AWS trial stack with synthetic data, including routing, caching, quotas, and logging. |
| Weeks 11–12 | Validate on physical phones and with target users, review production prerequisites, and hand over operating instructions. |

Section 6 uses a 90-day period to plan AWS spending. At the start of the pilot, record the trial dates and monitoring window that will actually be used.

---

### 6. COST: Budget Estimation

The estimate states a **US$200 AWS target for 90 days**, with a reproducible partial estimate of approximately **US$0.23 per month** under the stated request assumptions. Download the FinOps script and inputs from the [infrastructure bundle](/attachments/LabelVoiceInfrastructure.zip), or view the [estimation script](/attachments/LabelVoiceInfrastructure/scripts/finops/estimate.py) and [assumptions](/attachments/LabelVoiceInfrastructure/scripts/finops/ASSUMPTIONS.md).

#### Resource Investment Time Estimation

This estimate is based on five contributors working 20 hours per week for two weeks in each phase. It accounts for six weeks of team work within the 12-week schedule in Section 5, and assumes each person volunteers their time.

| Project phase | Total estimated hours |
| :---: | :---: |
| Phase 1. Platform setup | 200 hours (5 people × 20 hours/week × 2 weeks) |
| Phase 2. Core feature development | 200 hours (5 people × 20 hours/week × 2 weeks) |
| Phase 3. Testing, deployment and handover | 200 hours (5 people × 20 hours/week × 2 weeks) |
| **Total hours** | **600 hours** |
| **Estimated labor cost** | **$0** |

#### Cost Optimization Measures

- **On-device OCR and speech.** Perform Tesseract OCR in the browser and use built-in device speech when available. Estimate optional Google Cloud speech as a separate cost.
- **Caching.** Store both successful and unsuccessful lookups in DynamoDB to avoid unnecessary provider requests. Let the service worker retain the PWA shell and OCR downloads to reduce repeat transfers.
- **Usage limits.** Manage pilot load with on-demand DynamoDB, ARM64 Lambda, API throttling, reserved concurrency, and application-level quotas.
- **Log retention and trial cleanup.** Keep production logs for 14 days and verify removal of the trial stack and S3 files after phone testing.

#### Budget Control

- **AWS spending target.** Reserve **US$200 before credits** for AWS over the proposal's 90-day period. Keep optional Google Cloud, devices, participant sessions, and paid labor in separate estimates.
- **Monitoring.** Name a billing owner, configure actual and forecast alerts with AWS Budgets, and review Cost Explorer or billing exports. If cloud speech is enabled, monitor Google Cloud charges too. [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- **Approval.** Use pilot data to estimate low, expected, and peak use. Add production and trial AWS costs, check account allowances, credits, support, and taxes, then include Google Cloud and approved delivery expenses in the total.

<details>
<summary>Unit prices and calculation details</summary>

The following public prices are in USD for **Asia Pacific (Singapore), `ap-southeast-1`**, the region configured by default in CDK, and were checked on **29 November 2026**. [AWS Pricing Calculator](https://calculator.aws/)

##### Production costs

| Cost item | Public unit rate in Singapore | What to size or measure |
| --- | --- | --- |
| API Gateway HTTP API | $1.25 per million billable request units in the first tier | Count page, static asset, health, product and speech traffic. Use billed request units for pricing and track response bytes separately for egress. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonApiGateway/current/ap-southeast-1/index.json) |
| AWS Lambda ARM64 | $0.20 per million invocations and $0.0000133334 per GB-second in the first compute tier | Site, Product and Speech each use 256 MiB. Multiply each function's invocation count by its average billed duration in seconds and 0.25 GB, then sum the GB-seconds. Reserved concurrency limits simultaneous executions. The stack specifies no provisioned concurrency. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/current/ap-southeast-1/index.json) |
| DynamoDB Standard on demand | $0.1425 per million read request units (RRU), $0.71 per million write request units (WRU), $0.285 per GB-month at the paid storage tier | Size the product and negative caches, lookup and speech quota counters, and GTIN locks. Reads depend on item size and consistency. Writes include counter updates, locks and cache writes, so measure consumed units for cache hits, misses, throttles and conditional failures. Confirm eligibility for the published storage allowance at the account level. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonDynamoDB/current/ap-southeast-1/index.json) |
| CloudWatch Logs | $0.70 per GB for standard ingestion at the applicable first-tier rates, $0.03 per GB-month for log storage | Track ingested bytes and stored GB-month across one API log group and three Lambda log groups. The production retention is 14 days. Add bytes scanned by Logs Insights at $0.007 per GB if used, and price any added alarms, custom metrics or dashboards. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/current/ap-southeast-1/index.json) |
| Internet data transfer out | $0.12 per GB in the first paid Singapore tier after the applicable shared allowance | Measure cold and cached visits separately. The Site Lambda returns the PWA, OCR engine and Vietnamese model through API Gateway. Also count JSON and optional MP3 responses. Use transferred bytes and verify the remaining account allowance before calculating billable GB. [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/#Additional_Charges) · [AWS data transfer price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSDataTransfer/current/ap-southeast-1/index.json) |
| S3 deployment assets | Standard storage starts at $0.025 per GB-month. PUT/COPY/POST/LIST are $0.005 per 1,000 and GET and most other requests are $0.0004 per 1,000. | In production, include CDK bootstrap and asset publishing, package uploads/downloads and retained ZIP versions. Allocate a share if the bootstrap bucket is shared. Photos are processed in the browser. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/ap-southeast-1/index.json) · [CDK bootstrapping](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html) |
| IAM, AWS CDK and CloudFormation | No separate service fee for the execution roles, CDK tooling or CloudFormation's use of native AWS resource types in these stacks | Carry the cost of the resources created and the deployment assets in their own rows. [IAM pricing FAQ](https://aws.amazon.com/iam/faqs/) · [CloudFormation pricing](https://aws.amazon.com/cloudformation/pricing/) |

**Reproducible partial estimate.** Use the repository's example inputs: 100,000 requests per month and 250 ms average billed Lambda time. For this calculation, count each as one billable HTTP API unit and one Lambda invocation. At 256 MiB, the workload is 6,250 GB-seconds. API Gateway requests cost $0.125, Lambda requests $0.020, and Lambda compute about $0.0833. The total is **about $0.23 monthly, or $0.69 over three matching months**, before free allowances, credits, and tax. This covers request and compute charges only. Measure DynamoDB, CloudWatch, data transfer, and deployment assets to estimate production more fully. The earlier 128 MiB example in the repository predates the split production stack. [Scenario inputs](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/finops/ASSUMPTIONS.md)

During a local test with gzip enabled, the Site handler returned 2,204,518 bytes for the OCR engine and Vietnamese model combined. At the first paid data-transfer tier, 1,000 downloads of those responses would cost approximately $0.25. Use network measurements from the pilot to account for the full page, repeat visits, and audio.

##### Optional voice and the temporary trial

| Cost item | Rate and calculation basis |
| --- | --- |
| AWS Secrets Manager | With cloud voice enabled, allocate $0.40 per secret-month and $0.05 per 10,000 API calls. The production Speech handler reads the existing secret after admitting a request under the speech quotas. Count the actual secret API calls and include the attributable storage time even when an active secret is idle. [AWS price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSSecretsManager/current/ap-southeast-1/index.json) |
| Google Cloud Text-to-Speech | The adapter selects `vi-VN-Neural2-A`. Price the characters sent to Google at $16 per million billable characters at the published Neural2 rate. Verify any Google allowance separately. The code limits speech to 5 attempts per minute, 100 per UTC day, and 4,500 UTF-8 bytes per request. These controls count requests and bytes. Google bills characters. Include speech Lambda, quota writes, secret reads and audio egress in the AWS rows. [Google pricing](https://cloud.google.com/text-to-speech/pricing) · [Speech adapter](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice/google_tts.py) |
| Temporary HTTPS trial | Estimate per run using HTTP requests, one 128 MiB ARM64 Lambda, DynamoDB on demand, API and Lambda logs, egress, and S3 storage and requests for the temporary ZIP. Trial retention is 3 days for API logs and 7 days for Lambda logs. The interactive phone test has a 30-minute automatic cleanup trigger. Include setup and cleanup time and verify that the stack, ZIP and bucket have been removed after the run. [Trial stack](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-trial-stack.js) · [Trial script](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh) |

Include PWA and OCR asset delivery in the AWS estimate. Before production, review Open Food Facts usage terms, attribution, and request limits. Add device purchase or lending, network access, and approved participant expenses to the delivery budget. Base longer-term projections on measured monthly traffic.

</details>

---

### 7. Risk Assessment

| Risk | Mitigation |
| --- | --- |
| Blur, glare, or curved packaging causes OCR errors. | Allow users to adjust the crop, take another photo, or edit recognized text. Clearly label OCR as unverified. |
| Open Food Facts has missing information or differs from the physical label. | Identify the source and evidence state for each field, flag gaps or conflicts, and let users refer to a package photo. |
| The browser denies camera access or lacks a Vietnamese voice. | Preserve manual barcode entry and large text. Test camera and speech on actual devices, and enable cloud speech when configured. |
| External providers are slow, unavailable, or rate-limited. | Apply caching and request quotas, review CloudWatch logs, and offer photo-based reading if lookup is unavailable. |
| Cloud speech sends text to an external provider. | Process photos locally, disclose text transfer before playback, send only the words to be read, and keep the provider key on the server. |
| Traffic spikes, repeated asset downloads or voice usage increase costs. | Review route and provider usage, track billed units, keep throttling and quotas in place, and have an operator respond to alerts or turn off optional speech. |
| Device support or label coverage limits rollout. | Evaluate named Android and iOS devices using real packages and target users. Document completion, errors, and assistance before making accessibility or coverage claims. |

---

### 8. Expected Outcomes

- **User outcome.** The pilot will assess whether older adults and people who find small print difficult can locate and read label information themselves, listen in Vietnamese, and recognize when they should check the package.
- **Technical outcome.** Barcode lookup and Vietnamese OCR are available in the PWA, with photo reading as a fallback for incomplete online data. CDK describes distinct AWS production and trial setups with scoped permissions, request quotas, and logs.
- **Validation outcome.** Trials on physical phones and with users will record task completion, OCR accuracy, and speech clarity before rollout readiness is decided.

#### Technical References

- [LabelVoice source code and deployment guide](https://github.com/nhanhqq/LabelVoice)
- [PWA feature scope](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)
- [AWS service inventory and architecture roles](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)
- [Phone and product validation plan](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)

The linked repository materials are available to users with access to LabelVoice.
