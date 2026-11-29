---
title: "Uploading files directly to Amazon S3: How can we reduce backend load while keeping uploads secure?"
menuTitle: "S3 Presigned URL"
description: "Use presigned URLs to send files straight to Amazon S3, ease backend load, and manage access while keeping the bucket private."
weight: 2
author: "Hoang Quang Nhan"
chapter: false
pre: " <b> 3.2. </b> "
---

**Author:** Hoang Quang Nhan

As I studied cloud architecture, I realized that uploaded data does not always need to pass through the backend.

For example, an application may accept images, videos, or PDF files. In a conventional setup, the frontend sends each file to the backend, which relays it to storage.

This method is simple to build, but the backend must devote more resources to forwarding data as files get larger and the number of users rises.

Amazon S3 presigned URLs provide an alternative design.

## 1. How does a presigned URL work?

AWS credentials are used to sign a presigned URL, which grants its holder permission to perform a defined Amazon S3 action for a limited period.

To upload through the URL, the user does not need an AWS account or access key.

After checking the user's authorization, the backend creates a temporary upload URL with an AWS SDK.

The file can then be sent straight to S3 without making the bucket public.

## 2. Changing the upload workflow

The flow in a serverless design can be arranged this way:

1. The user signs in and selects a file to upload.
2. The frontend sends a request to Amazon API Gateway with information such as the file name, type, and expected size.
3. AWS Lambda checks the user's access permissions, creates a unique object key, and generates a presigned URL using an AWS SDK.
4. The backend returns the signed URL to the frontend.
5. The frontend uses `HTTP PUT` to upload the file directly to Amazon S3.
6. Once the file is stored, an S3 Event Notification can invoke another Lambda to validate the file, process an image, or update database records.

In this setup, the backend coordinates the process and checks permissions instead of forwarding the full file.

This is also an example of separating the control plane from the data plane in a cloud application.

{{< blog-figure src="images/3-Blog/3.2-Blog2/s3-presigned-url-architecture.png" alt="Traditional uploads pass file bytes through a backend. With a presigned URL, the browser obtains a signed URL from the backend and sends the file directly to a private S3 bucket with HTTP PUT." caption="Figure 2. Comparing uploads through a backend with direct uploads to Amazon S3 using a presigned URL." >}}

## 3. Are presigned URLs secure?

Although presigned URLs keep AWS credentials away from users, using them alone does not secure an application.

Here are the principles I would pay attention to:

- **Keep validity short:** Allow only enough time to complete the upload, for example five minutes for a small file. A URL can expire earlier if the credentials used to sign it are no longer valid.
- **Use unique object keys:** Combining a user ID with a UUID can reduce the risk of users overwriting each other's files.
- **Apply least privilege:** The Lambda IAM role should have access only to the bucket and prefixes it actually needs.
- **Keep the bucket private:** S3 Block Public Access does not need to be disabled to use presigned URLs.
- **Validate files after upload:** Do not fully trust the file name or `Content-Type` supplied by the frontend.

By default, a presigned URL can be used more than once. Anyone with the URL can use it until its expiry time.

To avoid overwriting an existing object, consider conditional writes with the `If-None-Match: *` header and a suitable bucket policy. Sign the request with that header and include it in the upload as well.

## 4. Common implementation issues

### CORS errors

If the frontend and S3 use different origins, the browser may reject the upload. Set S3 CORS to permit the needed origin, methods, and headers. CORS is separate from authentication and bucket permissions.

### SignatureDoesNotMatch

This issue may arise if the URL changes or if the request headers differ from those that were signed.

### Large files

For large videos and documents, S3 Multipart Upload can split the file into parts, allowing failed parts to be retried individually when using presigned URLs.

### Enforcing a size limit

When S3 needs to enforce an upload size range, a presigned POST policy can include a `content-length-range` condition. A value reported only by the frontend should not be treated as sufficient validation.

## 5. A perspective on architecture optimization

Presigned URLs interest me both for what they enable and for the architectural idea they represent.

Rather than expanding backend capacity to handle more transfers, we can first identify operations that can bypass it.

Document platforms, e-commerce services, AI image workflows, and video storage systems can use this pattern to reduce backend request load and benefit from Amazon S3's scalability.

## References

- [Download and upload objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Uploading objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Conditional writes in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
- [Configuring CORS for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enabling-cors-examples.html)
