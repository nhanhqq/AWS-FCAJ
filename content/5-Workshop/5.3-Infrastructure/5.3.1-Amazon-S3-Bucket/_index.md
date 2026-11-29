---
title: "Code Packaging and Temporary S3"
weight: 1
chapter: false
pre: " <b> 5.3.1 </b> "
---

## 1. S3 in the trial

Every execution of `scripts/aws_trial.sh` makes a bucket with a name such as `labelvoice-trial-ACCOUNT-SUFFIX`. The bucket stores `labelvoice-trial-lambda.zip`, which bundles the Python `labelvoice/` package and web files, including OCR libraries.

The ZIP structure needs to allow Python to import `labelvoice.aws_web_handler.handler`. Python bytecode and `__pycache__` are omitted by the script.

## 2. Follow the packaging steps

Trace the `deploy_trial` function in the script to see how it packages and deploys the trial.

1. Resolve the account through STS and generate a unique bucket suffix.
2. Create the bucket in the selected region.
3. Enable all four Block Public Access settings and AES256 encryption.
4. ZIP `backend/src/labelvoice`.
5. Upload the package with server-side encryption.
6. Pass `LV_LAMBDA_ASSET_BUCKET` and `LV_LAMBDA_ASSET_KEY` to CDK.
7. Synthesize the trial, create its change set and deploy `Code.fromBucket`.

Section 5.5.1 runs these steps through the script. Leave a `phone` session active while you inspect its bucket.

## 3. Inspect the live package

In S3 Console, locate the bucket created for this run and review **Permissions**, **Properties** and **Objects**. From a second Git Bash terminal, use the same profile and the bucket name printed by the script.

```bash
read -r -p "Temporary bucket name: " LV_TRIAL_BUCKET
aws s3api get-public-access-block --bucket "$LV_TRIAL_BUCKET" --profile "$AWS_PROFILE"
aws s3api get-bucket-encryption --bucket "$LV_TRIAL_BUCKET" --profile "$AWS_PROFILE"
aws s3api head-object --bucket "$LV_TRIAL_BUCKET" \
  --key labelvoice-trial-lambda.zip --profile "$AWS_PROFILE"
```

Confirm that the content length is above zero and that `ServerSideEncryption=AES256` appears. Save the bucket name in case cleanup needs to be recovered.

> **Image to add LV-05**  
> Capture the ZIP object and Block Public Access settings. Suggested files `5-3-s3-package.png` and `5-3-s3-permissions.png`.

## 4. Package lifetime

When a trial exits normally, cleanup removes its stack, ZIP object and temporary bucket. If the run stops unexpectedly, follow section 5.6 to inspect both the stack and bucket. The script's `destroy` action removes only the stack, so check any leftover staging bucket separately.

For production, `Code.fromAsset` packages the code and CDK bootstrap resources publish the assets.

## Checkpoint and recovery

| Symptom | Check |
| --- | --- |
| Missing asset variables during synth | Use the trial script or the illustrative synth block in section 5.3 |
| Lambda cannot import its module | Confirm top-level `labelvoice/` and the handler name |
| Upload fails | STS identity, bucket region and S3 permissions |
| Bucket remains | Inspect cleanup output and remaining objects, then follow section 5.6 |

[Trial packaging source](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh)
