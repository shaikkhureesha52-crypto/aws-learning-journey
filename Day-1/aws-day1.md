# VPC (Virtual Private Cloud)

Amazon VPC is a service that allows users to create an isolated virtual network within AWS.

It provides control over networking resources such as:

- IP address ranges
- Subnets
- Route tables
- Internet gateways
- NAT gateways
- Security groups
- Network ACLs

## Public Subnet

A public subnet is a subnet that has a route to an Internet Gateway.

## Private Subnet

A private subnet does not have a direct route to an Internet Gateway.

## Internet Gateway

An Internet Gateway enables communication between a VPC and the internet.

## Route Table

A route table contains rules that determine where network traffic is directed.

## NAT Gateway

A NAT Gateway allows instances in private subnets to initiate outbound internet connections.

## Security Group

A Security Group acts as a virtual firewall that controls inbound and outbound traffic.

## NACL (Network Access Control List)

A NACL is a subnet-level firewall that controls inbound and outbound traffic.
