# AWS DevOps Engineer Internship Assignment

## Name
Manoranjani ES

## College
Bannari Amman Institute of Science and Technology

## Branch
Electrical and Electronics Engineering

## Objective
The objective of this assignment is to host a simple website on an AWS EC2 instance using Nginx.

## EC2 Setup
- Created an Ubuntu EC2 instance.
- Created a Security Group.
- Allowed SSH (22) and HTTP (80) ports.
- Connected to the EC2 instance.

## Nginx Installation
I updated the packages and installed Nginx using the following commands:

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

## Linux Commands Used

```bash
sudo systemctl restart nginx
df -h
free -h
ps -ef
```

## Website Hosting
I created a simple HTML page with my name, college, branch, email, and current date. I replaced the default Nginx page with my HTML page and verified it using the EC2 Public IP.

## Files
- index.html
- README.md
