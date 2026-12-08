# Spring Boot Application Deployment on AWS ECS Fargate

## Project Overview

This project demonstrates the containerization and deployment of a Java Spring Boot application on **Amazon ECS using AWS Fargate**.

Docker is used to containerize the application, AWS CodeBuild automates the build process, and Amazon ECR stores the Docker image. Amazon ECS Fargate runs the container, while an Application Load Balancer (ALB) allows users to access the application through a public endpoint.

## Technologies Used

- Java
- Spring Boot
- Maven
- Docker
- AWS CodeBuild
- Amazon Elastic Container Registry (ECR)
- Amazon Elastic Container Service (ECS)
- AWS Fargate
- Application Load Balancer (ALB)
- AWS Identity and Access Management (IAM)
- Amazon CloudWatch

## Architecture

The deployment follows this workflow:

```text
GitHub Repository
       |
       v
AWS CodeBuild
(Maven Build + Docker Image Build)
       |
       v
Amazon ECR
(Docker Image Storage)
       |
       v
Amazon ECS Fargate
       |
       v
ECS Task Definition
       |
       v
ECS Service
       |
       v
Application Load Balancer
       |
       v
Target Group
       |
       v
Spring Boot Application
(Container Port: 8080)
       |
       v
Browser
```

## Deployment Workflow

### 1. Application and Docker Configuration
- Used a Java Spring Boot application.
- Configured a Dockerfile to package the application into a Docker image.
- Prepared a `buildspec.yml` file to define the AWS CodeBuild build instructions.

### 2. Continuous Build Using AWS CodeBuild
- Connected the GitHub repository to AWS CodeBuild.
- Configured the build environment and IAM permissions.
- Used Maven to build the Spring Boot application.
- Built and tagged the Docker image.
- Pushed the generated Docker image to Amazon ECR.

### 3. Amazon ECR
- Created an ECR repository to store the Docker image.
- Verified that the image was successfully pushed from CodeBuild.
- Used the ECR image URI in the ECS task definition.

### 4. Amazon ECS with AWS Fargate
- Created an ECS cluster.
- Registered an ECS task definition with the required CPU and memory configuration.
- Configured the container image, container name and application port (8080).
- Created an ECS service to maintain the desired number of running tasks.
- Used AWS Fargate to run the application without managing EC2 instances.

### 5. Application Load Balancer
- Created an internet-facing Application Load Balancer.
- Configured an HTTP listener on port 80.
- Created a target group with IP target type for the Fargate tasks.
- Configured the health check path as `/demo/data`.
- Verified the target health.

### 6. Security Groups and Networking
- Configured the ALB security group to allow HTTP traffic on port 80.
- Configured the ECS task security group to allow application traffic on port 8080 from the ALB security group.
- Enabled public access to the application through the ALB.

### 7. Application Verification
- Accessed the application using the ALB DNS name.
- Verified the Spring Boot endpoint:

```text
/demo/data
```

- Successful response:

```text
First message from AWS Ecs
```

## AWS Services and Their Purpose

| AWS Service | Purpose |
|---|---|
| IAM | Manage permissions and roles |
| CodeBuild | Build the application and Docker image |
| ECR | Store Docker images |
| ECS | Manage container deployment |
| Fargate | Run containers without managing servers |
| ALB | Distribute incoming application traffic |
| Target Group | Route traffic to ECS tasks and check health |
| Security Groups | Control inbound network traffic |
| CloudWatch | Store and monitor application logs |

## Screenshots

The following screenshots document the application, Docker configuration and AWS deployment process.

### 1. Spring Boot Application
![Spring Boot Application](screenshots/01-springboot-application.png)

### 2. Dockerfile
![Dockerfile](screenshots/02-dockerfile.png)

### 3. AWS CodeBuild Successful Build
![CodeBuild Success](screenshots/03-codebuild-success.png)

### 4. Amazon ECR Docker Image
![ECR Docker Image](screenshots/04-ecr-docker-image.png)

### 5. ECS Task Execution IAM Role
![ECS Task Execution Role](screenshots/05-ecs-task-execution-role.png)

### 6. ECS Cluster
![ECS Cluster](screenshots/06-ecs-cluster.png)

### 7. ECS Task Definition
![ECS Task Definition](screenshots/07-ecs-task-definition.png)

### 8. ECS Service Running
![ECS Service](screenshots/08-ecs-service-running.png)

### 9. Target Group Health
![Target Group Healthy](screenshots/09-target-group-healthy.png)

### 10. Application Load Balancer
![Application Load Balancer](screenshots/10-application-load-balancer.png)

### 11. Security Group Rules
![Security Group Rules](screenshots/11-security-group-rules.png)

### 12. Live Application Output
![Live Application Output](screenshots/12-live-application-output.png)

## Learning Outcomes

Through this hands-on project, I gained practical experience in:

- Containerizing a Java Spring Boot application using Docker.
- Automating application builds using AWS CodeBuild.
- Storing and managing container images in Amazon ECR.
- Deploying containers using Amazon ECS and AWS Fargate.
- Configuring task definitions and ECS services.
- Connecting ECS Fargate tasks to an Application Load Balancer.
- Configuring security groups and application health checks.
- Verifying application availability through a public endpoint.

## Acknowledgement

The Spring Boot application used in this project was provided as part of a faculty-led learning exercise. I independently worked through the Docker configuration, AWS CodeBuild setup, ECR image management, ECS Fargate deployment, networking, security groups and Application Load Balancer configuration as part of my hands-on DevOps learning.
