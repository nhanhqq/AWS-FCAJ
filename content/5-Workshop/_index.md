---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

In this workshop, take LabelVoice from a locally running Python site to a short-lived HTTPS deployment on AWS, then review its production setup. The mobile-first PWA gives older adults large text and Vietnamese speech for reading food labels.

The steps are based on commit `ac13457658214a346d6437fe648685a0287fbfbb`. On Windows, run PowerShell examples in PowerShell and Bash examples in Git Bash, from the LabelVoice repository root. After changing terminals, use `pwd` to confirm your location.

## Learning outcomes

- Run the website and Python API at `http://127.0.0.1:8080/`.
- Scan or enter a barcode, read label photos with Tesseract.js, and listen to individual fields.
- Recognize source information, missing fields, and unverified OCR text.
- Inspect the three production Lambdas, DynamoDB cache, IAM roles, and CloudWatch logs.
- Run the HTTPS trial, check the PWA, and verify removal of temporary resources.

## Workshop route

| Section | Activity | Checkpoint |
| --- | --- | --- |
| [5.1 Overview](5.1-Workshop-overview/) | Users and processing flows | Explain device and AWS responsibilities |
| [5.2 Preparation and local run](5.2-Prerequiste/) | Tools, clone, Python server and API | Open the local site and synthetic record |
| [5.3 AWS infrastructure](5.3-Infrastructure/) | CDK, S3 package and DynamoDB | Identify resources for each environment |
| [5.4 Processing and integration](5.4-Backend/) | Lookup, OCR, speech, API and permissions | Exercise success and recovery paths |
| [5.5 Deployment and validation](5.5-Fullstack/) | Trial, physical phone and production | Record results for each environment |
| [5.6 Cleanup](5.6-Cleanup/) | Trial stack, S3 and retained resources | Verify cleanup in CLI and Console |

## Add screenshots

Every **Image to add** callout lists an ID, what the screenshot should show and a proposed filename. Place the images in the workshop site's `static/images/5-Workshop/labelvoice/` folder, then replace the callout with Markdown.

```markdown
![Description of the screenshot](/images/5-Workshop/labelvoice/5-2-local-home.png)
```

Show the operation and its on-screen outcome in each capture. AWS Console screenshots should include the service and resource status. Hide API keys, tokens and account details before sharing.

## Source material

- [LabelVoice repository](https://github.com/nhanhqq/LabelVoice)
- [Current PWA scope](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)
- [AWS service inventory](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)
