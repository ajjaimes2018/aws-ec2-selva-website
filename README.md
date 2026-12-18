
# SELVA — AWS EC2 Web Deployment

## Project Overview

SELVA is an emerging premium performance running apparel brand. This project establishes the foundation of its official website while demonstrating hands-on cloud computing and AWS architecture skills.

The objective was to deploy a functional website using Amazon EC2, configure a Linux web server, implement network security controls, and practice cloud cost management.

## Technologies Used

- Amazon EC2
- Amazon EBS
- Amazon VPC
- AWS Security Groups
- AWS Budgets
- Amazon Linux 2023
- Apache HTTP Server
- HTML and CSS
- Git and GitHub

## Architecture

The website was deployed on an EC2 instance within a public subnet in the Ohio AWS Region (us-east-2).

Incoming HTTP requests were permitted through a security group and processed by an Apache web server running on Amazon Linux 2023.
```mermaid
flowchart TD
    U[Website Visitors] -->|HTTP Port 80| IGW

    subgraph AWS["AWS Cloud - Ohio us-east-2"]
        IGW[Internet Gateway]

        subgraph VPC["Default VPC"]
            subgraph SUB["Public Subnet"]
                SG[Security Group]
                EC2["Amazon EC2 - t3.micro"]
                AP[Apache HTTP Server]
                WEB[SELVA Website]
                EBS["Amazon EBS - 8 GiB gp3"]

                SG --> EC2
                EC2 --> AP
                AP --> WEB
                EC2 --- EBS
            end
        end

        IGW --> SG
        BUD[AWS Budgets - Cost Monitoring]
    end
```


## Infrastructure Configuration

| Component | Configuration |
|---|---|
| Region | US East (Ohio) |
| Instance type | t3.micro |
| Operating system | Amazon Linux 2023 |
| Storage | 8 GiB gp3 EBS |
| Web server | Apache HTTP Server |
| HTTP port | 80 |
| SSH port | 22 |
| Network | Default VPC |
| Cost monitoring | AWS Zero Spend Budget |

## Implementation

1. Configured AWS budget monitoring.
2. Provisioned an EC2 instance.
3. Configured network security rules.
4. Connected to the Linux instance.
5. Installed and configured Apache.
6. Developed the SELVA landing page.
7. Tested public website accessibility.
8. Documented the deployment.
9. Terminated the instance and verified resource cleanup.

## Linux Commands

```bash
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
sudo nano /var/www/html/index.html
```

## Security and Cost Management

- Configured security group rules for network access.
- Used SSH-based instance administration.
- Configured AWS budget alerts.
- Terminated unused compute resources.
- Verified EBS volumes, Elastic IPs, and snapshots after termination.

## Troubleshooting

During deployment, the website initially failed to load because the browser attempted an HTTPS connection while the server was configured for HTTP.

The issue was resolved by accessing the website through HTTP. A future production deployment will implement HTTPS and SSL/TLS certificates.

## Project Screenshots

### SELVA Website

![SELVA Website](screenshots/01-selva-website.png)

### EC2 Instance

![EC2 Instance](screenshots/02-ec2-instance-running.png)

### Security Group Configuration

![Security Group](screenshots/03-security-group-rules.png)

### Apache Server Status

![Apache Status](screenshots/04-apache-server-statues.png)

### AWS Budget

![AWS Budget](screenshots/05-aws-budget.png)

## Skills Demonstrated

- Cloud infrastructure provisioning
- Linux system administration
- Cloud networking
- Web server configuration
- Security group management
- Technical troubleshooting
- Cloud cost optimization
- Technical documentation

## Future Improvements

- Amazon S3 static website hosting
- Amazon CloudFront
- Amazon Route 53 custom domain
- HTTPS and AWS Certificate Manager
- Infrastructure as Code using Terraform
- Automated deployment pipelines
- Product catalog and e-commerce functionality

## Project Status

Initial deployment successfully completed in a learning environment. The EC2 instance was terminated after testing to avoid unnecessary resource consumption.

The website source code is preserved for continued SELVA development.

## Author

Abel Jaimes

Cloud Computing | AWS Solutions Architecture | Computer Science

