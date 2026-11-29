---
title: "Deploy Production and the PWA"
weight: 2
chapter: false
pre: " <b> 5.5.2 </b> "
---

## 1. Review the production design

Site Lambda serves the production PWA through API Gateway from the same origin as the API. CDK bundles `backend/src/labelvoice/web/` with the Lambda code and declares three functions and a protected cache table.

Before deploying, confirm the target profile and region, set a real OFF contact email and review the provider's usage terms. Cloud speech may stay off during the initial deployment.

## 2. Configure the target and provider

From the repository root in Git Bash.

```bash
export AWS_PROFILE=labelvoice-production
export LV_AWS_REGION=ap-southeast-1
aws sts get-caller-identity --profile "$AWS_PROFILE"
read -r -p "Expected 12-digit production account ID: " LABELVOICE_EXPECTED_AWS_ACCOUNT
export LABELVOICE_EXPECTED_AWS_ACCOUNT
export CDK_DEFAULT_ACCOUNT="$(aws sts get-caller-identity --profile "$AWS_PROFILE" --query Account --output text)"
export CDK_DEFAULT_REGION="$LV_AWS_REGION"
export LV_BUILD_TRIAL_STACK=false
export LV_BUILD_PRODUCTION_STACK=true
export LABELVOICE_OFF_ENABLED=true
read -r -p "Real project contact email: " LABELVOICE_OFF_CONTACT_EMAIL
export LABELVOICE_OFF_CONTACT_EMAIL
export LABELVOICE_OFF_BASE_URL=https://world.openfoodfacts.org
```

Verify that the displayed account is the intended target. Repository checks compare the credential account, CDK account and expected account value.

Once OFF usage and attribution have been reviewed, set the required operator confirmation variable. If cloud speech is needed, provide the optional secret ARN from section 5.4.3 before synthesizing.

```bash
export LABELVOICE_OFF_PRODUCTION_APPROVED=true
```

## 3. Synthesize, inspect and deploy

```bash
(
  cd infra/cdk
  npm ci
  npm test
  npx cdk synth LabelVoiceProduction --strict
  npx cdk bootstrap "aws://$CDK_DEFAULT_ACCOUNT/$LV_AWS_REGION" --profile "$AWS_PROFILE"
  npx cdk diff LabelVoiceProduction --profile "$AWS_PROFILE"
  npx cdk deploy LabelVoiceProduction --profile "$AWS_PROFILE"
)
```

Review the diff before proceeding, paying close attention to IAM updates and any table replacement. Bootstrap sets up CDK asset publishing in the selected account and region. Production resources remain after the command completes.

> **Image to add LV-18**  
> Capture CDK diff, CloudFormation completion and production Outputs. Suggested file `5-5-production-stack.png`.

## 4. Verify the endpoint

Run the following commands in that Git Bash session.

```bash
LV_PRODUCTION_URL=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceProduction --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='ProductionWebsiteUrl'].OutputValue | [0]" --output text)
echo "$LV_PRODUCTION_URL"
curl -i "$LV_PRODUCTION_URL/v1/health"
curl --silent --show-error --dump-header - --output /dev/null "$LV_PRODUCTION_URL/"
```

The health endpoint should report `aws-production` and a speech flag consistent with configuration. Visit the site, search a barcode from an actual package and compare the returned data with its source. Inspect the asset and API requests on the shared origin.

Play a field aloud. When cloud speech is off, check device playback; when it is on, inspect the speech request and Lambda logs. For 202, 429 or 503, use the recovery guidance in section 5.4.

## 5. Install the PWA

For a supported Android browser, choose **Install app** or **Add to Home screen**. On iPhone, open the site in Safari and select **Share → Add to Home Screen**.

After the assets have loaded, reopen the PWA to test cached interface/OCR resources and the message shown when lookup is offline. Product, health and speech calls still need a network connection. Use section 5.5.3 for the full validation set.

> **Image to add LV-19**  
> Capture installation, the home-screen icon and standalone app window. Suggested file `5-5-pwa-install.png`.

## 6. Update a version

For an update, commit the changes, rerun checks, synthesize the stack, inspect its diff and deploy to the same target. Confirm new files in Network and reload after the service worker updates. Note the commit and deployment time.

**Checkpoint** is a production URL, correct three-function routing and permissions, source-bearing lookup, configured speech and PWA results.

[Repository production guide](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/README.md)
