Three-Tier NotesApp | End-to-End DevOps CI/CD Project

A Django-based Notes Application originally developed by LondheShubham153, containerized, deployed, and automated using Docker, Docker Compose, Jenkins, GitHub Webhooks, DockerHub, and AWS EC2.

My contribution: Docker containerization, Docker Compose configuration, Nginx integration, troubleshooting, AWS EC2 hosting, and fully automated CI/CD pipeline implementation.

🏗️ Project Architecture
text
                 DEVELOPER
                     |
                     v
                GITHUB REPO
                     |
                     |
              GITHUB WEBHOOK
                     |
                     v
                  JENKINS
             Declarative Pipeline
                     |
          +----------+----------+
          |          |          |
          v          v          v
       BUILD       TEST      PUSH TO
                              DOCKERHUB
                                 |
                                 v
                              DEPLOY
                                 |
                                 v
                             AWS EC2
                                 |
                                 v
                              NGINX
                                 |
                                 v
                           DJANGO APP
                                 |
                                 v
                              MYSQL

⚙️ Technologies Used
Technology	Purpose
Django	Backend Application
Python	Programming Language
MySQL	Database
Docker	Containerization
Docker Compose	Multi-container Management
Nginx	Reverse Proxy
Jenkins	CI/CD Automation
GitHub	Source Code Management
GitHub Webhooks	Automatic Pipeline Trigger
DockerHub	Docker Image Registry
AWS EC2	Cloud Hosting
Ubuntu Linux	Server Operating System
Git	Version Control
🔄 Fully Automated CI/CD Pipeline

Implemented an end-to-end CI/CD pipeline using Jenkins Declarative Pipeline and GitHub Webhooks.

The deployment process is fully automated. No manual Jenkins build trigger is required after a GitHub push.

How It Works
Developer makes changes to the application.
Developer commits and pushes changes to GitHub.
GitHub Webhook automatically notifies Jenkins.
Jenkins automatically triggers the pipeline.
Jenkins checks out the latest source code.
Docker image is built.
Application tests are executed.
Docker image is pushed to DockerHub.
Latest application version is deployed on AWS EC2.
Jenkins Pipeline Stages

The Jenkins Declarative Pipeline consists of the following stages:

Stage	Description
Declarative: Checkout SCM	Retrieves source code
Git Checkout	Checks out application code
Build	Builds Docker image
Test	Executes application tests
Push to DockerHub	Publishes Docker image
Deploy	Deploys the updated application
🔥 Automated Deployment Workflow
text
Edit Code on GitHub
        |
        v
GitHub Webhook Trigger
        |
        v
Jenkins Pipeline Starts Automatically
        |
        v
Declarative: Checkout SCM
        |
        v
Git Checkout
        |
        v
Build
        |
        v
Test
        |
        v
Push to DockerHub
        |
        v
Deploy on AWS EC2
        |
        v
Application Updated

🐳 Docker Implementation

Containerized the Django application and configured Docker Compose to manage multiple services.

Services:

Nginx: Reverse proxy for incoming HTTP requests.
Django: Backend application running with Gunicorn.
MySQL: Database with persistent Docker volume.

Start the application:

bash
docker compose up -d --build


Check containers:

bash
docker ps


View logs:

bash
docker compose logs -f


Stop containers:

bash
docker compose down

☁️ AWS EC2 Deployment

Deployed and hosted the application on an AWS EC2 Ubuntu instance.

Implementation includes:

Ubuntu server configuration.
Docker Engine installation.
Docker Compose configuration.
Jenkins setup and integration.
Nginx reverse proxy configuration.
MySQL database container.
GitHub Webhook integration.
Automated application deployment.
🧰 Real-World Issues Troubleshot

During implementation, several practical DevOps issues were encountered and resolved:

Docker socket permission denied in Jenkins.
Jenkins user permissions and workspace ownership.
MySQL container crashes caused by insufficient EC2 memory.
Django database connectivity and Docker networking.
Container startup and health-check issues.
Git repository permission errors.
Jenkins pipeline execution and deployment troubleshooting.
🎯 Key Learnings
Docker image creation and containerization.
Docker Compose multi-container orchestration.
Jenkins Declarative Pipeline.
GitHub Webhook integration.
Fully automated CI/CD implementation.
DockerHub image publishing.
AWS EC2 deployment.
Nginx reverse proxy configuration.
Linux administration and troubleshooting.
End-to-end DevOps workflow implementation.
👨‍💻 Project Credits

DevOps Implementation & Deployment: Devashish Pandey

Original Application Developer: LondheShubham153

My GitHub Repository: Three-tier-notesapp

⭐ If you find this project useful, feel free to explore the repository!

Built with ❤️ and automated with DevOps tools.
