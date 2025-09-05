# oddball-code-challenge-repo-1757085550759-bergman-devops

# Coding Challenge

## Problem Description
Hello Josh! As a junior DevOps Engineer, you will be working on projects that automate and streamline processes, ensuring that systems are efficient and reliable. This challenge is designed to assess your ability to create and document CI/CD pipelines, work with infrastructure as code tools like Terraform, and manage deployment environments. You'll be provided with starter files that contain some bugs. Your task is to fix these bugs, complete the implementation, and ensure the code adheres to best practices.

## Requirements
1. Fix the bugs present in the provided starter files.
2. Implement a simple CI/CD pipeline using GitHub Actions to automate the deployment of a basic application.
3. Create a Terraform script to provision an AWS S3 bucket and an EC2 instance.
4. Write an Ansible playbook to configure a web server on the EC2 instance.
5. Document your thought process and any assumptions you make in a README file.

## Technical Specifications
- **Languages/Tools Required**: Python, Terraform, Ansible, GitHub Actions
- **Environment**: AWS (you may use the AWS Free Tier for testing)
- **Starter Files**:
  - `app.py`: A simple Python web application.
  - `Dockerfile`: A file to containerize the application.
  - `terraform/main.tf`: A Terraform configuration file for AWS resources.
  - `ansible/playbook.yml`: An Ansible playbook for server configuration.
  - `.github/workflows/deploy.yml`: A GitHub Actions workflow file for CI/CD.

### Starter Code Files

**app.py**
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello, World! Welcome to the DevOps Challenge."

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000, debug=True)
```

**Dockerfile**
```dockerfile
FROM python:3.8-slim

WORKDIR /app

COPY requirements.txt ./
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

**terraform/main.tf**
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-devops-bucket-${random_string.bucket_suffix.result}"
}

resource "random_string" "bucket_suffix" {
  length  = 8
  special = false
}

resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0" # Update with a valid AMI
  instance_type = "t2.micro"
}
```

**ansible/playbook.yml**
```yaml
- hosts: all
  become: yes
  tasks:
    - name: Update APT packages
      apt:
        update_cache: yes

    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Start nginx
      service:
        name: nginx
        state: started
```

**.github/workflows/deploy.yml**
```yaml
name: Deploy Application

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

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1

    - name: Build and push Docker image
      uses: docker/build-push-action@v2
      with:
        context: .
        push: true
        tags: user/app:latest
```

## Evaluation Criteria
- **Code Quality**: Clean, understandable, and well-structured code.
- **Documentation**: Clarity and completeness of the README file.
- **Functionality**: Successful execution of the CI/CD pipeline, deployment of the application, and proper configuration of the AWS resources.
- **Problem Solving**: Ability to identify and fix bugs in the starter files.

## Submission Instructions
1. Fork this repository to your own GitHub account.
2. Complete the coding challenge by making the necessary changes and adding your README documentation.
3. Once finished, push your changes to your forked repository.
4. Submit a link to your repository in the designated submission area.

You have 90 minutes to complete this challenge. Good luck!