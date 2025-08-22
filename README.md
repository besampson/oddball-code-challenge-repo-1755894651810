# oddball-code-challenge-repo-1755894651810

# Coding Challenge: DevOps Engineer

## Problem Description
Hello, [User's Name]! As a prospective DevOps Engineer at Oddball, you'll be working on a pivotal Federal program that aims to improve the daily lives of millions of people. In this challenge, you'll be tasked with automating a deployment process using CI/CD practices, creating infrastructure with Terraform, and writing an Ansible playbook to configure an application.

## Requirements
1. Create a GitHub Actions workflow file that will:
   - Build a Docker image for a sample application.
   - Push the Docker image to a container registry.
   - Deploy the application to a Kubernetes cluster.
   
2. Write a Terraform script to provision an AWS S3 bucket and an RDS instance for storing application data.

3. Create an Ansible playbook to:
   - Install necessary packages on an EC2 instance.
   - Start the application service after deployment.

## Technical Specifications
### Starter Code Files
- **Dockerfile**: A basic Dockerfile for a sample Node.js application.
- **github-actions.yml**: A GitHub Actions workflow file template to build and deploy your application.
- **main.tf**: A Terraform configuration file template to provision AWS resources.
- **playbook.yml**: An Ansible playbook template to configure the EC2 instance.

### Sample Code Files
```Dockerfile
# Dockerfile
FROM node:14

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000
CMD ["npm", "start"]
```

```yaml
# .github/workflows/github-actions.yml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
        
      - name: Build Docker image
        run: |
          docker build -t myapp .

      - name: Push Docker image
        run: |
          docker tag myapp myregistry/myapp:latest
          docker push myregistry/myapp:latest

      - name: Deploy to Kubernetes
        run: |
          kubectl apply -f deployment.yaml
```

```hcl
# main.tf
provider "aws" {
  region = "us-west-2"
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-app-bucket"
}

resource "aws_db_instance" "my_db" {
  allocated_storage = 20
  engine          = "mysql"
  instance_class  = "db.t2.micro"
  name            = "mydb"
  username        = "admin"
  password        = "password"
}
```

```yaml
# playbook.yml
- hosts: all
  become: yes
  tasks:
    - name: Install packages
      apt:
        name: 
          - git
          - nginx
        state: present

    - name: Start application service
      service:
        name: myapp
        state: started
```

## Evaluation Criteria
- **Functionality**: Does the workflow build the Docker image, push it to the registry, and deploy it successfully to the Kubernetes cluster?
- **Terraform**: Does the Terraform script correctly provision the specified AWS resources?
- **Ansible**: Does the playbook install the necessary packages and start the application service?
- **Code Quality**: Is the code well-structured, readable, and follows best practices?
- **Error Handling**: Are there appropriate checks and balances for errors in the CI/CD pipeline?

## Submission Instructions
1. Clone the starter repository provided to you.
2. Implement the required components based on the specifications listed above.
3. Commit your changes and push them to your own GitHub repository.
4. Submit the link to your repository along with a brief README explaining your approach and any assumptions you made.

Good luck, [User's Name]! We look forward to seeing your automation skills in action!