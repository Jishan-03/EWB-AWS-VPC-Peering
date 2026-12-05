# AWS VPC Peering – Network Configuration

## 1. Project Information

| Parameter             | Configuration                            |
| --------------------- | ---------------------------------------- |
| Project Name          | AWS VPC Peering – Connect Two VPCs       |
| Cloud Provider        | Amazon Web Services (AWS)                |
| AWS Region            | Asia Pacific (Sydney)                    |
| Region Code           | `ap-southeast-2`                         |
| Operating System      | Amazon Linux 2023                        |
| Instance Type         | `t3.micro`                               |
| VPC Peering Status    | Active                                   |

## 2. VPC Configuration

Two separate VPCs were created to demonstrate private communication through VPC Peering.

| Parameter  | VPC A                    | VPC B                    |
| ---------- | ------------------------ | ------------------------ |
| VPC Name   | `ewb-vpc-a`              | `ewb-vpc-b`              |
| VPC ID     | `vpc-05f4c7c9e335e9077`  | `vpc-02186297c8f4095da`  |
| IPv4 CIDR  | `10.10.0.0/16`           | `10.20.0.0/16`           |
| Region     | `ap-southeast-2`         | `ap-southeast-2`         |

## 3. Subnet Configuration

### VPC A – Subnets

| Parameter         | Public Subnet       | Private Subnet       |
| ----------------- | ------------------- | -------------------- |
| Subnet Name       | `ewb-a-public`      | `ewb-a-private`      |
| CIDR Block        | `10.10.1.0/24`      | `10.10.2.0/24`       |
| Availability Zone | `ap-southeast-2a`   | `ap-southeast-2a`    |
| Purpose           | Bastion Host access | Application instance |

### VPC B – Subnet

| Parameter              | Configuration        |
| ---------------------- | -------------------- |
| Subnet Name            | `ewb-b-private`      |
| CIDR Block             | `10.20.1.0/24`       |
| Availability Zone      | `ap-southeast-2a`    |
| Purpose                | Application instance |
| Public IPv4 Assignment | Disabled             |

## 4. EC2 Instance Configuration

Three EC2 instances were launched using Amazon Linux 2023.

| Instance Name  | VPC   | Private IPv4   | Public IPv4   | Subnet  |
| -------------- | ----- | -------------- | ------------- | ------- |
| `ewb-bastion`  | VPC A | `10.10.1.10`   | `3.107.181.8` | Public  |
| `ewb-app-a`    | VPC A | `10.10.2.10`   | Not assigned  | Private |
| `ewb-app-b`    | VPC B | `10.20.1.82`   | Not assigned  | Private |

> **Important:** The application instances do not have public IPv4 addresses. They are accessed through the Bastion Host using SSH ProxyJump.

## 5. Internet Gateway Configuration

| Parameter              | Configuration                              |
| ---------------------- | ------------------------------------------ |
| Internet Gateway Name  | `ewb-igw-a`                                |
| Attached VPC           | `ewb-vpc-a`                                |
| Purpose                | Internet connectivity for the public subnet |
| Default Internet Route | `0.0.0.0/0`                                |

No Internet Gateway was attached to VPC B.

## 6. VPC Peering Configuration

| Parameter               | Configuration          |
| ----------------------- | ---------------------- |
| Peering Connection Name | `ewb-a-b-peer`         |
| Peering Connection ID   | `pcx-048519b0553bb2ff9` |
| Requester VPC           | `ewb-vpc-a`            |
| Accepter VPC            | `ewb-vpc-b`            |
| Requester CIDR          | `10.10.0.0/16`         |
| Accepter CIDR           | `10.20.0.0/16`         |
| Connection Status       | Active                 |
| Region                  | `ap-southeast-2`       |

The VPC Peering connection allows private network communication between the two VPCs.

## 7. Route Table Configuration

The following routes were configured to enable communication between the VPCs.

### 7.1 Route Table – ewb-rt-a-public

**Associated subnet:** `ewb-a-public`

| Destination CIDR | Target                  | Purpose                    |
| ---------------- | ----------------------- | -------------------------- |
| `10.10.0.0/16`   | Local                   | Communication within VPC A |
| `10.20.0.0/16`   | `pcx-048519b0553bb2ff9` | Communication with VPC B   |
| `0.0.0.0/0`      | Internet Gateway        | Internet access            |

### 7.2 Route Table – ewb-rt-a-private

**Associated subnet:** `ewb-a-private`

| Destination CIDR | Target                  | Purpose                    |
| ---------------- | ----------------------- | -------------------------- |
| `10.10.0.0/16`   | Local                   | Communication within VPC A |
| `10.20.0.0/16`   | `pcx-048519b0553bb2ff9` | Communication with VPC B   |

### 7.3 Route Table – ewb-rt-b-private

**Associated subnet:** `ewb-b-private`

| Destination CIDR | Target                  | Purpose                    |
| ---------------- | ----------------------- | -------------------------- |
| `10.20.0.0/16`   | Local                   | Communication within VPC B |
| `10.10.0.0/16`   | `pcx-048519b0553bb2ff9` | Communication with VPC A   |

## 8. Security Group Configuration

Security Groups were configured to control SSH and ICMP traffic.

### 8.1 Bastion Host – ewb-sg-bastion

| Type | Protocol | Port | Source                            | Purpose           |
| ---- | -------- | ---- | --------------------------------- | ----------------- |
| SSH  | TCP      | 22   | Authorized client public IP `/32` | Secure SSH access |

### 8.2 Application A – ewb-sg-app-a

| Type                   | Protocol | Port | Source          | Purpose                  |
| ---------------------- | -------- | ---- | --------------- | ------------------------ |
| SSH                    | TCP      | 22   | `10.10.1.10/32` | SSH through Bastion Host |
| ICMP IPv4 Echo Request | ICMP     | N/A  | `10.20.1.82/32` | Allow ping from App-B    |

### 8.3 Application B – ewb-sg-app-b

| Type                   | Protocol | Port | Source          | Purpose                  |
| ---------------------- | -------- | ---- | --------------- | ------------------------ |
| SSH                    | TCP      | 22   | `10.10.1.10/32` | SSH through Bastion Host |
| ICMP IPv4 Echo Request | ICMP     | N/A  | `10.10.2.10/32` | Allow ping from App-A    |

**Outbound Rules:** Default outbound traffic was allowed.

## 9. SSH Access Configuration

SSH access to private instances was configured through the Bastion Host using the SSH ProxyJump feature.

**Connection flow:**

```text
Local Machine → Bastion Host → Private EC2 Instance
```

Example SSH commands:

```bash
ssh ewb-bastion
ssh ewb-app-a
ssh ewb-app-b
```

The private application instances were accessed without assigning them public IPv4 addresses.

## 10. Connectivity Testing

The following tests were performed to verify VPC Peering connectivity.

### Test 1 – Baseline Connectivity

- **Source:** App-A (`10.10.2.10`)
- **Destination:** App-B (`10.20.1.82`)

```bash
ping -c 4 10.20.1.82
```

**Result:** 100% packet loss before the required peering connectivity and routing configuration was completed.

### Test 2 – Forward Connectivity

- **Source:** App-A
- **Destination:** App-B

```bash
ping -c 4 10.20.1.82
```

**Result:** 4 packets transmitted, 4 received, 0% packet loss.

### Test 3 – Reverse Connectivity

- **Source:** App-B
- **Destination:** App-A

```bash
ping -c 4 10.10.2.10
```

**Result:** 4 packets transmitted, 4 received, 0% packet loss.

### Test 4 – SSH Through Bastion Host

```bash
ssh ewb-app-b
```

**Result:** Successfully connected to App-B through the Bastion Host.

### Test 5 – Controlled Failure

The ICMP Echo Request inbound rule on App-B was temporarily removed.

**Result:** Ping communication from App-A failed as expected.

After restoring the Security Group rule, connectivity was successfully recovered.

## 11. Verification Summary

| Verification Item       | Expected Outcome | Observed Result |
| ----------------------- | ---------------- | --------------- |
| VPC Peering             | Active           | Active          |
| App-A Public IPv4       | Not assigned     | Not assigned    |
| App-B Public IPv4       | Not assigned     | Not assigned    |
| App-A to App-B Ping     | Successful       | Successful      |
| App-B to App-A Ping     | Successful       | Successful      |
| SSH Through Bastion     | Successful       | Successful      |
| Controlled ICMP Failure | Ping blocked     | Verified        |
| Connectivity Recovery   | Ping restored    | Verified        |

## 12. Conclusion

The network configuration successfully established private communication between two independent AWS VPCs using VPC Peering.

The project demonstrates subnet configuration, route table management, Security Group rules, private IP communication, and secure SSH access through a Bastion Host.

All connectivity tests were performed using the private IP addresses of the EC2 instances.
