# AWS Project: Secure Multi-VPC Network Architecture with VPC Peering

## 📌 Project Overview
In this project, I designed and implemented a secure networking solution to enable private communication between distinct isolated networks (VPCs) within the AWS Cloud. The objective was to allow specific departments (**Marketing** and **Developer**) to access resources hosted in a central **Finance** VPC without exposing sensitive data to the public internet.

This implementation demonstrates proficiency in AWS Networking, specifically **VPC Peering**, **Route Table modifications**, and **CIDR block management**.

## 🏗️ Architecture Scenario
* **Source VPC A:** Developer Department
* **Source VPC B:** Marketing Department
* **Destination VPC:** Finance Department (contains sensitive databases/resources)
* **Challenge:** The Developer and Marketing teams needed low-latency, secure access to the Finance servers. Using the public internet or a VPN gateway was deemed unnecessary and less secure for internal AWS traffic.
* **Solution:** Established **VPC Peering Connections** to route traffic internally via AWS's private infrastructure.

## 🛠️ Technical Implementation Steps

### 1. Network Planning & CIDR Analysis
* Verified that the CIDR blocks of the Developer, Marketing, and Finance VPCs did not overlap (a prerequisite for successful VPC Peering).

### 2. Establishing Peering Connections
* Initiated a VPC Peering connection request from the **Developer VPC** to the **Finance VPC**.
* Initiated a separate Peering connection request from the **Marketing VPC** to the **Finance VPC**.
* Accepted both peering requests within the Finance VPC dashboard to establish the link.

### 3. Configuring Route Tables (Crucial Step)
Simply connecting the VPCs does not enable traffic flow. I had to manually update the **Route Tables** for each subnet to direct traffic correctly:
* **In the Developer & Marketing Route Tables:** Added a route sending traffic destined for the Finance VPC's CIDR block to the specific `peering-connection-id` target.
* **In the Finance Route Table:** Added return routes pointing back to the Developer and Marketing VPC CIDRs to ensure bidirectional communication.

### 4. Security & Verification
* Utilized **Network Reachability Analyzer** to verify that the packets could flow from the source instances to the destination private IPs.
* Ensured traffic remained entirely within the AWS backbone network, providing better security and lower latency compared to internet-based routing.

## 🚀 Key Takeaways & Skills Demonstated
* **AWS Networking:** Deep understanding of VPC isolation and how to bridge it securely using Peering.
* **Routing Logic:** Ability to manipulate Route Tables to control traffic flow between different network segments.
* **Security Best Practices:** Keeping internal traffic private (Private IP communication) rather than exposing endpoints to the public internet.
* **Troubleshooting:** Verifying connectivity across peered networks.

---
*This project was completed as part of a hands-on lab scenario simulating real-world enterprise network requirements.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#ffcc00', 'edgeLabelBackground':'#ffffff', 'tertiaryColor': '#f4f4f4'}}}%%
flowchart TB
    subgraph AWS_Region ["AWS Cloud Region"]
        direction LR
        
        %% Definitions
        subgraph DEV_VPC ["Developer VPC (Source)"]
            direction TB
            DevRT["Route Table Entry:<br>Destination: Finance CIDR<br>Target: Peering-Conn-1"]
        end

        subgraph MKT_VPC ["Marketing VPC (Source)"]
            direction TB
            MktRT["Route Table Entry:<br>Destination: Finance CIDR<br>Target: Peering-Conn-2"]
        end

        subgraph FIN_VPC ["Finance VPC (Target/Secure)"]
            direction TB
            FinRT["Route Table Entries:<br>Dest: Dev CIDR -> Target: PCX-1<br>Dest: Mkt CIDR -> Target: PCX-2"]
            Database[(Sensitive Database)]
            FinRT --> Database
        end
    end

    %% Peering Connections
    DEV_VPC <== "VPC Peering Connection 1<br>(Private Network Traffic)" ==> FIN_VPC
    MKT_VPC <== "VPC Peering Connection 2<br>(Private Network Traffic)" ==> FIN_VPC

    %% Style Settings
    classDef sourceVPC fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef targetVPC fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef routeTable fill:#fff9c4,stroke:#fbc02d,stroke-dasharray: 5 5;
    
    class DEV_VPC,MKT_VPC sourceVPC;
    class FIN_VPC targetVPC;
    class DevRT,MktRT,FinRT routeTable;
    
    linkStyle 0,1 stroke:#ff9800,stroke-width:4px;
```
