# TECHBRIDGE
## Website Development, AWS Cloud Architecture & Deployment Guide

**Project:** TechBridge Website  
**Repository:** `techbridge`  
**Cloud Provider:** Amazon Web Services (AWS)  
**Version Control:** GitHub  
**Project Management:** Trello  
**Deployment Model:** EC2 + Application Load Balancer + Auto Scaling + CloudFront  
**Documentation Version:** 1.0

---

# 1. Project Overview

TechBridge is a collaborative website development and cloud deployment project designed to give interns practical experience in web development, GitHub collaboration, project management and AWS cloud infrastructure.

The project involves developing a responsive website, hosting it on Amazon EC2, configuring an Application Load Balancer (ALB), implementing Auto Scaling, distributing website content through Amazon CloudFront, and monitoring the deployment using Amazon CloudWatch.

Interns will collaborate through GitHub using a structured branching and Pull Request workflow. Trello will be used to assign responsibilities, track tasks and monitor project progress.

This documentation provides step-by-step instructions for developing, configuring, deploying, monitoring and maintaining the website.

## 1.1 Project Objectives

The primary objectives are to:

1. Develop a functional and responsive website.
2. Establish a collaborative development environment using GitHub.
3. Implement structured version control using branches and Pull Requests.
4. Configure an AWS Virtual Private Cloud (VPC).
5. Host the website on Amazon EC2.
6. Configure an Application Load Balancer to distribute incoming traffic.
7. Implement EC2 Auto Scaling to accommodate changing traffic demands.
8. Configure Amazon CloudFront for global content delivery.
9. Implement AWS WAF for web application protection.
10. Monitor infrastructure performance using Amazon CloudWatch.
11. Apply AWS security best practices.
12. Deploy and operate the website while managing AWS costs.

## 1.2 Project Scope

The project consists of four major areas:

| Area | Activities |
|---|---|
| Website Development | Design, frontend development and functionality |
| Version Control | Git, GitHub branches, commits and Pull Requests |
| Cloud Infrastructure | VPC, EC2, ALB, Auto Scaling and CloudFront |
| Monitoring and Security | CloudWatch, IAM, security groups and WAF |

---

# 2. Proposed AWS Architecture

The website will use a scalable AWS architecture in which CloudFront distributes website content, AWS WAF protects incoming requests, and the Application Load Balancer distributes application traffic across EC2 instances.

The EC2 instances will be managed by an Auto Scaling Group to accommodate changes in traffic.

## 2.1 Architecture Components

| Component | Purpose |
|---|---|
| Amazon CloudFront | Global content delivery and caching |
| AWS WAF | Protection against malicious web requests |
| Amazon VPC | Isolated virtual network for AWS resources |
| Public Subnets | Host the internet-facing ALB |
| Private Application Subnets | Host EC2 instances |
| Application Load Balancer | Distributes incoming HTTP/HTTPS traffic |
| EC2 Auto Scaling Group | Automatically adjusts the number of EC2 instances |
| Amazon EC2 | Hosts the website application |
| Amazon RDS (Optional) | Stores website application data |
| Amazon CloudWatch | Monitors infrastructure, metrics, logs and alarms |
| AWS IAM | Controls access to AWS resources |
| AWS Certificate Manager | Provides SSL/TLS certificates |
| Amazon S3 (Optional) | Stores static assets, deployment artifacts and backups |

## 2.2 Website Traffic Flow

The expected traffic flow is:

**Global Users → Amazon CloudFront → Application Load Balancer → EC2 Auto Scaling Group → Website Application**

AWS WAF will be associated with CloudFront to inspect and filter incoming web requests.

If the website requires a database, the EC2 instances will communicate with Amazon RDS through the private network.

CloudWatch will collect monitoring data from EC2, ALB, Auto Scaling and other supported services.

## 2.3 Network Architecture

The AWS infrastructure will be deployed inside a VPC.

The recommended network arrangement is:

### Public Subnets
- Internet-facing Application Load Balancer.
- Deployed across at least two Availability Zones.

### Private Application Subnets
- EC2 instances hosting the website.
- Managed by an Auto Scaling Group.
- No direct public IP addresses.

### Private Database Subnets (If RDS is Used)
- Amazon RDS database.
- Database access restricted to the application instances.

**Important:** The ALB must be reachable from CloudFront. EC2 instances should accept application traffic only from the ALB security group.

---

# 3. Prerequisites and Required Tools

Before beginning the project, every intern should have access to the required tools.

## 3.1 Software Requirements

| Tool | Purpose |
|---|---|
| Visual Studio Code | Code editor |
| Git | Version control |
| GitHub | Repository hosting and collaboration |
| Git Bash / Terminal | Executing Git commands |
| Web Browser | Testing the website |
| HTML | Website structure |
| CSS | Website styling |
| Bootstrap | Responsive website design |
| JavaScript | Website functionality |
| Trello | Project management |

The actual application framework and programming languages should be documented once the team finalizes them.

## 3.2 AWS Requirements

The project lead should have access to an AWS account with permissions to configure:

- Amazon VPC
- EC2
- Application Load Balancer
- Auto Scaling
- Amazon CloudFront
- AWS WAF
- Amazon CloudWatch
- AWS IAM
- AWS Certificate Manager
- Amazon S3, if required
- Amazon RDS, if required

Use an IAM administrative identity for initial account setup only where necessary. Interns should receive individual, restricted permissions rather than sharing root or administrator credentials.

## 3.3 GitHub Requirements

Each intern must:

1. Have a GitHub account.
2. Install Git.
3. Configure Git locally.
4. Be invited to the TechBridge repository.
5. Understand basic Git commands.
6. Understand the Pull Request review process.

## 3.4 Git Configuration

Configure Git using your own details:

```bash
git config --global user.name "Your Name"

git config --global user.email "your-email@example.com"
```

Verify your configuration:

```bash
git config --global --list
```

---

# 4. GitHub Repository Setup

## 4.1 Create the Repository

The project lead will create a GitHub repository named:

`techbridge`

Repository URL:

`https://github.com/YOUR-USERNAME/techbridge`

The repository will contain all website source code, documentation and deployment configuration.

**Repository visibility:** Private is recommended for team projects. If a public repository is deliberately selected, ensure that no secrets, credentials or sensitive information are committed.

## 4.2 Initialize the Local Repository

Open the website project folder in Visual Studio Code.

Open the terminal and execute:

```bash
git init -b main
```

This initializes Git and creates the main branch.

Add the project files:

```bash
git add .
```

Create the initial commit:

```bash
git commit -m "Initial website"
```

Connect the local repository to GitHub:

```bash
git remote add origin https://github.com/YOUR-USERNAME/techbridge.git
```

Push the main branch:

```bash
git push -u origin main
```

## 4.3 Create the Develop Branch

The team will use a separate `develop` branch for integrating completed website pages.

Execute:

```bash
git checkout -b develop
```

Push the branch to GitHub:

```bash
git push -u origin develop
```

The local project is now on the develop branch.

Verify the branches:

```bash
git branch -a
```

Expected branches:

- main
- develop

## 4.4 Branching Strategy

The project will use a feature-branch workflow.

| Branch | Purpose |
|---|---|
| main | Stable and approved website version |
| develop | Integration branch |
| feature/home-page | Homepage development |
| feature/about-page | About page development |
| feature/services-page | Services page development |
| feature/contact-page | Contact page development |
| feature/login-page | Login page development, if applicable |
| bugfix/... | Fixing identified bugs |

Each intern must work on an assigned feature branch.

No intern should push directly to `main` or `develop`.

## 4.5 Intern Branch Creation

Before creating a feature branch, the intern must update the local develop branch:

```bash
git checkout develop

git pull origin develop
```

Create the assigned branch.

Example:

```bash
git checkout -b feature/about-page
```

The intern can now work on the About page without directly modifying the main project branches.

## 4.6 Commit and Push Changes

After completing the assigned work:

```bash
git add .
```

Commit the changes:

```bash
git commit -m "Add about page"
```

Push the branch:

```bash
git push -u origin feature/about-page
```

## 4.7 Pull Request Workflow

Every completed feature must be submitted through a Pull Request.

The Pull Request must follow these steps:

1. Open the TechBridge GitHub repository.
2. Navigate to Pull Requests.
3. Click New Pull Request.
4. Select `develop` as the base branch.
5. Select the intern's feature branch as the compare branch.
6. Provide a clear description of the changes.
7. Assign a reviewer.
8. Submit the Pull Request.

The reviewer must examine the code before approving it.

### Pull Request Review Requirements

The reviewer should confirm:

- The assigned page is complete.
- The website follows the agreed design.
- HTML, CSS and JavaScript are properly structured.
- Bootstrap styling is consistent.
- The page is responsive.
- Navigation links work.
- There are no unnecessary duplicate files.
- Existing pages have not been broken.
- No credentials or sensitive information have been committed.

Once approved, the reviewer merges the feature branch into `develop`.

After merging, the intern can delete the feature branch.

## 4.8 Final Integration

Once all website pages have been merged into `develop`:

1. Review the complete website.
2. Test navigation between pages.
3. Test responsiveness.
4. Check for broken links and errors.
5. Conduct integration testing.
6. Create a Pull Request from `develop` into `main`.
7. Obtain final approval.
8. Merge the approved version into `main`.

The `main` branch will contain the stable version approved for deployment.

---

# 5. Website Development Guidelines

## 5.1 Development Responsibilities

The project lead will divide the website into manageable sections and assign each section to an intern.

Example:

| Intern Assignment | Responsibility |
|---|---|
| Intern 1 | Homepage |
| Intern 2 | About page |
| Intern 3 | Services page |
| Intern 4 | Contact page |
| Intern 5 | Navigation and shared components |
| Project Lead | Integration, review and coordination |

The actual assignments will depend on the number of interns.

## 5.2 Website Development Standards

All interns must follow the agreed project standards.

1. Use semantic HTML.
2. Use Bootstrap for layout and responsive styling.
3. Keep CSS organized.
4. Use JavaScript where functionality requires it.
5. Use consistent naming conventions.
6. Ensure mobile responsiveness.
7. Avoid unnecessary code duplication.
8. Test each page before submitting a Pull Request.

## 5.3 Suggested Repository Structure

The exact structure may change depending on the selected framework.

For a basic HTML, CSS and JavaScript website:

```text
techbridge/
│
├── index.html
│
├── pages/
│   ├── about.html
│   ├── services.html
│   └── contact.html
│
├── css/
│   ├── style.css
│   └── responsive.css
│
├── js/
│   └── main.js
│
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── deployment/
│   ├── nginx.conf
│   └── deploy.sh
│
├── .gitignore
├── README.md
└── LICENSE
```

The project lead should agree on the final folder structure before interns begin development.

## 5.4 Local Testing

Before pushing code to GitHub:

1. Open the website locally.
2. Test all navigation links.
3. Test buttons and interactive elements.
4. Check desktop and mobile layouts.
5. Check the browser console for errors.
6. Verify that all images and assets load correctly.

---

# 6. Trello Project Management

Trello will be used to manage assignments, responsibilities and project progress.

## 6.1 Create the Trello Board

Create a board named:

**TechBridge Website Development and AWS Deployment**

Invite all interns and the project lead.

## 6.2 Recommended Trello Lists

Create the following lists:

| Trello List | Description |
|---|---|
| Project Backlog | Tasks not yet assigned |
| To Do | Tasks ready to begin |
| In Progress | Tasks currently being developed |
| Code Review | Tasks with submitted Pull Requests |
| Changes Requested | Tasks requiring corrections |
| Approved | Tasks approved and merged |
| Completed | Tasks integrated and tested |

## 6.3 Trello Card Requirements

Every task should have:

- Task title.
- Description.
- Assigned intern.
- Deadline.
- Checklist.
- GitHub branch name.
- Pull Request link, when available.

Example:

**Card Title:** Develop About Page

Description:
- Design About page.
- Implement the page using HTML and Bootstrap.
- Ensure responsiveness.
- Test navigation.
- Push changes to GitHub.
- Create Pull Request.

Branch:

`feature/about-page`

---

# 7. AWS Infrastructure Setup

This section explains how to prepare the AWS environment for the website deployment.

The project lead should complete the foundational infrastructure setup before deploying the website.

## 7.1 Create an AWS VPC

A VPC provides an isolated virtual network for the website infrastructure.

Recommended configuration:

| Setting | Example |
|---|---|
| VPC Name | techbridge-vpc |
| IPv4 CIDR | 10.0.0.0/16 |
| Availability Zones | Two |
| Public Subnets | Two |
| Private Application Subnets | Two |
| Private Database Subnets | Two, if using RDS |

Example subnet allocation:

| Subnet | CIDR |
|---|---|
| Public Subnet A | 10.0.1.0/24 |
| Public Subnet B | 10.0.2.0/24 |
| Private App Subnet A | 10.0.11.0/24 |
| Private App Subnet B | 10.0.12.0/24 |
| Private DB Subnet A | 10.0.21.0/24 |
| Private DB Subnet B | 10.0.22.0/24 |

Ensure that subnets do not overlap.

## 7.2 Configure Internet Connectivity

Create and attach an Internet Gateway to the VPC.

Associate the public subnets with a route table containing:

`0.0.0.0/0 → Internet Gateway`

Private application instances need a controlled way to access external services when required.

Possible approaches include:

- NAT Gateway.
- NAT instance.
- VPC endpoints for supported AWS services.

A NAT Gateway can incur significant charges. Consider this carefully when working within a limited budget.

## 7.3 Configure Security Groups

Create separate security groups.

### ALB Security Group

Inbound:

| Protocol | Port | Source |
|---|---|---|
| HTTPS | 443 | CloudFront origin-facing managed prefix list |
| HTTP | 80 | Only if needed for redirect |

Outbound:

- Application traffic to the EC2 security group.

### EC2 Security Group

Inbound:

| Protocol | Port | Source |
|---|---|---|
| HTTP | 80 | ALB Security Group |

If your application uses a different listening port, configure the corresponding port instead.

Do not expose SSH or application ports publicly without a specific requirement.

### RDS Security Group (If Required)

Inbound:

| Protocol | Port | Source |
|---|---|---|
| MySQL | 3306 | EC2 Security Group |
| PostgreSQL | 5432 | EC2 Security Group |

Use only the database port required by the selected engine.

---

# 8. Deploy the Website on Amazon EC2

Amazon EC2 will host the website application.

## 8.1 Launch an EC2 Instance

Navigate to:

AWS Console → EC2 → Instances → Launch Instance.

Recommended configuration:

| Setting | Configuration |
|---|---|
| Name | techbridge-web |
| Operating System | Amazon Linux |
| Architecture | 64-bit x86 or compatible |
| Instance Type | Free Tier-eligible type, if available |
| Storage | Appropriate EBS volume |
| VPC | techbridge-vpc |
| Subnet | Private Application Subnet |
| Public IP | Disabled |
| Security Group | EC2 Security Group |

The selected instance type must be checked against current AWS Free Tier eligibility.

For an Auto Scaling deployment, configure a launch template rather than relying on one manually maintained instance.

## 8.2 Configure an IAM Instance Role

Attach an IAM instance profile to the EC2 instances.

For Systems Manager management, attach the required Systems Manager permissions, such as:

`AmazonSSMManagedInstanceCore`

This allows authorized administrators to manage supported EC2 instances through Systems Manager without opening public SSH access.

## 8.3 Connect to EC2

Use AWS Systems Manager Session Manager where configured.

Alternatively, use an approved SSH management path.

Update the operating system:

```bash
sudo dnf update -y
```

Install the required web server.

For an Nginx-based static website:

```bash
sudo dnf install nginx -y
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable it on startup:

```bash
sudo systemctl enable nginx
```

Check its status:

```bash
sudo systemctl status nginx
```

## 8.4 Deploy Website Files

The deployment process depends on the application framework.

For a basic static website, the files can be placed in the Nginx web root:

```bash
/var/www/html/
```

For example:

```bash
sudo mkdir -p /var/www/html

sudo cp -r website-files/* /var/www/html/
```

Set appropriate file ownership and permissions:

```bash
sudo chown -R nginx:nginx /var/www/html

sudo chmod -R 755 /var/www/html
```

For a dynamic application, configure the appropriate application runtime and web server reverse proxy.

**Important:** The example above assumes a static website and Nginx. It should be adapted if the project uses React, Node.js, Python or another framework.

## 8.5 Test the Website

Confirm that:

- Nginx is running.
- Website files exist in the correct directory.
- The application is responding on its configured port.
- The EC2 security group allows traffic from the ALB.
- The application health-check endpoint returns the expected response.

---

# 9. Configure the Application Load Balancer

The Application Load Balancer distributes incoming requests across EC2 instances.

## 9.1 Create a Target Group

Navigate to:

AWS Console → EC2 → Target Groups → Create Target Group.

Recommended configuration:

| Setting | Value |
|---|---|
| Target Type | Instances |
| Protocol | HTTP |
| Port | 80, if using Nginx |
| VPC | techbridge-vpc |
| Health Check Protocol | HTTP |
| Health Check Path | / |

Use a dedicated health-check endpoint such as `/health` if the application provides one.

## 9.2 Create the Application Load Balancer

Navigate to:

EC2 → Load Balancers → Create Load Balancer → Application Load Balancer.

Configure:

- Name: `techbridge-alb`
- Scheme: Internet-facing
- IP Address Type: IPv4
- VPC: `techbridge-vpc`
- Subnets: Public Subnet A and Public Subnet B
- Security Group: ALB Security Group
- Listener: HTTPS 443, with an ACM certificate
- Default Action: Forward traffic to the website target group

If HTTPS is not yet configured, HTTP can be used temporarily for controlled testing, but production traffic should use HTTPS.

## 9.3 Register Targets

Register the EC2 instances with the target group.

Check the target health status.

Expected status:

`Healthy`

If a target is unhealthy, investigate:

- Application service status.
- Health-check path.
- Listening port.
- EC2 security group.
- Application logs.

---

# 10. Configure EC2 Auto Scaling

Auto Scaling allows the website to respond to increasing or decreasing traffic.

Instead of manually launching additional EC2 instances, AWS manages the desired capacity.

## 10.1 Create a Launch Template

Navigate to:

EC2 → Launch Templates → Create Launch Template.

Configure:

- Name: `techbridge-launch-template`
- AMI: Approved application image.
- Instance type: Selected compatible EC2 type.
- IAM instance profile: Required application role.
- Security group: EC2 Security Group.
- User data: Application installation and startup instructions, if needed.

The launch template should install or retrieve the application consistently whenever an instance is launched.

## 10.2 Create an Auto Scaling Group

Navigate to:

EC2 → Auto Scaling Groups → Create Auto Scaling Group.

Configure:

| Setting | Example |
|---|---|
| Name | techbridge-asg |
| Launch Template | techbridge-launch-template |
| VPC | techbridge-vpc |
| Subnets | Private Application Subnet A and B |
| Desired Capacity | 2 |
| Minimum Capacity | 2 |
| Maximum Capacity | 4 |
| Target Group | Website target group |

These values are illustrative and should be adjusted according to budget and application demand.

## 10.3 Attach the Load Balancer

Attach the ALB target group to the Auto Scaling Group.

Enable Elastic Load Balancing health checks.

This allows the Auto Scaling Group to replace instances that become unhealthy.

## 10.4 Configure Scaling Policies

For example, configure target tracking using average CPU utilization.

An illustrative target could be:

`Average CPU Utilization = 60%`

When the workload increases, Auto Scaling can launch more EC2 instances.

When demand decreases, it can reduce capacity while respecting the configured minimum.

**Important:** A scaling policy does not automatically make the website scalable unless new instances can consistently install, configure and run the application.

---

# 11. Configure Amazon CloudFront

Amazon CloudFront distributes website content through its global edge network.

## 11.1 Create a CloudFront Distribution

Navigate to:

AWS Console → CloudFront → Create Distribution.

Configure:

| Setting | Value |
|---|---|
| Origin Domain | ALB DNS name |
| Origin Protocol Policy | HTTPS Only, once ALB HTTPS is configured |
| Viewer Protocol Policy | Redirect HTTP to HTTPS |
| Allowed Methods | GET and HEAD, plus required methods |
| Cache Policy | Suitable managed or custom policy |
| Origin Request Policy | Suitable for application requirements |

Use the ALB as the origin for dynamic website requests.

For static assets, an S3 origin can optionally be configured separately.

## 11.2 Configure HTTPS

Use AWS Certificate Manager to request an SSL/TLS certificate.

For CloudFront viewer HTTPS, the certificate must be requested or imported in:

`us-east-1`

For an HTTPS listener on the ALB, use an appropriate certificate in the same AWS Region as the ALB.

If a custom domain is used, configure the required DNS records.

## 11.3 Configure AWS WAF

Create or configure a Web ACL with CloudFront scope.

Associate the Web ACL with the CloudFront distribution.

Consider:

- AWS managed common rule groups.
- Known bad input protection.
- Rate-based rules.
- Appropriate request logging.

Test rules carefully to avoid blocking legitimate users.

## 11.4 Test CloudFront

After deployment:

1. Open the CloudFront distribution.
2. Copy its distribution domain name.
3. Open it in a browser.
4. Confirm the website loads.
5. Test page navigation.
6. Confirm HTTPS works.
7. Verify that the ALB is receiving requests from CloudFront.

CloudFront should be the public entry point for the website.

---

# 12. Configure Amazon CloudWatch Monitoring

Amazon CloudWatch will monitor the website deployment and AWS infrastructure.

## 12.1 Monitor EC2

Monitor:

- CPU utilization.
- Network traffic.
- Instance status checks.
- Disk utilization, using an appropriate monitoring agent where necessary.
- Application logs.

## 12.2 Monitor ALB

Monitor:

- Request count.
- Target response time.
- Healthy host count.
- Unhealthy host count.
- HTTP 4xx responses.
- HTTP 5xx responses.

## 12.3 Monitor Auto Scaling

Monitor:

- Desired capacity.
- Current capacity.
- Scaling activities.
- Instance launch failures.
- Instance termination events.

## 12.4 Create CloudWatch Alarms

Example monitoring thresholds:

| Metric | Example Threshold |
|---|---|
| EC2 CPU Utilization | Above 80% |
| ALB HTTP 5xx | Unexpected increase |
| Unhealthy Host Count | Greater than 0 |
| EC2 Status Checks | Failed |
| Billing Estimate | Budget threshold reached |

Thresholds should be adjusted to suit actual application behavior.

## 12.5 Configure Notifications

Amazon SNS can be integrated with CloudWatch alarms to notify the project team when important thresholds are exceeded.

---

# 13. Deployment and Release Process

The website must follow a controlled deployment process.

## 13.1 Development Release

1. Intern completes assigned page.
2. Intern pushes changes to the feature branch.
3. Intern creates a Pull Request into `develop`.
4. Reviewer examines the code.
5. Reviewer requests corrections or approves the changes.
6. Approved changes are merged into `develop`.
7. The integrated website is tested.

## 13.2 Production Release

1. The project lead verifies the complete website.
2. A Pull Request is created from `develop` into `main`.
3. Final review and approval are completed.
4. The approved code is merged into `main`.
5. The deployment process updates the application on EC2.
6. The ALB health checks are verified.
7. CloudFront delivery is tested.
8. CloudWatch is checked for errors.

## 13.3 Deployment Automation

GitHub Actions can be configured to automate deployment when approved changes reach `main`.

Recommended deployment approach:

- GitHub Actions runs tests and builds the application.
- GitHub authenticates to AWS using OpenID Connect (OIDC).
- An IAM deployment role grants only the required deployment permissions.
- The deployment workflow publishes the application artifact.
- AWS Systems Manager can execute the deployment on EC2 instances.
- Application health is verified after deployment.

Do not store permanent AWS access keys in GitHub repository files or workflow code.

For a production-grade deployment, use a controlled rollout strategy so that a failed release does not leave all website instances unavailable.

---

# 14. Security Best Practices

Security must be considered throughout development and deployment.

## 14.1 IAM Security

- Use least-privilege permissions.
- Avoid sharing AWS root credentials.
- Create separate identities for team members.
- Use IAM roles for EC2.
- Use OIDC for GitHub Actions.
- Rotate credentials where applicable.

## 14.2 Network Security

- Keep EC2 instances in private subnets.
- Allow application traffic only from the ALB.
- Restrict database access to the application tier.
- Use HTTPS.
- Avoid exposing management ports publicly.
- Restrict administrative access through Systems Manager or another approved secure method.

## 14.3 GitHub Security

Never commit:

- AWS access keys.
- Database passwords.
- Private SSH keys.
- Authentication tokens.
- Sensitive configuration files.
- Personal information.

Create a `.gitignore` file.

Example:

```gitignore
.env
.env.*
!.env.example

*.pem
*.key

node_modules/

__pycache__/

.DS_Store

*.log
```

Adapt the file to the selected technology stack.

---

# 15. AWS Cost Management

The project aims to use AWS Free Tier-eligible services and minimize unnecessary expenditure.

However, Free Tier eligibility and pricing depend on account age, service, Region and current AWS offers.

Not every component of this architecture is guaranteed to be free.

Potential cost-generating resources include:

- Application Load Balancer.
- NAT Gateway.
- EC2 instances.
- EBS storage.
- CloudFront data transfer.
- AWS WAF.
- Amazon RDS.
- CloudWatch logs and metrics.
- Public IPv4 addresses.

## 15.1 Cost Management Recommendations

1. Check current AWS pricing before creating resources.
2. Configure AWS Budgets.
3. Monitor usage regularly.
4. Delete unused resources.
5. Avoid oversized EC2 instances.
6. Set appropriate Auto Scaling limits.
7. Set CloudWatch log retention periods.
8. Remove test resources after testing.
9. Avoid leaving NAT Gateways and load balancers running when not required.
10. Use cost estimates before implementing multi-AZ infrastructure.

**Important:** A multi-AZ architecture with ALB, CloudFront, WAF and Auto Scaling may exceed a strict zero-cost budget. Treat the Free Tier objective as a cost-optimization goal, not a guarantee of free production infrastructure.

---

# 16. Testing and Validation Checklist

Before declaring the project complete, verify the following.

## Website Development

- [ ] All assigned pages are complete.
- [ ] Website navigation works.
- [ ] Website is responsive.
- [ ] Links and buttons work.
- [ ] No major browser errors.
- [ ] All assets load correctly.

## GitHub Collaboration

- [ ] Repository created.
- [ ] Main branch created.
- [ ] Develop branch created.
- [ ] Feature branches created.
- [ ] Pull Requests submitted.
- [ ] Code reviews completed.
- [ ] Changes merged into develop.
- [ ] Final release merged into main.

## AWS Infrastructure

- [ ] VPC created.
- [ ] Subnets configured.
- [ ] Internet connectivity configured where required.
- [ ] Security groups configured.
- [ ] IAM roles configured.
- [ ] EC2 launch template created.
- [ ] EC2 instances launched.
- [ ] Website successfully deployed.
- [ ] Application Load Balancer configured.
- [ ] Target group health checks passing.
- [ ] Auto Scaling Group configured.
- [ ] CloudFront distribution created.
- [ ] HTTPS configured.
- [ ] AWS WAF configured.

## Monitoring

- [ ] CloudWatch metrics available.
- [ ] EC2 monitoring configured.
- [ ] ALB monitoring configured.
- [ ] Auto Scaling monitoring configured.
- [ ] CloudWatch alarms configured.
- [ ] Notifications configured where required.

## Final Deployment

- [ ] Website accessible through CloudFront.
- [ ] HTTPS working.
- [ ] Application functions correctly.
- [ ] Scaling tested.
- [ ] Monitoring verified.
- [ ] AWS cost reviewed.
- [ ] Documentation updated.

---

# 17. Troubleshooting Guide

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Website not loading | EC2 web server stopped | Check web server status |
| ALB returns 502 | Application unavailable or incorrect target port | Check application and target group |
| Target unhealthy | Health-check failure | Verify health-check path and security groups |
| EC2 cannot access internet | Routing or NAT configuration | Review route tables and outbound connectivity |
| CloudFront returns 403 | WAF rule, origin restriction or permissions | Review WAF and CloudFront configuration |
| CloudFront returns 502/504 | Origin connectivity or timeout | Check ALB listener and target health |
| Auto Scaling does not launch instances | Launch template, quota or capacity issue | Review scaling activities and EC2 quotas |
| Git push rejected | Branch conflict or outdated branch | Pull and resolve conflicts |
| Pull Request has conflicts | Competing changes | Resolve conflicts before merging |
| Application changes not visible | Cached CloudFront content | Invalidate affected paths if necessary |
| HTTPS certificate error | Incorrect certificate or DNS configuration | Verify ACM certificate and domain records |

---

# 18. Project Deliverables

At the end of the project, the team should provide:

1. A completed and functional website.
2. A GitHub repository containing the source code.
3. A documented branching and Pull Request workflow.
4. A Trello board showing project progress.
5. An AWS architecture diagram.
6. A configured AWS VPC.
7. A working EC2 website deployment.
8. A configured Application Load Balancer.
9. A functioning Auto Scaling Group.
10. A CloudFront distribution.
11. AWS WAF protection.
12. CloudWatch monitoring and alarms.
13. Deployment documentation.
14. A final project demonstration.

---

# 19. Project Handover Information

The project lead should complete the following details before handing the project over.

| Information | Project Details |
|---|---|
| Project Name | TechBridge |
| GitHub Repository | [Insert repository URL] |
| Trello Board | [Insert Trello URL] |
| AWS Region | [Insert Region] |
| VPC ID | [Insert VPC ID] |
| EC2 Launch Template | [Insert Name/ID] |
| Auto Scaling Group | [Insert Name] |
| Load Balancer DNS | [Insert DNS name] |
| CloudFront Domain | [Insert Distribution Domain] |
| Website Domain | [Insert Custom Domain, if applicable] |
| Monitoring Dashboard | [Insert Dashboard Name] |
| Project Lead | [Insert Name] |
| Deployment Date | [Insert Date] |

Do not include passwords, access keys, private keys or other secrets in this document.

---

# 20. Conclusion

The TechBridge project provides practical experience in collaborative web development and AWS cloud deployment.

Through this project, interns will learn how to develop and manage a website using GitHub, collaborate through structured Pull Requests, organize work using Trello, and deploy a scalable website infrastructure using AWS.

The final deployment will demonstrate how CloudFront, AWS WAF, Application Load Balancer, EC2 Auto Scaling and CloudWatch work together to deliver, protect, scale and monitor a web application.

This README should be maintained throughout the project. Whenever the architecture, deployment process, repository structure or configuration changes, the documentation must be updated to reflect the actual implementation.

**End of Documentation.**