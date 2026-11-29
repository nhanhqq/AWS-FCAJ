---
title: "API Gateway, IAM and Secrets"
weight: 3
chapter: false
pre: " <b> 5.4.3 </b> "
---

## 1. Production routing

In `infra/cdk/lib/labelvoice-production-stack.js`, locate `targets` to review the production routes. This HTTP API uses payload format 2.0 with an automatically deployed `$default` stage.

| Route | Function | Result |
| --- | --- | --- |
| `GET /` | Site | HTML |
| `GET /{proxy+}` | Site | Allowed CSS, JavaScript, OCR model and assets |
| `GET /v1/health` | Site | Handler status, version, mode and speech flag |
| `GET /v1/products/{gtin}` | Product | Product JSON or error |
| `POST /v1/speech` | Speech | MP3 or JSON error |

The public reader is limited to 10 requests/second with a burst of 20. Reserved concurrency is 8 for Site, 2 for Product and 1 for Speech. Once production is deployed, compare each integration under **API Gateway → LabelVoiceProduction → Routes**. Trial sends requests to a single shared handler.

> **Image to add LV-12**  
> Capture production route integrations, or label a trial route capture with its environment. Suggested file `5-4-api-routes.png`.

## 2. Execution permissions

| Role | Permissions |
| --- | --- |
| Site | Write its own log group |
| Product | Get/Put/Update/Delete cache items and write its logs |
| Speech | Update speech-quota keys, write its logs, and read the configured secret ARN |

The Lambda resource policies permit invocation from API Gateway and scope it to the source account and API ARN. For each function, review its execution role under **Lambda → Configuration → Permissions**.

## 3. Optional production Google TTS secret

Set up the required Google Cloud project first. In Secrets Manager for the target region, create or choose a secret managed by the team. Per the repository guidance, put the raw API key in **Plaintext**, restrict it to Google Cloud Text-to-Speech and use the default Secrets Manager encryption key.

Copy the ARN and enter it in the Git Bash production terminal.

```bash
read -r -p "Google TTS secret ARN: " LABELVOICE_GOOGLE_TTS_SECRET_ARN
export LABELVOICE_GOOGLE_TTS_SECRET_ARN
```

Follow section 5.5.2 to synthesize, review the diff and deploy again. CDK points to the existing secret, and Speech Lambda reads its `SecretString` server-side.

Leaving the ARN empty keeps cloud speech disabled. The health response exposes the configuration flag; a real playback attempt is needed to confirm provider connectivity.

> **Image to add LV-13**  
> Capture the secret name and masked ARN, plus the Speech role permission. Keep the key outside the image. Suggested file `5-4-speech-secret.png`.

## 4. Logs and diagnosis

The production stack keeps four log groups, each with a 14-day retention period.

| Log group | Inspect |
| --- | --- |
| `/aws/apigateway/LabelVoiceProduction` | requestId, routeKey, status and responseLength |
| `/aws/lambda/LabelVoiceSiteHandler` | Web and health failures |
| `/aws/lambda/LabelVoiceProductionHandler` | Lookup, table and provider failures |
| `/aws/lambda/LabelVoiceSpeechHandler` | Speech and secret failures |

Run the following commands with the production profile and region selected.

```bash
MSYS_NO_PATHCONV=1 aws logs tail /aws/lambda/LabelVoiceProductionHandler \
  --since 10m --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
MSYS_NO_PATHCONV=1 aws logs tail /aws/apigateway/LabelVoiceProduction \
  --since 10m --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

If secret access fails, verify the ARN and Speech role. For a product 503, check `DATA_TABLE`, OFF settings and related log entries. For 429, review the quota and `Retry-After` value.

> **Image to add LV-14**  
> Capture access logs with a successful request and an error status. Suggested file `5-4-cloudwatch-logs.png`.

[Production API and role definitions](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-production-stack.js)
