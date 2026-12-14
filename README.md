🚀 Three-Tier NotesApp – DevOps CI/CD Project

A containerized Notes Application built using Python Django, MySQL, Docker, Nginx, and Jenkins, deployed on an AWS EC2 instance using a CI/CD pipeline.

This project demonstrates the implementation of a three-tier architecture and DevOps automation practices.

📌 Project Overview

The Three-Tier NotesApp is a web-based application that allows users to create, manage, and store notes.

The application is deployed using Docker containers, with Nginx acting as a reverse proxy, Django handling application logic, and MySQL managing the database.

The project also integrates Jenkins for Continuous Integration and Continuous Deployment (CI/CD).

🏗️ Architecture
text
              USER
                |
                v
          AWS EC2 INSTANCE
                |
                v
          NGINX (Port 80)
          Reverse Proxy
                |
                v
        DJANGO APPLICATION
          (Port 8000)
                |
                v
           MYSQL DATABASE
            (Port 3306)

-----------------------------------
        CI/CD PIPELINE

       GitHub Repository
                |
                v
             Jenkins
                |
                v
          Docker Build
                |
                v
           DockerHub
                |
                v
         AWS EC2 Deployment

🛠️ Technologies Used
Technology	Purpose
Python	Programming Language
Django	Backend Framework
MySQL	Database
Docker	Containerization
Docker Compose	Container Orchestration
Nginx	Reverse Proxy
Jenkins	CI/CD Automation
Git & GitHub	Version Control
DockerHub	Docker Image Registry
AWS EC2	Cloud Hosting
Linux Ubuntu	Operating System
📂 Project Structure
text
Three-tier-notesapp/
│
├── api/
├── mynotes/
├── notesapp/
├── nginx/
│
├── staticfiles/
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── Procfile
├── requirements.txt
├── manage.py
├── README.md
└── .gitignore

⚙️ Application Setup
1. Clone the Repository
bash
git clone https://github.com/devashish-pandey/Three-tier-notesapp.git

cd Three-tier-notesapp

2. Configure Environment Variables

Create a .env file in the project root.

Configure the database credentials and Django settings according to your application configuration.

Example:

env
DB_NAME=test_db
DB_USER=root
DB_PASSWORD=your_password
DB_HOST=mysql
DB_PORT=3306


Note: Adjust variable names to match your Django settings. Never commit .env or production credentials to GitHub.

3. Build and Start Containers
bash
docker compose up -d --build

4. Check Running Containers
bash
docker ps

5. Check Application Logs
bash
docker compose logs -f

6. Stop Containers
bash
docker compose down

🐳 Docker Configuration

The application uses Docker to containerize the services.

Services include:

Nginx: Handles incoming HTTP requests and forwards them to Django.
Django: Runs the backend application using Gunicorn.
MySQL: Stores application data persistently using Docker volumes.
🔄 Jenkins CI/CD Pipeline

Jenkins automates the application's build and deployment process.

Pipeline stages:

Git Checkout: Retrieves source code from GitHub.
Build: Builds the Docker image.
Test: Performs application testing.
Push to DockerHub: Uploads the Docker image to DockerHub.
Deploy: Deploys the latest application version on AWS EC2.
☁️ AWS Deployment

The application is hosted on an AWS EC2 Ubuntu instance.

Deployment components:

EC2 instance for hosting.
Docker Engine for running containers.
Docker Compose for managing services.
Nginx for reverse proxy configuration.
Jenkins for CI/CD automation.
🔐 Security Considerations
Environment variables are used for sensitive configuration.
Database credentials should not be committed to GitHub.
Production deployments should use secure passwords.
Restrict database access to trusted services.
Use HTTPS with an SSL certificate for production.
📸 Application Screenshots

Add your application screenshots here.

text
screenshots/
├── home.png
├── login.png
├── dashboard.png
└── jenkins-pipeline.png

🎯 Key Learning Outcomes
Implemented a three-tier application architecture.
Containerized Django and MySQL using Docker.
Configured Nginx as a reverse proxy.
Used Docker Compose to manage multiple containers.
Integrated GitHub with Jenkins.
Implemented CI/CD pipeline automation.
Deployed a containerized application on AWS EC2.
Managed application configuration using environment variables.
👨‍💻 Author

Devashish Pandey

GitHub: @devashish-pandey

Project Repository: Three-tier-notesapp

⭐ If you find this project useful, consider giving it a star!

Built with ❤️ using Django and DevOps tools.
