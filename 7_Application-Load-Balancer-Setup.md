# 7_1: Introduction

In this lab, we will configure an Internet-facing Application Load Balancer (ALB) in the Hub VPC.
The ALB will forward traffic to Web EC2 instances located in the Spoke VPC. This allows external users to access the Web application via a public URL, while keeping Web and App EC2 instances private.


# 7_2: Quick Theory of ALB

Application Load Balancer (ALB) is a Layer 7 load balancer in AWS.

It routes traffic based on application-level information (HTTP headers, paths, hostnames).

Key Features:

* Supports path-based routing (e.g., /api → App servers, / → Web servers).

* Provides health checks to send traffic only to healthy targets.

* Works across multiple Availability Zones for high availability.

In our architecture:

Internet (Browser)
       |
       v
Hub VPC ALB (Public Subnet)
       |
       v
Spoke VPC Web EC2 ---> Spoke VPC App EC2

* ALB resides in Hub VPC public subnet.

* Web and App EC2s are in Spoke VPC private subnets.

* Security groups control tier-by-tier access.

# 7_3: Prerequisites

* Hub VPC  : CIDR: 10.0.0.0/24

* Public Subnet: 10.0.0.0/25 with IGW attached

* Spoke VPC : CIDR: 10.1.0.0/24

* Web EC2 Subnet: 10.1.0.0/26

* App EC2 Subnet: 10.1.0.64/26

* Security Groups

* SGs already created in Lab 5 & 6

* Ensure VPC Peering or Transit Gateway exists between Hub and Spoke VPCs

# 7_4: Step 1 — Create Security Group for ALB in Hub VPC

Note: We cannot reuse the Spoke VPC SG for Hub VPC. Security Groups are VPC-specific.

Go to VPC → Security Groups → Create Security Group

Name: SG-ALB-Hub

VPC: Hub VPC (10.0.0.0/24)

Inbound Rule:

Type: HTTP

Port: 80

Source: 0.0.0.0/0

Outbound Rule:

All traffic allowed (default)

Save SG

![image](https://github.com/user-attachments/assets/a728c5f3-0c2e-4fd1-a56b-99950013d085)
![image](https://github.com/user-attachments/assets/62edb388-6a00-4d06-8d74-9bbcf6bad831)

# 7_5: Step 2 — Create ALB

Go to EC2 → Load Balancers → Create Load Balancer → Application Load Balancer

Name: ALB-Hub

Scheme: Internet-facing

Listeners: HTTP:80

VPC: Hub VPC

Availability Zones: Select public subnet 10.0.0.0/25

Security Group: Attach SG-ALB-Hub

Target Group:

Name: TG-Web-Spoke

Target type: IP Addresses

Protocol: HTTP, Port: 80

VPC: Hub VPC (as load balancer is hosted by Hub VPC)

Add Web EC2 private IPs to target group(10.1.0.59) 

![image](https://github.com/user-attachments/assets/5a8cf315-153f-40fa-a873-003e3d74359b)
![image](https://github.com/user-attachments/assets/30041760-f012-4b8c-be88-92cede74d66e)
![image](https://github.com/user-attachments/assets/9a8c435a-7151-4f99-b9e9-da3518d9f94a)
![image](https://github.com/user-attachments/assets/de92801e-1424-4834-a9f8-a735b5a2c9da)
![image](https://github.com/user-attachments/assets/2b87d518-5409-4bc4-b1ab-2be3ece1334a)
![image](https://github.com/user-attachments/assets/6316d316-787f-4436-bf8c-e2a10846ec18)
![image](https://github.com/user-attachments/assets/bce36e80-41fe-4bd7-ae07-f0f7889c021b)
![image](https://github.com/user-attachments/assets/979e9591-21b5-48ad-bf64-90737a298d0d)
![image](https://github.com/user-attachments/assets/3afaf7c8-5fb3-40e8-9b69-63eeabd476a9)
![image](https://github.com/user-attachments/assets/bcdfa2ec-d18a-4587-a8a0-6c21cc582e6a)
![image](https://github.com/user-attachments/assets/b69df108-8cf8-44d8-b559-0526b6946088)
![image](https://github.com/user-attachments/assets/c982c037-959d-470b-bae9-b5e3dbce7a94)

![image](https://github.com/user-attachments/assets/94d4320d-8d3a-43f0-8951-b504cee87438)
![image](https://github.com/user-attachments/assets/68b048bc-ed61-4105-832b-5cf93423da61)
![image](https://github.com/user-attachments/assets/5a703d37-e4c4-4729-a9fb-75575f8c8b0c)
![image](https://github.com/user-attachments/assets/7b08ebf6-bb5d-4c8b-a53f-c4e21fabec04)

Updated the Hub_Public_Subnet1's route table with IGW access. 

![image](https://github.com/user-attachments/assets/74d5c4f9-5d23-4096-8919-6255664282a1)


# 7_6: Step 3 — Configure Health Checks

Protocol: HTTP

Path: /index.html (or /)

Success codes: 200

Interval: 30s (default)

# 7_7: Step 4 — Security Groups and SG Rules Validation

ALB SG (Hub VPC): Inbound HTTP from 0.0.0.0/0 → Outbound HTTP to Web EC2s in Spoke VPC

![image](https://github.com/user-attachments/assets/0427e76b-a8b4-4f5d-9225-b3e6a853b11b)
![image](https://github.com/user-attachments/assets/d603cb17-82e5-43cf-b9c4-4cad70010f00)
![image](https://github.com/user-attachments/assets/0fd17f2d-1bdb-440e-b1bf-cf7fd2c9917d)


Web SG (Spoke VPC): Inbound HTTP from Hub ALB private IPs or VPC CIDR of Hub VPC → Outbound HTTP to App EC2

![image](https://github.com/user-attachments/assets/a5e94205-0ba1-404f-b8c5-91ca41f16004)
![image](https://github.com/user-attachments/assets/ac63693c-6701-4de6-bd4a-c1d072fdd753)


App SG (Spoke VPC): Inbound HTTP from Web SG → Outbound default

![image](https://github.com/user-attachments/assets/60680651-164e-4d2b-b9b8-87dbed653641)
![image](https://github.com/user-attachments/assets/8f97c038-b606-4320-9b9a-cfa4d6c6201a)


# 7_8: Step 5 — Testing

Open ALB DNS in browser

Expected Result:

Index page from Web EC2 is displayed

API calls from Web EC2 forward to App EC2 (if configured)

Troubleshoot:

Verify SG rules

Confirm VPC Peering / TGW connectivity

Check target group health checks

Note: It will not work as Application is still not configured.

# 7_9: Conclusion

ALB is Internet-facing in Hub VPC, forwarding traffic to private Web EC2s in Spoke VPC

Maintains Hub-and-Spoke isolation while providing public access

Security Groups enforce tier-by-tier access

# 7_10: Next Labs Roadmap

Lab 8: Configure Bastion host and verify SSH access to Spoke EC2s

Lab 9: Install HTTP application on Web and App EC2s

Lab 10: End-to-end testing with ALB URL, Web, and App interaction