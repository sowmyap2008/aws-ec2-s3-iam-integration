# aws-ec2-s3-iam-integration
Secure communication between Amazon EC2 and Amazon S3 using IAM roles and AWS CLI for bidirectional file transfer.
# Secure EC2 to S3 Communication Using IAM Roles

## Project Overview

This project demonstrates secure communication between an Amazon EC2 instance and an Amazon S3 bucket using AWS Identity and Access Management (IAM) roles.

The AWS CLI is used to perform bidirectional file transfers between EC2 and S3 without storing AWS access keys on the EC2 instance.

## Objective

To configure an EC2 instance with an IAM role and verify secure access to an S3 bucket through the AWS CLI.

## AWS Services Used

- Amazon EC2
- Amazon S3
- AWS IAM
- AWS CLI
- EC2 Instance Connect

## Architecture

Amazon EC2 communicates with Amazon S3 through permissions provided by an attached IAM role.

## Implementation Steps

1. Created an S3 bucket.
2. Created and uploaded a sample file named `data.txt`.
3. Launched an Amazon Linux 2023 EC2 instance.
4. Created an IAM role with the AmazonS3FullAccess policy.
5. Attached the IAM role to the EC2 instance.
6. Connected to EC2 using EC2 Instance Connect.
7. Verified S3 access using the AWS CLI.
8. Downloaded `data.txt` from S3 to EC2.
9. Created `index.txt` on EC2 and uploaded it to S3.
10. Verified both files in the S3 bucket.

## AWS CLI Commands

### Verify AWS CLI

```bash
aws --version
```

### List S3 Buckets

```bash
aws s3 ls
```

### Download File from S3

```bash
aws s3 cp s3://YOUR-BUCKET-NAME/data.txt .
```

### Create a File

```bash
touch index.txt
```

### Upload File to S3

```bash
aws s3 cp index.txt s3://YOUR-BUCKET-NAME/
```

### Verify Files

```bash
ls
```

## Security

- Used IAM roles for EC2-to-S3 authentication.
- Avoided storing AWS access keys on the EC2 instance.
- Used Security Group inbound rules to enable SSH connectivity.
- Kept S3 Block Public Access enabled.

## Results

Successfully established communication between Amazon EC2 and Amazon S3.

- Downloaded `data.txt` from S3 to EC2.
- Uploaded `index.txt` from EC2 to S3.
- Verified both files in the S3 bucket.

## Conclusion

The project successfully demonstrates IAM role-based access to Amazon S3 from an EC2 instance and bidirectional file transfer using the AWS CLI.

This practical provided hands-on experience with AWS cloud infrastructure, IAM permissions, networking, and command-line operations.
