---
title: "Cleanup and Verification"
weight: 6
chapter: false
pre: " <b> 5.6 </b> "
---

## 1. Finish the normal trial

The `trial` command removes its resources after smoke checks. To end `phone`, press Enter in the terminal waiting for input. Confirm the output reports removal of `LabelVoiceTrial` and its temporary S3 bucket.

If you need Console evidence, note the table and bucket names before closing the session. Trial tables and logs use `DESTROY`; the script handles its staging bucket separately from the stack.

## 2. Verify deletion

In Git Bash at the repository root, select the same profile and region used for the trial.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
bash scripts/aws_trial.sh status
aws cloudformation describe-stacks --stack-name LabelVoiceTrial \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

Once deletion is complete, `describe-stacks` may return a not-found response. Since the script's status action hides read errors, check STS identity and run the direct CLI command if the output is blank.

In S3 Console, search for the recorded bucket; use DynamoDB to check the trial table name saved earlier.

> **Image to add LV-23**  
> Capture cleanup output and Console results filtered by the trial resource names. Suggested file `5-6-trial-cleanup.png`.

## 3. Recover from interruption

Review which trial resources remain before starting cleanup.

```bash
aws sts get-caller-identity --profile "$AWS_PROFILE"
aws cloudformation describe-stack-resources --stack-name LabelVoiceTrial \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
bash scripts/aws_trial.sh destroy
```

`destroy` waits until the stack deletion finishes. If it reaches `DELETE_FAILED`, review Events and address any permission or dependency issue before trying again.

Handle any leftover staging bucket as a separate cleanup task. Use the exact name from the run record, review its objects, then remove the trial ZIP and bucket.

```bash
read -r -p "Exact temporary trial bucket to remove: " LV_TRIAL_BUCKET
aws s3api list-objects-v2 --bucket "$LV_TRIAL_BUCKET" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws s3api delete-object --bucket "$LV_TRIAL_BUCKET" \
  --key labelvoice-trial-lambda.zip --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws s3api delete-bucket --bucket "$LV_TRIAL_BUCKET" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

Before deletion, use the bucket name, contents and deployment notes to confirm it is the trial bucket. Investigate unexpected objects first. Check the stack and bucket deletion results independently.

## 4. Retire production when required

Production has termination protection on the stack and deletion protection on its table; the table and logs use `RETAIN`. Before the project owner retires the environment, save the resource names, endpoint and any results that need to be preserved.

Select the production profile and region configured in section 5.5.2.

```bash
aws cloudformation list-stack-resources --stack-name LabelVoiceProduction \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws cloudformation update-termination-protection --no-enable-termination-protection \
  --stack-name LabelVoiceProduction --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
(
  cd infra/cdk
  npx cdk destroy LabelVoiceProduction --profile "$AWS_PROFILE"
)
```

Retain the production synth environment from section 5.5.2 because CDK runs account and provider checks at startup. Review the selected stack details before confirming the command.

The cache table and logs remain after the stack is deleted. To retire them too, locate the exact table in DynamoDB Console, turn off deletion protection and remove it only after saving needed data. Delete the recorded LabelVoice log groups when they are no longer required.

The referenced secret is managed separately, so check whether other workloads use it before scheduling removal. CDK bootstrap resources may support additional stacks in the same account/region; confirm ownership before deleting their assets or resources.

Resources retained after stack deletion may still generate charges. [AWS DeletionPolicy reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)

> **Image to add LV-24**  
> For production retirement, capture stack status, retained/deleted resources and the final check. Suggested file `5-6-production-retained.png`.

## 5. Finish local work

Stop the local server using Ctrl+C. If enabled, erase recent history and watched phrases in the app. To reset a PWA test, uninstall the app and clear its site data in browser settings.

| Item | Completion evidence |
| --- | --- |
| Trial stack | Deleted, or a recorded cleanup issue |
| Trial bucket | Exact bucket checked and removed |
| Trial table/logs | Removed with the stack |
| Production | Continued operation or retirement recorded |
| Retained resources | Inventory and retention/deletion decision |
| Local/PWA | Server stopped and test storage managed |

The workshop is complete when task outcomes are recorded and every remaining resource has a named owner and lifecycle status.
