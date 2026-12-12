CI/CD Pipeline for Containerized Web App Deployment

Project Overview

This project demonstrates an automated CI/CD pipeline using Jenkins and Docker to build and deploy a containerized web application.

Technologies Used

* AWS EC2
* Docker
* Jenkins
* Git & GitHub
* Nginx
* AWS S3
* AWS IAM
* CloudWatch

Project Structure

* index.html – Web application homepage
* style.css – Application styling
* Dockerfile – Docker image configuration
* Jenkinsfile – CI/CD pipeline configuration

Key Features

* Automated build and deployment using Jenkins.
* Docker-based application containerization.
* AWS EC2 hosting.
* Nginx reverse proxy configuration.
* S3 artifact storage and IAM-based access control.
* CloudWatch monitoring.

Deployment Workflow

1. Push code to GitHub.
2. Jenkins triggers the pipeline.
3. Docker builds the application image.
4. Application is deployed on AWS EC2.
5. Nginx routes incoming application traffic.

Author

Pranav Raj
