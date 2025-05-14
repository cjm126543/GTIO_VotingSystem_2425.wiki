Here all global terms used by the project's participants are described. Also all definitions that comply with a sequence of tasks will be defined and described here.

***

# Terms

## ADR (Architecture Decision Record)
A document that captures an important architectural decision made during the project, along with its context, alternatives considered, and consequences.

## ECS (Elastic Container Service)
A container orchestration service by AWS used to deploy and manage containers in clusters, based on either EC2 instances or AWS Fargate.

## RDS (Relational Database Service)
Managed relational database service by AWS used in the project to host a Microsoft SQL Server instance.

## Load Balancer
A system that automatically distributes incoming application traffic across multiple targets to ensure availability and scalability.

## API Gateway
A centralized entry point for APIs, used to handle authorization, logging, and routing of requests to backend services. Implemented using Kong in this project.

## Kanban
A workflow visualization tool used to manage and track the progress of project tasks. Implemented using GitHub Projects.

## Microservices
An architectural style that structures the application as a collection of loosely coupled services. Each service is deployed independently.

## JWT (JSON Web Token)
A compact, URL-safe token used for securely transmitting information between parties, especially for authentication and authorization.

## API Key
A secret token passed in headers to authenticate external access to internal APIs, commonly used with tools like Postman.

## CI (Continuous Integration)
A software practice where code changes are automatically tested and validated before being merged. Implemented using GitHub Actions in this project.

***

# Definitions

## DoD (Definition of Done):
Our team will list an issue or request as "done" if the following characteristics can be proven:
1. Issue is marked as "Done" or "Dismissed".
2. Assignees attach in a comment a resource that proves the termination of the issue (the comment itself can be used as proof).
3. Someone from the team (different from the assignees) comment in the issue that it can be moved from "In review".
4. The commenting user from step 3 decides whether with the information provided the issue must be marked as "Done" or "Dismissed".
5. If all prior steps are followed, the issue can be closed and marked as done.

> If the issue is documentation, the assignee can close the issue once all information has been written down and linked to it in the issue itself.

## Issue Referencing:
A practice where each code change (e.g., commits or pull requests) includes a reference to the related issue in order to improve traceability and streamline reviews.

## Mock:
A simulated object or service used to test parts of the system in isolation, often replacing real backend services during frontend development.

## Blocked (Kanban Status):
A task status indicating that the issue is currently paused and cannot proceed until a dependency or blocking condition is resolved.

## Cluster:
A group of connected compute resources (e.g., EC2 instances) managed together, used to host containerized services in ECS.

## Task Definition (ECS):
A blueprint used by ECS that describes how to run a Docker container, including resource allocation, port mappings, and other runtime settings.

## Health Check:
A mechanism used to verify the availability and responsiveness of a service, typically using a specific endpoint like `/alive`.

## Publish (CI step):
The process of compiling and packaging code into a deployable artifact that can be executed or deployed to production-like environments.

