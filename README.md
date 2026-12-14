Web Application Deployment | End-to-End DevOps CI/CD Project

An end-to-end web application deployment project using Docker, Docker Compose, Nginx, MySQL, Jenkins, GitHub Webhooks, DockerHub, and AWS EC2.

The original Django Notes Application was developed by LondheShubham153.

My contribution was containerizing the application, configuring Nginx and MySQL, troubleshooting deployment issues, hosting it on AWS EC2, and implementing a fully automated CI/CD pipeline using Jenkins and GitHub Webhooks.

🏗️ Project Architecture
text
             DEVELOPER
                 |
                 v
             GITHUB
                 |
                 v
          GITHUB WEBHOOK
                 |
                 v
              JENKINS
                 |
          DECLARATIVE PIPELINE
                 |
        +--------+--------+
        |        |        |
        v        v        v
      BUILD    TEST   DOCKERHUB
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
                    DJANGO WEB APP
                          |
                          v
                       MYSQL

🛠️ Technologies Used
Technology	Purpose
Python	Programming Language
Django	Web Application Framework
MySQL	Database
Docker	Containerization
Docker Compose	Container Management
Nginx	Web Server and Reverse Proxy
Jenkins	CI/CD Automation
GitHub	Source Code Management
GitHub Webhooks	Automatic Pipeline Trigger
DockerHub	Docker Image Registry
AWS EC2	Cloud Hosting
Ubuntu Linux	Server Operating System
Git	Version Control
🔄 Fully Automated CI/CD Pipeline

Implemented a fully automated CI/CD pipeline using Jenkins Declarative Pipeline integrated with GitHub Webhooks.

Whenever code is pushed or edited in GitHub, Jenkins automatically detects the change and starts the deployment pipeline without manually triggering a build.

Pipeline Workflow
Developer pushes code changes to GitHub.
GitHub Webhook sends an event notification to Jenkins.
Jenkins automatically triggers the pipeline.
Jenkins checks out the latest source code.
Docker image is built.
Application tests are executed.
Docker image is pushed to DockerHub.
Latest application version is deployed on AWS EC2.
Jenkins Pipeline Stages
Stage	Description
Declarative: Checkout SCM	Source code checkout
Git Checkout	Retrieves application source
Build	Builds Docker image
Test	Executes application tests
Push to DockerHub	Uploads Docker image
Deploy	Deploys application on AWS EC2
🐳 Docker Implementation

Containerized the Django web application using Docker.

Configured Docker Compose to manage the following services:

Nginx: Handles incoming HTTP traffic and forwards requests to the Django application.
Django: Runs the backend web application using Gunicorn.
MySQL: Manages application database storage.
Start the Application
bash
docker compose up -d --build

Check Running Containers
bash
docker ps

View Container Logs
bash
docker compose logs -f

Stop Containers
bash
docker compose down

☁️ AWS EC2 Deployment

Successfully deployed and hosted the web application on an AWS EC2 Ubuntu instance.

Deployment activities:

Configured Ubuntu EC2 instance.
Installed and configured Docker.
Configured Docker Compose.
Deployed Django, MySQL, and Nginx containers.
Configured Nginx reverse proxy.
Integrated Jenkins with GitHub.
Configured GitHub Webhooks.
Implemented automated Docker image build and deployment.
🧰 Real-World Issues Resolved

During deployment, I encountered and resolved several practical DevOps challenges:

Docker socket permission denied while executing Jenkins pipeline.
Jenkins workspace ownership and Linux permission issues.
MySQL container crashes caused by insufficient EC2 memory (OOM).
Django database connection and Docker networking issues.
Container startup and health-check problems.
Git repository permission errors.
Jenkins pipeline build and deployment troubleshooting.
🎯 Key Skills Demonstrated
Docker containerization.
Docker Compose.
Nginx configuration and reverse proxy.
MySQL database containerization.
Jenkins Declarative Pipeline.
GitHub Webhook integration.
Automated CI/CD implementation.
DockerHub image management.
AWS EC2 deployment.
Linux administration.
Real-world DevOps troubleshooting.
👨‍💻 Project Credits

DevOps Implementation, Containerization & Deployment: Devashish Pandey

Original Application Developer: LondheShubham153

My GitHub Repository: devashish-pandey/Three-tier-notesapp

⭐ If you find this project useful, feel free to explore the repository!

Built with ❤️ using DevOps tools and automation.
