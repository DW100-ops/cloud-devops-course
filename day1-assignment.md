# Cloud Service Provider (CSP) Security Assignment

## Overview

- **Cloud Provider / Environment:**
- **Service Model (IaaS / PaaS / SaaS):**

## Shared Responsibility Model

- **Provider Responsibilities:**
- **Customer / DevSecOps Responsibilities:**

## Security Controls & Hardening

- **Identity & Access Management (IAM / RBAC / OIDC):**
- **Network & Perimeter Controls (VNets/VPCs, NSGs, Private Access):**
- **Infrastructure as Code (IaC) & Posture Checks:**
- **Secrets & Key Management:**

## Notes & Findings

# Day 1 Assignment

## Cloud Service Model & Responsibility Map

**Student Name:** Dennis W  
**Course:** Cloud DevOps & Platform Engineering

---

## Task 1: Identify Cloud Service Models

| Application                         | Service Model | Why?                                                                                                                                                                         |
| ----------------------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Microsoft 365 (Outlook/Word Online) | SaaS          | It is a complete, ready-to-use productivity suite accessed through a web browser with zero server or software maintenance required by the user.                              |
| Google App Engine                   | PaaS          | It provides a managed runtime and deployment platform where developers only upload their application code while Google handles scaling, patching, and underlying OS updates. |
| AWS EC2                             | IaaS          | It provides raw virtualized compute instances where the customer has full control over—and responsibility for—the operating system, middleware, and installed applications.  |

---

## Task 2: Shared Responsibility Model

**Selected Service:** AWS EC2 (IaaS)

### Provider Responsibilities

1. Secure and maintain physical data centers, power, cooling, and networking hardware.
2. Manage and patch the underlying virtualization layer (hypervisor) and physical host servers.

### Customer Responsibilities

1. Configure virtual network firewalls (Security Groups), IAM access permissions, and encryption for stored data.
2. Maintain, patch, and secure the guest operating system, runtime dependencies, and deployed application code.

---

## Task 3: Explain DevOps

DevOps is a collaborative engineering approach that unites software development and IT operations teams so they can build, test, and deliver reliable software faster. A strong **Culture** of shared ownership breaks down traditional silos between developers who write code and operators who run it in production. **Automation** eliminates repetitive manual tasks—such as testing and deployments—reducing human error and speeding up release cycles. Combined with continuous **Measurement**, teams use real-time logs and performance metrics to learn from issues and improve their systems over time.

---

## Task 4: My Learning Outcomes

1. **What did you learn about cloud computing?**  
   Cloud computing delivers on-demand IT resources—like servers, storage, and networking—over the internet with pay-as-you-go pricing, removing the need to buy and maintain physical data center hardware upfront.
2. **What is the difference between IaaS, PaaS and SaaS?**  
   **IaaS** provides raw virtual infrastructure (servers and storage) where you manage the OS and apps; **PaaS** provides a managed platform so you only manage your code and data; and **SaaS** delivers a finished software application over the web managed entirely by the provider.
3. **Why is version control important?**  
   Version control tracks every change made to files over time—recording who made the change, when it happened, and why—allowing teams to collaborate safely and roll back to a working version if a bug breaks production.
4. **What is the purpose of GitHub?**  
   GitHub is a cloud-based hosting platform for Git repositories that enables teams to store code, inspect commit history, review changes via pull requests, and automate testing and deployments through CI/CD pipelines.

---

## Conclusion

I have completed the Day 1 Cloud DevOps assignment.

-
