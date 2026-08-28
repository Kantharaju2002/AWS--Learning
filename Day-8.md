# Day-8 – AWS Elastic Load Balancer (ELB)
## Today's Topic
Today, I learned about AWS Elastic Load Balancer (ELB) and its different types.
# What is Elastic Load Balancer (ELB)?
Elastic Load Balancing (ELB) is an AWS service that automatically distributes incoming application traffic across multiple targets, such as EC2 instances.

High availability.

Fault tolerance.

Scalability.

Application performance

Instead of sending all users directly to one EC2 instance, the Load Balancer distributes traffic across multiple healthy instances.
# Types of AWS Load Balancers
## Application Load Balancer (ALB)
ALB is an AWS load balancer that distributes incoming HTTP/HTTPS traffic across multiple targets such as EC2 instances.
## Network Load Balancer (NLB)
Network Load Balancer (NLB) is an AWS load balancer designed for high-performance, low-latency network traffic.
## Classic Load Balancer (CLB)
Classic Load Balancer (CLB) is the older generation of AWS Elastic Load Balancing.
## Gateway Load Balancer (GWLB)
Gateway Load Balancer (GWLB) is an AWS load balancer used to deploy, scale, and manage third-party virtual network appliances such as firewalls and security systems.
# AWS Application Load Balancer (ALB)
## Created Two EC2 Instances
I created two Ubuntu EC2 instances and configured different web servers:

EC2 Instance 1 → Ubuntu-apache2

EC2 Instance 2 → ubuntu-nginx
<img width="1910" height="986" alt="Screenshot 2026-08-28 153216" src="https://github.com/user-attachments/assets/13789577-f1d4-4d24-a6e4-a91550b9ca21" />
<img width="1901" height="682" alt="Screenshot 2026-08-28 153733" src="https://github.com/user-attachments/assets/b9fb16d6-54e1-4c24-a327-43ab1b8485a1" />
## Target Group
I created a Target Group and registered both EC2 instances with it. The registered targets were checked using health checks and successfully reached a healthy status.
## Application Load Balancer – Provisioning
The Application Load Balancer was created successfully and was initially in the Provisioning state while AWS prepared the required load balancing resources.
<img width="1905" height="967" alt="Screenshot 2026-08-28 155216" src="https://github.com/user-attachments/assets/6e19e848-3711-41b6-b011-20072caedf26" />
The Application Load Balancer is Active, indicating that the load balancer has been created and is ready to handle incoming traffic.
<img width="1907" height="506" alt="Screenshot 2026-08-28 162851" src="https://github.com/user-attachments/assets/a1ca91ac-fcdd-4642-9714-738bdf1ca9eb" />
# Nginx Verification
Finally, I tested the Nginx web server on the Ubuntu EC2 instance using `localhost` and successfully received the **Welcome to Nginx!** page, confirming that Nginx was installed and running correctly.
<img width="1916" height="898" alt="Screenshot 2026-08-28 162704" src="https://github.com/user-attachments/assets/38e6331f-e411-4b12-ac12-64b4bfe7c2e2" />







