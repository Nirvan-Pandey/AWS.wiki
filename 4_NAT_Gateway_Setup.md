# 4_1: Overview

This lab guides you through deploying a single NAT Gateway in your Hub VPC and configuring all route tables via the AWS Management Console, so that private subnets in your Spoke VPC (Web, App, DB) can perform outbound internet access only, without any EC2 launches in this lab.

# 4_2: 📌 Why NAT Gateway Lives in a Public Subnet (AWS vs OCI)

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

## 1. Create an Elastic IP for the NAT Gateway

* Open the VPC Dashboard.

* In the left nav, choose Elastic IPs.

![image](https://github.com/user-attachments/assets/4ecb158d-d2d7-467b-a595-074b7a2f009d)

* Click Allocate Elastic IP address.

* For Scope, select VPC and click Allocate.

* Note the Allocation ID.

<img width="1891" height="839" alt="image" src="https://github.com/user-attachments/assets/fbdce83e-a5df-4fa4-b723-b6c21824a6a8" />

<img width="1885" height="781" alt="image" src="https://github.com/user-attachments/assets/3ce32dc7-829d-4a02-9252-ca04864be710" />


2. Create the NAT Gateway

In the VPC Dashboard, choose NAT Gateways.

Click Create NAT Gateway.

Select:

Subnet: Hub_Public_Subnet (10.0.0.0/25)

Elastic IP allocation ID: the one you allocated.

Click Create NAT Gateway and wait until the status is Available.

3. Verify Hub Public Subnet Route Table

In the VPC Dashboard, choose Route Tables.

Locate the route table associated with Hub_Public_Subnet.

Select the route table, then the Routes tab.

Ensure there is a route:

Destination: 0.0.0.0/0

Target: your Internet Gateway (igw-*)

4. Configure Spoke Private Subnet Route Tables

Repeat for Web and App subnets:

In Route Tables, locate the table associated with Web_Subnet (10.1.0.0/26).

Under Routes, click Edit routes, then Add route.

Set:

Destination: 0.0.0.0/0

Target: Transit Gateway (tgw-*)

Click Save routes.

Repeat steps 1–4 for App_Subnet (10.1.0.64/26) only. DB_Subnet does not typically require outbound internet access unless you have a specific use case (e.g., pulling packages or updates), so it can be excluded from NAT routing.

Why 0.0.0.0/0 → Transit Gateway?

Catch-All for Outbound Traffic: Private subnets do not have direct Internet Gateway access. By routing 0.0.0.0/0 to the TGW, any Internet-bound request (software updates, API calls, DNS queries, etc.) is forwarded to the Hub VPC’s NAT Gateway.

Centralized Egress: This single route ensures all outbound traffic from Web and App layers uses the centralized NAT in the Hub, simplifying management and logging.

No Inbound Exposure: The route only affects outbound traffic. The NAT Gateway in the Hub allows responses only to these requests, and does not permit unsolicited inbound connections.

5. Configure Transit Gateway Route Tables Configure Transit Gateway Route Tables

5a. Spoke Attachments Table

In the Transit Gateway section, choose Transit Gateway Route Tables. There is only one Transit Gateway Route Table in this lab. It should include two routes:

Destination CIDR: 0.0.0.0/0 → Target: TGW attachment to the Hub VPC (for spokes’ internet-bound traffic).

Destination CIDR: 10.0.0.0/24 → Target: TGW attachment to the Spoke VPC (for Hub return traffic).

This ensures bi-directional routing between the Hub and Spoke VPCs.

🔍 Validation (No EC2 Needed)

Use VPC Reachability Analyzer:

In the VPC Dashboard, choose Reachability Analyzer.

Click Create and analyze path.

Under Source type, choose Transit Gateway Attachment, and select the Spoke VPC attachment.

For Destination type, choose IP address and enter 8.8.8.8.

Run the analysis.

You should see the path:
Spoke VPC → TGW → Hub NAT Gateway → IGW → Internet

Note: Since EC2 or ENI is not deployed, use the TGW attachment as the source instead of an instance or subnet.

✅ Security & Next Steps

Spoke subnets have no IGW and no public IPs.

NAT Gateway allows only outbound connections and their responses.

Next Labs:

Lab 4: Security Group rules for Web/App/DB

Lab 5: ALB in Hub for inbound HTTP

Lab 6: Launch EC2s in Spoke and configure them

Lab 7: End-to-end testing (HTTP, API calls)