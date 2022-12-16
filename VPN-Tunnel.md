# VPN Tunnel

## Site-to-Site VPN Defined
VPNs are the internets parents. Before the internet computers were connected between locations through a private network and TCP/IP. Modern VPNs are popular because people want to mask their IP addresses to browse safer. VPNs designed for recreational use aren't commercial grade.

## Understanding VPN and Its Types

### Remove Access VPNs
How people remote in to work and stuff. Comprised of a central location and multiple users. Often times used to provide location access. Users receive an experience similar to the central locations despite being able to access remotely.

### Intranet-based Site-to-Site
Linking several LANs to create a WAN. I'm sure there's some intricacy in these words that I'm missing, but it's just linking LANs together until I figure out what that is.

### Extranet-based Site-to-Site
Multiple entities connect to the VPN and chooses what they want to share. Seems pretty straight forward.

## How to Create a Site-to-Site VPN

### Creating an Internet-based Site-to-Site VPN
Utilizes existing network and the internet. Make a tunnel connecting two networks, requiring:
1. A base network somewhere
2. A satellite network somewhere else
3. A tunnel with security gateways on each end _are those really technical terms?_

Each gateway will encrypt the data to send to the other. Gateways can be configured to require credentials

### Creating an MPLS Site-to-Site VPN
Infrastructure is made by a VPD provider for companies to use. Utilizes labels instead of IP addresses. Allows a more direct transfer of data by avoiding extra routing. VPN provider will provide an MPLS-suitable switch that connects to a router, each site must have this switch.

### Why Implement a Site-to-Site VPN
Determining factors include but are not limited to:
1. Number of locations
2. Business size
3. Distance between locations
4. Resources intended for sharing

Basically you want a lot of all four to justify the VPN.

## 5 Key Components of a Site-to-Site VPN

### Watertight Security
Not air?

### Ease of Operations
Sections like this are why I never used to type up my notes.

### Simple and Secure Scalability
Same with this one.

### Business Continuity
Basically referencing remote backups.

### Flexible Deployment
This part also seems extremely intuitive.

## The Benefits of Managed VPN Services
Resource intensive to create and maintain, like creating the funding to buy your network back from the ransomware.

Page summarized from [fortinet.com What is a Site-to-Site VPN?](https://www.fortinet.com/fr/resources/cyberglossary/what-is-site-to-site-vpn)

