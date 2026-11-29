---
title: "Event 5"
draft: true
weight: 1
chapter: false
pre: " <b> 4.5. </b> "
---

### **AWS Cloud Mastery Series #3: ​Theo AWS Well-Architected Security Pillar**

**Time:** 8:30AM – 12PM Saturday, November 29, 2026
**Location:** 26th Floor, Bitexco Financial Tower, HCMC


## **Event Objectives**

The workshop examined the **AWS Well-Architected Security Pillar** in detail, with an emphasis on designing, deploying, and running secure AWS workloads.  
It covered all **five security domains**, including identity and incident response, and highlighted **practical security practices** that can be applied in regular operations.


## **Program Structure & Key Topics**

### **Opening & Security Foundations**

* Introduction to the **Security Pillar** within the AWS Well-Architected Framework  
* Foundational security principles:
  * **Least Privilege**
  * **Zero Trust**
  * **Defense in Depth**
* Review of the **AWS Shared Responsibility Model**


### **Pillar 1 — Identity & Access Management (IAM)**

* Current approaches to IAM design:
  * Users vs Roles vs Policies
* **IAM Identity Center**:
  * Single Sign-On (SSO)
  * Permission sets
* Recommended security practices:
  * Multi-Factor Authentication (MFA)
  * Credential rotation
  * IAM Access Analyzer


### **Pillar 2 — Detection & Monitoring**

* Ongoing detection with services such as:
  * AWS CloudTrail  
  * Amazon GuardDuty  
  * AWS Security Hub  
* Collecting logs throughout the stack:
  * VPC Flow Logs  
  * Application Load Balancer logs  
  * Amazon S3 access logs  
* Initial look at **Detection-as-Code**


### **Pillar 3 — Infrastructure Protection**

* Protecting networks and workloads through:
  * VPC segmentation strategies  
  * Security Groups vs Network ACLs  
* Using multiple perimeter controls:
  * AWS WAF  
  * AWS Shield  
  * AWS Network Firewall  


### **Pillar 4 — Data Protection**

* Approaches to data encryption:
  * Encryption at rest  
  * Encryption in transit  
* Managing keys and secrets with:
  * AWS KMS  
  * AWS Secrets Manager  
  * AWS Systems Manager Parameter Store  


### **Pillar 5 — Incident Response**

* Preparing for the Incident Response (IR) lifecycle  
* Playbooks for responding to:
  * Compromised IAM credentials  
  * Public S3 bucket exposure  
* Automating response actions with:
  * AWS Lambda  
  * AWS Step Functions  


### **Wrap-up & Q&A**

* Recap of major security topics  
* Open Q&A and discussion of practical scenarios


## **What I Learned**

* **Least Privilege is the foundation**  
  * Begin with the smallest access scope and grant more only when justified.

* **Zero Trust Architecture**  
  * Do not rely on assumed trust; apply checks to internal components as well as external ones.

* **Defense in Depth**  
  * Strong security comes from controls working together across multiple layers.

* **Automation in Detection**  
  * For monitoring to be effective, it should run continuously and with automation.

* **Prepared Incident Response**  
  * Keep playbooks documented, exercised, and reviewed on a regular basis.


## **Applications to Work**

* Turn on **IAM Access Analyzer** for the AWS accounts currently in use.  
* Bring security findings together with **GuardDuty** and **Security Hub**.  
* Create and maintain **incident response playbooks** for frequent scenarios.  
* Review **Security Group rules** and reduce access according to least privilege.  
* Apply encryption to each data store:
  * Amazon S3  
  * Amazon RDS  
  * Amazon DynamoDB  


## **Event Experience**

Security once seemed abstract and difficult to approach, but the workshop made it **concrete through scenario-based problem solving**.

* Examples such as **exposed access keys** and **public S3 buckets** illustrated how seemingly minor configuration mistakes can create major risks.  
* **Zero Trust** shifted my view of system design: every component needs verification instead of automatic trust.  
* **GuardDuty** and **Security Hub** act as ongoing security monitors, helping teams observe their environments and feel more confident during operations.


## **Key Takeaways**

* **Security by Design**  
* Include security from the earliest architecture decisions rather than adding it at the end.

* **Least Privilege Saves You**  
* Detailed IAM work takes time, but it can substantially reduce the impact of an incident.

* **Always Be Ready to Respond**  
* Incidents can happen despite safeguards.  
* Tested playbooks help teams respond methodically and quickly under pressure.
