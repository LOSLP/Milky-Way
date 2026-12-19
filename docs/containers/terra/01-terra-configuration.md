# First Container Creation

## Objective

Perform the necessary configurations to create the first container in the infrastructure.
## Context

This documentation was prepared after resolving issue INC-Incorrect Storage Partitioning. For details about the changes made during that stage, refer 
to [Incorrect Storage Partitioning](https://github.com/LOSLP/Milky-Way/blob/main/docs/incidents/02-incorrect-storage-partitioning.md).

## Configuration

### Incus Installation

Incus was not available for installation through the default Rocky Linux repositories. To install it, I first had to enable the CRB repository and add and enable the Incus packages hosted 
on COPR. Only after completing these steps was I able to install Incus.

<img width="1014" height="283" alt="image" src="https://github.com/user-attachments/assets/c35ee910-c1e5-4372-89ab-62ccb2736ecf" />

### Bridge Configuration

Although there are several ways to configure container networking, I decided to use a Linux bridge. Since my networking knowledge was still limited at this stage, I considered a bridge a 
simpler option to configure and manage.

The networking architecture is relatively straightforward. A virtual Ethernet (veth) interface connects the container to the bridge on the host. The bridge provides Layer 2 connectivity, 
while the host handles IPv4 forwarding between the bridge network and its primary network interface. NAT is then used to allow containers to access the internet through the host.

Incus allows users to create and manage bridge interfaces directly. This approach provides several conveniences, such as DHCP and firewall management. However, I decided to create the bridge 
manually and configure Incus to use it.

I chose this approach because I wanted to understand how Linux bridges work and gain more control over the network configuration. By managing the bridge externally, both the bridge 
configuration and firewall rules remain under my responsibility, rather than being managed by Incus.

Rocky Linux comes with NetworkManager enabled by default, so I used it to create and configure the bridge.

I named the bridge `br-terra` and assigned it the IPv4 address `10.10.10.1/24`, establishing the `10.10.10.0/24` network.

I chose this name because I intend to connect a container running Samba 4 to this bridge.

Initially, I created only one bridge. However, I plan to create a separate bridge for each container in the future, providing network isolation by placing each container on a different 
network.

<img width="1181" height="767" alt="image" src="https://github.com/user-attachments/assets/ed018f71-9914-49cd-a52b-0c23525b5563" />

### Storage Configuration

Using the Logical Volume previously dedicated to Incus, I mounted its filesystem under `/srv/incus`.

I then created an Incus storage pool named `incus`, configured to use that directory.

This storage pool will be used to store the containers and their associated files.

<img width="680" height="249" alt="image" src="https://github.com/user-attachments/assets/03fe7b43-160b-46fd-8ad5-f34d2461fc3f" />

### User Namespace Configuration

I configured subordinate UID and GID ranges for the root user on the host. The purpose is to ensure that root and other users inside the containers do not share the same UID and GID values 
as users on the Data Center host.

This adds an additional layer of isolation. If a container is compromised, the root user inside it will not automatically have root privileges on the host.

To accomplish this, I added the following entries to `/etc/subuid` and `/etc/subgid`:

```text
root:1000000:1048576
```

This configuration defines a range of 1,048,576 subordinate UIDs and GIDs starting at ID 1000000, available for user ID mapping.

Although the containers are created and managed by root on the host, this mapping also applies to root and other users inside the containers.

As a result, root inside a container has UID and GID 0 within that container, but its corresponding IDs on the Data Center host are mapped to values within the configured subordinate ranges.

When configuring the container profile, I will use the `security.idmap.isolated` setting. This instructs Incus to allocate separate UID and GID mapping ranges for each container.

Each isolated container receives its own range of 65,536 UIDs and GIDs, selected from the ranges defined in `/etc/subuid` and `/etc/subgid`.

This prevents containers from sharing the same mapped user ID ranges and provides an additional layer of isolation between them.

<img width="512" height="179" alt="image" src="https://github.com/user-attachments/assets/7687859d-ca93-4af8-a259-c25ef59c593e" />

### Initial Profile Creation

Incus allows configuration profiles to be created and assigned to containers. Once a profile is attached to a container, the container inherits the configuration defined in that profile.

Initially, I created a single profile dedicated to the container that will host Samba 4. For this reason, I named it `samba-server`.

The profile includes the following configurations:

- Automatic container startup after the host boots.
    
- CPU limit of 1 core.
    
- Memory limit of 1 GiB.
    
- Process limit of 200.
    
- UID/GID mapping isolation.
    
- Network interface type set to bridge.
    
- Network bridge set to `br-terra`.
    
- Virtual network interface using the `nic` device type.
    
- Root disk mounted at `/`.
    
- Storage pool set to `incus`.
    
- Disk device type set to `disk`.

<img width="603" height="523" alt="image" src="https://github.com/user-attachments/assets/34690651-c685-4e3f-b617-583a045c7ec9" />

### Initial Container Creation

I decided to use system containers in my infrastructure and selected Debian Trixie as the operating system for my first container.

Following my infrastructure planning, I named the first container `terra`.

I assigned the previously created `samba-server` profile to it, allowing the container to inherit the configurations defined in that profile.

When the container started, Incus created its virtual network interface. However, since I was not using an Incus-managed bridge, the network interface did not receive an IP address 
automatically through DHCP.

Therefore, I manually assigned an IP address to the interface. Following the address range configured for the bridge, I selected `10.10.10.2/24`.

I also configured the container's route using the IP address of the `br-terra` bridge (`10.10.10.1`) as its gateway.

<img width="1014" height="319" alt="image" src="https://github.com/user-attachments/assets/aee3b1ad-8a3d-4cd8-a44c-961995d9e4be" />

### Firewall Configuration

In addition to the firewall rules that were already in place, I created new rules to allow the container to access the internet.

Initially, this connectivity will be necessary to update the operating system and install Samba 4.

I also decided to organize the firewall rules into separate files instead of keeping everything in a single file, as I had previously done with `firewall.nft`.

I created two files:

- `filter.nft`: Contains the filtering tables and their associated rules.
    
- `nat.nft`: Contains the NAT tables and their associated rules.
    

This organization makes the firewall configuration easier to manage and maintain.

The new filtering rules are as follows:

**Input:**

- Allow network traffic arriving from the `br-terra` bridge to the Data Center host.
    

**Forward:**

- Allow SSH traffic from the WireGuard interface to the `terra` container through the `br-terra` bridge.
    
- Allow network traffic forwarded from the `br-terra` bridge to the Data Center network interface `ens18`.
    
- Allow network traffic forwarded from the WireGuard interface to the `br-terra` bridge.
    
- Allow established and related connections.
    

The NAT rules are:

- Apply masquerading to traffic originating from the `br-terra` network and leaving through the Data Center network interface `ens18`. This allows the containers to access external
networks without requiring a fixed source IP address.

<img width="889" height="840" alt="image" src="https://github.com/user-attachments/assets/f8fdc304-26b4-41c9-800f-3b4eb14eed33" />

### Kernel Configuration

I also had to modify a kernel setting to allow the Data Center host to forward IPv4 traffic between network interfaces.

Even with the appropriate firewall rules in place, traffic forwarding would not work without enabling this kernel feature.

To make this configuration persistent, I created a file named `01-rede.conf` under `/etc/sysctl.d`.

Inside the file, I added the following setting:

```ini
net.ipv4.ip_forward = 1
```

This enables IPv4 forwarding, allowing the server to operate as a router and forward packets between network interfaces.

After creating the file, I executed the following command to load and apply the system's sysctl configurations:

```bash
sysctl --system
```

It would also be possible to enable IPv4 forwarding directly through a command. However, that approach would not provide the persistent configuration I wanted.

By storing the setting in `/etc/sysctl.d`, the system automatically loads it during startup, ensuring that IPv4 forwarding remains enabled after server reboots.

<img width="797" height="215" alt="image" src="https://github.com/user-attachments/assets/60a03e91-3d78-4241-a6d6-9a189e80f156" />

### WireGuard Configuration

Since I intend to access the container directly without first logging in to the Data Center host, I plan to configure SSH on the container later, allowing connections only through the 
WireGuard interface.

To prepare for this, I added the container's IP address (`10.10.10.2/32`) to the `AllowedIPs` setting in the WireGuard peer configuration on my Windows client, alongside the existing 
WireGuard network (`10.0.0.0/24`).

This configuration allows the Windows client to route traffic destined for the container through the WireGuard tunnel, in addition to accessing the Data Center host.

Since IPv4 forwarding is enabled on the Data Center host and the firewall rules allow traffic to be forwarded from the WireGuard interface to the `br-terra` bridge, the host forwards 
incoming requests to the container's internal IP address.

This allows me to access the container directly through SSH over the VPN, without requiring a public IP address on the container or an intermediate SSH session to the Data Center host.

<img width="425" height="154" alt="image" src="https://github.com/user-attachments/assets/44517f96-4adb-4a2f-ad21-a808bacece35" />
