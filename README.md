EC2 Monitoring with CloudWatch

Overview
This project demonstrates how to monitor an Amazon EC2 instance using
Amazon CloudWatch and configure an alarm based on CPU utilization.

Objective
- Monitor EC2 performance metrics
- Create a CloudWatch alarm for high CPU usage
- Understand basic observability concepts

AWS Services Used
- Amazon EC2
- Amazon CloudWatch
- IAM

Implementation Summary
- Launched a t2.micro EC2 instance
- Verified default CloudWatch metrics
- Created a CloudWatch alarm for CPU utilization > 70%
- Observed alarm state changes during high CPU load

Key Takeaways
- CloudWatch provides built-in EC2 monitoring
- Alarms help detect performance issues early
- Monitoring is critical for reliability and cost control

Possible Future Improvements
- Add SNS notifications
- Monitor memory and disk usage
- Automate alarm creation using Terraform

More work on my portfolio page! 

https://github.com/JakeNS-Cloud/JakeNS-Portfolio
