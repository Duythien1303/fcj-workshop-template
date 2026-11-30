---
title: "Worklog"
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

### Introduction

During my internship at **First Cloud AI Journey (FCAJ)**, I had the
opportunity to study technologies related to Cloud Computing, Amazon Web
Services (AWS), and Artificial Intelligence (AI), and apply this
knowledge to a practical project.

The internship helped me strengthen my technical foundation, develop
independent research and problem-solving skills, and become familiar
with technologies and workflows used in software development.

The first phase focused on AWS fundamentals and Generative AI. The
second phase focused on researching, designing, and developing **Driver
Drowsiness & Distraction Detection**, a driver-monitoring project based
on Computer Vision and local AI processing.

This worklog is organized into **10 weeks**, documenting the main
learning activities, project tasks, and progress from September 21 to
November 27, 2026.

### Weekly Worklog Overview

#### Phase 1: AWS Technology Research and Exploration

**Week 1 (September 21--25, 2026):** [Introduction to Cloud Computing
and Amazon Web Services (AWS)](1.1-week1/)

-   Become familiar with the First Cloud AI Journey internship program.
-   Study Cloud Computing and the IaaS, PaaS, and SaaS service models.
-   Explore AWS Global Infrastructure and the AWS Shared Responsibility
    Model.
-   Become familiar with the AWS Management Console.

**Week 2 (September 28--October 2, 2026):** [AWS Networking &
Security](1.2-week2/)

-   Explore Amazon VPC, Subnets, and Route Tables.
-   Study Internet Gateways, Security Groups, and Network ACLs.
-   Learn about AWS Identity and Access Management (IAM).
-   Research security principles and access management.

**Week 3 (October 5--9, 2026):** [AWS Storage & Database](1.3-week3/)

-   Study Amazon S3, Amazon EBS, and Amazon EFS.
-   Differentiate between Object Storage, Block Storage, and File
    Storage.
-   Explore Amazon RDS and Amazon DynamoDB.
-   Study data security, backup, and data-management methods.

**Week 4 (October 12--16, 2026):** [AWS Serverless & Application
Deployment](1.4-week4/)

-   Understand Serverless Computing architecture.
-   Explore AWS Lambda and Amazon API Gateway.
-   Study Amazon CloudWatch and application-monitoring methods.
-   Research the design and deployment process for Serverless
    applications.

**Week 5 (October 19--23, 2026):** [Generative AI on AWS](1.5-week5/)

-   Explore Generative AI, Large Language Models, and Foundation Models.
-   Study Amazon Bedrock and Prompt Engineering.
-   Understand Retrieval-Augmented Generation (RAG) and Knowledge Bases.
-   Explore AI Agents and Agentic AI.
-   Study methods for evaluating and deploying Generative AI
    applications.

#### Phase 2: Driver Monitoring System Research and Development

**Week 6 (October 26--30, 2026):** [Project Research and System
Requirements Definition](1.6-week6/)

-   Research the driver-monitoring problem and identify signs that may
    be associated with drowsiness or distraction.
-   Review Computer Vision approaches and facial features, including eye
    state, blinking, yawning, head pose, and gaze direction.
-   Study facial landmarks and relevant measurements such as Eye Aspect
    Ratio (EAR) and Mouth Aspect Ratio (MAR).
-   Define the initial project scope, functional and non-functional
    requirements, system inputs and outputs, and evaluation criteria.

**Week 7 (November 2--6, 2026):** [System Analysis and Architecture
Design](1.7-week7/)

-   Analyze the project requirements and define the responsibilities of
    the Edge AI, Backend, and Frontend components.
-   Design the local processing flow from webcam capture and
    facial-feature extraction to state analysis and event handling.
-   Compare local processing with the proposed Edge--Cloud approach and
    establish local execution as the implementation direction.
-   Define component boundaries, data flow, interface requirements, and
    the expected alert workflow.
-   Document AWS services as part of the researched cloud architecture
    without treating them as deployed components of the local
    implementation.

**Week 8 (November 9--13, 2026):** [Edge AI Pipeline and Model
Research](1.8-week8/)

-   Prepare and verify the Python development environment and the
    libraries required for Computer Vision and AI processing.
-   Develop and test the webcam and video-processing pipeline using
    OpenCV and MediaPipe.
-   Extract and examine facial features such as EAR, MAR, head pose, and
    gaze-related information.
-   Research and test available pretrained models for eye-state and
    driver-related object recognition.
-   Review model loading, inference outputs, feature quality, and
    hardware constraints.

**Week 9 (November 16--20, 2026):** [Backend and Frontend
Integration](1.9-week9/)

-   Review the existing project structure and organize the AI-processing
    and Backend service components.
-   Integrate model inference and extracted features into the
    driver-state processing workflow.
-   Develop or refine Backend services for receiving analysis results
    and managing driver states and events.
-   Connect the Frontend with Backend APIs for displaying monitoring
    information.
-   Prepare and test the local alert workflow, while identifying
    integration issues and cases that require further validation.

**Week 10 (November 23--27, 2026):** [Local Testing, Optimization, and
Project Handover](1.10-week10/)

-   Run local tests on the project copy and review the implementation
    and acceptance status of the completed development phases.
-   Test pretrained-model loading and video inference, inspect
    recognition outputs, and investigate false detections or missed
    detections.
-   Review the Backend and Frontend startup process, dependencies, and
    local operating workflow.
-   Fix or document environment, integration, and performance issues
    found during testing.
-   Consolidate the final completion report, test report, startup guide,
    and research-pipeline documentation.
-   Prepare the project handover package for team members and verify the
    package integrity.

### Overall Progress

The first five weeks established the foundational knowledge of AWS and
Generative AI. The final five weeks applied Computer Vision and AI
concepts to the Driver Drowsiness & Distraction Detection project.

The project work progressed from problem research and requirements
definition to architecture design, Edge AI pipeline development,
Backend--Frontend integration, local testing, and documentation.

The implementation described in this worklog focuses on the **local
version** of the project. AWS services were researched and documented as
part of the cloud-architecture study and proposal; this overview does
not claim that the AWS architecture was deployed.

The worklog covers **10 weeks, from September 21 to November 27, 2026**.
