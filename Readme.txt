AWS Cost Optimization using Lambda for EBS Snapshot Cleanup

Overview

This project demonstrates a serverless AWS cost optimization solution that automatically identifies and removes stale EBS snapshots that are no longer required. Over time, unused snapshots accumulate and increase AWS storage costs. This automation helps reduce unnecessary expenses by cleaning up orphaned snapshots.

Problem Statement

Organizations often create EBS snapshots for backup purposes. When EC2 instances or EBS volumes are deleted, their snapshots may remain in the account and continue incurring storage charges.

Manually identifying these snapshots is time-consuming and error-prone.

Solution

An AWS Lambda function written in Python using Boto3 automatically:

- Retrieves all EBS snapshots owned by the AWS account.
- Identifies active EC2 instances.
- Checks whether the snapshot's associated EBS volume still exists.
- Verifies whether the volume is attached to an active instance.
- Deletes stale snapshots that are no longer required.
- Logs cleanup activities for auditing and troubleshooting.

AWS Services Used

- AWS Lambda
- Amazon EC2
- Amazon EBS
- AWS IAM
- Amazon CloudWatch
- Boto3 (AWS SDK for Python)

Architecture Flow

1. Lambda function is triggered.
2. Lambda retrieves all EBS snapshots owned by the account.
3. Lambda fetches active EC2 instances.
4. Associated EBS volumes are validated.
5. Stale snapshots are identified.
6. Unused snapshots are deleted.
7. Cleanup actions are recorded in CloudWatch Logs.

Benefits

- Reduces AWS storage costs.
- Eliminates manual snapshot cleanup.
- Improves operational efficiency.
- Demonstrates serverless automation using AWS services.

Future Enhancements

- Trigger Lambda automatically using EventBridge schedules.
- Send cleanup notifications using Amazon SNS.
- Tag snapshots before deletion for approval workflows.
- Generate cost optimization reports.

Technologies Used

- Python
- Boto3
- AWS Lambda
- Amazon EC2
- Amazon EBS
- CloudWatch
- IAM
