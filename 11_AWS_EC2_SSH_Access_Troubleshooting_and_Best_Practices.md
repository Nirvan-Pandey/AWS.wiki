# 3_1: AWS EC2 SSH Access Troubleshooting and Best Practices

This document covers common scenarios and solutions for connecting to an AWS EC2 Ubuntu instance (e.g., Bastion Host) using SSH from Windows, including both Windows CMD/PowerShell and PuTTY. It also explains key file handling and common mistakes.

---

## 3_2: Key Concepts
- **.pem file**: The private key file downloaded from AWS when you create a key pair. Used for SSH authentication.
- **.ppk file**: PuTTY's private key format. You must convert `.pem` to `.ppk` to use with PuTTY.
- **authorized_keys**: File on the EC2 instance that stores allowed public keys for SSH login.

---

## 3_3: Connecting from Windows CMD/PowerShell

### Prerequisites
- You have the `.pem` file on your Windows machine.
- The EC2 instance was launched with the matching key pair.

### Example Command
```powershell
ssh -i "D:\Path\To\AWS_Key.pem" ubuntu@<public-ip>
```
- Replace `D:\Path\To\AWS_Key.pem` with your actual file path.
- Replace `<public-ip>` with your EC2 instance's public IP address.


### Common Issues
- **Permissions error**: If you see `UNPROTECTED PRIVATE KEY FILE!`, restrict permissions using the following commands in CMD or PowerShell:
  ```cmd
  icacls "D:\Path\To\AWS_Key.pem" /reset
  icacls "D:\Path\To\AWS_Key.pem" /inheritance:r
  icacls "D:\Path\To\AWS_Key.pem" /remove "Authenticated Users" "Users" "Everyone" "SYSTEM" "Administrators"
  icacls "D:\Path\To\AWS_Key.pem" /grant:r "%USERNAME%:R"
  icacls "D:\Path\To\AWS_Key.pem"
  ```
  Only your username should have (R) permission. This ensures your private key is not accessible by other users.
- **Permission denied (publickey)**: Ensure the `.pem` file matches the public key in `~/.ssh/authorized_keys` on the server.

---

## 3_4. Connecting from Windows using PuTTY

### Step-by-Step
1. **Convert `.pem` to `.ppk`**
   - Open PuTTYgen.
   - Click `Load` and select your `.pem` file (set file type to "All Files").
   - Click `Save private key` (no passphrase needed unless you want one).
   - Save as `.ppk`.

2. **Configure PuTTY**
   - Host Name: `ubuntu@<public-ip>`
   - Port: `22`
   - Connection > Data > Auto-login username: `ubuntu`
   - Connection > SSH > Auth: Browse and select your `.ppk` file.
   - Click `Open` to connect.

### Common Issues
- **Server refused our key**: Usually means the `.ppk` does not match the public key in `authorized_keys`, or the wrong username is used.
- **No supported authentication methods available**: Double-check the `.ppk` file and username.

---

## 3_5. Key File Handling: Do's and Don'ts

- **Do**: Keep your `.pem` and `.ppk` files secure and only on your local machine.
- **Do**: Use `.pem` with `ssh` in CMD/PowerShell, and `.ppk` with PuTTY.
- **Don't**: Copy your private key (`.pem` or `.ppk`) to the EC2 instance. This is insecure and unnecessary.
- **Don't**: Try to use a `.ppk` file directly from CMD/PowerShell. The `ssh` command only accepts `.pem` (OpenSSH format), not `.ppk` (PuTTY format).

### Example of Incorrect Usage
```bash
# This will NOT work (wrong format for OpenSSH):
ssh -i "D:\Path\To\AWS_Key.ppk" ubuntu@<public-ip>
```

---

## 3_6: Verifying Key Match
- To ensure your `.pem` matches the public key on the server, run this on your local machine:
  ```bash
  ssh-keygen -y -f D:\Path\To\AWS_Key.pem
  ```
- The output should match the line in `~/.ssh/authorized_keys` on the EC2 instance.

---

## 3_7: Troubleshooting Checklist
- Check username (`ubuntu` for Ubuntu EC2 AMIs).
- Ensure the correct key file is selected.
- Verify security group allows inbound SSH (port 22).
- Confirm the instance is running and reachable.
- If using PuTTY, always use a `.ppk` generated from your `.pem` via PuTTYgen (do not use "Generate" in PuTTYgen for this purpose).

---

## 3_8: Security Reminder
Never share your private key files or copy them to any server. Only the public key should be on the EC2 instance.

---

**For more details, see the [official AWS documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstances.html).**