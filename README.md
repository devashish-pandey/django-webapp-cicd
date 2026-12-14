🚀 Three-Tier NotesApp | Docker | Jenkins | AWS EC2

A DevOps implementation of the Django Notes Application originally developed by LondheShubham153.

I worked on containerizing the application, configuring Docker Compose, resolving deployment issues, and hosting the application on an AWS EC2 Ubuntu instance.

This project demonstrates practical experience with Docker, Nginx, MySQL, Jenkins, GitHub, and AWS.

📌 Project Overview

The original application is a Django-based Notes App.

My contribution focused on its DevOps implementation, including:

Creating and configuring Docker containers.
Configuring Docker Compose for multi-container deployment.
Integrating MySQL as the database service.
Configuring Nginx as a reverse proxy.
Troubleshooting Docker networking and container startup issues.
Resolving Linux permissions and Docker socket permission issues.
Configuring Jenkins for CI/CD.
Deploying and hosting the application on AWS EC2.
🏗️ Application Architecture
text
                  USER
                    |
                    v
              AWS EC2 SERVER
                    |
                    v
                NGINX
              Port 80
                    |
                    v
             DJANGO APPLICATION
               Port 8000
                    |
                    v
                MYSQL DB
               Port 3306


             CI/CD WORKFLOW

                 GITHUB
                    |
                    v
                 JENKINS
                    |
                    v
              DOCKER BUILD
                    |
                    v
                DOCKERHUB
                    |
                    v
              AWS EC2 DEPLOYMENT

🛠️ Technologies & Tools
Technology	Purpose
Python	Application Language
Django	Backend Framework
MySQL	Database
Docker	Containerization
Docker Compose	Multi-container Management
Nginx	Reverse Proxy
Jenkins	CI/CD
Git & GitHub	Version Control
DockerHub	Image Registry
AWS EC2	Cloud Hosting
Ubuntu Linux	Server Operating System
📂 Project Structure
text
Three-tier-notesapp/
│
├── api/
├── mynotes/
├── notesapp/
├── nginx/
│
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── requirements.txt
├── manage.py
├── Procfile
├── README.md
└── .gitignore

🐳 Docker Implementation

Created a Dockerfile to containerize the Django application.

Configured Docker Compose to manage three services:

Nginx: Handles incoming HTTP traffic and forwards requests to Django.
Django: Runs the application using Gunicorn.
MySQL: Stores application data using persistent Docker volumes.
Start the application
bash
docker compose up -d --build

Check running containers
bash
docker ps

View container logs
bash
docker compose logs -f

Stop containers
bash
docker compose down

🔄 Jenkins CI/CD Pipeline

Configured a Jenkins pipeline using a Jenkinsfile.

Pipeline stages:

Git Checkout
Docker Image Build
Application Testing
Push Docker Image to DockerHub
Deployment

The pipeline integrates GitHub, Jenkins, and Docker to automate the application delivery process.

☁️ AWS EC2 Deployment

Hosted the containerized application on an AWS EC2 Ubuntu instance.

Deployment tasks included:

Configuring the Ubuntu server.
Installing and configuring Docker.
Deploying services using Docker Compose.
Configuring Nginx.
Troubleshooting container connectivity.
Fixing MySQL container startup issues caused by insufficient server memory.
Resolving Jenkins Docker socket permissions.
Fixing Git repository ownership and permission issues.
Successfully hosting the application.
🧰 Issues Resolved During Deployment

Some practical issues encountered and resolved:

Issue	Resolution
Docker socket permission denied	Fixed Jenkins Docker permissions
MySQL container exiting	Investigated OOM kills and server memory
Django unable to resolve MySQL host	Fixed Docker Compose networking and service availability
Jenkins pipeline failure	Troubleshot Docker build permissions
Git permission denied	Corrected workspace ownership
Container startup problems	Configured and verified service health checks
🎯 Skills Demonstrated
Docker image creation and containerization.
Docker Compose multi-container orchestration.
Nginx reverse proxy configuration.
MySQL container management and persistent volumes.
Jenkins pipeline configuration.
GitHub repository management.
Linux administration and troubleshooting.
AWS EC2 deployment and hosting.
CI/CD concepts and implementation.
👨‍💻 DevOps Implementation

DevOps Implementation & Deployment: Devashish Pandey

Original Application: LondheShubham153/django-notes-app

My DevOps Repository: Three-tier-notesapp

⭐ If you find my DevOps implementation useful, feel free to explore the repository!
