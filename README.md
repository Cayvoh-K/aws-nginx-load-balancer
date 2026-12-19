# AWS EC2 Nginx Load Balancer with Custom Domain & HTTPS

## Project Overview

This project demonstrates how to deploy and configure an Nginx reverse proxy and load balancer on AWS EC2, distributing incoming HTTP/HTTPS traffic across two backend web servers.

The implementation includes custom domain configuration using Spaceship, Elastic IP association, DNS management, Nginx reverse proxy configuration, and SSL/TLS certificate provisioning using Let's Encrypt and Certbot.

The goal was to build a practical, publicly accessible web infrastructure setup that demonstrates core cloud infrastructure, networking, server administration, and security concepts.

## Architecture

**Request flow:**

Browser → Custom Domain → AWS Elastic IP → Nginx Load Balancer → Web1 / Web2

### Infrastructure Components

| Component | Purpose |
|---|---|
| AWS EC2 | Hosts the load balancer and backend servers |
| Nginx | Reverse proxy and load balancer |
| Apache | Serves content from backend servers |
| Spaceship | Domain registration and DNS management |
| Elastic IP | Provides a stable public IPv4 address |
| Let's Encrypt | Provides free SSL/TLS certificates |
| Certbot | Automates certificate issuance and renewal |

## Architecture Diagram

```text
                    Internet
                        |
                        |
              aws-lb.niatechai.com
                        |
                   DNS (A Record)
                        |
                   Elastic IP
                        |
                AWS EC2 Instance
                  Nginx Load Balancer
                        |
                  Reverse Proxy
                        |
                Upstream: myproject
                   /          \
                  /            \
             Web1 Server     Web2 Server
              Apache          Apache
                |               |
          Hello from Web1  Hello from Web2
```

## Implementation Steps

### 1. Provisioning AWS EC2 Instances

Provisioned three EC2 instances:

- Nginx LB – Hosts the Nginx reverse proxy and load balancer.
- Web1 – First backend web server.
- Web2 – Second backend web server.

Ubuntu was used as the operating system.

The backend servers were configured to serve simple HTML pages to verify traffic distribution.

<img width="1277" height="262" alt="Screen Shot 2026-12-16 at 20 12 47" src="https://github.com/user-attachments/assets/c2878924-4378-4db9-95ad-c3a6e043295e" />


### 2. Configuring Backend Web Servers

Installed and configured Apache on both backend instances.

**Web1 test page:**

```html
<h1>Hello from Web1</h1>
```

**Web2 test page:**

```html
<h1>Hello from Web2</h1>
```

Verified connectivity from the Nginx server using:

```bash
curl http://Web1
curl http://Web2
```
<img width="1235" height="262" alt="Screen Shot 2026-12-16 at 20 48 42" src="https://github.com/user-attachments/assets/afc21e15-e690-494c-96ea-4d01b28371a9" />

### 3. Configuring Nginx as a Load Balancer

Installed Nginx on the load balancer instance and configured an upstream group containing both backend servers.

```nginx
upstream myproject {
    server Web1 weight=5;
    server Web2 weight=5;
}

server {
    listen 80;
    server_name aws-lb.niatechai.com;

    location / {
        proxy_pass http://myproject;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The two backend servers were assigned equal weights, allowing Nginx to distribute requests between them.

Validated the configuration:

```bash
sudo nginx -t
```

Reloaded Nginx:

```bash
sudo systemctl reload nginx
```
<img width="1241" height="283" alt="Screen Shot 2026-12-16 at 20 21 42" src="https://github.com/user-attachments/assets/2a834966-3683-4337-be32-f82abe7de6ca" />

### 4. Configuring an Elastic IP

Allocated an Elastic IP through AWS EC2 and associated it with the Nginx load balancer instance.

This ensured the load balancer retained a stable public IPv4 address.

<img width="1280" height="223" alt="Screen Shot 2026-12-18 at 21 19 59" src="https://github.com/user-attachments/assets/65fd6f98-3862-4a48-8d1d-81b3c03d6497" />


### 5. Domain and DNS Configuration

Used an existing domain registered through Spaceship:

`niatechai.com`

Created a dedicated subdomain:

`aws-lb.niatechai.com`

Added an A record in Spaceship DNS pointing the subdomain to the AWS Elastic IP.

Verified DNS resolution:

```bash
dig +short aws-lb.niatechai.com
```

Tested HTTP connectivity:

```bash
curl -I http://aws-lb.niatechai.com
```
<img width="1270" height="451" alt="Screen Shot 2026-12-17 at 10 00 03" src="https://github.com/user-attachments/assets/30f7f92f-7697-4bf0-a7fd-bc33e3e0b90b" />

### 6. Configuring SSL/TLS with Let's Encrypt

Installed Certbot using Snap and the Nginx plugin.

```bash
sudo snap install --classic certbot

sudo ln -sf /snap/bin/certbot /usr/bin/certbot
```

Requested and installed the SSL certificate:

```bash
sudo certbot --nginx
```

Configured HTTPS for:

`aws-lb.niatechai.com`

Enabled HTTP-to-HTTPS redirection through Certbot.

Verified HTTPS connectivity:

```bash
curl -I https://aws-lb.niatechai.com
```
<img width="1264" height="791" alt="Screen Shot 2026-12-17 at 09 46 55" src="https://github.com/user-attachments/assets/9ae27985-3b6f-4903-99e5-f2c3ad259184" />

<img width="1276" height="499" alt="Screen Shot 2026-12-17 at 10 03 27" src="https://github.com/user-attachments/assets/e914c9eb-4e13-4efe-868f-eeb1430108fb" />


### 7. Certificate Renewal Verification

Checked the installed certificate:

```bash
sudo certbot certificates
```

Tested automatic renewal:

```bash
sudo certbot renew --dry-run
```
<img width="1260" height="248" alt="Screen Shot 2026-12-17 at 09 53 35" src="https://github.com/user-attachments/assets/0bc1cb6c-0700-4296-b93f-05a1f45e68c9" />

## Security Configuration

The following security group rules were configured:

**Nginx Load Balancer**

| Protocol | Port | Source |
|---|---:|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |

**Backend Web Servers**

| Protocol | Port | Source |
|---|---:|---|
| HTTP | 80 | Nginx Load Balancer Security Group |
| SSH | 22 | Restricted administrative access |

Backend servers communicate with the load balancer over private networking.

## Testing and Validation

The following checks were performed:

- Verified connectivity between the Nginx server and both backend servers.
- Verified DNS resolution of the custom domain.
- Confirmed that the domain successfully reached the Nginx load balancer.
- Confirmed successful HTTP responses.
- Verified HTTPS connectivity.
- Tested certificate renewal using Certbot's dry-run functionality.
- Verified that HTTP requests redirect to HTTPS.

## Key Learnings

Through this project, I gained practical experience in:

- Provisioning and managing AWS EC2 infrastructure.
- Configuring Nginx as a reverse proxy and load balancer.
- Deploying Apache backend web servers.
- Configuring DNS records and custom domains.
- Associating Elastic IP addresses with EC2 instances.
- Implementing HTTPS using Let's Encrypt and Certbot.
- Managing Linux services and troubleshooting Nginx configurations.
- Understanding security group rules and private backend communication.

## Author

**Moses Karigii**

Cloud & AI Solutions | Cloud Infrastructure | DevOps

- GitHub: [https://github.com/Cayvoh-K](url)
- LinkedIn: [https://linkedin.com/in/moseskarigii](url)

---
