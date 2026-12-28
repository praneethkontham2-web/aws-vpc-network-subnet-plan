# aws-vpc-network-subnet-plan
AWS VPC Network and Subnet Plan

Project Overview

A practical cloud networking project focused on designing an AWS VPC and allocating IPv4 subnets.

What I learned

- VPC and CIDR fundamentals
- IPv4 subnet calculations
- 30% IP capacity planning
- Public, App and Data subnet architecture
- Non-overlapping subnet allocation
- Python IP validation using the ipaddress library
- Cloud network security basics

Tools Used

- AWS Networking Concepts
- Python
- GitHub

Project Files

- "Task_2_VPC_Network_and_Subnet_Plan.pdf" – Project documentation and architecture.

Objective

Design a secure production VPC with nine subnets across three Availability Zones.

Learning project – Cloud Computing / DevOps


Python code
import ipaddress

subnets = [
    "10.128.12.0/26",
    "10.128.0.0/22",
    "10.128.12.192/27",
    "10.128.12.64/26",
    "10.128.4.0/22",
    "10.128.12.224/27",
    "10.128.12.128/26",
    "10.128.8.0/22",
    "10.128.13.0/27"
]

networks = [ipaddress.ip_network(s) for s in subnets]

for i, a in enumerate(networks):
    for b in networks[i+1:]:
        assert not a.overlaps(b)

print("All 9 subnets are non-overlapping!")
