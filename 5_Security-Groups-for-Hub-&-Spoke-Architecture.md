# 5_1: Objective

Define security groups for each tier — ALB, Web, Application, and Database — ensuring least-privilege, tier-based communication.

# 5_2: Security Group Design

![image](https://github.com/user-attachments/assets/3ebca2f4-0965-4fd7-961f-7c287bd1635c)

# 5_3: Architecture:

![image](https://github.com/user-attachments/assets/e220b722-0c73-4e87-85f7-47fb4c8973eb)




Step-by-Step
Step 1 — Create SG for ALB
Go to AWS Console → EC2 → Security Groups → Create Security Group.

Name: SG-ALB

VPC: Hub-VPC

Inbound Rules:

Type: HTTP
Protocol: TCP
Port Range: 80
Source: 0.0.0.0/0

Outbound: Keep default All traffic.

Create Security Group.

Step 2 — Create SG for Web Tier
Name: SG-Web

VPC: Spoke-VPC

Inbound Rules:

Type: HTTP
Protocol: TCP
Port Range: 80
Source: SG-ALB (select by SG ID from Hub VPC)

Outbound: Keep default All traffic.

Create Security Group.

Step 3 — Create SG for Application Tier
Name: SG-App

VPC: Spoke-VPC

Inbound Rules:

Type: Custom TCP
Protocol: TCP
Port Range: 8080
Source: SG-Web

Outbound: Keep default.

Create.

Step 4 — Create SG for Database Tier
Name: SG-DB

VPC: Spoke-VPC

Inbound Rules:

Type: MySQL/Aurora (or your DB type)
Protocol: TCP
Port Range: 3306
Source: SG-App

Outbound: Keep default.

Create.

Validation Checklist
✅ SG-ALB allows HTTP from the internet.
✅ SG-Web only accepts HTTP from ALB.
✅ SG-App only accepts app-port traffic from Web tier.
✅ SG-DB only accepts DB-port traffic from App tier.

This structure ensures:

The internet can only reach ALB, not EC2 directly.

Web tier only talks to App tier.

App tier only talks to DB tier.

💡 Next Lab (Lab 6) — Create ALB in Hub VPC and attach SG-ALB. Targets will be Web EC2 instances in Spoke VPC.

If you want, I can also draw a simple SG traffic flow diagram for your GitHub so readers visually see:
Internet → ALB → Web → App → DB.