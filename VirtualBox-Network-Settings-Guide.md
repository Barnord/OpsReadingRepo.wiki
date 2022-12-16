# VirtualBox Network Settings

## Virtual Network Adapters
Each VM can utilize eight virtual network adapters called Network Interface Controllers (NIC). Only half can be configured with the gui, the rest need to be setup with the VBoxManage modifyvm command. VBoxManage is used in the terminal.

## Types of Virtual Network Adapters in VirtualBox
- AMD PCnet-PCI II (Am79C970A) Based on an AMD chip, can be used in pre 7 versions of windows.
- AMD PCnet-FAST III (Am79C973)Supported by almost all OSs that run on VB. GRUB can use this for network boot. You can tell it's AMD cause of the way that it is.
- Intel PRO/1000 MT Desktop (82540EM) Work good with vista and newer. Linux distros work well with it too.
- Intel PRO/1000 T Server (82543GC) Windows recognizes this by default.
- Intel PRO/1000 MT Server (82545EM) Useful for importing OVF templates from other platforms. Can facilitate import process.
- Paravirtualized Network Adapter (virtio-net) Uses a guest OS to provide a software interface to avoid emulating hardware.

### Jumbo frames support
Jumbo frames are ethernet frames that can carry packets larger than 1500 bytes. For use only with intel VNAs configured for bridged mode. DOES NOT WORK WITH AMD.

## VirtualBox Network Modes
### Not attached
Like a cable. Why did I give this its own header?

### NAT
The default. Guest VM's can access physical LANs with a virtual Network Address Translation (NAT) device. External networks are also accessible from a guest OS. Guest machines aren't accessible from a host machine, or from other machines on the network when NAT mode is active. Good for simple internet access.

IP Addresses of VM network adapters are obtained through DHCP & IP addresses of networks used in this mode cannot be changed in the GUI. A virtual NAT device will use the physical network adapter of the VB host as an external network interface. The default address used by the virtual DHCP server will be 10.0.2.2 network mask is 255.255.255.0. This is true even when multiple VMs are running in Nat mode, they'll be isolated in their networks.

Use VboxManage to enable NAT mode with the command `VBoxManage modifyvm VM_NAME --VNA# nat`

### NAT Network
Like NAT mode on a router. Can link multiple VMs. Can access physical network hosts and external networks inc. internet. External machines cannot access the VMs in the Nat network. Built-in VirtualBox NAT router uses a physical network interface controller as an external network interface.

The default address of the NatNetwork is 10.0.2.0/24, default gateway IP is 10.0.2.1. Settings can be editted in the GUI, new Nat networks can be added with VBoxManage with `VBoxManage natnetwork add --netname ACTUALNETNAME --network "NETADDRESS" --enable`
Configure a VM network adapter to use NAT Network mode with `VBoxManage modifyvm VM_name --FIRSTVNA natnetwork`
May need to restart VM afterwards.

### Bridged Adapter
Physical connections only? Low level wifi features disabled in guest OS. Promiscuous mode makes the network adapter pass all received traffic. Promiscuous mode allows the physical network adapter to have multiple MAC addresses. Most wireless netowrk adapters don't support promiscuous mode, but it's usefule for network testing and security audits.

### Internal Network
Can be used for modelling real networks as VMs connected to this can communicate with each other, but not the host machine, or any other hosts on the physical or external networks.

### Host-only Adapter
Used for communicating between a host and guests. VMs can communicate with each other and the host machine, and the host machine can access all the VMs.

### Generic Driver
Allows you to share generic network interface. Users select the appropriate driver to be distributed with an extension pack or VirtualBox. Has two sub-modes:
- UDP Tunnel, VMs running on different hosts can communicate transparently by using an existing network infrastructure.
- VDE Networking, VMs can connect to a virtual distributed switch on Linux or FreeBSD. Standard VirtualBox packages don't include this feature.

Summarized from [nakivo.com virtualbox network settings guide.](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)