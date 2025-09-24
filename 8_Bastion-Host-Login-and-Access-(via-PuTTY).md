# 8_1: Introduction

In this lab, we will configure and test secure SSH access to EC2 instances in the Spoke VPC using a Bastion Host in the Hub VPC.

Bastion Host provides controlled access to private EC2s.

We will use PuTTY (Windows SSH client) instead of Linux terminal.

# 8_2: Architecture Flow

Admin PC (PuTTY) → Bastion Host (Hub VPC, Public Subnet) → Web/App EC2 (Spoke VPC, Private Subnets)

# 8_3: Prerequisites

Bastion EC2 (Hub VPC, Public Subnet).

Web EC2 (10.1.0.0/26) and App EC2 (10.1.0.64/26) in Spoke VPC.

Security Groups from Lab 5:

Bastion SG → inbound SSH (22) from Admin PC public IP.

Web/App SG → inbound SSH (22) only from Bastion SG.

Key Pair downloaded in .pem format.

PuTTY + PuTTYgen installed on Admin PC.

# 8_4: Step 1 — Convert .pem to .ppk with PuTTYgen

Open PuTTYgen.

Click Load → Select your .pem file.

Click Save private key → Save as .ppk file.

Example: AWS_Key_New.ppk

# 8_5: Step 2 — Connect to Bastion Host using PuTTY

Open PuTTY.

In Host Name (or IP address): enter Bastion Public IP.

In Connection → SSH → Auth, browse and select AWS_Key_New.ppk.

Click Open.

Login as: ec2-user

<img width="1763" height="793" alt="image" src="https://github.com/user-attachments/assets/095804ac-1ca1-4330-b69c-bdafff514630" />
<img width="957" height="727" alt="image" src="https://github.com/user-attachments/assets/bb916ab6-9292-428b-9c92-717c93bc4b3c" />
<img width="1412" height="737" alt="image" src="https://github.com/user-attachments/assets/5e8c3c2e-2de2-427a-a187-4df839c0a2de" />
<img width="927" height="647" alt="image" src="https://github.com/user-attachments/assets/9bcd960a-27b6-46c8-b012-9369b3a27bdb" />
<img width="1853" height="872" alt="image" src="https://github.com/user-attachments/assets/77af4b18-5d99-4214-9194-cdf67125d48d" />

Now you are inside the Bastion host.

# 8_6: Step 3 — Configure SSH Agent Forwarding for Private EC2 Access

Since Web/App EC2s are in the private subnet, you cannot connect directly from your PC. You will connect via Bastion:

In PuTTY → Connection → SSH → Auth, check Allow agent forwarding.

<img width="928" height="652" alt="image" src="https://github.com/user-attachments/assets/4f95c75b-91b9-4f79-8508-4beda180f3c3" />

From Bastion shell, connect to Web EC2:

ssh ec2-user@<Web_Private_IP>

Example: ssh ec2-user@10.1.0.59

<img width="1181" height="537" alt="image" src="https://github.com/user-attachments/assets/a23a5eca-5524-444b-a17b-104268a74365" />

Error Occured!!!

# 8_7: Error Fix

## 8_7_1: Why you see:

Permission denied (publickey,gssapi-keyex,gssapi-with-mic)

Web/App EC2 expects SSH key authentication, but your Bastion doesn’t have the private key.

When you run ssh ec2-user@10.1.0.59, no matching private key is available

## 8_7_2: Ways to fix

Option 1: Copy .pem key to Bastion (From your local machine, use scp or WinSCP to copy the .pem key file into the Bastion host)
Option 2: Use SSH Agent Forwarding (On your local PC, load your private key into Pageant which comes with PuTTY).

## 8_7_3: Choosing Option 1

Open Command Prompt on windows.

For scp / ssh from Windows Command Prompt, you should use the PEM file (not .ppk).

🔹 Step 1: Copy PEM file into Bastion with scp

Run this in Command Prompt (replace <Bastion_Public_IP> with actual IP):

```
scp -i "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" ec2-user@<Bastion_Public_IP>:/home/ec2-user/
```
⚠️ Notice the quotes " " → required because your path has spaces.

```
scp -i "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" ec2-user@44.223.63.34:/home/ec2-user/
```

<img width="1908" height="254" alt="image" src="https://github.com/user-attachments/assets/3477941d-7a64-4f4d-b15a-70fce238249f" />

We were not able to write yes and connection failed. 

So we tried another command: 

```
scp -o StrictHostKeyChecking=no -i "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" ec2-user@44.223.63.34:/home/ec2-user/
```

It also failed. 

<img width="1916" height="357" alt="image" src="https://github.com/user-attachments/assets/bbcda8ec-d585-45c4-86de-f2f101d902c3" />

The issue now is Windows file permissions on your .pem key file.

AWS requires that your private key file is only readable by you (the owner). Right now, it is too “open” and other users (like NT AUTHORITY\Authenticated Users) also have access. That’s why SSH refuses it.

✅ Fix Private Key Permissions in Windows

```
icacls "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" /reset
```
```
icacls "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" /inheritance:r
```
```
icacls "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" /grant:r "%USERNAME%:R"
```

This will:

* Reset permissions

* Remove inheritance

* Grant your Windows account read-only (R) access.

✅ Retry scp Command

After fixing permissions, try again:

```
scp -o StrictHostKeyChecking=no -i "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" ec2-user@44.223.63.34:/home/ec2-user/
```

<img width="1890" height="437" alt="image" src="https://github.com/user-attachments/assets/e8cb67b8-12bf-47ec-88ec-57d9107d398f" />

```
ssh -i "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" ec2-user@44.223.63.34
```
This time it copied without errors 🎉

SSH into Bastion, From Bastion, check if key is present(ls -l) and Fix key permissions inside Bastion(chmod 400 AWS_Key_New.pem)


<img width="1682" height="423" alt="image" src="https://github.com/user-attachments/assets/2167686c-07a1-4374-9f42-69cd1c791461" />




