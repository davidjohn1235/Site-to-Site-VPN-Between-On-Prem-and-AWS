# Site-to-Site-VPN-Between-On-Prem-and-AWS

## Objective

Create a Secure Hybrid Lab – Connected On-Prem GNS3 lab with Fortinet firewall as edge device to AWS VPC using a Site-to-Site VPN, ensuring secure hybrid connectivity.

### Skills Learned

- Hybrid Network Architecture Design – Planning and implementing secure connectivity between on-premises and cloud infrastructure.
- Fortinet Firewall Configuration – Setting up and managing FortiGate as an edge security device.
- Site-to-Site VPN Deployment – Configuring IPsec VPN tunnels for secure data exchange between environments.
- AWS Networking – Creating and managing VPCs, route tables, and security groups to integrate with on-prem networks.
- GNS3 Lab Simulation – Designing and testing network topologies in a virtual lab environment.
- Routing & Network Integration – Configuring static/dynamic routing for seamless interconnectivity.
- Security Best Practices – Applying encryption, firewall rules, and access controls to protect hybrid infrastructure.

### Tools Used

- GNS3 – Network simulation and topology design
- Fortinet FortiGate Firewall – Edge security device configuration and VPN setup
- AWS VPC – Cloud networking, routing, and security group configuration
- AWS Site-to-Site VPN – Secure IPsec connectivity between on-prem and AWS
- AWS Management Console & CLI – Resource provisioning and configuration
- Routing Protocols – Static routing / BGP (if used) for network integration
- Network Utilities – ping, traceroute, packet captures for connectivity testing

## Steps

On-Prem Lab Setup

Built a network topology in GNS3 simulating on-prem infrastructure.

Installed and configured a Fortinet FortiGate firewall as the edge device.

AWS Environment Preparation

Created an AWS VPC with appropriate subnets, route tables, and security groups.

Set up a Virtual Private Gateway (VGW) in AWS for VPN termination.

VPN Configuration

Configured an IPsec Site-to-Site VPN between FortiGate and AWS VGW.

Defined Phase 1 & Phase 2 settings (IKE, encryption, authentication, lifetimes).

Routing Integration

Added static routes (or BGP if dynamic routing used) to enable communication between AWS subnets and on-prem lab networks.

Security Hardening

Applied firewall policies on FortiGate to allow only necessary traffic.

Verified encryption and secure data flow over the tunnel.

Testing & Validation

Verified connectivity using ping, traceroute, and application tests between AWS instances and on-prem devices.

Performed failover and reconnection tests to ensure tunnel stability.

Documentation

Created detailed network diagrams, configuration backups, and step-by-step setup notes.
