# AWS-Projects
## Purpose of the Project - Launching a webpage on EC2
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
## Part D - Access EC2 via https
