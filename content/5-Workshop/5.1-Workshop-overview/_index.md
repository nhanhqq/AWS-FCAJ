---
title: "Overview"
weight: 1
chapter: false
pre: " <b> 5.1 </b> "
---

## Users and purpose

LabelVoice is designed for older adults and anyone who finds small print on food packaging difficult to read. The app brings together barcode search, OCR from photos and Vietnamese audio. Source and evidence details accompany each field for comparison with the package.

## Architecture

![LabelVoice architecture](/images/2-Proposal/labelvoice-architecture.jpg)

The Proposal uses the same diagram. Deployment settings are defined in `infra/cdk/lib/labelvoice-production-stack.js` and `labelvoice-trial-stack.js`.

| Component | Responsibility |
| --- | --- |
| Browser PWA | Camera, barcode decoding, OCR, large text and speech controls |
| Amazon API Gateway | HTTP requests and Lambda routing |
| AWS Lambda | Web assets, product lookup and speech |
| Amazon DynamoDB | Product and negative cache, quota counters and GTIN locks |
| AWS IAM | Separate Lambda execution permissions |
| Amazon CloudWatch | API access and Lambda logs |
| CloudFormation and CDK | Infrastructure definition, synthesis and deployment |
| Amazon S3 | Temporary trial package and CDK deployment assets |
| Secrets Manager | Existing Google TTS secret when enabled |

## Three user flows

1. **Barcode lookup.** Scan a code or type a GTIN. The API checks its format and cache, then queries Open Food Facts if needed. Each result includes its source, time and field evidence.
2. **Label photo.** Choose a photo, crop the text area and inspect the Tesseract.js transcript. The photo remains on the device, and recognized text is editable but labeled unverified.
3. **Speech.** If cloud speech is not configured, the browser reads with an available Vietnamese device voice. When enabled, the speech Lambda sends playback to Google TTS. The photo transcript is read through the device voice.

> **Image to add LV-01**  
> Capture the two primary actions, large text and read-aloud button on the LabelVoice home page. Suggested file `5-1-main-actions.png`.

## Environments

| Environment | Data and resources | Verification |
| --- | --- | --- |
| Local | Python server, synthetic fixture, optional OFF and RAM cache | Port 8080 and health API |
| AWS trial | One Lambda, HTTP API, DynamoDB, temporary S3 package | `trial` or `phone` script with fixture `000000000000` |
| AWS production | Three Lambdas, shared cache and quotas, explicitly configured OFF | CDK synth, diff, deploy and endpoint checks |

Trial lookups rely on synthetic records. To query real products, explicitly enable local OFF or use a production stack that has been configured for it.

## Checkpoint

Describe where photo processing happens, under what condition text is sent to a speech provider, and how the app marks missing or unverified fields. Use `GET /v1/health` to identify the active mode.

[Repository README and diagrams](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb)
