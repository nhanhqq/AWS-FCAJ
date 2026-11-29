---
title: "Lookup, OCR and Speech"
weight: 4
chapter: false
pre: " <b> 5.4 </b> "
---

## Objective

Trace each user action to its implementation. Python handlers run on the server and JavaScript powers the browser; API Gateway directs production requests to three Lambda functions.

| Production function | Python handler | Responsibility |
| --- | --- | --- |
| `LabelVoiceSiteHandler` | `labelvoice.aws_site_handler.handler` | Web assets, OCR libraries and health |
| `LabelVoiceProductionHandler` | `labelvoice.aws_product_handler.handler` | Lookup, cache and quotas |
| `LabelVoiceSpeechHandler` | `labelvoice.aws_speech_handler.handler` | Configured Google TTS |

## Practice sequence

1. [Lookup and evidence](5.4.1-ragsearch/) covers validation, OFF, missing data and conflicts.
2. [OCR and speech](5.4.2-other-lambdas/) covers photo selection, transcript review and audio controls.
3. [API, IAM and secrets](5.4.3-api-secrets/) connects routes, permissions and logs.

## Source map

| File | Inspect |
| --- | --- |
| `gtin.py` | Barcode format and check digit |
| `off.py`, `evidence.py` | Provider adapter and field evidence |
| `aws_web_handler.py` | Shared cache, quota and trial logic |
| `web/app.js`, `web/features.js` | UI, camera, OCR, comparison and export |
| `web/speech.js` | Device and cloud playback, error recovery |
| `google_tts.py` | Speech provider integration |
| `web/sw.js` | App-shell and OCR asset cache |

The default workflow and AWS trial use fixture `000000000000`. For real OFF results on a local run, follow section 5.4.1 and provide a project contact email. Include the environment and data source with each captured result.

> **Image to add LV-07**  
> Capture the three production functions after production deployment. For trial-only work, capture `LabelVoiceTrialHandler` and label the environment. Suggested file `5-4-lambda-functions.png`.

## Checkpoint

Run a barcode search, read a label photo and play audio. Point out each result's source and evidence state, then test an invalid code, blocked camera access and an unavailable Vietnamese voice.

[Handler source directory](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice)
