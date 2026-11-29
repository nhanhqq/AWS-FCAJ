---
title: "Blogs Posted"
description: "Three articles on asynchronous processing with SQS and Lambda, direct uploads with S3 presigned URLs, and RAG with Amazon Bedrock."
weight: 3
author: "Hoang Quang Nhan"
chapter: false
pre: " <b> 3. </b> "
---

In these three articles, I describe approaches to application design on AWS, from handling tasks outside the request flow to direct uploads to S3 and a chatbot grounded in private data. Each post contains an architecture diagram and references AWS documentation for readers who want more detail.

**Author:** Hoang Quang Nhan

## [Blog 1 · Amazon SQS and AWS Lambda]({{< relref "/3-BlogsTranslated/3.1-Blog1" >}})

If a backend can complete some work later, Amazon SQS can hold each job while AWS Lambda processes it in the background. The article traces an AI image analysis task from accepting a request and creating a Job ID through storing the result and checking its status.

**Topics:** Standard/FIFO queues, visibility timeout, dead-letter queues, partial batch responses, idempotency, and CloudWatch monitoring.

## [Blog 2 · Amazon S3 Presigned URL]({{< relref "/3-BlogsTranslated/3.2-Blog2" >}})

An application can let clients upload files straight to Amazon S3 by issuing a temporary URL, avoiding the need to route each file through the backend. The article covers this flow and the safeguards that help limit backend work while protecting the bucket.

**Topics:** Upload authorization, URL expiration, object keys, least privilege, conditional writes, CORS, and large files.

## [Blog 3 · RAG with Amazon Bedrock Knowledge Bases]({{< relref "/3-BlogsTranslated/3.3-Blog3" >}})

Rather than depending solely on a model's built-in knowledge, a chatbot can draw context from enterprise documents. This article outlines how documents are ingested, retrieved, and used to produce answers, and discusses what affects RAG quality.

**Topics:** Chunking, embeddings, vector stores, Retrieve, RetrieveAndGenerate, metadata filtering, data synchronization, and answer evaluation.
