---
title: "When the backend does not need to do everything immediately: Amazon SQS and AWS Lambda"
menuTitle: "SQS and Lambda"
description: "Build an asynchronous backend using Amazon SQS and AWS Lambda, with retries, dead-letter queues, partial batch responses, and monitoring."
weight: 1
author: "Hoang Quang Nhan"
chapter: false
pre: " <b> 3.1. </b> "
---

**Author:** Hoang Quang Nhan

Consider an application that lets users submit images for analysis by an AI service.

When the backend holds its response until the analysis is complete, users must wait for the AI model to finish. More incoming requests can also put the backend under pressure.

To address this pattern, I looked into a common AWS approach: using Amazon Simple Queue Service (SQS) together with AWS Lambda to process work asynchronously.

## 1. Why does the system need a queue?

Amazon SQS is a managed message queue that allows application components to exchange work without needing to handle it simultaneously.

The backend can place a task description in the queue and confirm receipt of the request, leaving the actual work for later.

SQS offers two main queue types:

- **Standard Queue:** Suitable for high-throughput systems that do not require strict message ordering.
- **FIFO Queue:** Suitable for workflows that require ordered processing within each message group and support for deduplicating message submissions.

A queue does not speed up any one AI job. Its value is in helping the system absorb and manage bursts of incoming requests.

## 2. Designing an architecture with SQS and Lambda

Assume the application should analyze an image only after the user's upload succeeds.

One possible sequence is:

1. The user submits an image analysis request through Amazon API Gateway.
2. A producer Lambda receives the request, creates a Job ID, stores its initial status in Amazon DynamoDB, and sends a message containing the Job ID and the image's Amazon S3 location to SQS.
3. The API returns `HTTP 202 Accepted` with the Job ID.
4. A Lambda Event Source Mapping polls SQS and invokes a worker Lambda to process the messages.
5. The worker reads the image from Amazon S3, calls the AI service, and stores the result in Amazon DynamoDB.
6. The user checks the status and retrieves the result through a status API using the Job ID. The API must verify that the user is authorized to access that job.

If thousands of requests come in together, SQS can hold their messages until the system is ready to process them at a sustainable pace.

This design separates request acceptance from task execution, so the two components do not have to remain active while waiting for one another.

{{< blog-figure src="images/3-Blog/3.1-Blog1/sqs-lambda-architecture.png" alt="A client submits a job through API Gateway and a producer Lambda to SQS. A worker reads an image from S3, calls AI, and stores the result in DynamoDB, with a dead-letter queue and a status API." caption="Figure 1. Asynchronous image processing with Amazon SQS, AWS Lambda, Amazon S3, and Amazon DynamoDB." >}}

## 3. What happens when Lambda processing fails?

These failure cases deserve careful attention before the design is used in production.

### Visibility Timeout

After Lambda receives a message, SQS makes it temporarily unavailable to other consumers for the configured visibility timeout. Lambda removes messages after successful batch processing; if processing fails, they can return to the queue when the timeout expires.

AWS recommends a visibility timeout of at least six times the function timeout, with any configured batching window added on top.

### Dead-Letter Queue (DLQ)

Invalid data can cause the same message to fail over and over. A redrive policy on the source SQS queue can send it to a dead-letter queue once its receives exceed `maxReceiveCount`. This queue-level DLQ is distinct from the DLQ for asynchronous Lambda invocations.

### Partial Batch Response

One Lambda invocation can contain several messages. If just one fails, retrying every message in the batch uses resources unnecessarily.

Turn on `ReportBatchItemFailures` for the Event Source Mapping and return a `batchItemFailures` list with the IDs of messages that did not succeed. For a FIFO queue, stop at the first failure and report that message together with those not yet processed so ordering is retained.

### Idempotency

Because a message may be delivered more than once, the worker should be idempotent: repeating the operation should not create duplicate records or charge a customer twice.

## 4. Metrics to monitor

For deployment monitoring, I would start with these Amazon CloudWatch metrics:

- `ApproximateNumberOfMessagesVisible`: Messages waiting to be processed.
- `ApproximateAgeOfOldestMessage`: The age of the oldest unprocessed message.
- **Lambda Errors:** Function invocations that result in errors.
- **Lambda Throttles:** Invocation requests that are throttled.

Setting a concurrency limit for the worker can also prevent it from opening too many database or AI-service connections simultaneously.

## 5. Conclusion

The SQS and Lambda pattern can suit image processing, email delivery, report creation, and other background AI work.

The key lesson for me is that a request does not always need to return its final result immediately. Keeping intake separate from processing can make a backend more resilient, adaptable, and scalable.

## References

- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Creating and configuring an SQS event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)
- [Handling errors and partial batch responses](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)
- [Configuring scaling behavior for SQS event source mappings](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html)
