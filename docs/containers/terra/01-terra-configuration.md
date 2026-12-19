# Container Terra Configuration

## Objective

Complete the container configuration, making it fully operational and accessible through the network.

## Configuration

### Hostname

I configured the hostname inside the Debian system using `hostnamectl`, setting it permanently to `terra`.

<img width="628" height="237" alt="image" src="https://github.com/user-attachments/assets/f048826c-fbfb-4c94-b7ce-4343a342a404" />

### System Time

System containers generally share the host's system clock because they use the host kernel. Therefore, I only needed to configure the container's time zone to match the one used by the host.

<img width="685" height="188" alt="image" src="https://github.com/user-attachments/assets/74c8ecf0-b2fd-48e8-8517-8d0cb720c974" />

### Network Configuration

Debian uses `systemd-networkd` as its default network manager. However, I decided to standardize network management across the environment by replacing it with NetworkManager, which is also used on the host.

Since the virtual network interface was created by Incus rather than NetworkManager, it was not automatically managed by NetworkManager.

To make NetworkManager manage this interface, I created a connection profile under `/etc/NetworkManager/system-connections`, using the interface name as the filename, followed by the appropriate NetworkManager configuration extension.

In this file, I defined the settings required for the container's network connection. I also configured the DNS servers and disabled IPv6, since it would not be used in this environment.

The container's IP address and gateway had already been configured during the initial container creation stage, as documented in [First Container Creation](https://github.com/LOSLP/Milky-Way/blob/main/docs/containers/01-first-container-creation.md).

<img width="1181" height="695" alt="image" src="https://github.com/user-attachments/assets/1585e769-1850-4e7b-b390-d2925f7bfb08" />

### System Update

After establishing internet connectivity, I updated the Debian system to ensure that the installed packages were up to date.

<img width="834" height="192" alt="image" src="https://github.com/user-attachments/assets/b3624ac8-8dbe-49fc-834f-f4df5f2b9204" />

### User, Group, Bash, PAM and SSH Configuration

The user, group, Bash, PAM and SSH configurations follow the same standards previously established on the host. To avoid repeating the same explanations, I will only summarize the main points here.

I created two users:

- `voyager`: An intermediate account allowed to log in through SSH, without administrative privileges.
    
- `octavio`: The final administrative account, used to perform privileged operations.
    

The `voyager` user cannot switch directly to root because it does not have the required privileges and is also subject to the PAM restrictions. Administrative access must therefore be obtained by switching to `octavio` first.

The Bash and SSH configurations follow the same approach documented for the host. The SSH banner also follows the same configuration, with the container displaying its own hostname, `terra`, instead of `sol`.

For further details about these configurations, refer to the previous documentation: [Security Configuration](https://github.com/LOSLP/Milky-Way/blob/main/docs/host/03-security-configuration.md).

<img width="951" height="554" alt="image" src="https://github.com/user-attachments/assets/9994d324-7083-4ab0-b48c-872ab381a1d0" />

### Samba Installation and Configuration

The original purpose of this container was to operate as a file server using Samba 4. Therefore, I installed Samba and configured it to provide file-sharing services.
#### Samba User and Group

I created a dedicated group named `samba-users` and added the `octavio` user to it. I then added `octavio` to the Samba user database, allowing the account to authenticate when accessing the share.

<img width="999" height="94" alt="image" src="https://github.com/user-attachments/assets/4391a35b-963b-4110-b7a6-fdefa439b0c3" />

#### Shared Directory

I created a dedicated directory at `/srv/samba` to store the files made available through the Samba share.

I configured its ownership and permissions as follows:

- Owner: `root`
    
- Group: `samba-users`
    
- Permissions: `2770`
    

These permissions allow the owner and group to read, write and access the directory, while denying access to other users.

I also enabled the setgid bit on the directory. This ensures that files and subdirectories created inside it inherit the `samba-users` group, regardless of the primary group of the user creating them.

<img width="628" height="46" alt="image" src="https://github.com/user-attachments/assets/c48a1d3c-6bf9-4574-82d1-0c4997e3dfa1" />

#### Samba Configuration

Before modifying the Samba configuration, I backed up the original `smb.conf` file by copying it to `smb-bkp`.

I then cleared the original file and added the configuration required for this environment.

The configuration is organized into two sections:

- `[global]`: Defines the server identification, authentication settings and network access restrictions.
    
- `[files]`: Defines the shared directory and its access permissions.
    

The server uses user-level authentication (`security = user`). Network access is restricted through the configured interface and the `hosts allow` directive, which permits connections originating from the WireGuard network (`10.0.0.0/24`).

The `files` share points to `/srv/samba`. Directory browsing is disabled through `browseable = no`, but the share remains available for direct access.

Access is restricted to members of the `samba-users` group through `valid users`. The `write list` directive grants these users write access, overriding the default read-only behavior defined by `read only = yes`. Guest access is disabled.

The complete configuration is shown below.

<img width="617" height="814" alt="image" src="https://github.com/user-attachments/assets/f625a698-8842-4557-922f-f9f63197bb2b" />

Since the main purpose of this container is file sharing, I focused on the options required for this service rather than configuring additional Samba features, such as printer sharing.
### Firewall Configuration

I decided not to install or configure a separate firewall inside the container. Instead, the host remains responsible for firewall management across the environment.

This decision is based on the network architecture already implemented. Since the container does not have a public IP address and relies on the host for external network access, I considered it more practical to manage the firewall rules directly on the host.

This approach keeps a single firewall configuration responsible for controlling traffic to and from the container, making administration and auditing easier.
#### Host Firewall

To allow the container to initiate connections to devices connected through WireGuard, I added the following rule to `filter.nft`, under the `forward` chain:

```nft
iif "br-terra" oif "wg0" accept
```

This rule allows traffic forwarded from the `br-terra` bridge to the WireGuard interface.

The opposite direction, from WireGuard to `br-terra`, had already been configured and documented during the initial container creation stage.

I did not add specific port or source IP restrictions to these forwarding rules. At this stage, the WireGuard network only had my Windows machine as an authorized peer. Therefore, I chose to rely on WireGuard peer authentication to control which devices could establish connections through the VPN, rather than duplicating these restrictions in the host firewall.

This decision also allows the container to initiate connections to authorized devices on the WireGuard network without requiring additional firewall rules for each service or port.
#### Windows Firewall

To allow the container to access a shared directory on Windows, I also configured an inbound rule in Windows Defender Firewall.

The rule was associated with the WireGuard application and configured to allow incoming connections. I did not specify a particular port, since the communication was intended to take place through the WireGuard network.

I relied on the restricted set of authorized WireGuard peers to limit which devices could reach the Windows machine through the VPN.

On Windows, I created a directory named `smb` under `C:\` and shared it on the network. This allowed the Linux container to access the Windows share through the WireGuard connection.
### Connectivity Testing

After completing the configuration, I tested file sharing in both directions to verify that the Samba service and network access were working as expected.

**Windows to Linux**

I accessed the Samba share hosted on the `terra` container from Windows through the WireGuard connection. The connection was successful, confirming that the Windows client could access the Linux file server.

<img width="695" height="155" alt="image" src="https://github.com/user-attachments/assets/4dc60c1d-b37e-40f9-9a88-f1aeeeee3889" />

**Linux to Windows**

I also accessed the shared directory created on Windows (`C:\smb`) directly from the `terra` container. This test was successful as well, confirming that the container could initiate connections to Windows through the WireGuard network.

Both tests confirmed that file sharing was working in both directions and that the firewall and network configurations allowed the intended communication.

<img width="895" height="239" alt="image" src="https://github.com/user-attachments/assets/e9622b5e-a218-4bd1-af2e-b76c0b95b9b9" />
