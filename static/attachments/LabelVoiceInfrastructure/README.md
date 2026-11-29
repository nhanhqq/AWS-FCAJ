# LabelVoice infrastructure attachment

Source snapshot: LabelVoice commit `ac13457658214a346d6437fe648685a0287fbfbb`.

This bundle contains an AWS CloudFormation template synthesized from the trial CDK stack, the CDK app and production/trial stack definitions, the AWS trial deployment script, and FinOps estimation inputs.

## CloudFormation template

`cloudformation/LabelVoiceTrial.template.json` is a synthesized, synthetic-data trial template for architecture review. Its S3 asset bucket and key are illustrative placeholders; replace them with the package location created by `scripts/aws_trial.sh` before using the template. The trial stack is temporary and intended for synthetic fixture checks.

## Synthesize production CloudFormation

Use Node.js 22+ and an authenticated AWS profile. From `infra/cdk`:

```bash
npm ci
export AWS_PROFILE=labelvoice-production
export LV_AWS_REGION=ap-southeast-1
export CDK_DEFAULT_ACCOUNT="$(aws sts get-caller-identity --profile "$AWS_PROFILE" --query Account --output text)"
export CDK_DEFAULT_REGION="$LV_AWS_REGION"
export LV_BUILD_TRIAL_STACK=false
export LV_BUILD_PRODUCTION_STACK=true
export LABELVOICE_EXPECTED_AWS_ACCOUNT="$CDK_DEFAULT_ACCOUNT"
export LABELVOICE_OFF_ENABLED=true
export LABELVOICE_OFF_CONTACT_EMAIL=your-project-contact@example.com
export LABELVOICE_OFF_BASE_URL=https://world.openfoodfacts.org
export LABELVOICE_OFF_PRODUCTION_APPROVED=true
npx cdk synth LabelVoiceProduction --strict
```

The production CloudFormation template is written to `cdk.out/LabelVoiceProduction.template.json`. Review the account, region, provider settings, and CDK diff before deployment. The trial script deploys synthetic data and cleans up temporary resources; see its usage text before running it.

## Contents

- `cloudformation/`: synthesized trial CloudFormation template.
- `infra/cdk/`: CDK app, production/trial stack definitions, pinned dependencies and template tests.
- `scripts/aws_trial.sh`: trial deployment and cleanup workflow.
- `scripts/finops/`: cost assumptions, public-price inputs and estimation script.
