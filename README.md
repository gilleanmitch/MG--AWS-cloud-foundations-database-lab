# MG--AWS-cloud-foundations-database-lab
Hands-on lab from AWS Academy Cloud Foundations: Launched a highly available Amazon RDS MySQL instance, configured security groups and DB subnet groups, and connected it to a web application.

## Overview

This lab focused on using **Amazon RDS** (Relational Database Service) to launch and configure a managed MySQL database instance in the AWS cloud. The goal was to understand how managed database services reduce operational overhead compared to self-managed databases on EC2.

## Lab Objectives

By completing this lab, I was able to:

- Launch an Amazon RDS DB instance with high availability
- Configure the DB instance to permit connections from a web server
- Open a web application and successfully interact with the database

## What I Built

- Created a **Security Group** to control inbound traffic to the RDS instance (port 3306)
- Created a **DB Subnet Group** spanning multiple Availability Zones
- Launched an **Amazon RDS MySQL** instance
- Configured the database to allow connections from an existing EC2 web server
- Verified connectivity by interacting with the database through a web application

## Key Skills Demonstrated

- Amazon RDS (MySQL)
- VPC Security Groups
- DB Subnet Groups
- High availability concepts with RDS
- Connecting application tier (EC2) to database tier
- Basic cloud networking and security best practices
