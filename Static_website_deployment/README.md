# Method 1: S3 + CloudFront + OAC + ACM + Route 53

## 1. Overview

This method is used to host a static website on AWS with HTTPS security, private storage and global content delivery.

It is suitable for company websites, coaching centre websites, portfolio websites, landing pages and React-based static websites.

## 2. Architecture

User → Route 53 → CloudFront → OAC → Private S3 Bucket

ACM provides the HTTPS certificate for CloudFront.

## 3. AWS Resources and Their Uses

**1. Amazon S3**
- Stores website files such as HTML, CSS, JavaScript, images and other static assets.

**2. Amazon CloudFront**
- Delivers website content to users through its global CDN and caches frequently accessed files to improve loading speed.

**3. Origin Access Control (OAC)**
- Keeps the S3 bucket private and allows authorised CloudFront access to website files.

**4. AWS Certificate Manager (ACM)**
- Provides an SSL/TLS certificate to enable secure HTTPS access to the website.

**5. Amazon Route 53**
- Manages DNS records and connects the custom domain to the CloudFront distribution.

**6. Custom Domain**
- Provides a professional website address, such as www.palakacademy.in, instead of a default AWS URL.

## 4. Cost Breakdown

Assumptions:
- Website storage: 1 GB
- Duration: 24 hours / 30 days
- Region: Mumbai (ap-south-1)
- Low website traffic
- Prices are indicative and in USD.

| AWS Resource | Estimated 24-Hour Cost | Estimated Monthly Cost |
|---|---:|---:|
| S3 Storage (1 GB) | $0.00083 | $0.025 |
| CloudFront | $0* | $0* |
| OAC | $0 | $0 |
| ACM Public Certificate | $0 | $0 |
| Route 53 Hosted Zone | $0.0167 | $0.50 |
| Custom Domain | Depends on domain | Annual renewal charges |

*CloudFront cost is assumed to be zero under its Free flat-rate plan, within the included monthly limits of 100 GB data transfer and 1 million requests. Other pricing options are available.*

**Additional Charges:**
- S3 requests (PUT, GET) depend on usage.
- Data transfer and CloudFront usage may incur charges depending on the selected pricing plan and usage.
- Domain registration and renewal charges are separate.
- Taxes may apply.

## 5. Cost Optimization

**1. Enable CloudFront Caching**
- Cache frequently accessed website files.
- Reduces repeated requests to S3.
- Improves website loading speed and reduces origin requests.

**2. Compress Images**
- Use WebP format and optimise image sizes.
- Reduces storage usage and data transfer.

**3. Remove Unused Files**
- Delete old builds, duplicate images and unnecessary assets.
- Reduces S3 storage consumption.

**4. Configure Cache TTL**
- Set suitable cache duration for static files.
- Reduces repeated requests to the S3 origin.
- Very low TTL can increase origin requests.

**5. Use AWS Budgets**
- Set monthly cost alerts.
- Helps identify unexpected increases in AWS spending.

**6. Avoid Unnecessary CloudFront Invalidations**
- Use versioned filenames when updating CSS and JavaScript files.
- Reduces unnecessary cache invalidation requests.

## 6. Impact of Cost Optimization

- Lower S3 storage consumption reduces storage charges.
- Better caching reduces repeated origin requests.
- Image compression reduces bandwidth usage.
- Removing unused resources reduces unnecessary expenses.
- Appropriate cache settings improve website performance.

**Important:** Do not delete required website files or reduce cache duration blindly. Incorrect changes can break the website or increase origin requests.

## 7. Suitable Website Types

This architecture is suitable for:

- Coaching centre websites.
- Company and business websites.
- Personal portfolio websites.
- Educational institution websites.
- Product landing pages.
- Static React, Angular and Vue websites.
- Informational websites that do not require a dedicated backend.

## 8. Conclusion

S3 + CloudFront + OAC + ACM + Route 53 is a secure and scalable architecture for hosting static websites on AWS.

It provides private file storage, HTTPS security, custom domain support and global content delivery without requiring an EC2 server.

It is a cost-effective option for websites that mainly display static content.

---

# Method 2: Static Website Deployment Using AWS Amplify Hosting

## 1. Introduction

AWS Amplify Hosting is a managed AWS service used to build, deploy and host static websites and frontend applications.

It connects with GitHub and automatically builds and deploys the website whenever new code is pushed to the connected repository.

AWS manages the hosting infrastructure, build environment, CDN and HTTPS certificate.

## 2. Architecture

```text
             Developer
                 |
                 v
             GitHub Repo
                 |
                 v
            AWS Amplify
                 |
                 v
          Build Environment
            (4 vCPU, 8 GB)
                 |
                 v
            Build Process
          (Install + Build)
                 |
                 v
           Amplify Hosting
                 |
                 v
             CDN
                 |
                 v
             End Users
                 |
                 v
          Static Website
```

Custom Domain Architecture:

```text
          User Browser
                |
                v
       www.example.com
                |
                v
            Route 53
                |
                v
         AWS Amplify CDN
                |
                v
          Website Content
```

## 3. Components and Their Responsibilities

1. **GitHub:** Stores the website source code and provides code updates to Amplify.

2. **AWS Amplify:** Manages the website build, deployment and hosting process.

3. **Build Compute:** Provides CPU and RAM required to build the website.

4. **Build Storage:** Provides temporary disk space for dependencies and build files.

5. **Hosting Storage:** Stores the final website files for delivery to users.

6. **CDN:** Delivers website content to users through AWS global edge locations.

7. **Data Transfer:** Measures the amount of website data delivered to users.

8. **ACM:** Provides the SSL/TLS certificate required for HTTPS.

9. **Route 53 (Optional):** Connects a custom domain to the Amplify-hosted website.

## 4. Configuration Steps

**Step 1: Create a GitHub Repository**

- Create a GitHub account.
- Create a new repository.
- Upload your website files (HTML, CSS, JavaScript and images).

**Step 2: Open AWS Amplify**

- Login to AWS Management Console.
- Search for AWS Amplify.
- Open Amplify Hosting.
- Select Create New App.

**Step 3: Connect GitHub**

- Select GitHub as the source provider.
- Authorize AWS Amplify.
- Select your repository.
- Select the branch you want to deploy.

**Step 4: Configure Build Settings**

- Amplify detects the framework and build settings.
- Review the build configuration.
- For a simple HTML website, configure the correct output directory containing the website files.
- Save and deploy.

**Step 5: Build and Deployment**

- Amplify downloads the source code.
- Installs dependencies if required.
- Builds the website.
- Publishes the final files to hosting.

**Step 6: Access the Website**

- Amplify provides a default website URL.
- Open the URL in your browser.
- Verify that the website is working.

**Step 7: Connect a Custom Domain (Optional)**

- Open Domain Management in Amplify.
- Add your registered domain.
- Follow the DNS configuration instructions.
- Amplify provisions the HTTPS certificate through ACM.

## 5. Working Flow

1. Developer creates or updates website code.
2. Code is pushed to GitHub.
3. Amplify detects the code changes.
4. Build Compute processes the code.
5. Build Storage holds temporary build files.
6. Final website files are generated.
7. Hosting Storage stores the deployed website files.
8. CDN delivers the website content to users.
9. Users access the website through the Amplify URL or custom domain.

## 6. Cost Breakdown

The following prices are based on AWS Amplify's traditional pay-as-you-go Hosting pricing model.

| Component | Specification / Usage | Cost |
|---|---|---:|
| Build Compute - Standard | 4 vCPU, 8 GB RAM | $0.01/minute |
| Build Storage | 128 GB temporary disk | Included |
| Hosting Storage | Final website files | $0.023/GB/month |
| Data Transfer | Website data delivered to users | $0.15/GB |
| CDN | Included with Amplify Hosting | No separate charge |
| SSL Certificate | HTTPS certificate through ACM | Free |
| GitHub | Source code repository | Free plan available |
| Route 53 | Hosted zone (optional) | $0.50/month |
| Custom Domain | Domain registration | Depends on domain |
| EC2 | Not required | $0 |
| EBS | Not required | $0 |
| Load Balancer | Not required | $0 |
| NAT Gateway | Not required | $0 |

**Important:**

- Build Compute is charged according to build minutes.
- Build Storage is temporary disk space included with the build instance.
- Hosting Storage is charged according to deployed website data stored on the CDN.
- Data Transfer is charged according to the amount of data delivered to users.
- No separate EC2 or S3 bucket needs to be created for normal Amplify Hosting.

## 7. Monthly Cost Calculation

Assumptions:

- Website size: 100 MB.
- Build duration: 5 minutes.
- Deployments: 4 per month.
- Monthly data transfer: 10 GB.
- Standard build instance.
- One Route 53 hosted zone.

| Component | Calculation | Monthly Cost |
|---|---|---:|
| Build Compute | 5 × 4 × $0.01 | $0.20 |
| Hosting Storage | 0.4 GB × $0.023 | $0.0092 |
| Data Transfer | 10 GB × $0.15 | $1.50 |
| Route 53 | 1 hosted zone | $0.50 |
| SSL Certificate | Free | $0 |
| CDN | Included | $0 |

**Total without Route 53: $1.71/month**

**Total with Route 53: $2.21/month**

Approximately ₹190 per month, assuming $1 = ₹86.

Domain registration and applicable taxes are additional.

Note: The storage estimate assumes 100 MB of deployed website data for each of four deployments, following AWS's illustrative storage calculation. Actual usage can vary.

## 8. Free Tier Benefits

Eligible accounts may receive the following Amplify Hosting allowances for the first 12 months:

- 1,000 build minutes per month.
- 5 GB hosting storage per month.
- 15 GB data transfer per month.

For the example above:

- Build usage: 20 minutes.
- Hosting storage: Approximately 0.4 GB.
- Data transfer: 10 GB.

All three are within the stated allowances.

Therefore, eligible accounts can have $0 Amplify Hosting charges for this example while remaining within these limits.

Route 53 and domain registration are separate charges.

## 9. Cost Optimization

1. **Use Standard Build Compute:** Avoid Large or XLarge instances for simple static websites.

2. **Reduce Unnecessary Builds:** Deploy only when website code changes. This reduces build-minute usage.

3. **Compress Images:** Use WebP images and reduce image sizes to lower storage and data transfer.

4. **Optimize Website Files:** Minify CSS and JavaScript to reduce the total website size.

5. **Use CDN Caching:** Configure suitable caching to improve delivery performance.

6. **Monitor Data Transfer:** Track website traffic to avoid unexpected usage increases.

7. **Avoid Unnecessary Services:** Do not create EC2, RDS, NAT Gateway or Load Balancer resources for a simple static website.

8. **Set AWS Budget Alerts:** Configure billing alerts to monitor AWS spending.

## 10. Suitable Use Cases

- Coaching Centre Websites.
- College and School Websites.
- Company Websites.
- Portfolio Websites.
- Landing Pages.
- Static React, Angular and Vue Applications.

## 11. Conclusion

AWS Amplify Hosting provides a managed solution for deploying static websites without managing servers or infrastructure manually.

It simplifies the deployment process through GitHub integration, automatic builds, hosting, CDN delivery and HTTPS support.

For a small static website, it can be operated with very low hosting costs, especially when usage remains within eligible free allowances.

---

# Cost-Optimized Static Website Deployment Using AWS EC2 and Nginx

## 1. Introduction

This document explains how to deploy a static coaching-centre website on AWS using an EC2 instance and Nginx web server.

The objective is to host the website with minimum infrastructure cost while maintaining good performance, security and reliability.

To optimize expenses, this architecture uses an AWS Graviton-based EC2 instance, smaller EBS storage and only the essential networking components.

The website contains static files such as HTML, CSS, JavaScript and images. Therefore, a separate database, load balancer or NAT Gateway is not required.

## 2. Architecture

### Recommended Architecture

Developer  
↓  
Website Files (HTML, CSS, JavaScript, Images)  
↓  
AWS VPC  
↓  
Public Subnet  
↓  
EC2 Instance (Ubuntu 24.04 ARM64)  
↓  
Nginx Web Server  
↓  
Internet  
↓  
End Users  
↓  
Coaching Centre Website

### Custom Domain and HTTPS Architecture

User Browser  
↓  
Custom Domain  
↓  
DNS Provider (Route 53 / Existing DNS Provider)  
↓  
EC2 Public IPv4 Address  
↓  
Security Group  
↓  
Nginx Web Server  
↓  
Website Content (HTTPS)

## 3. Components Required

| Component | Purpose |
|---|---|
| Amazon EC2 | Provides the virtual machine to host the website. |
| AWS Graviton2 | Provides cost-efficient ARM-based computing. |
| Ubuntu 24.04 ARM64 | Operating system for the EC2 instance. |
| Nginx | Serves website files to visitors. |
| Amazon EBS | Provides persistent disk storage. |
| Amazon VPC | Provides the networking environment. |
| Public Subnet | Allows the EC2 instance to communicate with the internet. |
| Internet Gateway | Provides internet connectivity to the public subnet. |
| Security Group | Controls incoming and outgoing network traffic. |
| Public IPv4 | Allows users to access the EC2 instance. |
| DNS Provider | Maps the custom domain to the EC2 public IP. |
| Let's Encrypt | Provides a free SSL/TLS certificate. |
| Certbot | Automates SSL certificate installation and renewal. |
| Amazon CloudWatch | Provides basic instance monitoring. |

## 4. Cost-Optimized Infrastructure Configuration

The following configuration is proposed for a small, low-traffic static website.

| Configuration | Recommended Selection |
|---|---|
| AWS Region | Asia Pacific (Mumbai) – ap-south-1 |
| Instance Family | T4g |
| Instance Type | t4g.micro |
| Processor | AWS Graviton2 |
| vCPU | 2 |
| RAM | 1 GiB |
| Operating System | Ubuntu 24.04 ARM64 |
| Storage Type | General Purpose SSD (gp3) |
| EBS Storage | 10 GB |
| Web Server | Nginx |
| Network | One VPC and one Public Subnet |
| Public IP | One Public IPv4 |
| Security | Security Group |
| SSL | Let's Encrypt |
| DNS | Existing DNS provider or Route 53 |
| Purchasing Option | On-Demand |

**Why t4g.micro?**

- Uses AWS Graviton2 processors.
- Provides 2 vCPUs and 1 GiB memory.
- Has a lower On-Demand price than comparable x86 options in the selected region.
- Suitable for testing and potentially low-traffic static websites.

**Important:** t4g.micro has only 1 GiB RAM. Its suitability must be validated through memory, CPU and load testing. If resource usage becomes high, consider upgrading to t4g.small with 2 GiB RAM.

The selected Ubuntu image must support ARM64 architecture.

## 5. Step-by-Step Configuration

### Step 1: Create an AWS VPC

Create a VPC to provide the networking environment.

Configuration:

- Create one VPC.
- Create one public subnet.
- Create one Internet Gateway.
- Attach the Internet Gateway to the VPC.
- Create one route table.
- Add a default route (0.0.0.0/0) pointing to the Internet Gateway.
- Associate the route table with the public subnet.

**Purpose:** This configuration allows the EC2 instance to communicate with the internet.

### Step 2: Launch an EC2 Instance

Launch an EC2 instance with the following configuration:

- Select the Mumbai region.
- Choose Ubuntu Server 24.04 ARM64.
- Select t4g.micro.
- Configure a 10 GB gp3 root volume.
- Select the public subnet.
- Enable automatic public IPv4 assignment.
- Select On-Demand purchasing.

**Purpose:** EC2 provides the computing environment where the website and Nginx will run.

### Step 3: Configure the Security Group

Create a Security Group with the following inbound rules:

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | Administrator's IP | Secure server access |
| HTTP | 80 | 0.0.0.0/0 | Website access |
| HTTPS | 443 | 0.0.0.0/0 | Secure website access |

Restrict SSH access to authorized IP addresses only.

**Purpose:** Security Groups protect the EC2 instance by controlling incoming network traffic.

### Step 4: Connect to EC2 and Install Nginx

Connect to the EC2 instance using SSH.

Update Ubuntu packages and install Nginx.

```bash
sudo apt update
sudo apt install nginx -y
```

Start and enable Nginx:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Verify the service:

```bash
sudo systemctl status nginx
```

**Purpose:** Nginx acts as the web server and serves the website files to visitors.

### Step 5: Upload Website Files

Upload the website files to the EC2 instance.

Example files:

- index.html
- style.css
- script.js
- images/

The default Nginx document root on Ubuntu is:

```bash
/var/www/html/
```

Copy the website files into this directory and configure appropriate file permissions.

**Purpose:** Nginx reads the website files from the document root and returns them to visitors.

### Step 6: Test Website Access

Open the EC2 Public IPv4 address in a browser.

```text
http://EC2-PUBLIC-IP
```

If Nginx is configured correctly, the website should load.

### Step 7: Configure a Custom Domain (Optional)

If a custom domain is required:

1. Purchase or use an existing domain.
2. Use Route 53 or an existing DNS provider.
3. Create an A record pointing to the EC2 public IPv4 address.
4. Wait for DNS propagation.
5. Verify that the domain resolves to the EC2 instance.

For a stable IP address, an Elastic IP can be used. However, it incurs public IPv4 charges. A normal automatically assigned public IP is sufficient if a fixed IP is not required, but it can change after instance stop/start operations.

### Step 8: Configure HTTPS

Use Let's Encrypt with Certbot to obtain and configure a free SSL/TLS certificate.

Install Certbot and the Nginx plugin:

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Run Certbot after the domain points to the EC2 instance:

```bash
sudo certbot --nginx -d yourdomain.com
```

Verify certificate renewal:

```bash
sudo certbot renew --dry-run
```

**Purpose:** HTTPS encrypts communication between the user's browser and the website.

## 6. Request Flow

When a visitor opens the coaching-centre website, the following process takes place:

1. The user enters the website domain in the browser.
2. The DNS provider resolves the domain to the EC2 public IP address.
3. The browser sends an HTTP or HTTPS request.
4. The Security Group checks whether the incoming connection is allowed.
5. The request reaches the Nginx web server.
6. Nginx locates the requested HTML, CSS, JavaScript or image file.
7. Nginx sends the requested content to the browser.
8. The browser renders and displays the website.

## 7. Detailed Cost Breakdown

### Cost Calculation Assumptions

| Parameter | Value |
|---|---|
| AWS Region | Mumbai (ap-south-1) |
| EC2 Instance | t4g.micro |
| Operating System | Linux / Ubuntu |
| Instance Running Time | 24 hours daily |
| Monthly Calculation | 30 days / 720 hours |
| EBS Storage | 10 GB gp3 |
| Public IPv4 | 1 |
| Website Type | Static |
| Traffic | Low |
| Load Balancer | Not Required |
| NAT Gateway | Not Required |

### A. Amazon EC2 Cost

EC2 provides the virtual machine required to run Ubuntu and Nginx.

| Detail | Cost |
|---|---:|
| Instance Type | t4g.micro |
| Hourly Price | $0.0056 |
| 24-Hour Cost | $0.1344 |
| 30-Day Cost (720 hours) | $4.03 |

The instance is charged while it is running.

### B. Amazon EBS Storage Cost

EBS provides persistent storage for the operating system, Nginx and website files.

| Detail | Cost |
|---|---:|
| Volume Type | gp3 |
| Allocated Storage | 10 GB |
| Assumed Price | $0.0912 per GB-month |
| 24-Hour Equivalent | $0.0304 |
| Monthly Cost | $0.91 |

Storage charges continue even when the EC2 instance is stopped.

### C. Public IPv4 Cost

A public IPv4 address allows users to access the website over the internet.

| Detail | Cost |
|---|---:|
| Hourly Price | $0.005 |
| 24-Hour Cost | $0.12 |
| Monthly Cost | $3.60 |

AWS charges for both in-use and idle public IPv4 addresses.

### D. VPC and Networking Cost

| Component | Cost |
|---|---:|
| VPC | $0 |
| Public Subnet | $0 |
| Route Table | $0 |
| Internet Gateway | $0 |
| Network ACL | $0 |
| Security Group | $0 |

There is no separate hourly charge for these basic components. NAT Gateway, VPN and other paid networking services are not included because they are unnecessary for this architecture.

### E. Ubuntu Operating System Cost

| Component | Cost |
|---|---:|
| Ubuntu License | $0 |
| Installation | $0 |
| 24-Hour Cost | $0 |
| Monthly Cost | $0 |

The EC2 compute charge already covers the selected Linux instance.

### F. Nginx Web Server Cost

| Component | Cost |
|---|---:|
| Nginx Software | $0 |
| Installation | $0 |
| Configuration | $0 |
| 24-Hour Cost | $0 |
| Monthly Cost | $0 |

Nginx is open-source software.

### G. SSL Certificate Cost

| Component | Cost |
|---|---:|
| Let's Encrypt Certificate | $0 |
| Certbot | $0 |
| Certificate Renewal | $0 |
| 24-Hour Cost | $0 |
| Monthly Cost | $0 |

### H. Route 53 DNS Cost (Optional)

Route 53 is required only if AWS is selected as the DNS provider.

| Component | Cost |
|---|---:|
| Hosted Zone | $0.50/month |
| Standard DNS Queries | Usage-based |
| 24-Hour Equivalent | Approximately $0.0167 |
| Monthly Hosted Zone Cost | $0.50 |

An existing DNS provider can be used instead to avoid creating a new Route 53 hosted zone.

### I. Domain Registration Cost (Optional)

Domain registration is generally an annual expense.

The price depends on the domain extension and registrar.

This cost is separate from EC2 infrastructure charges.

### J. Data Transfer Cost

Data transfer represents the website content delivered from EC2 to visitors.

- Incoming data transfer is generally free.
- AWS provides 100 GB of monthly data transfer out to the internet across eligible AWS services and regions, subject to current offer terms.
- The allowance is shared across eligible services; it is not a separate 100 GB allowance for every EC2 instance.
- Additional outgoing data transfer is charged according to AWS regional pricing.

For a small website operating within the available allowance, the estimated data transfer cost can be $0.

### K. CloudWatch Monitoring Cost

| Component | Cost |
|---|---|
| Basic EC2 Monitoring | Included |
| Detailed Monitoring | Additional charges |
| Custom Metrics | Usage-based |
| Log Ingestion | Usage-based |
| Log Storage | Usage-based |

Basic EC2 monitoring is sufficient for the initial setup. Additional monitoring and log collection should be enabled only when required.

### L. EBS Snapshot Backup Cost (Optional)

EBS snapshots can be used to back up the EC2 volume.

Snapshot storage is charged according to the amount of data stored.

For cost optimization:

- Create snapshots according to backup requirements.
- Retain only necessary recovery points.
- Delete outdated snapshots.
- Do not create frequent snapshots without a business requirement.

Snapshot costs are not included in the basic monthly estimate.

## 8. Total Estimated Infrastructure Cost

### Basic Architecture (Without Route 53)

| Component | 24-Hour Cost | Monthly Cost |
|---|---:|---:|
| EC2 t4g.micro | $0.1344 | $4.03 |
| EBS 10 GB gp3 | $0.0304 | $0.91 |
| Public IPv4 | $0.12 | $3.60 |
| VPC | $0 | $0 |
| Public Subnet | $0 | $0 |
| Internet Gateway | $0 | $0 |
| Security Group | $0 | $0 |
| Ubuntu | $0 | $0 |
| Nginx | $0 | $0 |
| Let's Encrypt SSL | $0 | $0 |
| Basic CloudWatch Monitoring | $0 | $0 |
| **Total** | **$0.2848** | **$8.54** |

### Architecture With Route 53

| Component | Monthly Cost |
|---|---:|
| Basic Infrastructure | $8.54 |
| Route 53 Hosted Zone | $0.50 |
| **Total** | **$9.04** |

These estimates exclude domain registration, applicable taxes, additional DNS queries, data transfer beyond the available allowance, snapshots and optional services.

The daily storage figure is an equivalent allocation of the monthly EBS charge; EBS is billed based on provisioned storage over time.

## 9. Additional Costs to Avoid

The following resources are not required for a basic static website.

| AWS Resource | Required? | Cost Optimization |
|---|---|---|
| Application Load Balancer | No | Avoid for a single EC2 instance. |
| NAT Gateway | No | Use the Internet Gateway for the public subnet. |
| Auto Scaling Group | No | Not required for low-traffic single-server hosting. |
| Additional EC2 Instances | No | Start with one instance and scale when required. |
| Elastic IP | Optional | Use only when a fixed IP is required. |
| Detailed CloudWatch Monitoring | No | Use basic monitoring initially. |
| AWS WAF | No | Add only when security requirements justify it. |
| EBS Snapshots | Optional | Retain only required backups. |
| AWS Backup | Optional | Use only if centralized backup management is needed. |

## 10. Cost Optimization Strategies

1. Use AWS Graviton-based t4g instances to reduce compute expenses.
2. Start with t4g.micro for a low-traffic website and upgrade if performance testing shows insufficient memory or CPU.
3. Use 10 GB gp3 storage instead of unnecessarily provisioning 30 GB.
4. Avoid NAT Gateway for a public-subnet architecture.
5. Avoid an Application Load Balancer when only one web server is required.
6. Use an existing DNS provider instead of creating a new Route 53 hosted zone.
7. Use Let's Encrypt instead of purchasing an SSL certificate.
8. Enable Nginx and browser caching to reduce repeated content delivery.
9. Compress images and minify CSS and JavaScript files.
10. Monitor CPU, memory, disk usage and network traffic.
11. Configure AWS Budgets and billing alerts.
12. Delete unused snapshots, volumes and other resources.
13. Review EC2 CPU credit usage to avoid unexpected T4g Unlimited surplus-credit charges.

## 11. Security and Reliability Considerations

To maintain a secure and reliable website:

- Allow SSH access only from authorized IP addresses.
- Allow public HTTP and HTTPS traffic only on ports 80 and 443.
- Keep Ubuntu and Nginx updated.
- Configure HTTPS and automatic certificate renewal.
- Use appropriate Linux file permissions.
- Keep regular backups of website files and important configurations.
- Monitor EC2 health, CPU utilization and disk usage.
- Test website availability after deployment.
- Configure recovery procedures for instance failure.

**Availability Limitation:** This architecture uses one EC2 instance. If that instance becomes unavailable, the website will also become unavailable. It is a cost-optimized single-server design, not a high-availability multi-AZ architecture. If the client requires high availability, additional infrastructure and cost will be necessary.

## 12. Final Architecture Summary

| Category | Configuration |
|---|---|
| Deployment Method | EC2 + Nginx |
| AWS Region | Mumbai (ap-south-1) |
| Instance Type | t4g.micro |
| Processor | AWS Graviton2 |
| Operating System | Ubuntu 24.04 ARM64 |
| vCPU | 2 |
| RAM | 1 GiB |
| Storage | 10 GB gp3 |
| Web Server | Nginx |
| Networking | VPC + Public Subnet |
| Internet Connectivity | Internet Gateway |
| Security | Security Group |
| Public Access | Public IPv4 |
| HTTPS | Let's Encrypt |
| DNS | Existing DNS Provider / Route 53 |
| Estimated 24-Hour Cost | $0.2848 |
| Estimated Monthly Cost | $8.54 |
| Monthly Cost with Route 53 | $9.04 |

## 13. Conclusion

EC2 with Nginx provides a self-managed hosting solution with control over the operating system, web server and deployment configuration.

The proposed architecture uses AWS Graviton-based computing, limited EBS storage and essential networking components to reduce infrastructure expenses.

It is suitable for a small static website when server-level control is required and traffic is expected to remain low.

However, it requires operating system maintenance, security updates, monitoring and recovery planning. For a website that does not require server-level control, managed hosting options such as Amazon S3 with CloudFront may provide lower operational overhead.

---

