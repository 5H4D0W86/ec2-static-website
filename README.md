# EC2 Static Website Deployment (One‑Day Project)

Launch an EC2 instance and host a simple HTML page using Apache. This project demonstrates EC2 provisioning, SSH, security groups, and basic web hosting.

---

## Architecture (Simple)

* Internet → Security Group (HTTP 80) → EC2 (Amazon Linux 2023 + Apache)
* SSH (22) restricted to your IP only

---

## Prerequisites

* AWS account with a user that can create EC2, key pairs, and security groups
* Local SSH client (Terminal on macOS, PowerShell on Windows)
* Region: choose one (e.g., us‑west‑2). Keep it consistent.
* Estimated cost: a few cents on t2.micro/t3.micro for <24h (terminate when done)

---

## Step‑by‑Step

### 1) Create a Security Group (SG)

Console path: EC2 → Network & Security → Security Groups → Create security group

* Name: `ec2-static-web-sg`
* Inbound rules:

  * HTTP, TCP 80, Source: `0.0.0.0/0`
  * SSH, TCP 22, Source: `Your IP` (recommended) or `0.0.0.0/0` (not recommended)
* Outbound: allow all (default)

### 2) Create/Use a Key Pair

Console path: EC2 → Network & Security → Key Pairs → Create key pair

* Name: `ec2-static-web-key` (PEM)
* Download and store the `.pem` file securely

### 3) Launch the EC2 Instance

Console path: EC2 → Instances → Launch instances

* Name: `ec2-static-website`
* AMI: Amazon Linux 2023 (x86_64)
* Instance type: t2.micro or t3.micro (free‑tier eligible)
* Key pair: `ec2-static-web-key`
* Network: default VPC, any public subnet
* Auto‑assign public IP: Enabled
* Security group: `ec2-static-web-sg`
* **User data** (bootstraps Apache + sample page):

```bash
#!/bin/bash
set -eux
sudo dnf -y update
sudo dnf -y install httpd
sudo systemctl enable httpd
sudo systemctl start httpd
sudo bash -c 'cat > /var/www/html/index.html <<"EOF"\n<!doctype html>\n<html>\n<head><meta charset="utf-8"><title>EC2 Static Site</title></head>\n<body style="font-family: system-ui; margin:40px;">\n  <h1>✓ Deployed on EC2</h1>\n  <p>Owner: Jared M. Rollins</p>\n  <p>Web server: Apache on Amazon Linux 2023</p>\n</body>\n</html>\nEOF'
```

Launch the instance and wait until **Status checks = 2/2**.

### 4) Verify the Site

* From the instance list, copy the **Public IPv4 address** (e.g., `203.0.113.10`)
* Visit `http://<PUBLIC_IP>` in your browser
* You should see the sample page

### 5) Optional: SSH In

On macOS/Linux:

```bash
chmod 400 ~/Downloads/ec2-static-web-key.pem
ssh -i ~/Downloads/ec2-static-web-key.pem ec2-user@<PUBLIC_IP>
```

On Windows (PowerShell with OpenSSH):

```powershell
ssh -i C:\Users\<you>\Downloads\ec2-static-web-key.pem ec2-user@<PUBLIC_IP>
```

Edit the page (if desired):

```bash
sudo bash -c 'echo "<h1>Hello from EC2</h1>" > /var/www/html/index.html'
```

### 6) Take a Screenshot

* Show the web page with the public IP visible in the address bar
* Save to repo as: `screenshots/site.png` (create the folder)

### 7) Cleanup (avoid charges)

* Terminate the instance (EC2 → Instances → Instance state → Terminate)
* Delete the security group and key pair if no longer needed

---

## Example Security Group Configuration

**Inbound**

* Type: HTTP | Protocol: TCP | Port: 80 | Source: 0.0.0.0/0
* Type: SSH  | Protocol: TCP | Port: 22 | Source: your public IP (e.g., 73.158.x.x/32)

**Outbound**

* All traffic: allowed (default)

JSON example (for documentation):

```json
{
  "GroupName": "ec2-static-web-sg",
  "Description": "Allow HTTP from anywhere and SSH from my IP",
  "IpPermissions": [
    {"IpProtocol": "tcp", "FromPort": 80, "ToPort": 80, "IpRanges": [{"CidrIp": "0.0.0.0/0"}]},
    {"IpProtocol": "tcp", "FromPort": 22, "ToPort": 22, "IpRanges": [{"CidrIp": "73.158.0.0/32"}]}
  ]
}
```

---

## Troubleshooting

* **Site not loading**: SG must allow inbound 80; instance must have a public IP.
* **Connection refused**: Ensure Apache is running: `sudo systemctl status httpd`.
* **Timeout**: Confirm subnet route to Internet Gateway and NACL allows return traffic.
* **SSH denied**: Key perms `chmod 400`, username `ec2-user`, source IP allowed in SG.

---

## Repository Structure

```
EC2-Static-Website/
├─ README.md
├─ screenshots/
│  └─ site.png
└─ infra/
   └─ sg-example.json
```

---

## What You Learned

* Provisioning compute with EC2
* Network access control with security groups
* Bootstrapping via User Data
* Verifying and hardening basic web hosting

---

## Project Recap (Fill after completion)

**What we did**: Launched EC2, configured SG, installed Apache with user data, verified site, documented and cleaned up.

**Key terms**: EC2, AMI, key pair, security group, inbound/outbound rules, user data, public IP, Apache, HTTP.

**Challenges & resolutions**:

* No page loading → opened port 80 in SG.
* SSH issues → fixed key permissions and source IP.
* No Internet route → verified public subnet and IGW route.

Add your notes here with any unique issues and fixes you encountered.
