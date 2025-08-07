# 4_1: Overview

This lab guides you through deploying a single NAT Gateway in your Hub VPC and configuring all route tables via the AWS Management Console, so that private subnets in your Spoke VPC (Web, App, DB) can perform outbound internet access only, without any EC2 launches in this lab.

# 4_2: 📌 Why NAT Gateway Lives in a Public Subnet (AWS vs OCI)

![image](https://github.com/user-attachments/assets/c4d9f6eb-cb16-4363-b042-71ce2bb92eb9)

AWS NAT Gateway is a subnet-scoped resource that must be placed in a subnet with a route to an Internet Gateway (IGW).

OCI NAT Gateway is a VCN-scoped service, not tied to a specific subnet. AWS’s NAT Gateway must live in a public subnet.

Here’s an authoritative clarification backed by AWS documentation and community sources, explaining why a NAT Gateway cannot forward traffic to an Internet Gateway (IGW) in another VPC—such as across a Transit Gateway (TGW).

AWS NAT Gateway Documentation

AWS explicitly differentiates public vs private NAT gateways:

** Public NAT Gateway:**

* Must be created in a public subnet

* Requires an Elastic IP address

* Routes traffic to the IGW within the same VPC

[AWS Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)

**Private NAT Gateway:**

* Cannot have an Elastic IP

* Can connect to other VPCs or on-prem networks via a Transit Gateway or VPN

* Cannot route traffic to an IGW—such traffic will be dropped

[AWS Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)

**This confirms that for internet-bound traffic via NAT, the NAT Gateway must reside in the same VPC that holds the IGW.**

**AWS Technical Blog — Central Egress VPC Pattern**

AWS provides a best practice architecture for centralizing egress to the internet using a Hub VPC:

**A central (Hub) VPC hosts both the IGW and the NAT Gateway**

**Spoke VPCs route outbound traffic to the Hub via Transit Gateway**

**All internet-bound traffic egresses via the NAT in the Hub, not through a Spoke NAT**

[AWS](https://aws.amazon.com/blogs/networking-and-content-delivery/creating-a-single-internet-exit-point-from-multiple-vpcs-using-aws-transit-gateway/)

**This model demonstrates that using a NAT Gateway in one VPC (Hub) to exit traffic for other VPCs is the supported approach.**

# 4_3: 🗺️ Our IP Space

Hub VPC: 10.0.0.0/24

Hub_Public_Subnet: 10.0.0.0/25

Spoke VPC: 10.1.0.0/24

Web_Subnet: 10.1.0.0/26

App_Subnet: 10.1.0.64/26

DB_Subnet:  10.1.0.128/26

# 4_4: 🔧 Step-by-Step (Console)

## 4_4_1: Create an Elastic IP for the NAT Gateway

* Open the VPC Dashboard.

* In the left nav, choose Elastic IPs.

![image](https://github.com/user-attachments/assets/4ecb158d-d2d7-467b-a595-074b7a2f009d)

* Click Allocate Elastic IP address.

* For Scope, select VPC and click Allocate.

* Note the Allocation ID. ([54.147.89.192]

![image](https://github.com/user-attachments/assets/fbdce83e-a5df-4fa4-b723-b6c21824a6a8)

![image](https://github.com/user-attachments/assets/3ce32dc7-829d-4a02-9252-ca04864be710)

## 4_4_2: Create the NAT Gateway

In the VPC Dashboard, choose NAT Gateways.

![image](https://github.com/user-attachments/assets/49331da0-9b5c-450a-87f2-98d6bd8c8e53)

Click Create NAT Gateway.

![image](https://github.com/user-attachments/assets/c5348d91-944e-440d-87a0-9b4a6f1b44c5)

Select:

Subnet: Hub_Public_Subnet (10.0.0.0/25)

![image](https://github.com/user-attachments/assets/71a3ebb0-bb16-4cff-828d-9b21a04f5533)

Elastic IP allocation ID: the one you allocated.

![image](https://github.com/user-attachments/assets/a6083ace-bb57-42b1-8807-05d474c94896)

![image](https://github.com/user-attachments/assets/51f5fcfc-ac97-429a-bf4f-eda57ce0132a)

* Click Create NAT Gateway and wait until the status is Available.

![image](https://github.com/user-attachments/assets/292d1bf8-b3fb-4222-920d-39c106cd2211)

## 4_4_3: Verify Hub Public Subnet Route Table

In the VPC Dashboard, choose Route Tables.

Locate the route table associated with Hub_Public_Subnet.

Select the route table, then the Routes tab.

Ensure there is a route:

Destination: 0.0.0.0/0

Target: your Internet Gateway (igw-*)

![image](https://github.com/user-attachments/assets/80d21d4c-f728-40b0-983f-4e14816ae70b)

## 4_4_4: Configure Spoke Private Subnet Route Tables

Repeat for Web and App subnets:

In Route Tables, locate the table associated with Web_Subnet (10.1.0.0/26).

Under Routes, click Edit routes, then Add route.

Set:

Destination: 0.0.0.0/0

Target: Transit Gateway (tgw-*)

Click Save routes.

![image](https://github.com/user-attachments/assets/031ff789-d75f-4cca-885d-13523eefcee8)

![image](https://github.com/user-attachments/assets/efe09b5e-9175-4890-a242-89f31a1d7b17)

![image](https://github.com/user-attachments/assets/cb0b3a56-f104-4c67-93ba-7f2c3b69b44e)


Repeat steps 1–4 for App_Subnet (10.1.0.64/26) only. DB_Subnet does not typically require outbound internet access unless you have a specific use case (e.g., pulling packages or updates), so it can be excluded from NAT routing.

![image](https://github.com/user-attachments/assets/f3519121-f8c9-41fa-8b97-aaa3cca0dbcb)


## 4_4_5: Why 0.0.0.0/0 → Transit Gateway?

Catch-All for Outbound Traffic: Private subnets do not have direct Internet Gateway access. By routing 0.0.0.0/0 to the TGW, any Internet-bound request (software updates, API calls, DNS queries, etc.) is forwarded to the Hub VPC’s NAT Gateway.

Centralized Egress: This single route ensures all outbound traffic from Web and App layers uses the centralized NAT in the Hub, simplifying management and logging.

No Inbound Exposure: The route only affects outbound traffic. The NAT Gateway in the Hub allows responses only to these requests, and does not permit unsolicited inbound connections.

# 4_5: Configure Transit Gateway Route Tables Configure Transit Gateway Route Tables

## 4_5_1: Transit Gateway Route Table

Original Setup:
TGW Route Table:

10.0.0.0/24 → Hub VPC attachment

10.1.0.0/24 → Spoke VPC attachment

This means:

TGW knows how to send traffic between Hub and Spoke.

Hub and Spoke can talk to each other.

![image](https://github.com/user-attachments/assets/b978d56b-181a-4ba2-b81f-c94808869b8e)

**What’s missing if you want internet access from Spoke private subnets?**

When Spoke wants to reach the internet (like 0.0.0.0/0), Spoke subnets send the traffic to TGW.

TGW does not have a route for 0.0.0.0/0 initially.

So TGW drops this traffic because it doesn’t know where to send it.

The change: add a route 0.0.0.0/0 → Hub attachment in TGW route table
This means:

If TGW gets traffic for internet (0.0.0.0/0), it forwards it to the Hub.

Hub has NAT Gateway and Internet Gateway to route traffic outside AWS.

Hub does the NAT job for Spoke.

![image](https://github.com/user-attachments/assets/b22dbdce-61f9-4279-a767-80276624ce7d)

![image](https://github.com/user-attachments/assets/621c2c2b-8d81-43b7-9f2e-15c18540a77c)


# 4_6: 🔍 Validation (No EC2 Needed)

Use VPC Reachability Analyzer:

In the VPC Dashboard, choose Reachability Analyzer.

Click Create and analyze path.

Under Source type, choose Transit Gateway Attachment, and select the Spoke VPC attachment.

For Destination type, choose IP address and enter 8.8.8.8.

Run the analysis.

You should see the path:
Spoke VPC → TGW → Hub NAT Gateway → IGW → Internet

![image](https://github.com/user-attachments/assets/310078e6-5a06-414e-b3c6-d2f9513951f6)

![image](https://github.com/user-attachments/assets/401e5f46-82da-4317-829b-27a138df4b25)

![image](https://github.com/user-attachments/assets/4dec64f1-2135-4d25-a93f-209f50a80067)

Results:

![image](https://github.com/user-attachments/assets/e9394c46-1c51-41ad-83ec-ed0cd9e6fe89)

![image](https://github.com/user-attachments/assets/aa290738-27d6-44f0-aa7e-5161980f326c)

![image](https://github.com/user-attachments/assets/83e0e85a-0d50-4c55-a2ff-75957056b005)

Note: Since EC2 or ENI is not deployed, use the TGW attachment as the source instead of an instance or subnet.

# 4_7: ✅ Security & Next Steps

Spoke subnets have no IGW and no public IPs.

NAT Gateway allows only outbound connections and their responses.

Next Labs:

Lab 5: Security Group rules for Web/App/DB

Lab 6: ALB in Hub for inbound HTTP

Lab 7: Launch EC2s in Spoke and configure them

Lab 8: End-to-end testing (HTTP, API calls)