# aws_secmon_stack
# AWS Security Monitoring Stack

## What this project is
This project explains how to set up security monitoring in an AWS environment using AWS-native services.

## Services used
- CloudTrail – records all API activity in an AWS account
- GuardDuty – detects suspicious or malicious behavior
- AWS Config – tracks configuration changes and compliance
- Security Hub – central place to view security findings

## How it works (in simple terms)
1. CloudTrail logs everything that happens in the AWS account
2. GuardDuty analyzes logs to find threats
3. AWS Config tracks changes and checks rules
4. Security Hub brings all security alerts together

## Why this matters
Security monitoring is required for detecting incidents, meeting compliance requirements, and maintaining visibility in cloud environments.

## Current status and learning guides

README-only AWS security monitoring concept; no infrastructure or detection evidence is implemented.

- [Documentation and options](docs/README.md)
- [Review, risks, and completion sequence](docs/PROJECT-REVIEW.md)

Maintain these guides with changes to setup, APIs, dependencies, decisions, and measured results.
