# Automated AWS Cost Optimizer

## Project Overview
This project automatically stops running EC2 instances on a schedule to reduce AWS costs.

## AWS Services Used
- AWS Lambda
- Amazon EC2
- Amazon SNS
- Amazon EventBridge Scheduler
- Amazon CloudWatch

## Architecture

EventBridge Scheduler
        ↓
AWS Lambda
        ↓
EC2 Instances
        ↓
SNS Email Notification

## Features
- Automatically detects running EC2 instances
- Stops unnecessary EC2 instances
- Sends email notifications using SNS
- Reduces AWS cloud costs

## Setup Steps
1. Create EC2 Instance
2. Create SNS Topic
3. Create IAM Role
4. Deploy Lambda Function
5. Create EventBridge Schedule
6. Test and Monitor

## Author
Avdhoot Ranjekar