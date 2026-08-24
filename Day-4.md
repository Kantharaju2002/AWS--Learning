# Day 4 – AWS Account Creation & Setup

## Today I created my Amazon Web Services (AWS) account and completed the initial account setup.

# AWS Account Creation Steps one by one :
Explain the basic steps followed to create an AWS account:
AWS account registration,

Providing account information,

Billing information,

Payment method verification,

Identity verification,

Completing account activation

# Aws Account Creation Successfully Done...
## <img width="1917" height="1068" alt="Screenshot 2026-08-24 114008" src="https://github.com/user-attachments/assets/e81b2b9f-aa71-46a4-8b1c-3af40811cd92" />

# Billing & Cost Management
Mention that I checked the AWS Billing and Cost Management dashboard.

## AWS Budget:

## <img width="1542" height="376" alt="Screenshot 2026-08-24 130938" src="https://github.com/user-attachments/assets/b51aecb8-34b2-466f-af4e-724e727a322a" />

## what is IAM(Identity and Access Management) :
IAM is an AWS service used to control who can access your AWS account and what they are allowed to do.

### Root user has MFA: 
MFA is enabled for the root user, which provides an extra layer of security for the AWS account.
### Root user has no active access keys:
No access keys are associated with the root user, which improves account security.

##<img width="1883" height="852" alt="Screenshot 2026-08-24 190324" src="https://github.com/user-attachments/assets/7555b8f3-3ca7-4b85-a268-2d4293ff93b2" />

### IAM User Created:
Created an IAM user named developer-user to provide a separate identity for accessing AWS resources.
### Console Access:
The user currently has Console access disabled, meaning developer-user cannot sign in to the AWS Management Console using a password.

### <img width="1597" height="470" alt="Screenshot 2026-08-24 192739" src="https://github.com/user-attachments/assets/6cefadac-8204-487f-88cf-4338a4e01daa" />

# IAM Dashboard Overview

## Security Recommendations: 0 –
There are no pending security recommendations for the AWS account.
## Root User MFA Enabled –
Multi-factor authentication (MFA) is enabled for the root user, providing additional account security.
## Root User Has No Active Access Keys – 
The root user does not have active access keys, which follows AWS security best practices.
## IAM Resources –
The account currently has 1 IAM user, 1 user group, 4 roles, 0 customer-managed policies, and 0 identity providers.
## IAM User – 
An IAM user named developer-user has been created for managing AWS access separately from the root user.
## User Group –
One IAM group has been created to organize users and manage permissions.

### <img width="1017" height="531" alt="Screenshot 2026-08-24 200100" src="https://github.com/user-attachments/assets/1ef1dde2-6509-4b3b-a1ca-88a6711bcf7b" />

# What is Amazon EC2 (Elastic Compute Cloud)?
Amazon EC2 is an AWS service that provides virtual servers (computers) in the cloud.
Instead of buying a physical computer/server, you can create an EC2 instance in AWS and use it to.

## EC2 Instance Status Intalizing :
When you launch an EC2 instance, AWS automatically performs status checks to make sure the instance and its underlying infrastructure are working properly.

## <img width="1600" height="732" alt="Screenshot 2026-08-24 204655" src="https://github.com/user-attachments/assets/0e1fe5be-8914-4f68-a6b0-c4895776fe38" />

# HERE, EC2 Instance status passed :
## <img width="1588" height="277" alt="Screenshot 2026-08-24 204709" src="https://github.com/user-attachments/assets/e1dc7623-1c79-441e-b283-ba1a6a2b7412" />

## I have successfully connected to our EC2 instance, and it is running Amazon Linux 2023.
## <img width="1857" height="460" alt="Screenshot 2026-08-24 205420" src="https://github.com/user-attachments/assets/90092652-b337-4ede-8ed2-4bbd86641856" />

## EC2 instance is actively running.
## <img width="1917" height="916" alt="Screenshot 2026-08-24 210127" src="https://github.com/user-attachments/assets/0472340a-1ee0-4eef-8371-d29f14148864" />

# Successfully launched my first EC2 server and obtained its Public IPs address:
## <img width="1917" height="1078" alt="Screenshot 2026-08-24 212652" src="https://github.com/user-attachments/assets/d81b91e0-a351-4149-b095-649473eee6dd" />















