---
title: "Cloud Mastery"
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

**Location**: AWS Event Hall, 26th floor, Bitexco Tower, Ho Chi Minh City  

**Time**: 9AM - 12AM, Saturday, November 14, 2026  

## **Event Objectives**

* Review AWS AI/ML, covering traditional ML, foundation models, and complete agent workflows on **Amazon Bedrock AgentCore**.
* Explore an **IT Assistant** built with the Strands Agents SDK, RAG, and AgentCore Memory. [Strands Agents](https://aws.amazon.com/blogs/opensource/introducing-strands-agents-an-open-source-ai-agents-sdk/)
* Use **AgentCore Identity** to define who may use the agent and which resources it can access. Apply **Bedrock Guardrails** for safety, governance, and content policies. [AgentCore authentication](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-oauth.html)
* Follow model and tool calls and review latency and errors through **AgentCore Observability** and **Amazon CloudWatch**. [Agent observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
* Compare **cost per successful task** when selecting models and setting token or tool-call caps. Support **reliability** with timeouts, bounded retries, and fallback options. [Cost optimization](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/cost-optimization.html) · [Tool failure handling](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentops04-bp03.html)


## **Program Structure & Key Highlights**

### **Introduction — From Prototype to Production**

A prototype can demonstrate that an AI agent completes a task using a model and selected tools. Moving toward production also requires decisions about access, data permissions, and behavior when a dependency is unavailable. Reusing a test set helps evaluate quality, reliability, and spending against the team's targets.

After a networking session, the program introduced AWS AI/ML. The Amazon SageMaker portion covered preparing data, training and deploying models, and monitoring them.

### **Live Demo — IT Assistant on Amazon Bedrock AgentCore**

The live demo showed an **IT Assistant** implemented with **Amazon Bedrock AgentCore**. For example, an employee might ask how to request VPN access. Using retrieval-augmented generation (RAG), the assistant can find the internal guide, summarize its instructions, and reference the source.

Try questions covered by IT procedures as well as requests the guides do not address. Verify the assistant cites the correct material when it answers and signals missing information when it should clarify or direct the user to IT support.

### **Design the agent workflow with Strands Agents and AgentCore Memory**

A **Strands Agents SDK** implementation could provide IT documentation search as a read-only tool. Developers set the agent's task and tools, and the model chooses when to use them. If the employee follows up with “Where do I submit the request?”, **AgentCore Memory** can retain the VPN context, while retrieval finds the instructions needed for the next answer. [AWS documentation on AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)

### **Set access and content controls for production**

In the IT Assistant, **AgentCore Identity** can define eligible users and the resources available during request processing. Keep access limited to necessary IT documents and tools. **Bedrock Guardrails** can apply the application's content rules; test both allowed requests and those that should be rejected.

### **Monitor failures, reliability, and cost**

Using **AgentCore Observability** with **Amazon CloudWatch**, traces can help locate whether retrieval, a model invocation, or an external tool caused delays or errors. Timeouts and a capped retry policy prevent a stalled tool from holding the request indefinitely. If it remains unavailable, the agent can state what it verified and what it could not complete.

For a fair comparison of two configurations, use identical questions and record sourced-answer accuracy, response time, and cost for each correctly completed task. Use these results to adjust the model and limits on tokens and tool calls.

## **Key Learnings**

* Amazon SageMaker offers a **full ML platform** that can simplify operational work.  
* Foundation model selection involves trade-offs among **capability, cost, and the intended use case**.  
* Output quality depends in part on strong **prompt engineering**.  
* RAG supports GenAI applications that use **internal or regularly updated information**.  
* Safety and governance should be **built into the design from the outset**.


## **Applications to Work**

* Create **RAG-based GenAI applications** with Amazon Bedrock for internal documents or knowledge bases.  
* Prepare reusable **prompt templates and best practices**.  
* Add **Bedrock Guardrails** to GenAI applications to support safety and compliance.


## **Event Experience**

This workshop gave me one of my most practical experiences with AI.  
The **IT Assistant demo on Amazon Bedrock AgentCore** linked GenAI ideas to a familiar task: helping employees resolve IT requests.

* I found it useful to see how an assistant can split an IT request into smaller steps and use its available tools.  
* Learning about Guardrails made me more confident about managing AI-generated content in practical applications.

## **Key Takeaways**

* **RAG connects GenAI with enterprise information**: It lets AI draw on internal knowledge without retraining the model each time.  
* **Prompt engineering takes both practice and precision**: Minor edits can lead to substantially different results.  
* **AI safety and security are essential**: Guardrails belong in the initial GenAI design, not as a later addition.

### **Event Photos**

![Presentation slide on authorization in Bedrock AgentCore Gateway](/images/4-Event/Event-3/3.1.jpg)

![Group selfie in the Community Day event hall](/images/4-Event/Event-3/3.2.jpg)

![Audience watching a presentation at Community Day](/images/4-Event/Event-3/3.3.jpg)

![Community Day group photo at the AWS venue](/images/4-Event/Event-3/3.4.jpg)
