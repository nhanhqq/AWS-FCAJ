---
title: "DynamoDB, Cache and Quotas"
weight: 2
chapter: false
pre: " <b> 5.3.2 </b> "
---

## 1. Table layout

The two stacks configure a String partition key named `pk`, `PAY_PER_REQUEST` billing, AWS-managed encryption and the `expiresAt` TTL field. Trial and production each have a separate table. Their generated names appear in the trial `DataTableName` and production `ProductionCacheTableName` outputs.

| Record | Key pattern | Purpose |
| --- | --- | --- |
| Product | `product#GTIN` | Product payload or confirmed miss |
| Lookup quota | `quota#lookup#day#YYYYMMDD` | Valid requests per UTC day |
| OFF quota | `quota#off#minute#...`, `quota#off#day#...` | External provider limits |
| Lock | `lock#off#GTIN` | Coordinate concurrent requests for one product |
| Speech quota | `quota#speech#minute#...`, `quota#speech#day#...` | Google TTS requests |

Conditional updates in DynamoDB let Lambda instances share the same quota counters.

## 2. Production defaults

| Setting | Repository value |
| --- | --- |
| Valid lookups | 100/day, configurable through `LABELVOICE_DAILY_LOOKUP_LIMIT` |
| Uncached OFF calls | 10/minute and 25/day |
| Positive cache | 7 days |
| Confirmed OFF miss cache | 6 hours |
| GTIN lock lease | 8 seconds |
| Google speech | 5/minute and 100/day |
| Speech text | Maximum 4,500 UTF-8 bytes |

Each valid lookup may count toward the daily limit, including a cache hit. Using cached results reduces requests to OFF, and daily counters follow UTC.

TTL cleanup is asynchronous, so the handler also checks an entry's expiration when it reads from cache. [DynamoDB TTL documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)

## 3. Inspect the trial table

While the `phone` session from section 5.5.1 is active, retrieve its table name.

```bash
LV_TRIAL_TABLE=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceTrial --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='DataTableName'].OutputValue | [0]" --output text)
aws dynamodb describe-table --table-name "$LV_TRIAL_TABLE" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query 'Table.{Name:TableName,Keys:KeySchema,Billing:BillingModeSummary.BillingMode}'
aws dynamodb describe-time-to-live --table-name "$LV_TRIAL_TABLE" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

In **DynamoDB → Explore table items**, open `product#000000000000`, which the trial script inserted. After making a request, check for the daily quota record. This trial has OFF turned off.

> **Image to add LV-06**  
> Capture `pk`, TTL `expiresAt`, and fixture/quota items. Suggested file `5-3-dynamodb-items.png`.

## 4. Verify behavior with tests

Run these commands in PowerShell from the repository root.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -p "test_aws_web_handler.py" -v
py -3 -m unittest discover -s backend/tests -p "test_split_handlers.py" -v
```

Review the tests for cache, quota and concurrent-request behavior. Where applicable, note the HTTP status and `Retry-After` value.

**Checkpoint** is explaining cache hits, misses, HTTP 202 and 429, and identifying the correct environment table.
