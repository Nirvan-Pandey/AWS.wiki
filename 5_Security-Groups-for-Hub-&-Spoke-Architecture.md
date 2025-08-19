# 5_1: Objective

In this lab, we will configure Security Groups (SGs) for each layer of our 3-tier Spoke VPC architecture.
The goal is to ensure controlled, layer-by-layer communication:

Internet → ALB

ALB → Web tier

Web tier → App tier

App tier → DB tier

# 5_2: Security Group Design

![image](https://github.com/user-attachments/assets/06ac0f0d-6aa8-471b-846e-3037c0b6685b)

# 5_3: Architecture:

![image](https://github.com/user-attachments/assets/3e802899-bf04-4d61-b8a8-1cfef2d1ba92)

# 5_4: Step-by-Step for Spoke VPC

## Step 1: Create SG for ALB

Go to VPC → Security Groups → Create security group.

Name: SG-ALB

VPC: Spoke VPC

Inbound Rule:

Type: HTTP (80)

Source: 0.0.0.0/0

Outbound Rule: Leave default (all traffic allowed).

![image](https://github.com/user-attachments/assets/05a92e6e-e7de-4639-992f-3d6862ea0f1e)
![image](https://github.com/user-attachments/assets/a0f74217-4809-4ca8-8370-2442911384cd)
![image](https://github.com/user-attachments/assets/00fdd948-7bc0-44bc-bedd-68da653779cd)

## Step 2 — Create SG for Web Tier

Name: SG-Web

VPC: Spoke-VPC

Inbound Rules:

Type: HTTP

Protocol: TCP

Port Range: 80

Source: SG-ALB (select by SG ID from Hub VPC)

Outbound: Keep default All traffic.

Create Security Group.

![image](https://github.com/user-attachments/assets/72207133-a5b2-4f1e-a83c-8b9093efc871)
![image](https://github.com/user-attachments/assets/e008f7b8-155d-444f-b4d1-8c7305d0e1c0)

## Step 3 — Create SG for Application Tier

Name: SG-App

VPC: Spoke-VPC

Inbound Rules:

Type: Custom TCP

Protocol: TCP

Port Range: 8080

Source: SG-Web

Outbound: Keep default.

Create.

![image](https://github.com/user-attachments/assets/f566c656-0d5c-43a8-b6fc-8de7752a78e9)
![image](https://github.com/user-attachments/assets/6b1d03a1-78d6-4e15-977b-92e37008bd47)

## Step 4 — Create SG for Database Tier

Name: SG-DB

VPC: Spoke-VPC

Inbound Rules:

Type: MySQL/Aurora (or your DB type)

Protocol: TCP

Port Range: 3306

Source: SG-App

Outbound: Keep default.

Create.

![image](https://github.com/user-attachments/assets/4f72d208-23c9-4b69-9941-c9cfa63c49ed)
![image](https://github.com/user-attachments/assets/e9669309-2dab-4930-a8c1-e1cf1abc777f)

## Step 5 - Validation

* Attach SGs to their respective resources (ALB, Web EC2, App EC2, DB EC2).

* Test connectivity:

  * Browser → ALB DNS → Web EC2 (port 80).

  * Web EC2 → curl App EC2 (port 8080).

  * App EC2 → MySQL client → DB EC2 (port 3306).

Key Notes

✔ Inbound = restricted, tier-by-tier.

✔ Outbound = default (all allowed).

✔ This ensures minimum privilege for inbound, while keeping outbound simple for updates, NAT access, and internal communication.

# 5_5: Step-by-Step for Hub VPC

## SG-Bastion (Hub VPC)

**Inbound Rules**

SSH (22) → Source: Your workstation public IP (x.x.x.x/32).Keeping 0.0.0.0 for lab test. 

**Outbound Rules**

All traffic (default).

This allows you to log in securely from your laptop into the Bastion instance.

![image](https://github.com/user-attachments/assets/4226a5e3-cd4a-4f36-b8c8-87d315dc1c82)
![image](https://github.com/user-attachments/assets/59df73ac-813e-4448-816a-f62fb7c5f7b)

**Changes in Web/App/DB SGs (Spoke VPC)**

Since Security Group references don’t work across VPCs, we must allow SSH from the Hub Bastion’s private IP range (Hub VPC CIDR).

Web SG → Add Inbound Rule: SSH (22), Source = 10.0.0.0/24 (Hub VPC CIDR).

![image](https://github.com/user-attachments/assets/81fee1dd-b62f-4287-963c-ae8f3de6a05c)
![image](https://github.com/user-attachments/assets/6c4cd273-3a73-4346-9fbd-1bc7c5ada83b)

App SG → Add Inbound Rule: SSH (22), Source = 10.0.0.0/24.

![image](https://github.com/user-attachments/assets/293c4895-36d9-41c4-882b-04c5c031349c)
![image](https://github.com/user-attachments/assets/617bb0df-0733-41a0-97aa-d0dc038e8a1c)

DB SG → Add Inbound Rule: SSH (22), Source = 10.0.0.0/24.

![image](https://github.com/user-attachments/assets/35c8cd41-9f39-4312-b68c-897c4c692918)
![image](https://github.com/user-attachments/assets/a79f2be2-db64-4439-ab02-bdc380b24df4)

# 5_6: Conclusion

In Lab 5, we designed and configured Security Groups for each layer of the 3-tier Spoke VPC architecture.

SG-ALB → allows inbound HTTP (80) from the internet, forwards to Web tier.

SG-Web → allows inbound HTTP (80) from ALB only.

SG-App → allows inbound TCP (8080) from Web tier only.

SG-DB → allows inbound MySQL (3306) from App tier only (optional for now).

SG-Bastion (Hub VPC) → allows inbound SSH (22) from your workstation.

🔒 Inbound rules are strictly tier-by-tier, while outbound rules remain open (default).
This ensures minimum privilege and enforces the intended traffic flow.

# 5_7: Next Labs Roadmap

Lab 6 — EC2 Installation

Launch EC2 instances: Bastion (Hub), Web (Spoke), App (Spoke).

Attach the proper SGs.

Lab 7 — SSH Login & Access

Connect from your workstation → Bastion → Web/App EC2s.

Validate Security Group rules for management access.

Lab 8 — Install HTTP Applications

Install Apache (httpd) on Web EC2 and App EC2.

Web tier → serves index page.

Web tier calls App tier (iframe/API) on port 8080.

Lab 9 — Load Balancer Configuration

Create ALB in Spoke VPC.

Register Web EC2 in Target Group.

Validate: Browser → ALB DNS → Web EC2 → App EC2.