# 2_1: Introduction  

This guide helps you replicate your OCI setup using AWS native components: AWS Organizations (for compartments), VPCs for Hub and Spoke, Transit Gateway (DRG equivalent), Internet Gateway (IGW), NAT Gateway, and subnets for tiered architecture.


# 2_2: Setup Compartments (Accounts)
  
   - Use **AWS Organizations** with separate member accounts per environment/project :contentReference[oaicite:1]{index=1}  
   - Alternatively, use AWS **Resource Groups** and IAM tags for resource isolation



## 2_3: Create Hub VPC (Public)

- Search VPC. 

![image](https://github.com/user-attachments/assets/57ac7b68-5573-4361-8fb8-4dd857d7e1b4)

![image](https://github.com/user-attachments/assets/ac5f52bf-3063-493e-8a8c-41b4ea323e7e)

- **VPC** with public subnets in each AZ  
- Attach **Internet Gateway (IGW)**  
- Launch a **public VM** (bastion/web server) in Hub subnet  
- Add **Transit Gateway (TGW)** for inter-VPC routing :contentReference[oaicite:2]{index=2}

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