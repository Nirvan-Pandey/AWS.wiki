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

4. Create a Private Subnet with CIDR 10.0.0.128/25 (for NAT gateway traffic pass)

![image](https://github.com/user-attachments/assets/8fd6403d-3e79-4f56-9704-c8e8d2e5e8d7)

Click “Actions → Edit subnet settings”
Ensure “Auto-assign public IPv4 address” is Disabled (this makes it private) and save changes.

![image](https://github.com/user-attachments/assets/4a337467-b249-4272-9c01-594fe5e9dde6)
![image](https://github.com/user-attachments/assets/4f5500db-03ad-4216-a462-de342862dd59)

5. Create Route Table:
   * Name: Hub-Public-RT
   * VPC: Hub_VPC

![image](https://github.com/user-attachments/assets/d7911269-2b8b-4b8d-a364-512e8ceaa931)

Fill in:
  * Name tag: Hub-Public-RT
  * VPC: Select Hub_VPC
  * Click Create route table

![image](https://github.com/user-attachments/assets/99331a7d-2d91-4599-9388-78d228e60d92)

Similarly route table for Hub-Private-Subnet
   * Name: Hub-Private-RT
   * VPC: Hub_VPC

![image](https://github.com/user-attachments/assets/9157206c-7c80-48a0-9fe6-feb1c62a322d)

![image](https://github.com/user-attachments/assets/c038a31a-7ada-4602-817e-88e181a9bed3)

**✅ Done! Now your Hub VPC has:**
 
  * A public subnet (for NAT Gateway).
  * A private subnet (to route Spoke traffic through NAT).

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

6. Add Route for Internet Access:
 
 * Destination: 0.0.0.0/0
 * Target: Internet Gateway (Hub-IGW)
 * Save changes

![image](https://github.com/user-attachments/assets/ff462827-aa80-40f0-9355-c2aa585e0933)

Click “Add route”

Destination: 0.0.0.0/0

Target: Choose the Internet Gateway (Hub-IGW)

![image](https://github.com/user-attachments/assets/abf10151-02d4-47e4-9f9c-e964af3e096c)

![image](https://github.com/user-attachments/assets/927451a3-0c31-4be2-80b2-dd7cc64f3bfb)

![image](https://github.com/user-attachments/assets/cfba31d5-fc22-4add-9ae6-99b2f35272a9)

Click Save changes

![image](https://github.com/user-attachments/assets/23160b0d-e652-46ce-8fc9-c001a98a95e8)

7. Associate Route Table with Public Subnet:

 * Go to Subnet Associations tab
 * Edit and select Public Subnet (10.0.0.0/25)
 * Save

![image](https://github.com/user-attachments/assets/8fc68c14-b95a-452f-8886-02b8c579da77)

![image](https://github.com/user-attachments/assets/4bd48513-b87a-4e7f-b29f-24781d66673f)

![image](https://github.com/user-attachments/assets/1bce6675-5e2e-405d-8b2f-dbe029aca5d0)


## 2_4: Create Spoke VPC (Private)

In this section, we'll create the Spoke VPC which contains private subnets for Web, App, and DB tiers. This VPC will not have an Internet Gateway and will instead use the Transit Gateway to communicate with the Hub VPC for internet-bound or cross-VPC traffic.

### 🛠️ Step-by-Step Instructions

🔹 2_4_1: Create the Spoke VPC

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

🔹 2_4_2: Create Subnets

You’ll create 3 private subnets within Spoke_VPC:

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

🔹 2_4_3: Create Route Tables

You need a custom route table for Spoke VPC traffic:

 * Go to Route Tables → Click Create route table
 * Name it Spoke-RT
 * Select Spoke_VPC
 * Click Create

![image](https://github.com/user-attachments/assets/a137b66f-2087-41ff-852c-09a5f30b0eed)
![image](https://github.com/user-attachments/assets/50d82b54-eabc-4860-ab26-782cbc780e1e)


🔹 2_4_4: Associate Route Table to Subnets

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

**✅ At this point, your Spoke VPC is created with private subnets ready for internal traffic only.**


# 2_5: Transit Gateway (DRG Equivalent)

🧠 What is a Transit Gateway?

An AWS Transit Gateway (TGW) is a centralized router that connects multiple VPCs and on-prem networks. It's AWS’s equivalent of OCI's DRG. Instead of peering each VPC directly, TGW simplifies and scales network communication through a hub-and-spoke topology.

🧭 Goal

Connect Hub VPC and Spoke VPC using Transit Gateway.
Route traffic between VPCs securely.
Prepare for centralized internet access via Hub’s NAT Gateway.

🔹 2_5_1: Create Transit Gateway

 * Go to VPC Dashboard → Transit Gateways
 * Click Create Transit Gateway
 * Fill details:
   * Name tag: Central-TGW
   * Amazon ASN: Leave default (64512) unless needed otherwise
   * Auto accept shared attachments: Enable
   * Default route table association: Enable
   * Default propagation: Enable
   * Click Create Transit Gateway

![image](https://github.com/user-attachments/assets/45ca7cf2-fca9-4866-ad5f-720c8bdf9bc1)

![image](https://github.com/user-attachments/assets/b0c46282-2ca5-4162-b636-e9b62527bd41)

![image](https://github.com/user-attachments/assets/fe9b9497-397b-4a6a-a128-4dc63a1f537c)

![image](https://github.com/user-attachments/assets/b36efd93-446a-4177-a8ac-d41c0962974e)

![image](https://github.com/user-attachments/assets/c1dd7fd6-3dc8-4a04-961d-94a042810de9)

🔹 2_5_2: Attach Hub VPC to TGW

 In Transit Gateways, select Central-TGW

 Go to Attachments → Click Create attachment

 Choose:

 Attachment type: VPC

 VPC ID: Hub VPC

 Subnets: Choose at least one public subnet (e.g., 10.0.0.0/25)

 Name tag: TGW-Hub-Attachment

 Click Create attachment

![image](https://github.com/user-attachments/assets/77c79791-6938-45a5-a88b-ff50a61e8d66)

![image](https://github.com/user-attachments/assets/f70b08ab-ef3c-4401-868e-2a7fe7043fe8)

![image](https://github.com/user-attachments/assets/9c621099-5896-42ac-9c9f-7c6c03f147f1)

![image](https://github.com/user-attachments/assets/415e62d0-8ab0-49d9-b07a-1019f679eabc)

![image](https://github.com/user-attachments/assets/977b693f-5de5-4dd4-b585-5f48737d2db6)

![image](https://github.com/user-attachments/assets/599e2f53-6a09-45b9-99e1-642c3d377918)

🔹 2_5_3: Attach Spoke VPC to TGW

 Repeat same steps for Spoke VPC:

 Attachment type: VPC

 VPC ID: Spoke VPC

 Subnets: Choose private subnets (Web_Subnet)

 Name tag: TGW-Spoke-Attachment

![image](https://github.com/user-attachments/assets/13459580-54f4-46a4-97ad-18b19b5c2e79)

![image](https://github.com/user-attachments/assets/efbdc494-a4ab-4f85-a84d-e7c5f6c5e732)

![image](https://github.com/user-attachments/assets/1f295c7c-0e9c-41f9-bcfd-1ffc68736246)

🔹 2_5_4: Update TGW Route Table

 Go to Transit Gateway Route Tables

 Select the default TGW route table

 Go to Routes → Click Edit routes

 Add:
 Destination: CIDR of Spoke VPC (e.g., 10.1.0.0/24)

 Target: TGW-Spoke-Attachment

 Similarly, add Hub VPC’s CIDR (e.g., 10.0.0.0/24) if not present

![image](https://github.com/user-attachments/assets/a18d4647-fcee-41c0-9d9f-e2a00499e5e1)

![image](https://github.com/user-attachments/assets/7d57a02e-aed4-4fc4-ae84-d569e7b414ad)

Propagation is working correctly — TGW knows about both VPCs through their attachments.

**But there's no static route for 0.0.0.0/0, which is essential to enable Spoke VPC instances to access internet via the Hub VPC NAT Gateway.**

✅ What You Need To Do Now

 Step 1: Add Static Route to TGW Route Table

 Click on “Create static route”.

 Set Destination CIDR as: 0.0.0.0/0

 Choose the Hub VPC attachment (whichever VPC has the NAT Gateway).

 Save.

![image](https://github.com/user-attachments/assets/09ac2e40-9036-436b-a686-1de879e32553)

![image](https://github.com/user-attachments/assets/c3c5f0a1-94c6-4395-b77f-8dfbb30a7802)

<img width="1868" height="757" alt="image" src="https://github.com/user-attachments/assets/526fb653-c82c-4999-8623-d98c0d99e3ee" />

💡 This tells the TGW:

**“When a spoke sends traffic to the internet, route it to the Hub VPC — it has the NAT.”**

 Step 2: Update Route Tables in Spoke VPC Subnets

 In Spoke VPC Route Table (used by app/web subnets):

 Add a route:

 Destination: 0.0.0.0/0

 Target: Transit Gateway (TGW)

![image](https://github.com/user-attachments/assets/2a95d48c-7454-4b24-84a9-220884b6d6c5)

![image](https://github.com/user-attachments/assets/89d0f7c9-0a12-4524-90d8-5136ed2d987c)

![image](https://github.com/user-attachments/assets/97e63e92-654d-4e0a-b728-7f35f3760694)

![image](https://github.com/user-attachments/assets/ceed118e-9e56-4cec-885b-3edf3c729853)

![image](https://github.com/user-attachments/assets/51f62df0-0e5f-44b6-a3be-60fafecd2afd)


**This ensures instances in private subnets send internet-bound traffic to TGW ➝ TGW routes it to Hub ➝ Hub NAT Gateway handles egress.**

# 2_6: Recap

At this point, you’ve:

✅ Set up Hub and Spoke VPCs

✅ Created public and private subnets

✅ Attached both to a Transit Gateway (TGW)

✅ Configured routing so that internet-bound traffic from private subnets routes via TGW to the Hub VPC

✅ Prepared for centralized NAT Gateway egress via the Hub

# 2_7: Create and Configure NAT Gateway in Hub VPC

To enable internet access for instances in the Spoke VPC's private subnets, a NAT Gateway must be created in the Hub VPC (public subnet) and the Hub's route table must forward 0.0.0.0/0 traffic to this NAT Gateway.

🔧 Step-by-step

## 2_7_1: Allocate Elastic IP (EIP)

 * Go to EC2 → Elastic IPs (EC2 Dashboard-->Network & Security-->Elastic IPs)

 * Click Allocate Elastic IP

 * Allocate and note the EIP [44.214.237.227]

![image](https://github.com/user-attachments/assets/df5421a6-7774-49c8-9bee-9d626ebcf919)

![image](https://github.com/user-attachments/assets/99de967e-ad74-404e-8e57-1735124425e8)

<img width="1908" height="925" alt="image" src="https://github.com/user-attachments/assets/ae4dfa22-d150-4a48-806d-43c5c6e4fff2" />


## 2_7_2: Create NAT Gateway

 * Go to VPC → NAT Gateways

 * Click Create NAT Gateway

 * Fill in:
     * Subnet: Select Hub Public Subnet (10.0.0.0/25)
     * Elastic IP: Choose the EIP allocated earlier
     * Name tag: Hub-NAT-GW
     * Click Create NAT Gateway

![image](https://github.com/user-attachments/assets/51edcdb6-1486-4915-99f7-678f47b4c1e5)

![image](https://github.com/user-attachments/assets/dedd82da-cd82-4760-8843-0be431332482)

<img width="1582" height="810" alt="image" src="https://github.com/user-attachments/assets/14c8c798-7155-427c-b9b7-76e511e6f6b2" />

<img width="1891" height="751" alt="image" src="https://github.com/user-attachments/assets/7022c247-f784-45d2-a188-0e1dfe8218ad" />

<img width="1892" height="785" alt="image" src="https://github.com/user-attachments/assets/5f322c91-5bec-4a63-81a3-8624a333c135" />

🕐 Wait for the status to become available

<img width="1865" height="660" alt="image" src="https://github.com/user-attachments/assets/58417e31-578c-416d-ae87-e7d8a769b119" />

## 2_7_3: Update Hub Private Route Table

  * Go to Route Tables
  * Select the Hub-Private-RT
  * Add a new route:
     * Destination: 0.0.0.0/0
     * Target: NAT Gateway (Hub-NAT-GW)
     * Click Save Changes

![image](https://github.com/user-attachments/assets/d8ecce3b-451e-4be1-bd6d-2d43d20ef598)

<img width="1866" height="673" alt="image" src="https://github.com/user-attachments/assets/4a07413b-40bc-4a35-8341-dcd791030cbb" />

<img width="1912" height="603" alt="image" src="https://github.com/user-attachments/assets/9dcf2b28-b4e5-420b-b9fe-25876f9f8ac1" />

<img width="1905" height="722" alt="image" src="https://github.com/user-attachments/assets/32a77b9a-119d-4723-9825-f3e73b404196" />


**✅ Now the Hub VPC can route traffic from the TGW → NAT → Internet.**

** A NAT Gateway itself cannot communicate across VPCs — it only serves the VPC it resides in**.

BUT — in a Hub-and-Spoke model, that’s not what we’re doing directly.

Instead, what does work (and is standard architecture) is:

**💡 Traffic from the Spoke VPC routes to the Hub VPC over Transit Gateway (TGW) or VPC Peering.**
**Then, in the Hub VPC, it hits a NAT Gateway that does have internet access (via IGW)**.

So in practice:

* The NAT Gateway still only lives in the Hub VPC.

* The Spoke's private traffic is forwarded to the Hub through the TGW.

* The Hub's Route Table routes 0.0.0.0/0 to the NAT Gateway.

* The NAT Gateway sends it out to the internet.

To make this work:

1: Spoke Private Route Table (where App Server is): 0.0.0.0/0 → Transit Gateway (TGW)

<img width="1918" height="673" alt="image" src="https://github.com/user-attachments/assets/3c99446f-2dde-4e9d-b7dd-201e78d86f90" />

2: Transit Gateway routing table: Spoke VPC → Hub VPC


3: Hub Private Route Table: 0.0.0.0/0 → NAT Gateway (which is in Hub Public Subnet)

Add Return Route to Hub-Private-RT

Go to Route Table: rtb-0a1f8ddcac64ea53f (Hub-Private-RT), and:

➕ Add:
Destination: 10.1.0.0/16 (or specific Spoke CIDR, if narrower)

Target: Transit Gateway → tgw-03a549814a4bd0b1e

This will ensure return packets from internet (via NAT) to the Spoke App Server can find their way back through the TGW.

<img width="1907" height="640" alt="image" src="https://github.com/user-attachments/assets/a8b97e87-7cd9-4b6e-8c17-c2cd5682629b" />

<img width="1622" height="685" alt="image" src="https://github.com/user-attachments/assets/f88f98eb-7582-4e15-b429-e39a9f94a576" />


4: Hub VPC: Has an Internet Gateway attached ✅

# 2_8: Launching Instances

## 2_8_1: Hub VPC (Public Subnet)

    * Launch a small Linux instance (e.g., Amazon Linux 2 or Ubuntu).

    * Attach a public IP.

    * Ensure the subnet is associated with a route table that has a route to the internet (via IGW).

    * Security Group (SG):

       * Inbound: Allow SSH (TCP 22) from your IP.

       * Outbound: Allow all traffic.

![image](https://github.com/user-attachments/assets/4f89ba92-c650-48ee-b9c8-5237b944e2f2)

![image](https://github.com/user-attachments/assets/f37d1fa2-d20a-407b-b329-fe2cc96db43c)

![image](https://github.com/user-attachments/assets/c1efc254-a579-4a29-80a2-521c52c01bba)

<img width="1593" height="785" alt="image" src="https://github.com/user-attachments/assets/188db2e0-f082-4ea0-b939-235746a49b07" />

<img width="1808" height="831" alt="image" src="https://github.com/user-attachments/assets/fa955660-e136-44f9-a0bf-a055e983f8a5" />

![image](https://github.com/user-attachments/assets/a13a81bf-d50d-4340-a2e9-87b744efb135)

![image](https://github.com/user-attachments/assets/545f569f-99c7-4b53-a312-fb6510bfe150)

![image](https://github.com/user-attachments/assets/0de43ac5-a4aa-4241-a4c3-5e6af7935b38)

![image](https://github.com/user-attachments/assets/882c6e92-4c0d-43e4-a954-1a332643be15)

<img width="1853" height="456" alt="image" src="https://github.com/user-attachments/assets/48ca36ce-8eba-40bd-bdee-524d7a58f749" />



## 2_8_2: Spoke VPC (Private Subnet):

     * Launch another EC2 instance.

     * No public IP.

     * Subnet should not have direct internet access.

     * Security Group:

         * Inbound:

         * Allow SSH (22) from the hub VPC's security group or its CIDR block.

         * Allow HTTP/HTTPS if needed.

        * Outbound:

        * Allow all traffic (default).

![image](https://github.com/user-attachments/assets/8cd68eba-c46a-43d6-ac1b-a6390d2afa6a)

![image](https://github.com/user-attachments/assets/c1682bb7-8182-4766-8fb4-6d8a1bf465f7)

<img width="1322" height="588" alt="image" src="https://github.com/user-attachments/assets/43349ab5-ecfe-499f-87cb-2f0ba41abab5" />

<img width="1862" height="826" alt="image" src="https://github.com/user-attachments/assets/115c8a75-4105-4b7f-9abe-e7f76a8b65d8" />

Allowing  SSH (22) from the hub VPC's security group or its CIDR block

<img width="1907" height="603" alt="image" src="https://github.com/user-attachments/assets/f7ecf351-b045-46dc-9387-de1d78d4f3d2" />

<img width="1855" height="756" alt="image" src="https://github.com/user-attachments/assets/5da755e9-0cd4-43a7-9fb0-160456d73a63" />

## 2_8: Peering

1. Set Up VPC Peering (if not already done)
In AWS Console, go to VPC > Peering Connections.
Create a peering connection between Hub_VPC and Spoke_VPC.
Accept the peering request in the target VPC.

<img width="1912" height="615" alt="image" src="https://github.com/user-attachments/assets/d7ab9c92-cf61-44db-a4fe-0bcfe9178d96" />

<img width="1667" height="838" alt="image" src="https://github.com/user-attachments/assets/9bbd08d3-c793-47a4-8a0e-bff37479f549" />

<img width="1832" height="724" alt="image" src="https://github.com/user-attachments/assets/eb2b10d5-db71-4cad-bd15-58a3913887c5" />

<img width="1906" height="878" alt="image" src="https://github.com/user-attachments/assets/7d493330-d16b-478b-bea6-41dc8901a4d7" />

<img width="1641" height="808" alt="image" src="https://github.com/user-attachments/assets/3afb8373-a22a-4211-939c-66d8656bfa6a" />

2. Update Route Tables
In both VPCs’ route tables, add a route to the other VPC’s CIDR block via the peering connection.
In Hub_VPC route table, add:
Destination: 10.1.0.0/16 (or the Spoke VPC’s CIDR) → Target: Peering connection

<img width="1907" height="697" alt="image" src="https://github.com/user-attachments/assets/1f57e186-cdc2-40cb-9b04-61673c78d1b9" />

<img width="1652" height="383" alt="image" src="https://github.com/user-attachments/assets/5afbd12e-c5ca-45b2-b589-8f9a94f97153" />

In Spoke_VPC route table, add:
Destination: 10.0.0.0/16 (or the Hub VPC’s CIDR) → Target: Peering connection

<img width="1868" height="595" alt="image" src="https://github.com/user-attachments/assets/e3e7f306-8c89-40fd-8958-8fbc61d34a85" />
<img width="1601" height="626" alt="image" src="https://github.com/user-attachments/assets/57016e4b-43c7-4f8d-896f-7771a6429ebc" />


## 2_9: Steps to SSH via Bastion Host

* 1. Convert .pem to .ppk for PuTTY

Use PuTTYgen to convert your AWS_Key.pem into AWS_Key.ppk.

<img width="1017" height="711" alt="image" src="https://github.com/user-attachments/assets/eb6db862-a075-432e-8a7e-62d7288dc3db" />

<img width="1260" height="737" alt="image" src="https://github.com/user-attachments/assets/6872fff1-f1d8-444d-906f-4f9317f5f6a4" />

<img width="960" height="582" alt="image" src="https://github.com/user-attachments/assets/0a59996c-1632-49fa-b3f8-56df0365eb52" />

<img width="790" height="641" alt="image" src="https://github.com/user-attachments/assets/4789cd67-9428-47a5-ab87-5ad09065928c" />

<img width="810" height="587" alt="image" src="https://github.com/user-attachments/assets/1992d2c0-4729-483e-9997-c364407a0955" />

<img width="798" height="572" alt="image" src="https://github.com/user-attachments/assets/e4f25558-7a34-4efb-9d0d-99e09a4754a4" />

<img width="907" height="548" alt="image" src="https://github.com/user-attachments/assets/b6dd4715-1aed-42c1-bee2-6772db1fef74" />

* 2. Configure PuTTY to Use the .ppk Key

Host Name: ubuntu@ubuntu@54.174.198.165 (ubuntu@<Public IP of Bastion Server>) 

Host name varies on your AMI (the image you have used) 

<img width="496" height="595" alt="image" src="https://github.com/user-attachments/assets/0c00039e-9830-4d10-80f8-94a378fddc94" />

Port: 22

<img width="597" height="532" alt="image" src="https://github.com/user-attachments/assets/1599c025-2f17-464b-bfd9-2d5f670cf64e" />

Connection > Data > Auto-login username: ubuntu

<img width="587" height="533" alt="image" src="https://github.com/user-attachments/assets/a7c02568-ea7d-4b76-aadf-7db1bab58e9b" />

Connection > SSH > Auth: Browse and select your new .ppk file.

<img width="596" height="535" alt="image" src="https://github.com/user-attachments/assets/e4934cc7-6dc4-4d96-b2be-7e68ddc92e5a" />

Login to Bastion_Server is successful via putty.

<img width="1121" height="911" alt="image" src="https://github.com/user-attachments/assets/0ab9f7c5-80a5-4bd7-84bf-dc8791390f3e" />

Now we will SSH into Application Server 

We were unable to login due to key not found. We will follow other way around. 

* Open PowerShell or CMD on your Windows PC (not inside the Bastion SSH session).

Run this command from your Windows PC:

```
pscp -i "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_new.ppk" ^
     "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key.pem" ^
     ubuntu@54.174.198.165:/home/ubuntu/AWS_Key.pem
```
<img width="1077" height="290" alt="image" src="https://github.com/user-attachments/assets/928f869e-ffd6-470e-8158-4aab24098b5d" />

Our .pem file has been successfully uploaded to the Bastion server.

Now, on your Bastion server, run these commands:

1. Set the correct permissions:

```
chmod 600 /home/ubuntu/AWS_Key.pem

```
2. SSH to the Application server:

```
ssh -i /home/ubuntu/AWS_Key.pem ubuntu@10.1.0.92
```

<img width="955" height="864" alt="image" src="https://github.com/user-attachments/assets/79f6ece0-d022-48b1-8365-cd8c58d86a6f" />

## 2_10: Installing HTTP Application: 

1. Update package indices

```
sudo apt update
```
<img width="1807" height="852" alt="image" src="https://github.com/user-attachments/assets/f185a90a-55fe-4cf8-b312-5a2589823f00" />

**This is failing despite NAT.**

<img width="1917" height="748" alt="image" src="https://github.com/user-attachments/assets/1615f26c-ce9d-443b-b7f6-329b83812b31" />

Lets do troubleshooting: 

**🔥 NAT Gateway does NOT work across VPC peering or Transit Gateway by default.**

**➤ A NAT Gateway only provides internet access to private subnets in the same VPC.**

✅ Summary of Your Architecture
Hub VPC

Public subnet: NAT Gateway + IGW

Private subnet: (maybe unused)

Spoke VPC

Private subnet: App Server (no NAT GW)

Transit Gateway connects them

Your current design:

App Server in Spoke VPC

NAT Gateway in Hub VPC

❌ Why It Fails
App Server → TGW → Hub VPC NAT GW → IGW
This flow doesn’t work because NAT GW must be in same VPC.

AWS does not support NAT over VPC peering or TGW unless you set up more advanced networking like:

Transit Gateway + VPC routing tweaks

Proxy server (like Squid)

Custom route tables per subnet with ECMP/border firewalls

## 2_11: ✅ Correct Setup for Spoke VPC NAT Gateway

Since our Spoke VPC already has a public subnet — Web_Subnet — that subnet can host a NAT Gateway.

🔧 Steps:

* Deleting NAT Gateway in Hub VPC:

<img width="1893" height="608" alt="image" src="https://github.com/user-attachments/assets/1a75def8-13c1-4d4b-9149-ed4866127b21" />

<img width="1558" height="162" alt="image" src="https://github.com/user-attachments/assets/ed1c2067-a33b-4d0a-9f5b-8d0d505bb62b" />

* Deleting the routes in Hub Private Route tables for NAT.

It is already not working as we have deleted NAT Gateway. 

<img width="1918" height="717" alt="image" src="https://github.com/user-attachments/assets/0900c5ee-6185-4fcf-a828-0d96334ec0a6" />

Still to keep it clean, we will delete this route. 

<img width="1912" height="532" alt="image" src="https://github.com/user-attachments/assets/705892b4-3eea-4162-8884-58862f54e92d" />

<img width="1891" height="747" alt="image" src="https://github.com/user-attachments/assets/efc8122a-d28a-484d-95f1-5a08d16274df" />


* Allocate an Elastic IP

In EC2 dashboard → Network & Security → Elastic IPs → Allocate

 We have already allocated Elastic IP for previous NAT GW in Public, so we can use that one again. 

<img width="1877" height="452" alt="image" src="https://github.com/user-attachments/assets/bfa069df-9da9-45ab-9aa9-a70979cc0b43" />

* Create NAT Gateway

Go to VPC → NAT Gateways → Create

<img width="1918" height="716" alt="image" src="https://github.com/user-attachments/assets/3a686d2e-1403-4814-b4e6-5e83a543cd9a" />

Subnet: Select Web_Subnet (Spoke VPC public subnet)

Elastic IP: Use the one you just allocated

Name tag: Spoke-NAT-GW

<img width="1890" height="862" alt="image" src="https://github.com/user-attachments/assets/fdc56e15-ae27-4103-b4a7-ba3faf1aee76" />

<img width="1918" height="632" alt="image" src="https://github.com/user-attachments/assets/b33b7dec-5046-452c-be11-b01a3a6bbced" />

* Update Route Table for App Server (Private Subnet in Spoke)

Go to Route Tables

Select the Spoke private subnet’s route table

<img width="1912" height="787" alt="image" src="https://github.com/user-attachments/assets/a2bf1358-59c4-41f4-a84a-117a45168ecb" />


Add route:
Destination: 0.0.0.0/0
Target: Spoke-NAT-GW

<img width="1890" height="664" alt="image" src="https://github.com/user-attachments/assets/08a78fa4-4396-4c09-ab58-dbaca0396efa" />
<img width="1856" height="552" alt="image" src="https://github.com/user-attachments/assets/27cb02e1-8f23-4314-ae9e-65f0bfda19ca" />

2. Install Apache2

```
sudo apt install -y apache2

```
This pulls in the web‑server plus its dependencies.

<img width="1752" height="360" alt="image" src="https://github.com/user-attachments/assets/2b1a9e84-2df9-4c40-bffa-b2df20dc9f1f" />



3. Start & enable Apache on boot

```
sudo systemctl start apache2
```
```
sudo systemctl enable apache2
```

4. Verify it’s running
bash
Copy
Edit
sudo systemctl status apache2
# or
curl -I localhost
You should see an HTTP 200 OK (or a default Apache response).

5. Adjust your firewall (if in use)
If you’re using ufw on the App server:

bash
Copy
Edit
sudo ufw allow 'Apache'
sudo ufw status
That opens port 80 (and 443, if you need HTTPS).

6. Deploy your content
– The default document root is /var/www/html/.
– You can replace the default page:

bash
Copy
Edit
echo '<h1>Hello from your App server!</h1>' | sudo tee /var/www/html/index.html
7. Test from the Bastion (optional)
Back on your Bastion, you can sanity‑check with:

bash
Copy
Edit
curl -I 10.1.0.97
# or if you set up your SSH tunnel:
curl -I localhost:8080
Swapping to Nginx
If you’d rather use Nginx:

bash
Copy
Edit
sudo apt install -y nginx
sudo systemctl start nginx
sudo systemctl enable nginx
# Deploy to /var/www/html or /usr/share/nginx/html






