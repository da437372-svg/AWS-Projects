# AWS Web Server Project

## Purpose of the Project - This repository details the process of spinning up an EC2 instance on AWS, configuring secure network access, and deploying a standard Apache web server via the CLI
## Reference Architecture
<img width="434" height="420" alt="Screenshot 2026-07-19 212202" src="https://github.com/user-attachments/assets/40231028-e6fa-40d9-b90c-6dae5bde168d" />

## Part A - Create Security Groups
### 🔒 Security Group Configuration

To access and interact with the web server you will build, ensure your security group rules are configured with the following inbound traffic permissions:

*   **HTTP (Port 80):** Set to **Anywhere (0.0.0.0/0)** so the public can access your website.
*   **HTTPS (Port 443):** Set to **Anywhere (0.0.0.0/0)** for secure, encrypted web traffic.
*   **SSH (Port 22):** Strictly restricted to **My IP** to ensure only you can securely connect to the command line and manage the server.

## Part B - Create an instance of EC2
## 🌐 How to Connect to Your EC2 Instance

Once your EC2 instance is launched, open your local terminal (or PowerShell) and follow these steps to securely connect via SSH:
<Sequence>
{/* Reason: Order is critical here. If they try to SSH before changing the key permissions (chmod), Linux will reject the connection for security reasons. */}
  <Step title="Navigate to your private key" subtitle="Step 1">
    Use the `cd` command to go to the folder where your private key file (`.pem`) was downloaded (usually your Downloads folder).
    ```bash
    cd ~/Downloads
    ```
  </Step>
  <Step title="Restrict key file permissions" subtitle="Step 2 (Mac/Linux only)">
    Linux requires your private key to be locked down before you can use it. Run this command to protect your key:
    ```bash
    chmod 400 your-key-name.pem
    ```
  </Step>
  <Step title="Connect via SSH" subtitle="Step 3">
    Run the SSH command using your key, the default username for your OS (e.g., `ec2-user` for Amazon Linux, `ubuntu` for Ubuntu), and your instance's Public IP.
    ```bash
    ssh -i "your-key-name.pem" ec2-user@your-instance-public-ip
    ```
  </Step>
</Sequence>

> 💡 **Pro Tip for Readers:** You can find your instance's **Public IP** right on your AWS EC2 Dashboard under the "Instances" tab. Common default usernames include `ec2-user` (Amazon Linux/RHEL), `ubuntu` (Ubuntu), or `rocky` (Rocky Linux).

## Part C - Access EC2 via CLI
## 🖥️ Connecting to the EC2 Instance via CLI

To configure your web server, you need to establish a secure remote connection from your local computer's terminal to the EC2 instance using **SSH (Secure Shell)**. 

### Prerequisites
Before running the commands below, make sure you have:
1. The **private key file** (`.pem`) downloaded during your EC2 instance creation.
2. The **Public IPv4 address** of your instance (found on your AWS EC2 dashboard).

### Step-by-Step Connection Guide

<Sequence>
{/* Reason: Order is critical. Changing file permissions (chmod) must happen before initiating the SSH handshake, otherwise the connection will be blocked for security reasons. */}
  <Step title="Open your terminal and locate your key" subtitle="Step 1">
    Open your local terminal (or PowerShell on Windows) and change directories (`cd`) to the folder where your `.pem` key file is saved.
    ```bash
    cd ~/Downloads
    ```
  </Step>
  <Step title="Secure your private key permissions" subtitle="Step 2">
    For security reasons, SSH will refuse to connect if your private key file is too openly accessible. Run this command to restrict its permissions so only you can read it:
    ```bash
    chmod 400 your-key-name.pem
    ```
    *(Note: Windows users using standard PowerShell can generally skip this permission step).*
  </Step>
  <Step title="Execute the SSH connection command" subtitle="Step 3">
    Connect to your instance by combining your key file, the operating system's default admin username, and your instance's public IP address:
    ```bash
    ssh -i "your-key-name.pem" ec2-user@your-instance-public-ip
    ```
  </Step>
</Sequence>

### 🔍 Quick Reference: Default Usernames
Depending on the Amazon Machine Image (AMI) you chose when launching your instance, your default login username will vary:
*   **Amazon Linux 2023 / RHEL:** `ec2-user`
*   **Ubuntu:** `ubuntu`
*   **Rocky Linux:** `rocky`
*   **CentOS:** `centos`

Once connected, your terminal prompt will change to show the internal IP of the EC2 instance, indicating you are successfully logged in and ready to begin installing Apache!

## Part D- Install apache in your EC2
## 🚀 Quick Start: Deploying a Basic Apache Web Server

This script automates the installation, configuration, and verification of an Apache HTTP web server on RHEL-based Linux distributions (like Red Hat, Fedora, or Rocky Linux).

```bash
# 1. Update system packages and install Apache (httpd) + wget downloader
sudo dnf update -y
sudo dnf install -y httpd wget

# 2. Start the web server immediately and set it to launch automatically on system boot
sudo systemctl start httpd
sudo systemctl enable httpd

# 3. Verify that the server is running and successfully configured to auto-start
sudo systemctl status httpd --no-pager
sudo systemctl is-enabled httpd

# 4. Create a basic 'Hello World' home page in Apache's default web directory
echo '<h1>Hello World</h1>' | sudo tee /var/www/html/index.html

# 5. Confirm the server is actively listening for web traffic on the standard HTTP port (80)
sudo ss -ltnp | grep ':80'
```
##Part E- Open the webpage from a local browser
## 🌐 Viewing Your Webpage in a Local Browser

Once you have successfully started Apache and created the `index.html` file, you can view your live "Hello World" webpage from any web browser on your local computer.

### Step-by-Step Instructions

1. **Copy your Public IP:** Go to your AWS EC2 Dashboard, locate your running instance, and copy its **Public IPv4 address**.
2. **Open your browser:** Open Google Chrome, Mozilla Firefox, or any browser of your choice.
3. **Navigate to the site:** Paste the IP address into the browser's address bar and hit `Enter`. 
   
   Your URL should look like this:
   `http://<YOUR_EC2_PUBLIC_IP>`

---

### Part F - ⚠️ Troubleshooting: If the page won't load...

If your browser times out or throws an error, double-check these two common issues:
* **Check the URL Protocol:** Ensure the URL starts with `http://` and **not** `https://`. Since we haven't configured an SSL certificate yet, an automatic redirect to `https` will cause a connection failure.
* **Check Security Groups:** Ensure your EC2 Instance's Inbound Security Group rules explicitly allow **HTTP traffic on Port 80** from anywhere (`0.0.0.0/0`).

## Part G- 🛑 Final Step: Clean Up Resources

To avoid incurring unexpected charges on your AWS account, make sure to terminate your EC2 instance once you have completed this exercise.

### How to Terminate Your Instance:
1. Open the **AWS Management Console** and navigate to the **EC2 Dashboard**.
2. Click on **Instances (running)** in the left-hand menu.
3. Select the checkbox next to the EC2 instance you built for this exercise.
4. Click on the **Instance state** dropdown menu at the top.
5. Select **Terminate instance** and click **Terminate** when prompted to confirm.

> ⚠️ **Warning:** Terminating an instance will permanently delete it and wipe any data stored on its temporary volumes. Ensure you are finished with the exercise before proceeding!




