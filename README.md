# AWS EC2 — ReelBox Web Application Deployment

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonwebservices)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?logo=ubuntu)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql)
![NGINX](https://img.shields.io/badge/Reverse_Proxy-NGINX-009639?logo=nginx)
![Status](https://img.shields.io/badge/Deployment-Successful-brightgreen)

## 1. Project Overview

This hands-on Cloud Engineering project demonstrates the deployment of ReelBox, a Python/Flask and MySQL movie rental web application, on a single Amazon EC2 instance.

The objective was to gain practical experience in cloud infrastructure provisioning, Linux administration, application deployment, database configuration, network security, and infrastructure troubleshooting.

The application was first deployed locally on Windows before being deployed on AWS.

## 2. AWS Architecture

```mermaid
graph TD
    A[Web Browser] -->|HTTP 80| B[Security Group]

    subgraph AWS Cloud
        subgraph Amazon EC2
            B --> C[NGINX]
            C -->|Port 8000| D[Gunicorn]
            D --> E[Python Flask]
            E -->|Port 3306| F[(MySQL)]
        end
    end
```

All application components and the database are hosted on a single Amazon EC2 instance.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Amazon EC2 | Cloud compute infrastructure |
| AWS Security Groups | Network access control |
| Ubuntu Linux | Server operating system |
| SSH | Remote server administration |
| Git and GitHub | Source code management |
| Python and Flask | Web application |
| MySQL | Relational database |
| SQLAlchemy | Object-relational mapping |
| Gunicorn | WSGI application server |
| NGINX | Reverse proxy |
| Linux Swap | Memory management |
| cURL | HTTP and application health checks |

## 4. Infrastructure Configuration

| Component | Configuration |
|---|---|
| AWS Region | Canada Central (ca-central-1) |
| Instance Type | t3.micro |
| Operating System | Ubuntu 26.04 LTS |
| Architecture | x86_64 |
| vCPUs | 2 |
| Instance Memory | 1 GiB |
| Swap Space | 2 GiB |
| Database | MySQL |
| Deployment Model | Single EC2 Instance |

## 5. Deployment Process

### Phase 1 — Local Environment

- Cloned the application repository.
- Installed Python and MySQL.
- Created a Python virtual environment.
- Installed application dependencies.
- Configured environment variables.
- Created and initialized the database.
- Loaded sample movie data.
- Successfully tested the application locally.

### Phase 2 — AWS Infrastructure

- Provisioned an Amazon EC2 instance.
- Established remote access using SSH.
- Updated Ubuntu package repositories.
- Installed application and system dependencies.
- Configured AWS Security Group rules.

### Phase 3 — Database Configuration

- Created a MySQL database.
- Configured a dedicated database user.
- Restricted database privileges to the application database.
- Initialized 11 database tables.
- Loaded a catalog of 22 movies.

### Phase 4 — Application Deployment

- Cloned the application onto the EC2 instance.
- Configured the Python virtual environment.
- Configured application environment variables.
- Started Gunicorn on the loopback interface.
- Configured NGINX as a reverse proxy.
- Validated application and database connectivity using health checks.
- Successfully accessed the application from an external web browser.

## 6. Troubleshooting and Solutions

One of the most valuable aspects of this project was diagnosing and resolving technical issues during deployment.

| Issue | Resolution |
|---|---|
| Ubuntu packages unavailable | Updated the APT package index |
| MySQL unknown database error | Created and verified the application database |
| MySQL access denied error | Corrected application environment variables |
| SSH banner exchange timeout | Diagnosed network connectivity and recovered access using EC2 Instance Connect |
| Limited available server memory | Configured 2 GiB of swap and reduced Gunicorn to one worker |
| External HTTP connection timeout | Added the required inbound HTTP Security Group rule |

## 7. Security Considerations

- Dedicated MySQL application user.
- Database privileges scoped to the application database.
- Gunicorn bound to the loopback interface.
- Database and application server ports not exposed directly to the internet.
- Sensitive application configuration stored in an environment file.
- Restricted environment file permissions.
- Sample catalog loaded without default demonstration accounts.

## 8. Deployment Validation

The following components were successfully validated:

- EC2 instance connectivity
- MySQL database connectivity
- Application initialization
- Gunicorn application server
- NGINX configuration
- HTTP 200 health check
- External browser access
### Deployment Screenshots

#### 1. Local Application Deployment
Initial application validation on Windows.

![Local Deployment](screenshots/01-local-deployment.png)

#### 2. AWS EC2 Infrastructure
Successful EC2 instance health checks.

![EC2 Status](screenshots/02-ec2-status.png)

#### 3. MySQL Database Initialization
Successful creation of 11 database tables.

![MySQL Tables](screenshots/03-mysql-tables.png)

#### 4. Linux Memory Optimization
Configuration of 2 GiB swap space to support
the memory-constrained EC2 instance.

![Swap Memory](screenshots/04-swap-memory.png)

#### 5. NGINX Health Check
Successful HTTP 200 OK response through
the NGINX reverse proxy.

![NGINX Health Check](screenshots/05-nginx-healthcheck.png)

#### 6. Successful AWS Deployment
ReelBox running on Amazon EC2 and accessible
from an external web browser.

![AWS Deployment](screenshots/06-aws-deployment.png)

## 9. Key Lessons Learned

- Cloud infrastructure provisioning and application deployment.
- Linux command-line administration.
- Database authentication and access management.
- Application configuration through environment variables.
- Reverse proxy and WSGI server architecture.
- Resource optimization on a small EC2 instance.
- Systematic infrastructure and network troubleshooting.

## 10. Future Improvements

- Configure Gunicorn as a persistent systemd service.
- Further restrict SSH access.
- Implement HTTPS and TLS certificates.
- Implement monitoring with Amazon CloudWatch.
- Separate the application and database using Amazon RDS.
- Design a custom VPC with public and private subnets.
- Automate infrastructure provisioning using Terraform.
- Implement a CI/CD deployment pipeline.

## 11. Project Credits

The original ReelBox application was developed by the authors of the following repository:

https://github.com/labs-netdevspances/movie-rental-app

My contribution to this project focuses on cloud infrastructure provisioning, application deployment, server configuration, database administration, troubleshooting, and technical documentation.

## 12. Author

**Hertz Sully Djihoua**

IT Professional | Cloud Engineering & DevOps Learning Journey

- GitHub: https://github.com/HertzSully
- LinkedIn: https://www.linkedin.com/in/hertzsullydjihoua-dataengineer/

---

*Learning by building. Building by troubleshooting.*
