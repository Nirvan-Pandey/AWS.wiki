# 2_1: Hub and Spoke VPC Creation

📌 Overview

In this lab, we will create the Hub VPC (with a public subnet) and the Spoke VPC (with three private subnets for Web, Application, and Database).

Later, we will connect them using a Transit Gateway (TGW), add a NAT Gateway in the spoke, and configure a Load Balancer for the web tier.

This is the first step in building a 3-tier hub-and-spoke architecture in AWS.

# 2_2: Architecture



# 2_3: Hub VPC, Hub_Public_Subnet, Hub_Route_Table

* 1. Search VPC in the AWS Console

![image](https://github.com/user-attachments/assets/57ac7b68-5573-4361-8fb8-4dd857d7e1b4)

* 2. Create a VPC with CIDR 10.0.0.0/24

![image](https://github.com/user-attachments/assets/ac5f52bf-3063-493e-8a8c-41b4ea323e7e)

![image](https://github.com/user-attachments/assets/5706d3ab-6b2d-49b5-91a6-f37b7096e24a)

![image](https://github.com/user-attachments/assets/e374e4ba-6179-49d5-995b-683e4e888f74)

![image](https://github.com/user-attachments/assets/174cdf98-e272-45c2-89c0-7f151beece81)

![image](https://github.com/user-attachments/assets/cd0cb923-fd34-4f21-8ceb-019771d5e7c7)

* 3. Create a Public Subnet with CIDR 10.0.0.0/25

![image](https://github.com/user-attachments/assets/ca8b6ee7-9a61-4569-8e06-6f9c52600fd4)

![image](https://github.com/user-attachments/assets/73dcdae8-b531-410f-9e7b-3a8238f22873)

![image](https://github.com/user-attachments/assets/3a59b567-9385-4b25-9a91-09c8dee4cfb4)

![image](https://github.com/user-attachments/assets/5d4717fa-9ecc-4c15-bd35-2d48d18c21b9)

![image](https://github.com/user-attachments/assets/2394a27d-539d-48bf-92a3-bfb13c6435da)

* 4. Create Route Table:
   * Name: Hub-Public-RT
   * VPC: Hub_VPC

![image](https://github.com/user-attachments/assets/d7911269-2b8b-4b8d-a364-512e8ceaa931)

Fill in:
  * Name tag: Hub-Public-RT
  * VPC: Select Hub_VPC
  * Click Create route table

![image](https://github.com/user-attachments/assets/99331a7d-2d91-4599-9388-78d228e60d92)


