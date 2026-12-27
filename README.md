# AWS Infrastructure Monitoring and Automated Alerting System

## Project Overview

This project demonstrates AWS infrastructure monitoring and automated alert notifications using Amazon EC2, Amazon CloudWatch, and Amazon SNS.

An EC2 instance is monitored using CloudWatch metrics. A CloudWatch alarm detects high CPU utilization and triggers an SNS notification that delivers an email alert.

A CloudWatch dashboard is also created to visualize infrastructure performance.

## Architecture Diagram

![AWS Infrastructure Monitoring Architecture](architecture/architecture-diagram.png)

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Instance used for infrastructure monitoring |
| Amazon CloudWatch | Collects and monitors EC2 metrics |
| CloudWatch Alarms | Detects high CPU utilization |
| CloudWatch Dashboard | Visualizes infrastructure metrics |
| Amazon SNS | Sends automated email notifications |

## Project Implementation

### 1. EC2 Instance Creation

- Created an EC2 instance named `Monitoring-EC2`.
- Selected Amazon Linux 2023.
- Used `t3.micro` instance type.
- Created a security group named `Monitoring-EC2-SG`.
- Kept inbound rules empty.

### 2. CloudWatch Metrics Monitoring

Verified automatically collected EC2 metrics:

- CPU Utilization
- Network In
- Network Out
- Network Packets In
- Network Packets Out
- Status Check Failed

### 3. SNS Topic Creation

- Created an SNS Standard topic named `Monitoring-Alerts`.
- Configured an email subscription.
- Confirmed the email subscription.

### 4. CloudWatch Alarm Configuration

Created a CPU utilization alarm with the following configuration:

| Configuration | Value |
|---|---|
| Alarm Name | Monitoring-EC2-High-CPU |
| Metric | CPUUtilization |
| Statistic | Average |
| Period | 5 Minutes |
| Threshold | Greater than 70% |
| Evaluation | 1 out of 1 datapoint |
| Notification | Amazon SNS |

### 5. CloudWatch Dashboard

Created a dashboard named `AWS-Infrastructure-Monitoring`.

Configured the following metrics:

- CPU Utilization
- Network In
- Network Out

### 6. Automated Email Notifications

- Connected the CloudWatch alarm to the SNS topic.
- Configured the alarm to send notifications when it enters the In Alarm state.
- Confirmed the SNS email subscription.
- Successfully received an email alert.

## Screenshots

### 1. EC2 Instance

![EC2 Instance](screenshots/ec2-instances.png)

### 2. CloudWatch Metrics

![CloudWatch Metrics](screenshots/cloudwatch-metrics.png)

### 3. SNS Topic

![SNS Topic](screenshots/sns-topic.png)

### 4. SNS Email Subscription

![SNS Subscription](screenshots/sns-subscription-confirmed.png)

### 5. CloudWatch Alarm

![CloudWatch Alarm](screenshots/cloudwatch-alarm.png)

### 6. CloudWatch Dashboard

![CloudWatch Dashboard](screenshots/cloudwatch-dashboard.png)

### 7. Email Alert

![Email Alert](screenshots/email-alert.png)

## Testing and Results

- Successfully collected EC2 monitoring metrics.
- Created and configured a CPU utilization alarm.
- Connected CloudWatch with Amazon SNS.
- Verified the SNS email subscription.
- Successfully received an email notification.
- Created a CloudWatch dashboard to visualize infrastructure metrics.

## Key Learnings

- AWS infrastructure monitoring.
- EC2 performance monitoring.
- CloudWatch metrics and alarms.
- SNS topic and email subscription configuration.
- Automated alert notification workflows.
- CloudWatch dashboard creation.
- Basic cloud operations and monitoring.

## Cost Management

- Used a small EC2 instance type.
- Avoided unnecessary inbound security group rules.
- Monitored resource usage.
- Planned resource cleanup after project completion.

## Conclusion

This project provided practical experience in AWS infrastructure monitoring and automated alerting.

By integrating Amazon EC2, CloudWatch, and SNS, I implemented a monitoring workflow that tracks infrastructure metrics and sends email notifications when predefined conditions are met.

---

**Technologies:** AWS | Amazon EC2 | Amazon CloudWatch | Amazon SNS | Infrastructure Monitoring | Automated Alerting
