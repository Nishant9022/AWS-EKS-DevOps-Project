# AWS EKS DevOps Project

A hands-on personal portfolio lab demonstrating a production-style AWS application delivery workflow with Jenkins, Docker, Amazon ECR, Amazon EKS, Kubernetes and Terraform.

> **Project status:** This repository contains the application, tests, Dockerfile, Kubernetes manifests, Jenkins pipeline example and documentation. The AWS infrastructure directory is currently an implementation plan. Cloud resources and the CI/CD deployment have not been verified as live; follow the runbook and add your own execution evidence before describing them as deployed.

## Architecture

![AWS EKS architecture](aws-eks-cicd-platform/docs/architecture.svg)

## Project contents

- [Project guide and setup](aws-eks-cicd-platform/README.md)
- [Architecture diagram](aws-eks-cicd-platform/docs/architecture.svg)
- [CI/CD pipeline diagram](aws-eks-cicd-platform/docs/cicd-pipeline.svg)
- [VPC network layout](aws-eks-cicd-platform/docs/network-layout.svg)
- [Interview preparation](aws-eks-cicd-platform/docs/interview-guide.md)
- [Operations runbook](aws-eks-cicd-platform/docs/runbook.md)
- [Jenkinsfile](aws-eks-cicd-platform/Jenkinsfile)
- [Kubernetes manifests](aws-eks-cicd-platform/k8s/)

## Quick start

```bash
cd aws-eks-cicd-platform
python -m venv .venv
source .venv/bin/activate
pip install -r app/requirements.txt
pytest -q app/tests
python app/main.py
```

Open `http://127.0.0.1:8080/health`.

Build the container:

```bash
docker build -f docker/Dockerfile -t retail-api:local .
docker run --rm -p 8080:8080 retail-api:local
```

## AWS cost and security

EKS, NAT gateways and RDS can incur charges. Review the AWS pricing estimate before provisioning, use least-privilege IAM, never commit credentials or Terraform state, and destroy lab resources when finished.

## Author

**Nishant Girase** · [GitHub](https://github.com/Nishant9022)
