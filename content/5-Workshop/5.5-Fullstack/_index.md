---
title: "Deployment and Validation"
weight: 5
chapter: false
pre: " <b> 5.5 </b> "
---

## Choose a deployment run

Use trial first to validate HTTPS, API responses and packaged files. For live device work and Console captures, start `phone` mode. Production follows its own account and provider checks.

| Flow | Main command | Lifetime |
| --- | --- | --- |
| Automated smoke | `bash scripts/aws_trial.sh trial` | Create, check and delete |
| Phone session | `bash scripts/aws_trial.sh phone` | Until Enter, Ctrl+C or 30 minutes |
| Production | `npx cdk deploy LabelVoiceProduction` | Persistent target-account deployment |

Continue through [5.5.1 AWS Trial and Phone](5.5.1-backend-deploy/), [5.5.2 Production and PWA](5.5.2-frontend-amplify/), then [5.5.3 PWA and User Validation](5.5.3-validation/).

## Browser review runner

Browser checks are stored in `backend/tests/browser/`. The PowerShell runner needs the local server on port 8080 with OFF enabled because some cases query real products. Set up the endpoint as described in section 5.4.1 and start the runner from the repository root.

```powershell
& ./backend/tests/browser/run_reviews.ps1
```

It uses the pinned `@playwright/cli@0.1.24`, launches a browser per review and saves `.playwright-cli/review-report.json` along with logs for each case. Consult `FEATURE_TEST_AUDIT.md` for prerequisites and keep the evidence from the current run.

## Manual validation matrix

| Area | Exercise | Record |
| --- | --- | --- |
| Input | Fixture, invalid and missing codes | Feedback, source and recovery |
| Camera | Allow, deny, close and leave page | Capture starts and stops correctly |
| OCR | Clear/difficult images, crop and cancel | Text, time and corrections |
| Speech | Play, pause, resume, repeat and speed | Physical-device pronunciation |
| Sources | Present, missing and conflicting fields | Field evidence labels |
| Extra tools | Compare, optional history, watch phrases, TXT export | Sources preserved and local data clearable |
| PWA | Install, reopen, cached OCR and offline | Online/offline behavior |
| AWS | Routes, table, quotas and logs | Environment and request evidence |

> **Image to add LV-15**  
> Capture the actual test report, commit and run time. Suggested file `5-5-test-report.png`.

## Handover record

For handover, note the commit, profile, region, environment, device and browser version. Save each task's outcome, duration and observed errors, then add field findings using the repository's phone and user-validation plan.

[Phone and product validation plan](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)
