# 2_1: Introduction  

This guide helps you replicate your OCI setup using AWS native components: AWS Organizations (for compartments), VPCs for Hub and Spoke, Transit Gateway (DRG equivalent), Internet Gateway (IGW), NAT Gateway, and subnets for tiered architecture.


# 2_2: Setup Compartments (Accounts)
  
   - Use **AWS Organizations** with separate member accounts per environment/project :contentReference[oaicite:1]{index=1}  
   - Alternatively, use AWS **Resource Groups** and IAM tags for resource isolation

Note: This is not going to affect current goal of this lab.

## 2_3: Create Hub VPC (Public)

## Steps:

1. Search VPC in the AWS Console

![image](https://github.com/user-attachments/assets/57ac7b68-5573-4361-8fb8-4dd857d7e1b4)

2. Create a VPC with CIDR 10.0.0.0/24

![image](https://github.com/user-attachments/assets/ac5f52bf-3063-493e-8a8c-41b4ea323e7e)

![image](https://github.com/user-attachments/assets/5706d3ab-6b2d-49b5-91a6-f37b7096e24a)

![image](https://github.com/user-attachments/assets/e374e4ba-6179-49d5-995b-683e4e888f74)

![image](https://github.com/user-attachments/assets/174cdf98-e272-45c2-89c0-7f151beece81)

![image](https://github.com/user-attachments/assets/cd0cb923-fd34-4f21-8ceb-019771d5e7c7)

3. Create a Public Subnet with CIDR 10.0.0.0/25

![image](https://github.com/user-attachments/assets/ca8b6ee7-9a61-4569-8e06-6f9c52600fd4)

![image](https://github.com/user-attachments/assets/73dcdae8-b531-410f-9e7b-3a8238f22873)

![image](https://github.com/user-attachments/assets/3a59b567-9385-4b25-9a91-09c8dee4cfb4)

![image](https://github.com/user-attachments/assets/5d4717fa-9ecc-4c15-bd35-2d48d18c21b9)

![image](https://github.com/user-attachments/assets/2394a27d-539d-48bf-92a3-bfb13c6435da)

4. Create Route Table:
   * Name: Hub-Public-RT
   * VPC: Hub_VPC
![image](https://github.com/user-attachments/assets/d7911269-2b8b-4b8d-a364-512e8ceaa931)

Fill in:
  * Name tag: Hub-Public-RT
  * VPC: Select Hub_VPC
  * Click Create route table

![image](https://github.com/user-attachments/assets/99331a7d-2d91-4599-9388-78d228e60d92)

5. Create and Attach Internet Gateway:
  
  * Name: Hub-IGW
  * Attach to Hub_VPC
  * Click “Create internet gateway

![image](https://github.com/user-attachments/assets/1bbe5a65-d9cc-45da-92ef-146b692685a0)

Name tag: Hub-IGW

![image](https://github.com/user-attachments/assets/a2b63a2c-b666-4bcf-adc6-bd44120b0b1f)

After creation, select it and click “Attach to VPC”

![image](https://github.com/user-attachments/assets/8577aceb-211c-4b0f-be8b-65921c0d4c75)

Choose Hub_VPC

![image](https://github.com/user-attachments/assets/42e9b783-63e5-49bd-96a0-c550031ae3b0)

![image](https://github.com/user-attachments/assets/8ec181ba-a83c-44d7-a654-1a5ce10d0422)

 3. Add Route for Internet Access
Go back to Route Tables

Select Hub-Public-RT

Go to “Routes” tab → Click “Edit routes”

![image](https://github.com/user-attachments/assets/ff462827-aa80-40f0-9355-c2aa585e0933)

Click “Add route”

Destination: 0.0.0.0/0

Target: Choose the Internet Gateway (Hub-IGW)

![image](https://github.com/user-attachments/assets/abf10151-02d4-47e4-9f9c-e964af3e096c)

![image](https://github.com/user-attachments/assets/927451a3-0c31-4be2-80b2-dd7cc64f3bfb)

![image](https://github.com/user-attachments/assets/cfba31d5-fc22-4add-9ae6-99b2f35272a9)

Click Save changes

![image](https://github.com/user-attachments/assets/23160b0d-e652-46ce-8fc9-c001a98a95e8)

4. Associate Route Table with Public Subnet
In Route Tables, select Hub-Public-RT

Go to “Subnet associations” tab

Click “Edit subnet associations”

![image](https://github.com/user-attachments/assets/8fc68c14-b95a-452f-8886-02b8c579da77)

Select your Public Subnet (10.0.0.0/25)

![image](https://github.com/user-attachments/assets/4bd48513-b87a-4e7f-b29f-24781d66673f)

Click Save

![image](https://github.com/user-attachments/assets/1bce6675-5e2e-405d-8b2f-dbe029aca5d0)


📸 *Insert screenshot of VPC + IGW + TGW attachment*

---

## 2_4: Create Spoke VPC (Private)

- **VPC** with three subnet groups per AZ:
  - **Web Subnet** (private): for internal ALB & HTTP traffic  
  - **App Subnet** (private): hosts private EC2 app instances  
  - **DB Subnet** (isolated): for RDS or private DB EC2

- No Internet Gateway here; traffic goes via **Transit Gateway** to Hub  
- Setup **Route Tables** to forward `0.0.0.0/0` to Transit Gateway

📸 *Insert screenshot of Spoke VPC subnets and route tables*

---

## 2_5: NAT Gateway & Central Egress

- In Hub VPC, create **NAT Gateways** (one per AZ)  
- Set spoke route tables to send internet-bound traffic to this NAT via Transit Gateway :contentReference[oaicite:3]{index=3}  
- Ensures spokes remain private while enabling outbound HTTP/S

📸 *Insert screenshot of NAT gateways & route associations*

---

## 2_6: Transit Gateway (DRG Equivalent)

- **Create a Transit Gateway** in AWS Console  
- Attach **Hub VPC** and **Spoke VPC**  
- Create TGW route tables:
  - Hub Table: spokes and internet via IGW/NAT  
  - Spoke Table: default `0.0.0.0/0` → Hub via TGW  
  :contentReference[oaicite:4]{index=4}

📸 *Insert screenshot of TGW and VPC attachments*

---

## 2_7: Deploy Application on Spoke VPC

- Launch EC2 instance in **App Subnet**  
- Run HTTP application (Nginx/Apache) listening on port 80  
- Create **Internal Application Load Balancer (ALB)** in Web Subnet, targeting App instances

📸 *Insert screenshot of EC2 + ALB setup*

---

## 2_8: Testing Connectivity

- From Hub public VM, run:
  ```bash
  curl http://<ALB-DNS-Name>
-> Expect HTTP response from private app

Validate NAT functionality from Spoke instance via:

bash
Copy
Edit
curl http://example.com
-> Should reach the internet through Hub NAT

📸 Insert screenshots of test commands/responses

2_9: Summary Diagram
markdown
Copy
Edit
[ Hub VPC ]
  - Public Subnet (IGW, NAT GW)
  - EC2 Bastion/Public VM
  - TGW attached

[ Spoke VPC ]
  - Web (Internal ALB)
  - App (Private EC2)
  - DB (Private)
  - No IGW

Traffic flow:
Spoke -> (via TGW) -> Hub -> NAT/IGW -> Internet
Internet -> Hub Public VM -> internal ALB -> App EC2
2_10: Best Practices
Use multiple AZ NAT Gateways for HA 
aws.amazon.com

Use TGW route tables to isolate traffic flows

Employ AWS Security Groups + NACLs to secure tier communication

Implement IAM tags or separate accounts to mimic OCI compartments