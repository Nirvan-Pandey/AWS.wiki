# 2_1: Hub and Spoke VPC Creation

📌 Overview

In this lab, we will create the Hub VPC (with a public subnet) and the Spoke VPC (with three private subnets for Web, Application, and Database).

Later, we will connect them using a Transit Gateway (TGW), add a NAT Gateway in the spoke, and configure a Load Balancer for the web tier.

This is the first step in building a 3-tier hub-and-spoke architecture in AWS.

# 2_2: Architecture



# 2_3: Hub VPC Creation

## 2_3_1: Search VPC in the AWS Console

![image](https://github.com/user-attachments/assets/57ac7b68-5573-4361-8fb8-4dd857d7e1b4)

## 2_3_2: Create a VPC with CIDR 10.0.0.0/24

![image](https://github.com/user-attachments/assets/ac5f52bf-3063-493e-8a8c-41b4ea323e7e)

![image](https://github.com/user-attachments/assets/5706d3ab-6b2d-49b5-91a6-f37b7096e24a)

![image](https://github.com/user-attachments/assets/e374e4ba-6179-49d5-995b-683e4e888f74)

![image](https://github.com/user-attachments/assets/174cdf98-e272-45c2-89c0-7f151beece81)

![image](https://github.com/user-attachments/assets/cd0cb923-fd34-4f21-8ceb-019771d5e7c7)

## 2_3_3: Create a Public Subnet with CIDR 10.0.0.0/25

![image](https://github.com/user-attachments/assets/ca8b6ee7-9a61-4569-8e06-6f9c52600fd4)

![image](https://github.com/user-attachments/assets/73dcdae8-b531-410f-9e7b-3a8238f22873)

![image](https://github.com/user-attachments/assets/3a59b567-9385-4b25-9a91-09c8dee4cfb4)

![image](https://github.com/user-attachments/assets/5d4717fa-9ecc-4c15-bd35-2d48d18c21b9)

![image](https://github.com/user-attachments/assets/2394a27d-539d-48bf-92a3-bfb13c6435da)

## 2_3_4: Attach Internet Gateway to Hub VPC

Go to Internet Gateways → Create internet gateway.

<img width="1893" height="662" alt="image" src="https://github.com/user-attachments/assets/e90e0ef0-5297-4a5c-aa8e-78cb44dd3495" />

Name: Hub-IGW

Click Create internet gateway.

<img width="1846" height="702" alt="image" src="https://github.com/user-attachments/assets/8e7843a3-5ebe-48df-a1c5-250b5de580f4" />

Select the IGW → Actions → Attach to VPC → choose Hub-VPC.

<img width="1887" height="597" alt="image" src="https://github.com/user-attachments/assets/b060b1e8-034e-40d7-b5d2-60fd765d95cb" />

<img width="1837" height="695" alt="image" src="https://github.com/user-attachments/assets/2c08d937-8d1f-4d99-af5c-097ff609c8bd" />

<img width="1902" height="622" alt="image" src="https://github.com/user-attachments/assets/a17ff656-09d7-4e6b-bdb0-917776f5ec7b" />


## 2_3_5: Create Route Table:

   * Name: Hub-Public-RT
   * VPC: Hub_VPC

![image](https://github.com/user-attachments/assets/d7911269-2b8b-4b8d-a364-512e8ceaa931)

Fill in:
  * Name tag: Hub-Public-RT
  * VPC: Select Hub_VPC
  * Click Create route table

![image](https://github.com/user-attachments/assets/99331a7d-2d91-4599-9388-78d228e60d92)

## 2_3_6: Add Route for Internet Access:

Select Hub-Public-RT → Edit routes → Add route:

<img width="1881" height="797" alt="image" src="https://github.com/user-attachments/assets/39c6116c-c549-406d-abb4-46c57a3a9803" />

<img width="1890" height="525" alt="image" src="https://github.com/user-attachments/assets/a3fb7658-e6b7-44c0-a8d1-373f7bcf9710" />

Destination: 0.0.0.0/0

Target: Hub-IGW

<img width="1872" height="765" alt="image" src="https://github.com/user-attachments/assets/29f4025c-277a-4c5d-965f-330e822b7bdc" />

<img width="1898" height="672" alt="image" src="https://github.com/user-attachments/assets/3ede83df-14b2-4277-9628-14f31983fc40" />

<img width="1868" height="756" alt="image" src="https://github.com/user-attachments/assets/14a26bac-ef17-44dc-b577-632096314ef0" />

## 2_3_7: Associate Route Table with Public Subnet

 * Go to Subnet Associations tab
 * Edit and select Public Subnet (10.0.0.0/25)
 * Save

<img width="1883" height="743" alt="image" src="https://github.com/user-attachments/assets/80a3901a-e0ec-4dc8-b121-37273af1fc9b" />

<img width="1903" height="656" alt="image" src="https://github.com/user-attachments/assets/e3b31d95-e617-409b-8cc9-0ba0f881d33d" />

<img width="1896" height="765" alt="image" src="https://github.com/user-attachments/assets/88a3a4ba-5e41-4046-b256-c987133b555e" />

# 2_4: Spoke VPC

Create Spoke VPC (Private)

In this section, we'll create the Spoke VPC which contains private subnets for Web, App, and DB tiers. This VPC will not have an Internet Gateway and will instead use the Transit Gateway to communicate with the Hub VPC for internet-bound or cross-VPC traffic.

## 2_4_1: Create the Spoke VPC

* Go to AWS Console → VPC → Your VPCs
* Click Create VPC
* Select VPC only
* Enter the following
 * Name tag: Spoke_VPC
 * IPv4 CIDR block: 10.1.0.0/24 (or appropriate range)
 * Leave rest as default

![image](https://github.com/user-attachments/assets/e5b0f528-b57b-4aac-9558-3e6350a15c70)
![image](https://github.com/user-attachments/assets/971e8aaf-4109-44e2-9cd9-a3b0e7d0f302)
![image](https://github.com/user-attachments/assets/e1ded745-d7ee-45db-ab23-932f5b547c68)
![image](https://github.com/user-attachments/assets/aa04588f-7762-4ea7-93b6-e0f8f3a073b0)

## 2_4_2: Create Subnets

We’ll create 3 private subnets within Spoke_VPC:

![image](https://github.com/user-attachments/assets/38068eb4-30e9-43d8-bf60-0ec11cb16e11)

Steps:
Go to Subnets → Click Create subnet

Select Spoke_VPC

Add 3 entries with appropriate Name tags and CIDR blocks

**Web_Subnet**

![image](https://github.com/user-attachments/assets/f7d3626f-3bc3-4c7e-8f41-093191db2a95)
![image](https://github.com/user-attachments/assets/57d01d0a-79df-4a7f-90dc-2e9412ea3d83)
![image](https://github.com/user-attachments/assets/2e0ea960-bcb4-47e2-822d-5fc0b941a3e3)

**App_Subnet**

![image](https://github.com/user-attachments/assets/d161b40f-360f-4ea7-83b9-d58ac1dd9149)

![image](https://github.com/user-attachments/assets/e5a0d900-c1c2-45ef-a542-00d6950bbf59)

![image](https://github.com/user-attachments/assets/6266c3e8-080d-4c58-ad7d-f19239a299d9)

**DB_Subnet**

![image](https://github.com/user-attachments/assets/e2ab4b3f-2ade-45de-b7b6-d1db670f3b61)

![image](https://github.com/user-attachments/assets/8297a520-79c8-4930-a993-b3dc1bccdfec)

![image](https://github.com/user-attachments/assets/f55b9069-9aba-477e-a6a6-732c7d2bf222)

![image](https://github.com/user-attachments/assets/35c8a6a5-85f2-4e76-bf05-d777b1b0c3d7)

## 2_4_3: Create Route Tables

We need a custom route table for Spoke VPC traffic:

 * Go to Route Tables → Click Create route table
 * Name it Spoke-RT
 * Select Spoke_VPC
 * Click Create

![image](https://github.com/user-attachments/assets/a137b66f-2087-41ff-852c-09a5f30b0eed)
![image](https://github.com/user-attachments/assets/50d82b54-eabc-4860-ab26-782cbc780e1e)


## 2_4_4: Associate Route Table to Subnets

 * Open the Spoke-RT Route Table
 * Go to Subnet Associations tab → Click Edit subnet associations
 * Select all three subnets:
    * Web Subnet
    * App Subnet
    * DB Subnet
 * Click Save

![image](https://github.com/user-attachments/assets/75b6b58f-de0f-490e-b60d-a3598e675028)
![image](https://github.com/user-attachments/assets/6d4c5837-cb23-4a34-a58c-3a155cf59d73)
![image](https://github.com/user-attachments/assets/6f576634-56b4-46e7-a9a2-10e06069faa8)

**✅ At this point, our Spoke VPC is created with private subnets ready for internal traffic only.**

<img width="1896" height="765" alt="image" src="https://github.com/user-attachments/assets/ada9b355-2419-4bda-a7ff-12eeb08c6c4a" />

![image](https://github.com/user-attachments/assets/6b7c06ce-d870-444b-bff9-56879d5edbec)





