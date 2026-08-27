# Day-7 – AWS EC2 Multi-Region & EBS
# Launched an Ubuntu EC2 Instance in a Different AWS Region
Learned how to switch between AWS Regions using the AWS Management Console. Selected an Ubuntu Amazon Machine Image (AMI) and launched an EC2 instance in a different Region.

* Understood that EC2 instances, AMIs, and Elastic IPs are Region-specific.
* Learned that instances created in one Region are not visible in another Region.
* Understood that an AMI can be copied to another Region and used to launch a new EC2 instance.
* Gained hands-on experience deploying and managing EC2 instances across multiple AWS Regions.

<img width="1903" height="562" alt="Screenshot 2026-08-27 144439" src="https://github.com/user-attachments/assets/fa3331c9-3e27-4207-bb4c-64b063a0bbbd" />

<img width="1891" height="637" alt="Screenshot 2026-08-27 145615" src="https://github.com/user-attachments/assets/4496fd3c-2bd0-4b73-93a8-398a4fe5d9fa" />

# What is EBS (Elastic Block Store)?
EBS (Elastic Block Store) is a storage service in AWS that provides persistent storage for EC2 instances.

## EBS Features:
### Persistent Storage – 
Data remains available even when the EC2 instance is stopped.
### Scalable –
You can increase the size of an EBS volume as your storage needs grow.

## EBS Snapshots
EBS Snapshot is a backup of an EBS volume. It stores the data from the EBS volume so you can restore it later.
### How it works
EBS Volume → Create Snapshot → Backup stored in AWS → Restore/Create new EBS Volume.
## EBS Encryption
EBS volumes can be encrypted to protect stored data.
## Unencrypted → Encrypted:
Create a snapshot → Encrypt the snapshot → Create a new encrypted volume.
## Encrypted → Unencrypted: 
Create a snapshot → Copy it without encryption → Create a new unencrypted volume, where supported.
 
 ## EBS Volume Management and Disk Usage in Ubuntu
 Used Linux commands to view EBS volumes, partitions, and available disk space.
 
 Learned how to monitor storage usage and disk capacity on an Ubuntu EC2 instance.
 <img width="1152" height="817" alt="Screenshot 2026-08-27 181930" src="https://github.com/user-attachments/assets/3cada6f1-5ce1-4335-8e36-0b91b6e4dc1e" />



 



