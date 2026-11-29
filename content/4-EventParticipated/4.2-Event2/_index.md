---
title: "Buildrathon Kickoff: Code the Future with CMC Global"
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---
**Location**: AWS Event Hall, L26 Bitexco Tower, HCMC  
**Time**: 9AM - 12AM Saturday, September 26, 2026

## **Event Objectives**

- **Exploring Generative AI & AI Agents:** Learn more about AWS Cloud, new Agentic AI developments, and enterprise applications of AI to practical business problems.
- **Hands-on Practice:** Build technical skills by designing and creating AI Agent solutions with guidance from industry specialists.
- **Meaningful Networking:** Meet professionals, share ideas, and connect with others interested in Cloud & AI technologies.

## **Speaker List**

* **Thien Lu** – Program manager FCAJ
* **Truong Bui** – Tech Lead CMC Global
* **Phong Pham** – Program manager FCAJ

## **Key Highlights**

### **The Thinking Behind Building The Bot**

* The discussion with CMC Global showed how agent architecture relates to routine business choices.
* For example, a team developing a support assistant must decide which documents it may access and whether it can perform tasks for a user.
* Answering a policy question depends on retrieving the correct text.
* Submitting a request additionally calls for complete information, authorization, and a preview the user can review.
* As a result, two similar-looking chat requests may need different implementation paths.

### **Working through the AI Agent Challenge**

* In the mentor-led mini challenge, we used prompt engineering, retrieval-augmented generation (RAG), and knowledge bases on AWS together.
* Each part has a distinct role in producing an answer.
* The knowledge base stores source material, retrieval finds passages related to a question, and the prompt guides the model in using them.
* This separation was helpful during the sample challenges: when an answer was wrong, the team had clear components to check before updating the prototype.

#### **Separate a retrieval problem from a prompt problem**

* If the assistant returns an incorrect duration, I would begin by checking which passage was retrieved.
* The kickoff information refers to one event, while the season announcement covers the full program.
* If the system retrieves the kickoff passage, I would review document labels and selection behavior.
* If the model receives the right announcement but still mixes up the two, I would adjust the instruction to clarify kickoff versus season.
* Investigating in this order helps show which change addresses the problem.

#### **Test the limits of the available information**

* I would save three test cases for the team to repeat after each change:
  * **A documented question.** Ask how long the season runs, then verify the response and its source passage.
  * **An ambiguous question.** Ask “How long is the event?” and see if the assistant asks which event is meant.
  * **A missing detail.** Ask for the largest permitted team size even though the announcement does not state one. The assistant should point out the gap and refer the participant to the organizers.
* These examples test answering, clarification, and recognition of insufficient evidence.
* Reusing the same prompts also makes mentor feedback easier to apply.

### **How to build an AI Agent**

#### **Define the job and its boundaries**

* **Start with a specific outcome.** An internal IT support agent might answer policy questions and help staff create support tickets. Policy responses should cite a source. For tickets, the agent should show a draft for confirmation and return a ticket ID after submission.
* **Specify what the agent can read and do.** Provide approved support documents and only the tools required for its role. Before creating a ticket, the application checks permissions and required fields. The agent requests missing details, and issues requiring administrator privileges are referred to IT.
* **Define when the agent hands the request over.** If the documents cannot answer a policy question or the ticket system keeps failing, the agent should stop and explain what it verified or completed. The employee can decide how to proceed.

#### **Put the main components together**

* **Model and instructions.** The model interprets what the user asks and selects a next step. Instructions specify when it should search, ask for clarification, prepare a ticket, or answer directly.
* **Knowledge base and tools.** The knowledge base provides relevant policy text, and every tool has a defined role and input format. For instance, the ticket tool accepts a category, title, and description, then returns a ticket ID or error.
* **Execution logic and task state.** The application validates each suggested tool call, runs approved calls, and sends results back to the model. It records ticket confirmation and submission status to avoid duplicates after a follow-up or retry.

#### **Control and measure the cost**

* **Route requests by complexity.** A routine policy question may need only a document lookup and one model call. Choose a lower-cost model for tasks it handles dependably in tests, and reserve a stronger model for comparing policies or resolving ambiguity.
* **Limit repeated work.** Include only useful excerpts and conversation history. Reuse stable lookup results for users with matching permissions, refreshing them when source material changes. Set caps for tokens, tool calls, retries, and total request time.
* **Track cost per successfully completed request.** Divide model, retrieval, and tool costs by the number of correctly completed requests. Compare cost with success rate and response time on the same test set before choosing a cheaper setup.

### **What the career discussions added**

* The Q&A touched on cloud career paths, certifications, and the Buildrathon program.
* Attendees could also talk individually with CMC Global recruiters and connect with possible teammates.
* I saw another use for the technical exercise in addition to learning.
* A prototype gives me a specific example to discuss: my contribution, a technical decision, and the evidence that prompted a change.

## **Key Learnings**

* Set boundaries for what an agent may read or perform, including required information, access permissions, and user confirmation.
* When a knowledge-base answer is wrong, review the retrieved text and prompt as separate possible causes.
* Keep repeatable test cases for known answers, ambiguous requests, and missing evidence to assess each revision.
* Use the question, retrieved passage, and response to explain and substantiate technical choices with mentors, teammates, or recruiters.
* Give the AI Agent a defined role and select an appropriate model, knowledge base, and tools. Track cost per correct completion together with quality and response time.

## **Applications to Work**

* Use AI-DLC in the current workflow to shorten planning, design, and review tasks.

* Use Amazon Q Developer to support coding, architecture work, and testing.

* Consider KIRO for work that needs quick prototyping or a strong visual presentation.

* Define workflows and record reasoning to maintain quality controls when AI plays a significant role in SDLC.

* Create a prototype internal IT support agent that uses approved documents and requests confirmation before creating tickets. Evaluate different model setups on identical test cases before broadening its scope.

## **Event Experience**

The session helped me understand how GenAI is changing software engineering.  
The speakers shared practical methods, current tools, and approaches that can be adapted to projects of different sizes.  
Amazon Q Developer and KIRO together illustrated AI-driven development, from enterprise workflows to prototype creation.

The Buildrathon challenge showed how an agent's design follows from its goal. For an IT request, I can map the process from finding the relevant policy to preparing a ticket for an employee to confirm. It also highlighted specific choices around the information the agent needs, when a person should take over, and how to measure the cost of a correct result.

### **Some photos from the event**

![Group selfie in front of the event poster](/images/4-Event/Event-2/1.1.jpg)

![Group selfie at the Buildrathon Kickoff](/images/4-Event/Event-2/1.2.jpg)

![Selfie inside the event hall](/images/4-Event/Event-2/1.3.jpg)

![Group photo of Buildrathon Kickoff attendees](/images/4-Event/Event-2/1.4.jpg)

![Audience seated in the Buildrathon Kickoff event hall](/images/4-Event/Event-2/1.5.jpg)
