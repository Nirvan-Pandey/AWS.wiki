# 8_1: Introduction

In this lab, we will configure and test secure SSH access to EC2 instances in the Spoke VPC using a Bastion Host in the Hub VPC.

Bastion Host provides controlled access to private EC2s.

We will use PuTTY (Windows SSH client) instead of Linux terminal.

# 8_2: Architecture Flow

Admin PC (PuTTY) → Bastion Host (Hub VPC, Public Subnet) → Web/App EC2 (Spoke VPC, Private Subnets)

# 8_3: Prerequisites

* Bastion EC2 (Hub VPC, Public Subnet).

* Web EC2 (10.1.0.0/26) and App EC2 (10.1.0.64/26) in Spoke VPC.

* Security Groups from Lab 5:

   Bastion SG → inbound SSH (22) from Admin PC public IP.

   Web/App SG → inbound SSH (22) only from Bastion SG.

* Key Pair downloaded in .pem format.

* PuTTY + PuTTYgen installed on Admin PC.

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

![image](https://github.com/user-attachments/assets/095804ac-1ca1-4330-b69c-bdafff514630)

![image](https://github.com/user-attachments/assets/bb916ab6-9292-428b-9c92-717c93bc4b3c)

![image](https://github.com/user-attachments/assets/5e8c3c2e-2de2-427a-a187-4df839c0a2de)

![image](https://github.com/user-attachments/assets/9bcd960a-27b6-46c8-b012-9369b3a27bdb)

![image](https://github.com/user-attachments/assets/77af4b18-5d99-4214-9194-cdf67125d48d)

**Now you are inside the Bastion host.**

# 8_6: Step 3 — Configure SSH Agent Forwarding for Private EC2 Access

Since Web/App EC2s are in the private subnet, you cannot connect directly from your PC. You will connect via Bastion:

In PuTTY → Connection → SSH → Auth, check Allow agent forwarding.

![image](https://github.com/user-attachments/assets/4f95c75b-91b9-4f79-8508-4beda180f3c3)

From Bastion shell, connect to Web EC2:

```
ssh ec2-user@<Web_Private_IP>
```
Example: ssh ec2-user@10.1.0.59

![image](https://github.com/user-attachments/assets/a23a5eca-5524-444b-a17b-104268a74365)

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

![image](https://github.com/user-attachments/assets/3477941d-7a64-4f4d-b15a-70fce238249f)

We were not able to write yes and connection failed. 

So we tried another command: 

```
scp -o StrictHostKeyChecking=no -i "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" ec2-user@44.223.63.34:/home/ec2-user/
```

It also failed. 

![image](https://github.com/user-attachments/assets/bbcda8ec-d585-45c4-86de-f2f101d902c3)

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

![image](image" src="https://github.com/user-attachments/assets/e8cb67b8-12bf-47ec-88ec-57d9107d398f)

```
ssh -i "D:\Sha Infotech\Oracle Cloud Infrastructure(OCI)\AWS\AWS_Key_Pairs\AWS_Key_New.pem" ec2-user@44.223.63.34
```
This time it copied without errors 🎉

SSH into Bastion, From Bastion, check if key is present(ls -l) and Fix key permissions inside Bastion(chmod 400 AWS_Key_New.pem)


![image](https://github.com/user-attachments/assets/2167686c-07a1-4374-9f42-69cd1c791461)


# 8_8: Login to Bastion, Web and Application Servers

## 8_8_1: Bastion Server Login

![image](https://github.com/user-attachments/assets/f422d5ec-d223-4526-94a5-aeb3ff4bf8e8)

![image](https://github.com/user-attachments/assets/8027a399-88ea-4e9d-bc35-ee0ead14948b)

![image](https://github.com/user-attachments/assets/d1be1b86-93bd-42c8-8646-e53e70d40768)

Bastion Login is Successful. 

## 8_8_2: Web Server Login

```
ssh -i AWS_Key_New.pem ec2-user@10.1.0.59   
```

![image](https://github.com/user-attachments/assets/fc390625-81a0-42e3-9c44-64c386c9c063)

Web Server Login is Successful

## 8_8_2: Application Server Login

```
ssh -i AWS_Key_New.pem ec2-user@10.1.0.110   
```
![image](https://github.com/user-attachments/assets/2550fd68-6338-4759-a89f-7889ffcabc5c)

Application Server Login is Successful.

# 8_9: Conclusion

In this lab, we successfully configured secure SSH access to private EC2 instances in a Spoke VPC using a Bastion Host in the Hub VPC.

Key takeaways:

1. Bastion Host Setup

* Bastion in the public subnet of the Hub VPC allows controlled access from Admin PC.

* SSH into Bastion was verified using PuTTY and the .ppk key file.

2. Private EC2 Access (Web & App)

* Direct SSH from Admin PC to private instances is not possible.

* Access is achieved via Bastion, either by copying the private key to Bastion or using SSH agent forwarding.

* Permissions on private key files must be restricted (chmod 400 on Linux, icacls adjustments on Windows).

3. Connectivity Verification

* Successfully logged into Bastion, Web EC2, and App EC2 from a single workflow.

* Ensured security group rules and subnet route tables allow Hub → Spoke communication.

4. Security Best Practices

* Only allow SSH from trusted sources.

* Private keys must remain secure.

* Use Bastion as a jump host to protect private resources.

✅ This lab demonstrates a secure, scalable, and controlled way to manage SSH access to private resources in AWS VPC architectures.

# 8_10: Next Labs Roadmap

Lab 9: Install HTTP applications on Web and App EC2 instances.

Lab 10: Perform end-to-end testing using the ALB URL to verify Web → App interaction.

