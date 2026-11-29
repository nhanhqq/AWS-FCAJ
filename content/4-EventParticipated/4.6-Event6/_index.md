---
title: "Event 6"
draft: true
weight: 1
chapter: false
pre: " <b> 4.6. </b> "
---
# **BUILDING AGENTIC AI - Context Optimization with Amazon Bedrock**

**Location**: 26th Floor, Bitexco Financial Tower, HCMC  
**Time**: 9AM Friday, December 05, 2026

## **Event Objectives**

* Introduce AWS’s vision for Agentic AI and the Amazon Bedrock AgentCore service.

* Present agentic solutions from partners Diaflow and CloudThinker along with real-world case studies.

* Discuss architecture and best practices for building Agentic AI systems.

## **Speaker List**

* **Nguyen Gia Hung** – Head of Solutions Architect, AWS

* **Kien Nguyen** – Solutions Architect, AWS

* **Viet Pham** – Founder & CEO, Diaflow

* **Thang Ton** – Co-founder & COO, CloudThinker

* **Henry Bui** – Head of Engineering, CloudThinker

* **Kha Van** – Community Leader, AWS

## **Key Highlights**

### **Opening – Nguyen Gia Hung**

* Outlined the workshop's aims: learn about Agentic AI on AWS, understand its operation, and create practical workflows.

### **Amazon Bedrock AgentCore – Kien Nguyen**

#### **1\. Evolution of Agentic AI**

* Traced the progression from chatbot → agent → multi-agent.

* AWS's direction is to provide a platform for building and scaling AI agents.

* Framework ecosystem: CrewAI, Google ADK, LangGraph, LangChain, LlamaIndex, OpenAI Agents SDK, Strands Agents.

#### **2\. AgentCore Architecture:**

**I. Enhance with tools & memory**

* **Memory:** retains contextual \+ long-term information and supports self-managed storage.

* **Gateway:** makes API/Lambda available as tools and supports MCP \+ IAM.

* **Browser Tool:** gives agents access to approved websites and resources.

* **Interpreter:** provides a sandbox for analysis, code generation, and safer script execution.

**II. Deploy securely at scale**

* **Runtime:** provides serverless execution, supports long-running workloads, optimizes cost, and isolates sessions.

* **Identity:** handles agent identity, access permissions, auditing, and approved tools/APIs.

**III. Agentic operations**

* **Observability:** follows the plan → tool calls and records token and latency metrics with detailed logs.

#### **3\. Key Benefits**

* Removes the need to manage infrastructure directly.

* Supports performance, scalability, security, and governance.

* Provides standardized multi-agent capabilities for enterprise use.

* Offers partner products through AWS Marketplace.

* Demo/POC: [agentcore.builderstudio.marketing.aws.dev](http://agentcore.builderstudio.marketing.aws.dev)

### **Diaflow – Use Case – Viet Pham**

#### **1\. Business Problems**

* Repetitive processes take significant time.

* External AI can raise data privacy concerns.  
   ➡ Diaflow operates inside the enterprise environment, keeping information within its infrastructure.

#### **2\. Architecture**

* Uses a multi-agent design.

* Lets users configure workflows that reflect enterprise processes.

* Can be packaged as widgets or integrated into existing systems.

#### **3\. Key Highlights**

* Automates recurring work to improve efficiency.

* Saves cost by shortening processing time and reducing manual mistakes.

* Supports rapid deployment.

* Simple to use, including for non-technical users.

#### **4\. Case Studies**

* Data extraction \+ automated analysis.

* Procurement automation.

* Clinical workflow automation.

* Vital metrics digitization from legacy systems.

* Automation of online payments.

### **CloudThinker**

#### **CloudThinker Intro – Thang Ton**

**Focus:** Agentic AI for Cloud Operations  
 **Capabilities:** collaboration, automation, optimization, continuous learning, multi-cloud support  
 **Features:** code review, incident response, operation automation, infra observability (Coming soon: Kubernetes management, Cloud Keeper)

#### **CloudThinker Agentic Orchestration & Context Optimization – Henry Bui**

**1\. Comparison: Chatbot – Agent – Multi-Agent**

* Chatbot: reactive, rule-based.

* Agent: planning \+ tool use.

* Multi-agent: coordinated roles for complex tasks.

**2\. Getting started with agents**

* Start with simple architectures like ReAct.

* Set up evals & observability from the beginning.

* Tool design strongly impacts output quality.

* Apply “quick win techniques.”

**3\. When a single agent hits limitations**

* When complexity increases → multi-agent or multi-session single-agent is needed.  
   **Multi-agent components:** supervisor, transfer architecture, specialized agents.

**4\. Context Optimization Techniques**

* Prompt caching.

* Context compaction.

* Tool consolidation (reports, dashboards, slideshows).

* Parallel tool calling.

#### **CloudThinker Hack: Hands-on Workshop – Kha Van**

The session provided practical exercises with CloudThinker across several use cases.

## **Key Learnings**

##### **About AgentCore**

AgentCore gives enterprises a platform for creating secure, adaptable AI agents without managing the underlying infrastructure.

##### **About Diaflow**

Diaflow demonstrated ways to automate recurring workflows while protecting data and managing expenses.

##### **About CloudThinker**

CloudThinker applies agentic orchestration and multi-agent optimization to cloud operations.

##### **About Technical Practices**

* Begin with straightforward system designs.

* Establish evaluation and observability early.

* Reduce context overhead through caching, compaction, and parallel calls.

## **Applications to Work**

* Try Amazon Bedrock AgentCore for multi-step agentic AI workflows that need security and scale.

* Consider Diaflow for enterprise workflows with strict data privacy needs.

* Apply CloudThinker to cloud operations such as cost, security, and infrastructure optimization.

* For complex agentic systems, begin with modular components and add memory \+ observability early to support scaling.

## **Event Experience**

The workshop surveyed Agentic AI from several angles: AWS's direction, AgentCore architecture, Diaflow and CloudThinker offerings, and practical exercises.

### **Some photos from the event**

* Add your images here
