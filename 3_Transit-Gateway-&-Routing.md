# 3_1: Objective

Attach a Transit Gateway (TGW) to the Hub and Spoke VPCs and configure route tables so that traffic can flow between the two VPCs (10.0.0.0/16 ↔ 10.1.0.0/16).

# 3_2: Prerequisites

* Completion of Lab 1 (Hub & Spoke VPC creation)

* AWS Console access with permissions to create and modify Transit Gateway and Route Tables

## Architecture Diagram

<img width="1078" height="697" alt="image" src="https://github.com/user-attachments/assets/937cbbde-2be1-494b-8a8a-dd056c2bad4e" />

# 3_3: Concept

🧠 What is a Transit Gateway?

An AWS Transit Gateway (TGW) is a centralized router that connects multiple VPCs and on-prem networks. It's AWS’s equivalent of OCI's DRG. Instead of peering each VPC directly, TGW simplifies and scales network communication through a hub-and-spoke topology.

🧭 Goal

Connect Hub VPC and Spoke VPC using Transit Gateway.
Route traffic between VPCs securely.

# 3_4: Steps

## 3_4_1: Create Transit Gateway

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


## 3_4_2: Attach Hub VPC to TGW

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


## 3_4_3: Attach Spoke VPC to TGW

 Repeat same steps for Spoke VPC:

 Attachment type: VPC

 VPC ID: Spoke VPC

 Subnets: Choose private subnets (Web_Subnet)

 Name tag: TGW-Spoke-Attachment

![image](https://github.com/user-attachments/assets/13459580-54f4-46a4-97ad-18b19b5c2e79)

![image](https://github.com/user-attachments/assets/efbdc494-a4ab-4f85-a84d-e7c5f6c5e732)

![image](https://github.com/user-attachments/assets/1f295c7c-0e9c-41f9-bcfd-1ffc68736246)


## 3_4_4: TGW Attachment: Subnet Selection Summary

* ENI Placement Only
* TGW attachments create one Elastic Network Interface (ENI) per selected subnet/AZ. These ENIs don’t host workloads—they simply anchor the TGW into your VPC’s routing fabric.

* Choose by Routing Needs

* Hub VPC: Use a Public Subnet (e.g. Hub-Public-Subnet) so that spoke-bound traffic enters a subnet already wired to your Internet Gateway (IGW).

* Spoke VPC: Use a private Web Subnet (e.g. Spoke-Web-Subnet) so that hub-bound or Internet-bound traffic leaves from a subnet that has no direct IGW.

* Multi-AZ Availability
Select one subnet in each AZ where your workloads run. This ensures the TGW has presence in every AZ for high-availability and lowest-latency routing.

* No Impact on Instances
Picking a subnet for the TGW ENI doesn’t change where you launch EC2s—your Web, App, and DB instances still live in their designated subnets. The ENIs simply inherit that subnet’s route table.

## 3_4_5: Update Hub Route Table

Go to VPC → Route Tables, find the route table named Hub-Public-RT.

Select Routes → Edit routes → Add route:

Destination: 10.1.0.0/24 (Spoke VPC CIDR)

Target: select tgw-<your-TGW-ID>

Save routes.

![image](https://github.com/user-attachments/assets/d52b9373-f6cd-4699-8b28-6b327173df55)

![image](https://github.com/user-attachments/assets/37050577-b9e5-4d2e-9a0b-bd812f9b4417)

![image](https://github.com/user-attachments/assets/ba8c7dae-e9fc-4751-8b26-6ccddee5e85e)

![image](https://github.com/user-attachments/assets/6f15cd63-11dd-45a9-8af9-5aa60c005493)


## 3_4_6: Update Spoke Route Table

In VPC → Route Tables, locate Spoke-RT (the private route table for the Spoke VPC).

Edit routes → Add route:

Destination: 10.0.0.0/24 (Hub VPC CIDR)

Target: tgw-<your-TGW-ID>

Save routes.

![image](https://github.com/user-attachments/assets/b21b136b-7546-4366-888d-d796a6249db6)

![image](https://github.com/user-attachments/assets/37ac6417-754e-4866-8348-9275dcd7dd24)

![image](https://github.com/user-attachments/assets/a91d0049-1396-406d-88c2-5265c838d74e)


# 3_5: Validation

Before launching EC2 instances, confirm that the TGW and routes are correctly configured:

TGW Attachment Status

Go to VPC → Transit Gateways → Transit Gateway Attachments.

* Verify both attachments (Hub and Spoke) show status Available.

![image](https://github.com/user-attachments/assets/bab7c1a6-8701-4ec6-88d4-6280fb7bca1d)

* Routes in Route Tables

Hub-Public-RT should list 10.1.0.0/24 → tgw-... under Routes.

![image](https://github.com/user-attachments/assets/06a893a7-b04d-4388-9a65-a0fe51c89824)

Spoke-RT should list 10.0.0.0/24 → tgw-... under Routes.

![image](https://github.com/user-attachments/assets/c61da345-ea26-42ca-95f3-e735c67742ed)

# 3_6: Reachability Analyzer (optional)

In the AWS Console, navigate to VPC → Reachability Analyzer → Create and analyze path.

Source: Resource type Transit Gateway Attachment, select Hub TGW Attachment

Destination: Resource type Transit Gateway Attachment, select Spoke TGW Attachment

Click Create and analyze and ensure the path status is Reachable.

![image](https://github.com/user-attachments/assets/6216ac03-ccc8-437e-b8d3-1ef17eaae4ff)

![image](https://github.com/user-attachments/assets/4e2f5585-a6e1-41ae-8365-686464fea65a)

![image](https://github.com/user-attachments/assets/ad9cacaa-4e96-45dd-a61a-b4ac4ddeed7d)

![image](https://github.com/user-attachments/assets/a689b715-9c4f-4841-9e2b-9a8ce8977247)

![image](https://github.com/user-attachments/assets/5ed90bb5-5d64-4eb0-80b7-3d2d1d5be627)

![image](https://github.com/user-attachments/assets/bc07a519-0664-4932-b480-268ae36c4f0a)

Results:

![image](https://github.com/user-attachments/assets/7209c7c5-d11a-4240-ab8b-ff8f4d885b02)

![image](https://github.com/user-attachments/assets/990c19ca-6daf-4a8f-b866-12a7a3798b6e)

![image](https://github.com/user-attachments/assets/0f716bf4-4fd5-4039-a945-16e26286c22b)


# 3_7: Next Steps

Proceed to Lab 4: NAT Gateway & Internet Access to give your Spoke private subnets outbound Internet connectivity.