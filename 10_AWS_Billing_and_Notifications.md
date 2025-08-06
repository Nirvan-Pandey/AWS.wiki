# 4_1: Overview

In this lab, we'll learn how to use the AWS Console to manage your account's billing and set up cost notifications. This includes accessing the 

billing dashboard, exploring costs, creating budgets, and enabling alerts via email.

By the end of this lab, you will be able to:

* View billing information via the AWS Console

* Set up and use the AWS Cost Explorer

* Create AWS Budgets with threshold alerts

* Configure email notifications for billing events

# 4_2: Table of Contents

* **AWS Billing Dashboard**

* **Cost Explorer**

* **Setting Up AWS Budgets**

* **Creating Billing Alerts & Email Notifications**

# 4_3: AWS Billing Dashboard

## 4_3_1: Accessing the Billing Dashboard

* Sign in to your AWS Management Console.

* In the top search bar, type "Billing" and select Billing Dashboard from the drop-down.
or
* Click on your account name (top-right corner).
  A dropdown menu will appear.
  Select "Billing & Cost Management

<img width="1912" height="846" alt="image" src="https://github.com/user-attachments/assets/a81a0931-d428-421b-9240-812abb91d505" />


* 4_3_2: Key Areas in Billing Dashboard

* Overview: Displays your current month-to-date charges.

* Bills: Breaks down service usage and charges.

* Payment Methods: Shows saved payment details.

* Preferences: Where you can enable detailed billing reports.

<img width="1913" height="811" alt="image" src="https://github.com/user-attachments/assets/5082c3cb-b8a7-40ea-9f48-e35781970a60" />

<img width="1910" height="777" alt="image" src="https://github.com/user-attachments/assets/5800d5f3-f978-4224-864b-95c8e1bbecb2" />

# 4_4: Cost Explorer

## 4_4_1: Enabling Cost Explorer

* Go to Billing Dashboard → Cost Explorer.

* Click Launch Cost Explorer.

* If this is your first time, click Enable Cost Explorer.

<img width="1871" height="832" alt="image" src="https://github.com/user-attachments/assets/6aed5457-bd88-4d5b-817f-b4509908ac8e" />

<img width="1202" height="718" alt="image" src="https://github.com/user-attachments/assets/f1540ef5-046a-44b9-960c-093d3e14df68" />

<img width="1195" height="562" alt="image" src="https://github.com/user-attachments/assets/ceab7dce-d9a5-4aa8-80e2-451a4667768a" />


## 4_4_2: Using Cost Explorer

* View cost trends by service or linked accounts.

* Adjust the time range and group filters (e.g., EC2, S3).

* Use daily, monthly granularity.

<img width="427" height="855" alt="image" src="https://github.com/user-attachments/assets/6847b458-3e33-4525-ab63-b09ff628cb1a" />

# 4_5: Setting Up AWS Budgets

## 4_5_1: Navigate to Budgets

* Go to Billing Dashboard → Budgets.

* Click Create budget.

<img width="1847" height="878" alt="image" src="https://github.com/user-attachments/assets/421011b0-860e-42db-81bc-4f9180fd9471" />

## 4_5_2: Budget Types

* Choose Cost budget.

<img width="1900" height="842" alt="image" src="https://github.com/user-attachments/assets/dc24dae3-74fb-4f4b-80f8-b8bd7e6abcdf" />

* Set a monthly budget (e.g., $100).

* Define scope: All services or selected ones.

* Add linked accounts if applicable.

<img width="1886" height="781" alt="image" src="https://github.com/user-attachments/assets/80e400d4-72fa-4c66-8f27-74095de7681b" />

<img width="1902" height="776" alt="image" src="https://github.com/user-attachments/assets/a610810e-4ee0-4bdb-b87b-61c5d44d6b4a" />

## 4_5_3: Configure Alerts

* Set alert threshold (e.g., 80% usage).

* Add email recipients to get notified.

<img width="1867" height="762" alt="image" src="https://github.com/user-attachments/assets/7564e901-03c4-47f3-8221-d502e8b692fa" />

Its already chosen in my plan, but if anybody wants to modify as per his requirements, he can edit alerts. 

# 4_6: Billing Alerts & Email Notifications

## 4_6_1: Setting Billing Preferences

* Go to Billing Dashboard → Preferences.

* Check Receive Billing Alerts.

* Save preferences.

<img width="1878" height="817" alt="image" src="https://github.com/user-attachments/assets/fed31a70-b9fc-4020-a5f8-32f9dd30a788" />

<img width="747" height="315" alt="image" src="https://github.com/user-attachments/assets/19384f19-e584-45ae-95f9-6cdd2e7539d6" />

<img width="1288" height="408" alt="image" src="https://github.com/user-attachments/assets/9c58615a-8ddf-421d-a56c-71b836e4e77d" />

<img width="995" height="555" alt="image" src="https://github.com/user-attachments/assets/3e2d5420-449b-4135-88b9-0a7e994c6319" />

<img width="1537" height="467" alt="image" src="https://github.com/user-attachments/assets/c4f01bd1-165f-4591-9586-2d1f29026070" />

## 4_6_2: Set Up CloudWatch Billing Alarm (Optional)

**Note: This is optional if you are using AWS Budgets for alerts**.

* Go to CloudWatch Console.

* Navigate to Alarms → Create Alarm.

* Select metric: Billing > Total Estimated Charge.

* Set threshold and configure email notifications.

<img width="1911" height="802" alt="image" src="https://github.com/user-attachments/assets/711123f0-c441-4997-b534-aac887bc50e8" />


# 4_7: ✅ Summary

* Accessed and explored the AWS Billing Dashboard.

* Enabled and used Cost Explorer for visualizing usage.

* Set up cost budgets with alerts.

* Enabled billing notifications via email.

