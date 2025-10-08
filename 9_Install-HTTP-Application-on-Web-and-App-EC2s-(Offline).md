# 9_1: Objective

Configure and test a simple HTTP application on Web and App EC2 instances in a Spoke VPC, accessible through an ALB. This lab demonstrates internal communication via ALB without requiring Internet access.

# 9_2: Architecture Flow

Browser → ALB (Public IP)
          ├─ Web EC2 (10.1.0.59) → index.html with navigation links
          └─ App EC2 (10.1.0.110) → simple HTML pages (Clothes, Gadgets)


Key points:

* All EC2s are in private subnets.

* No NAT Gateway is required because we perform offline installation.

* ALB handles all routing; browser communicates via ALB public IP.

# 9_3: Lab Justification: NAT Gateway Not Used

In typical AWS architectures, a NAT Gateway in the Hub VPC can provide Internet access for private subnets in Spoke VPCs via a Transit Gateway (TGW). However:

1. **AWS NAT Gateway is subnet-scoped** — it can only NAT traffic originating from the same VPC.

2. **Traffic from another VPC (Spoke → TGW → Hub NAT)** cannot egress to the Internet. AWS drops it.

3. **DNS queries and yum installations fail** when attempting to route through Hub NAT from a different VPC.

**Conclusion**: For this lab, we avoid NAT Gateway. Instead, we perform offline installation by copying the Apache RPMs from Bastion to Web and App EC2s. This allows full lab functionality without Internet access.

# 9_4: Prerequisites

* Bastion Host in Hub VPC (public subnet) with Internet access.

* Web EC2 and App EC2 in Spoke VPC (private subnets).

* Key pair (AWS_Key_New.pem) for SSH access.

* PuTTY + Pageant or SSH agent configured.

* ALB created in Hub or Spoke VPC for Web and App EC2s.

# 9_5: Step 1 — Install Apache on Bastion

On Bastion (has Internet access):

# Update package cache

```
sudo yum update -y
```

# Install Apache and dependencies

```
sudo yum install -y --downloadonly --downloaddir=/home/ec2-user/apache-offline httpd
```


* All required RPMs will be stored in /home/ec2-user/apache-offline/.

* These files will be transferred to Web and App EC2s.

# 9_6: Step 2 — Transfer RPMs to Web and App EC2s

From Bastion:

# Copy Apache RPMs to Web EC2
```
scp -i ~/AWS_Key_New.pem -r /home/ec2-user/apache-offline ec2-user@10.1.0.59:/home/ec2-user/
```

# Copy Apache RPMs to App EC2

```
scp -i ~/AWS_Key_New.pem -r /home/ec2-user/apache-offline ec2-user@10.1.0.110:/home/ec2-user/
```
# 9_7: Step 3 — Install Apache on Web and App EC2s (Offline)

On Web EC2:

```
cd /home/ec2-user/apache-offline
```
```
sudo rpm -Uvh *.rpm
```
```
sudo systemctl enable httpd
```
```
sudo systemctl start httpd
```

Repeat the same steps on App EC2.

Step 4 — Configure Sample HTML Pages
Web EC2 (/var/www/html/index.html)
<!DOCTYPE html>
<html>
<head>
    <title>Web EC2</title>
</head>
<body>
    <h1>Welcome to Web EC2</h1>
    <p>Navigation:</p>
    <ul>
        <li><a href="http://10.1.0.110/clothes.html">Clothes</a></li>
        <li><a href="http://10.1.0.110/gadgets.html">Gadgets</a></li>
        <li><a href="http://10.1.0.110/shop.html">Shop</a></li>
    </ul>
</body>
</html>

App EC2 (/var/www/html/clothes.html)
<!DOCTYPE html>
<html>
<head>
    <title>Clothes</title>
</head>
<body>
    <h1>Clothes Section</h1>
    <p>Sample clothing items displayed here.</p>
</body>
</html>


Similarly, create gadgets.html and shop.html with sample content.

Step 5 — Test via ALB

Open browser and navigate to ALB public IP:

http://<ALB_Public_IP>/


You should see the Web EC2 index page.

Click links (Clothes, Gadgets, Shop) → routed internally to App EC2 pages.

Everything works without requiring NAT or Internet access.

Step 6 — Verification

Apache service status:

sudo systemctl status httpd


Web EC2 index page accessible via ALB.

App EC2 pages load correctly when clicking links.

Lab Summary

Installed HTTP applications offline on Web and App EC2s.

No NAT Gateway or public Internet needed for Spoke EC2s.

ALB handles all internal routing between Web and App EC2s.

Lab demonstrates secure, private, and fully functional HTTP application deployment in AWS VPC architecture.