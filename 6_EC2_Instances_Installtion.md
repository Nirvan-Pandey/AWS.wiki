# 6_1: Introduction

In this lab, we will launch the required EC2 instances to support our 3-tier spoke architecture.
We will create the following:

**Bastion EC2** (Hub VPC, public subnet) → SSH jump host for secure access.

**Web EC2** (Spoke VPC, Web subnet) → Frontend server, receives traffic from ALB.

**App EC2** (Spoke VPC, App subnet) → Backend server, receives traffic from Web tier.

This setup prepares the environment for upcoming labs where we will install applications and configure load balancing.

# 6_2: Architecture Flow

Workstation (SSH) → Bastion EC2 (Hub VPC)

Browser (HTTP) → ALB (Spoke VPC, public subnets) → Web EC2 (private Web subnet) → App EC2 (private App subnet)

# 6_3: Prerequisites

Security Groups configured in Lab 5:

SG-Bastion, SG-Web, SG-App, SG-ALB.

VPC & subnet architecture already created (Hub & Spoke model).

Existing Key Pair for SSH login.

# 6_4: Launch Bastion EC2

Go to EC2 → Launch Instance.

Settings:

Name: Bastion-EC2

AMI: Amazon Linux 2

Type: t2.micro

Network: Hub VPC

Subnet: Hub Public Subnet

Enable: Auto-assign Public IP

Security Group: SG-Bastion

Key Pair: Select existing key(AWS_Key_New)

Launch instance.

![image](https://github.com/user-attachments/assets/1dfd03fe-ceab-40a5-99d3-110c17493013)
![image](https://github.com/user-attachments/assets/065fce0b-0373-4b31-aad9-077a10a6fcbb)
![image](https://github.com/user-attachments/assets/3ecec374-5eca-4548-b446-9b42ba0bbf0e)
![image](https://github.com/user-attachments/assets/1260e89a-8932-44a5-ad89-815566f79de2)
![image](https://github.com/user-attachments/assets/8d17ef70-d835-4eee-9531-d57a414aca21)

# 6_5: Launch Web EC2

Go to EC2 → Launch Instance.

Settings:

Name: Web-EC2

AMI: Amazon Linux 2

Type: t2.micro

Network: Spoke VPC

Subnet: Spoke Web Subnet (private)

Disable: Auto-assign Public IP

Security Group: SG-Web

Key Pair: Same as Bastion

Launch instance.

![image](https://github.com/user-attachments/assets/d70e1631-7892-4c56-b80b-5c8a22bfa2bc)
![image](https://github.com/user-attachments/assets/53aa862d-6773-4f63-b1bb-5feb7074fadb)
![image](https://github.com/user-attachments/assets/03259832-1396-415b-abfd-a7f9b0481f8d)
![image](https://github.com/user-attachments/assets/ede0aac7-9861-45e7-beb5-e2fd86cbb612)
![image](https://github.com/user-attachments/assets/7a7821f6-c4bc-4063-bdfe-42d33813038b)

# 6_6: Launch App EC2

Go to EC2 → Launch Instance.

Settings:

Name: App-EC2

AMI: Amazon Linux 2

Type: t2.micro

Network: Spoke VPC

Subnet: Spoke App Subnet (private)

Disable: Auto-assign Public IP

Security Group: SG-App

Key Pair: Same as Bastion

Launch instance.

![image](https://github.com/user-attachments/assets/2dc90131-2ad9-4ef7-a9c1-596508c31467)
![image](https://github.com/user-attachments/assets/85926a82-bb90-46ce-841b-c029c3320052)
![image](https://github.com/user-attachments/assets/671447c0-0f75-4caf-84ab-66ce6797525a)
![image](https://github.com/user-attachments/assets/68536501-510a-4271-a1b1-278735908685)

# 6_7: Validation

Go to EC2 Console → Instances.

Ensure all 3 instances (Bastion, Web, App) are in running state.

Verify SG assignments:

Bastion → SG-Bastion

Web → SG-Web

App → SG-App

Verify IP allocation:

Bastion → Public IP

Web → Private IP only

App → Private IP only

# 6_8: Conclusion

At the end of this lab, we have:

Bastion EC2 in Hub VPC (public subnet) for SSH access.

Web EC2 in Spoke VPC (private subnet) for frontend.

App EC2 in Spoke VPC (private subnet) for backend.

This completes the compute layer of our 3-tier architecture.

# 6_9: Next Labs Roadmap

Lab 7: SSH Login & Access → Connect from workstation → Bastion → Web/App EC2.

Lab 8: Install HTTP Applications → Apache (httpd) on Web & App EC2.

Lab 9: Configure ALB → Forward internet traffic to Web EC2, which calls App EC2 API.