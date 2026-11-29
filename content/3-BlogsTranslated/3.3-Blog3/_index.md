---
title: "From enterprise documents to an AI chatbot: Building RAG with Amazon Bedrock Knowledge Bases"
menuTitle: "RAG with Amazon Bedrock"
description: "Explore RAG with Amazon Bedrock Knowledge Bases, including document ingestion, vector search, answer generation, citations, and evaluation."
weight: 3
author: "Hoang Quang Nhan"
chapter: false
pre: " <b> 3.3. </b> "
---

**Author:** Hoang Quang Nhan

Large language models can respond to many questions, but how do they handle an organization's internal process, a document that has just changed, or a specialized dataset?

It may lack the needed information, draw on outdated knowledge, or return a convincing but inaccurate response.

This makes Retrieval-Augmented Generation (RAG) an approach worth considering for generative AI applications.

Here, I look at how Amazon Bedrock Knowledge Bases enables RAG and the issues to keep in mind when creating an AI chatbot grounded in private data.

## 1. How does RAG differ from a conventional chatbot?

With a standard LLM chatbot, the model receives the user's question directly and produces a response.

RAG places a retrieval step ahead of answer generation.

For instance, if an employee asks about leave, the system can locate relevant passages in HR documents and provide those passages to the LLM as answer context.

When documents are revised, the data source can be updated and the knowledge base synchronized, avoiding the need to retrain the model each time.

Amazon Bedrock Knowledge Bases supports document processing, embedding creation, indexing, and retrieval. The example here uses an S3 source and a vector store such as Amazon OpenSearch Serverless, though other RAG designs may differ.

## 2. What is inside a RAG architecture on AWS?

This architecture has two distinct workflows.

### Workflow one: Data ingestion

1. PDF, TXT, or other supported documents are stored in Amazon S3.
2. Amazon Bedrock Knowledge Bases ingests them through a synchronization process.
3. The documents are parsed and split into smaller passages called chunks.
4. An embedding model converts each chunk into a vector representing its meaning.
5. The vectors and associated information are indexed in a vector store, such as Amazon OpenSearch Serverless.

### Workflow two: Retrieval and generation

1. A user submits a question through the chatbot interface.
2. The backend calls Amazon Bedrock Knowledge Bases.
3. The system retrieves relevant document chunks from the vector store.
4. The question and retrieved context are supplied to a foundation model.
5. The model generates an answer using the retrieved information, with source citations returned by an API that supports them.

The two workflows can happen at different times: documents may be prepared ahead of time, and retrieval runs when a user submits a question.

{{< blog-figure src="images/3-Blog/3.3-Blog3/bedrock-rag-architecture.png" alt="S3 documents are parsed, chunked, embedded, and indexed in a vector store. At query time, a knowledge base retrieves context and a foundation model produces an answer with source citations." caption="Figure 3. The two RAG workflows: document ingestion and indexing; context retrieval and answer generation." >}}

## 3. How do Retrieve and RetrieveAndGenerate differ?

The knowledge base workflow offers two APIs to consider: `Retrieve` and `RetrieveAndGenerate`.

### Retrieve

This API returns matching material from the knowledge base. Developers can then decide how to handle reranking, context preparation, prompt design, and model selection.

### RetrieveAndGenerate

This API performs retrieval and answer generation together, which can simplify a RAG application by reducing the number of components developers manage themselves.

For research or systems that need detailed control over the RAG pipeline, I would look at `Retrieve`. `RetrieveAndGenerate` may be a better fit when quickly assembling a document question-answering application.

## 4. What affects answer quality?

Simply loading documents into a knowledge base does not ensure that the chatbot's answers will be correct.

### Chunking strategy

If chunks are too short, useful context may be lost; if they are too long, unrelated details can enter the prompt.

### Embedding model

Retrieval quality depends in part on how well the embedding model captures meaning, especially with Vietnamese text and specialized terms.

### Metadata filtering

Metadata such as document category, department, or update date can limit the search. The backend must enforce trusted access rules to keep users from retrieving documents outside their permissions.

### Data synchronization

After changing files in S3, synchronize the source to bring the knowledge base up to date.

The presence of source citations alone does not prove an answer is right. Evaluation should still measure retrieval relevance, response accuracy, and how faithfully the system uses its sources.

## 5. Cost and potential applications

RAG expenses may include data storage, embedding generation, the vector store, and tokens consumed by the foundation model.

For a smaller project, I would select a model that fits the need, keep context concise, and track vector store charges instead of defaulting to the most powerful setup.

Possible uses include student study assistants, enterprise knowledge chatbots, customer support, and research assistance.

## 6. Conclusion

Amazon Bedrock Knowledge Bases can reduce the infrastructure effort required to create RAG applications on AWS.

Still, an AI system's quality is shaped by more than its LLM. Data preparation, retrieval design, permission controls, and answer evaluation are equally important.

An effective chatbot need not know everything; it must locate relevant information and base its response on that evidence.

## References

- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Retrieving information from a knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-retrieval.html)
- [Content chunking strategies](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-chunking.html)
- [Synchronizing data with a knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html)
- [Querying a knowledge base and generating responses](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve-generate.html)
