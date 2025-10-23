# AWS-Cloud-gaming
Flappy bird game in amazon ec2. Making a simple game and running it with AWS Cloud

Flappy Cloud (Vanilla JS)

A tiny Flappy-Bird-style game written in plain HTML/CSS/JS.
Optional: when deployed on AWS EC2, the page shows an Instance Metadata panel populated via IMDSv2 (instance id, type, AZ, region, IPs, etc).

Features

💨 Smooth, lightweight, no frameworks

🖥️ Works anywhere (any static web server)

☁️ Optional EC2 metadata panel (AWS only, server-side injection)

Demo (Local)

Open index.html directly in your browser or run a tiny static server:

# Option A: Python 3
python3 -m http.server 8000
# visit http://localhost:8000

# Option B: Node (npx)
npx serve .

# Option C: BusyBox
busybox httpd -f -p 8000


Note: The game works everywhere. The metadata panel only shows real values on EC2 (or when you inject mock values as described below).

Run in Docker
# Dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html

docker build -t flappy-cloud .
docker run --rm -p 8080:80 flappy-cloud
# visit http://localhost:8080

Deploy on AWS EC2 (User Data)

Use an Amazon Linux AMI and open inbound port 80 in the security group.

#!/bin/bash
yum update -y
yum install -y httpd
systemctl enable --now httpd

# Get IMDSv2 token and metadata
TOKEN=$(curl -sS -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
md(){ curl -sS -H "X-aws-ec2-metadata-token: $TOKEN" \
  "http://169.254.169.254/latest/meta-data/$1"; }

AZ=$(md placement/availability-zone)
REGION="${AZ::-1}"
IID=$(md instance-id)
TYPE=$(md instance-type)
AMI=$(md ami-id)
PRIV=$(md local-ipv4)
PUB=$(md public-ipv4 || echo "N/A")
SG=$(md security-groups || echo "N/A")
MAC=$(md 'network/interfaces/macs/' | head -n1)
SUBNET=$(md "network/interfaces/macs/${MAC}subnet-id" || echo "N/A")
VPC=$(md "network/interfaces/macs/${MAC}vpc-id" || echo "N/A")

# Place your index.html in /var/www/html then inject values
sed -i \
 -e "s|__IID__|$IID|g" \
 -e "s|__TYPE__|$TYPE|g" \
 -e "s|__AMI__|$AMI|g" \
 -e "s|__AZ__|$AZ|g" \
 -e "s|__REGION__|$REGION|g" \
 -e "s|__PRIV__|$PRIV|g" \
 -e "s|__PUB__|$PUB|g" \
 -e "s|__SG__|$SG|g" \
 -e "s|__SUBNET__|$SUBNET|g" \
 -e "s|__VPC__|$VPC|g" \
 /var/www/html/index.html

chown apache:apache /var/www/html/index.html || true
chmod 0644 /var/www/html/index.html
systemctl restart httpd

Local Linux / Non-AWS (Mock Metadata)

If you’re not on EC2, you can hide the metadata panel or inject mock values for screenshots/tests:

# Example mocks
export IID=local-dev-123
export TYPE=dev.tiny
export AMI=n/a
export AZ=local-az-1a
export REGION=local-1
export PRIV=127.0.0.1
export PUB=N/A
export SG=dev-sg
export SUBNET=dev-subnet
export VPC=dev-vpc

# Replace placeholders in index.html
sed -i \
 -e "s|__IID__|$IID|g" \
 -e "s|__TYPE__|$TYPE|g" \
 -e "s|__AMI__|$AMI|g" \
 -e "s|__AZ__|$AZ|g" \
 -e "s|__REGION__|$REGION|g" \
 -e "s|__PRIV__|$PRIV|g" \
 -e "s|__PUB__|$PUB|g" \
 -e "s|__SG__|$SG|g" \
 -e "s|__SUBNET__|$SUBNET|g" \
 -e "s|__VPC__|$VPC|g" \
 index.html


Your index.html should include placeholders like __IID__, __TYPE__, etc. The game itself doesn’t depend on them.

Repo Structure
.
├── index.html          # the game; includes optional metadata panel
├── README.md
└── (optional) Dockerfile / scripts/

Controls

Space / Click – flap

Avoid the pipes, +1 score per gap.

Why AWS vs. plain Linux?

The game is 100% client-side and works anywhere.

The EC2 metadata panel reads from the instance-local IMDSv2 endpoint (169.254.169.254), which exists only on EC2. For non-AWS use, inject mock values or hide the panel.

Security Notes

The page does not fetch IMDS from the browser. Values are injected server-side at boot (user-data script), which avoids exposing IMDS to client requests.

License

MIT
