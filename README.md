# AWS VPC Peering: Private Connectivity Between Two VPCs

This project demonstrates private network connectivity between two Amazon
Virtual Private Clouds (VPCs) using AWS VPC Peering. EC2 instances in private
subnets communicate over private IPv4 addresses, while SSH access is secured
through a Bastion Host in VPC A.

## Project Details

| Item | Configuration |
| --- | --- |
| Cloud provider | Amazon Web Services (AWS) |
| Region | Asia Pacific (Sydney), `ap-southeast-2` |
| VPC peering connection | `pcx-048519b0553bb2ff9` |
| Operating system | Amazon Linux 2023 |
| Bastion host | `ewb-bastion` |
| Application instances | `ewb-app-a`, `ewb-app-b` |

## Architecture

```mermaid
flowchart TB
    User["USER"]
    IGW["Internet Gateway"]

    subgraph VPC_A["VPC-A"]
        direction LR
        PublicSubnet["Public Subnet"]
        Bastion["Bastion Host<br/>ewb-bastion"]
        PrivateSubnetA["Private Subnet"]
        AppA["ewb-app-a<br/>10.10.2.10"]
        PublicSubnet --- Bastion
        PublicSubnet --> PrivateSubnetA
        PrivateSubnetA --- AppA
    end

    subgraph Peering[" "]
        direction LR
        PeeringConnection((" "))
    end

    subgraph VPC_B["VPC-B"]
        direction LR
        PrivateSubnetB["Private Subnet"]
        AppB["ewb-app-b<br/>10.20.1.82"]
        PrivateSubnetB --- AppB
    end

    User --> IGW
    IGW --> PublicSubnet
    PrivateSubnetA <-->|VPC Peering| PeeringConnection
    PeeringConnection <-->|VPC Peering| PrivateSubnetB
```
## Objectives

- Create two isolated VPCs with non-overlapping CIDR blocks.
- Configure public and private subnets.
- Deploy EC2 instances in both VPCs.
- Configure an Internet Gateway for Bastion Host access.
- Establish an active VPC Peering connection.
- Update route tables for bidirectional private communication.
- Secure SSH access with a Bastion Host.
- Test ICMP connectivity and controlled Security Group failures.

## AWS Resources

### VPC A

| Resource | Name | Configuration |
| --- | --- | --- |
| VPC | `ewb-vpc-a` | `10.10.0.0/16` |
| Public subnet | `ewb-a-public` | `10.10.1.0/24` |
| Private subnet | `ewb-a-private` | `10.10.2.0/24` |
| Internet Gateway | `ewb-igw-a` | Attached to VPC A |
| Bastion Host | `ewb-bastion` | `10.10.1.10` |
| Application instance | `ewb-app-a` | `10.10.2.10` |

### VPC B

| Resource | Name | Configuration |
| --- | --- | --- |
| VPC | `ewb-vpc-b` | `10.20.0.0/16` |
| Private subnet | `ewb-b-private` | `10.20.1.0/24` |
| Application instance | `ewb-app-b` | `10.20.1.82` |

### Route Tables

| Route table | Associated subnet | Destination | Target |
| --- | --- | --- | --- |
| `ewb-rt-a-public` | VPC A public | `10.10.0.0/16` | Local |
| `ewb-rt-a-public` | VPC A public | `10.20.0.0/16` | VPC peering |
| `ewb-rt-a-public` | VPC A public | `0.0.0.0/0` | Internet Gateway |
| `ewb-rt-a-private` | VPC A private | `10.10.0.0/16` | Local |
| `ewb-rt-a-private` | VPC A private | `10.20.0.0/16` | VPC peering |
| `ewb-rt-b-private` | VPC B private | `10.20.0.0/16` | Local |
| `ewb-rt-b-private` | VPC B private | `10.10.0.0/16` | VPC peering |

## Security Configuration

- The Bastion Host accepts SSH from an authorized client public IP.
- Application instances have no public IPv4 addresses.
- SSH access to private instances uses SSH ProxyJump through the Bastion Host.
- Security Groups allow only the required SSH and ICMP traffic.
- App-A allows ICMP requests from App-B (`10.20.1.82/32`).
- App-B allows ICMP requests from App-A (`10.10.2.10/32`).
- Default outbound rules permit outbound traffic.

## Implementation

1. Created VPC A and VPC B with separate CIDR blocks.
2. Created public and private subnets.
3. Attached an Internet Gateway to VPC A.
4. Created and associated route tables.
5. Created Security Groups for each EC2 role.
6. Launched the Bastion Host and two private application instances.
7. Established and accepted the VPC Peering connection.
8. Added cross-VPC routes to both route tables.
9. Connected to private instances through SSH ProxyJump.
10. Tested bidirectional ping connectivity and Security Group failure recovery.

## Connectivity Tests

| Test | Source | Destination | Result |
| --- | --- | --- | --- |
| Baseline ping | App-A | App-B | Packet loss before route and peering setup |
| Forward ping | App-A (`10.10.2.10`) | App-B (`10.20.1.82`) | 4 received, 0% packet loss |
| Reverse ping | App-B (`10.20.1.82`) | App-A (`10.10.2.10`) | 4 received, 0% packet loss |
| SSH through Bastion | Local machine | App-B | Successful |
| Controlled ICMP failure | App-A | App-B | Ping blocked after removing the App-B ICMP rule |
| Connectivity recovery | App-A | App-B | Ping restored after restoring the ICMP rule |

Example SSH flow:

```text
Local Machine -> Bastion Host -> App-A or App-B
```

```bash
ssh -J ec2-user@<BASTION_PUBLIC_IP> ec2-user@10.10.2.10
ssh -J ec2-user@<BASTION_PUBLIC_IP> ec2-user@10.20.1.82
```

## Repository Structure

```text
EWB-AWS-VPC-Peering/
├── README.md
├── docs/
│   ├── configuration.md
│   └── Jishan_Ali_EWB_VPC_Peering.pdf
└── screenshots/
    ├── 1-VPC-Configuration.png
    ├── 2-Subnet Configuration.png
    ├── 3-Security-Group.png
    ├── 4-EC2-Instance.png
    ├── 5-Internet-Gateway.png
    ├── 6-Route-Tables.png
    ├── 7-Baseline-ping-failure.png
    ├── 8-Forward-Ping-Successful.png
    ├── 9-Reverse-Ping-Success.png
    ├── 10-ssh-through-bastion.png
    ├── bastion-host-name.png
    ├── Inbound-Rule-Of-bastion.png
    ├── Inbound-Rule-Of-App-a.png
    ├── Inbound-Rule-Of-App-b.png
    ├── Resource-map-for-vpc-a.png
    ├── ssh-app-a.png
    └── ssh-app-b.png
```

## Documentation

- [Network configuration](docs/configuration.md)
- [Final project report](docs/Jishan_Ali_EWB_VPC_Peering.pdf)

## Learning Outcomes

- Configured AWS VPCs, subnets, route tables, and Internet Gateways.
- Established private communication with VPC Peering.
- Used EC2 private IP addresses across separate VPCs.
- Secured SSH access through a Bastion Host.
- Configured and troubleshot Security Group rules.
- Verified network recovery after controlled failure testing.

## Conclusion

The project successfully established bidirectional private communication
between two independent AWS VPCs. The instances remained without public IPv4
addresses, and SSH access was restricted to a Bastion Host.
