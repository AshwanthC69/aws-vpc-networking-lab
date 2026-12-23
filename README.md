
# AWS VPC Networking Lab

Completed a hands-on AWS networking lab to understand how Virtual Private Cloud networking works.

## AWS Services and Concepts

- Amazon VPC
- IPv4 CIDR Blocks
- Subnets
- Route Tables
- Internet Gateway
- Availability Zones

## Practical Implementation

- Created a custom VPC with IPv4 CIDR `10.0.0.0/16`.
- Created a subnet with IPv4 CIDR `10.0.0.0/24`.
- Created and configured a dedicated route table.
- Attached an Internet Gateway to the VPC.
- Associated the developer subnet with the route table.
- Configured the default route `0.0.0.0/0` to the Internet Gateway.
- Verified route status and subnet association.

## Network Architecture

VPC → Subnet → Route Table → Internet Gateway

## Key Learnings

Understood IPv4 CIDR addressing, subnet configuration, route selection, public subnet routing and Internet Gateway connectivity.

**Environment:** AWS Management Console

This lab is part of my hands-on journey towards becoming a Cloud Engineer.

## Screenshots

### 1. VPC Overview

![VPC Overview](screenshots/01-vpc-list.webp)

### 2. VPC Resource Map

![VPC Resource Map](screenshots/02-vpc-resource-map.webp)

### 3. Subnet Details and Routes

![Subnet Details](screenshots/03-subnet-details-and-routes.webp)

### 4. Route Table Configuration

![Route Table](screenshots/04-route-table-details.webp)

# aws-vpc-networking-lab
Hands-on AWS VPC networking lab covering VPC, subnets, route tables and Internet Gateway configuration.

