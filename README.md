# ☁️ AWS EC2 Web Server Lab

## Objective
Deploy and configure a web server on AWS EC2 with proper security group configuration.

## Environment
- **Cloud Provider:** AWS Free Tier
- **Instance:** t3.micro — Amazon Linux 2023
- **Region:** us-east-1 (N. Virginia)
- **Public IP:** `<EC2_PUBLIC_IP>` *(redacted)*

## Steps Performed

### 1. EC2 Instance Launch
- AMI: Amazon Linux 2023 (Free Tier eligible)
- Instance type: t3.micro
- Key pair authentication configured (RSA `.pem`)

### 2. Security Group Configuration
- Port 22 (SSH) — Remote access *(recommended: restrict source to your own IP `/32`)*
- Port 80 (HTTP) — Web traffic

### 3. Apache Web Server
```bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
```

### 4. Verification
- Apache status: `active (running)`
- Web server accessible via public IP

## Key Findings
| Service | Port | Status |
| :--- | :--- | :--- |
| SSH | 22 | Open |
| HTTP | 80 | Open |
| Apache | - | Active |

## Skills Demonstrated
`AWS EC2` `Cloud Computing` `Linux` `Apache` `Security Groups` `SSH` `Infrastructure`
