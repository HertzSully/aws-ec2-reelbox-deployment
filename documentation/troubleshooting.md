# AWS EC2 Deployment — Troubleshooting Guide

**Project:** ReelBox Web Application  
**Author:** Hertz Sully Djihoua  
**Environment:** AWS EC2 | Ubuntu Linux | Flask | MySQL | NGINX | Gunicorn

## Overview

This document describes the technical challenges encountered during the local and AWS deployment of ReelBox, the diagnostic steps performed, and the solutions implemented.

## Incident 01 — MySQL Command Not Recognized

**Environment:** Windows / PowerShell

**Symptom:** MySQL was installed and running, but the terminal could not recognize the mysql command.

**Diagnosis:**

- Verified the MySQL Windows service.
- Located the MySQL installation directory.
- Tested the executable using its absolute path.
- Identified a missing PATH configuration.

**Resolution:**

Added the MySQL binary directory to the session's PATH environment variable.

**Lesson learned:** Installing software does not necessarily make its executable available from the command line.

## Incident 02 — Ubuntu Packages Unavailable

**Environment:** AWS EC2 / Ubuntu

**Symptom:** APT could not locate python3-pip and python3-venv.

**Diagnosis:**

```bash
apt-cache policy python3-pip python3-venv
```

**Resolution:**

```bash
sudo apt update
sudo apt install -y git python3 python3-pip python3-venv nginx mysql-server
```

**Result:** Required packages were successfully installed.

**Lesson learned:** Refresh the local package index before installing dependencies on a newly provisioned Linux server.

## Incident 03 — MySQL Unknown Database

**Error:**

```text
ERROR 1049 (42000): Unknown database 'movie_rental'
```

**Diagnosis:** The application database user had been created and granted permissions, but the database itself was missing.

**Resolution:**

```sql
CREATE DATABASE IF NOT EXISTS movie_rental
CHARACTER SET utf8mb4;

SHOW DATABASES;
```

**Validation:**

```bash
mysql -h 127.0.0.1 -u movie_user -p movie_rental
```

**Lesson learned:** Database creation, user creation, and privilege assignment are separate operations.

## Incident 04 — MySQL Authentication Failure

**Error:**

```text
OperationalError: (1698, Access denied for user 'root'@'localhost')
```

**Diagnosis:** Flask was attempting to authenticate as root instead of the dedicated application user.

**Resolution:** Corrected the application's environment configuration to use the dedicated MySQL account.

```dotenv
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USER=movie_user
MYSQL_DATABASE=movie_rental
```

Credentials are intentionally omitted from this documentation.

**Validation:**

```bash
python -m flask init-db
python -m flask seed --no-demo-data
```

**Result:** Database tables were initialized and the movie catalog was successfully loaded.

**Lesson learned:** Always verify application configuration and database credentials before investigating deeper application failures.

## Incident 05 — SSH Banner Exchange Timeout

**Error:**

```text
Connection established.
Connection timed out during banner exchange.
```

**Diagnostic steps:**

- Tested TCP connectivity on port 22.
- Used SSH verbose mode.
- Verified EC2 system, instance and EBS status checks.
- Attempted an EC2 reboot.
- Recovered server access using EC2 Instance Connect.

**Result:** Remote access was restored.

**Root cause assessment:** Limited available memory was identified as a possible contributing factor. However, the exact cause of the SSH timeout was not conclusively established.

**Lesson learned:** Successful TCP connectivity does not guarantee that an application-level protocol is functioning correctly.

## Incident 06 — Limited EC2 Memory

**Environment:** t3.micro instance with 1 GiB RAM.

**Diagnosis:**

```bash
free -h
uptime
df -h /
```

The server had limited available memory and no configured swap space.

**Resolution:**

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Configured persistent swap activation through `/etc/fstab`.

Reduced Gunicorn to one worker:

```bash
gunicorn -w 1 -b 127.0.0.1:8000 run:app
```

**Validation:**

```bash
free -h
sudo swapon --show
```

**Evidence:**

![Swap configuration](../screenshots/04-swap-memory.png)

**Lesson learned:** Resource monitoring and memory optimization are important when deploying multiple services on small cloud instances.

Swap provides additional virtual memory but does not replace physical RAM.

## Incident 07 — External HTTP Connection Timeout

**Error:**

```text
ERR_CONNECTION_TIMED_OUT
```

**Diagnosis:**

Internal application connectivity was validated through Gunicorn and NGINX.

```bash
curl -i http://127.0.0.1:8000/healthz
curl -i http://127.0.0.1/healthz
```

Both application health checks succeeded. Inspection of the AWS Security Group revealed that inbound HTTP traffic was not authorized.

**Resolution:**

Added an inbound HTTP rule on TCP port 80 to the EC2 Security Group.

**Result:** ReelBox became accessible from an external web browser.

![NGINX health check](../screenshots/05-nginx-healthcheck.png)

![Successful AWS deployment](../screenshots/06-aws-deployment.png)

**Lesson learned:** When an application works internally but is inaccessible externally, investigate network access controls before modifying the application.

## Troubleshooting Methodology

1. Identify the exact error message.
2. Determine the affected infrastructure layer.
3. Test individual components.
4. Isolate the potential cause.
5. Apply a targeted solution.
6. Validate the result.
7. Document the incident and lessons learned.

## Skills Demonstrated

- Linux system administration
- AWS infrastructure troubleshooting
- Network connectivity diagnostics
- Database authentication and authorization
- Application configuration management
- Memory optimization
- HTTP health checks
- Technical documentation

## Conclusion

This deployment reinforced the importance of systematic troubleshooting, infrastructure visibility, resource management, and secure application configuration.

Rather than rebuilding the environment whenever an issue occurred, each problem was investigated individually and addressed through targeted configuration changes.

## Project Reference

Original ReelBox application:
https://github.com/labs-netdevspances/movie-rental-app

My contribution focuses on AWS deployment, infrastructure configuration, troubleshooting and documentation.
