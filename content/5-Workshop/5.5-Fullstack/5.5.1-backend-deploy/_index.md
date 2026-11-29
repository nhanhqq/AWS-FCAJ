---
title: "Deploy the AWS Trial"
weight: 1
chapter: false
pre: " <b> 5.5.1 </b> "
---

## 1. Check prerequisites

At the LabelVoice root, open Git Bash. Install the CDK packages following section 5.2, then select the profile and region for trial.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
export LV_BUILD_TRIAL_STACK=true
export LV_BUILD_PRODUCTION_STACK=false
aws sts get-caller-identity --profile "$AWS_PROFILE"
node --version
jq --version
curl --version
```

On Windows, set a Git Bash path to an installed Chromium-based browser. Change the Edge example below to match the location on your machine.

```bash
export LV_BROWSER_BIN="$(cygpath -m '/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe')"
test -x "$LV_BROWSER_BIN" && echo "Browser path ready"
bash scripts/aws_trial.sh status
```

When Git Bash cannot find Node on PATH, set `LV_NODE_DIR` to the directory containing its executable. Before starting again, inspect any existing `LabelVoiceTrial`; the script will not proceed while that stack remains.

## 2. Run the automated smoke

```bash
bash scripts/aws_trial.sh trial
```

During this run, the script identifies the account, creates a private S3 bucket for the package, synthesizes the template, validates a CREATE change set against its 18-resource allowlist, deploys the stack, seeds a fixture, runs HTTP and browser checks, then invokes cleanup on exit. AWS resources may incur charges while active.

| Check | Expected result |
| --- | --- |
| `/`, `/styles.css`, `/app.js` | HTTP 200 and expected asset markers |
| `/v1/health` | `mode=aws-synthetic-trial` |
| Fixture product | HTTP 200, `synthetic_fixture` |
| Product `123` | HTTP 400, `INVALID_GTIN` |
| Product `4006381333931` | HTTP 404, `LOCAL_DEMO_NOT_FOUND` |
| Home page headers | Expected Content-Security-Policy |
| Exit | Stack and temporary bucket deletion messages |

If any check or cleanup step fails, the script exits with a failure status.

> **Image to add LV-16**  
> Capture PASS lines and cleanup results. Suggested file `5-5-trial-smoke.png`.

## 3. Keep a live endpoint for phone testing

Run this command in a terminal that accepts input.

```bash
bash scripts/aws_trial.sh phone
```

Once smoke checks pass, the script displays an HTTPS address and stays open. Visit it on a phone to try fixture lookup, camera scanning, OCR and PWA installation. Use the active session to inspect AWS resources and take Console screenshots.

Cleanup begins when you press Enter, use Ctrl+C or reach the 30-minute limit. Leave the terminal open throughout testing. Trial uses synthetic data and turns OFF and Google TTS off; use a sample package for camera and OCR exercises.

> **Image to add LV-17**  
> Capture CloudFormation `CREATE_COMPLETE`, API output and the phone page. Suggested files `5-5-trial-outputs.png` and `5-5-phone-preview.png`.

## 4. Check from a second terminal

Open another Git Bash terminal and select the same profile and region.

```bash
LV_TRIAL_URL=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceTrial --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue | [0]" --output text)
curl -i "$LV_TRIAL_URL/v1/health"
curl -i "$LV_TRIAL_URL/v1/products/000000000000"
```

Go back to the terminal running `phone`, press Enter and confirm that both resources report deletion.

## 5. Troubleshooting

| Symptom | Check |
| --- | --- |
| Missing browser, jq or Node | Correct PATH or `LV_BROWSER_BIN` |
| STS failure | Refresh the selected profile session |
| Change set fails allowlist | Compare source commit, script and generated template |
| Stack creation failure | Inspect FAILED resource events |
| Smoke failure | Read response bodies, Lambda logs and browser output |
| Cleanup unconfirmed | Complete section 5.6 before another run |

**Checkpoint** is the saved smoke/phone evidence and confirmation that temporary resources were removed.

[Trial script source](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh)
