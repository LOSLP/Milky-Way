# Security Configuration

## Objective

Perform the initial security configurations of the operating system.
## Configurations

### Group Creation

I created a group named `ssh-users` and added the `voyager` user to it. This group will be used to control SSH access to the server.

<img width="871" height="49" alt="image" src="https://github.com/user-attachments/assets/18390800-f8e8-4275-862f-35239dfa0ee0" />

### SSH Architecture

#### SSH Configuration

OpenSSH was installed during the operating system installation. I made several changes to its configuration to reduce the risk of unauthorized 
access to the server.

By default, the selected Rocky Linux image uses an `Include` directive in the main SSH configuration file, `sshd_config`. This directive allows 
the SSH daemon (`sshd`) to read additional configuration files from the `/etc/ssh/sshd_config.d` directory.

The directory initially contained a default configuration file with a single rule allowing root login over SSH.

I decided to preserve this default configuration structure because I consider it easier to manage. To do so, I renamed the existing file 
to `01-ssh.conf` and modified its settings.

The following rules were configured in this file:

- Disabled root login over SSH.
    
- Disabled password-based authentication, allowing login only through SSH keys.
    
- Enabled public key authentication.
    
- Restricted SSH access to members of the `ssh-users` group.
    
- Limited the maximum number of authentication attempts to three.
    
- Set the SSH port to `22`.
    
- Disabled SSH tunneling.
    
- Disabled X11 forwarding over SSH.

<img width="585" height="668" alt="image" src="https://github.com/user-attachments/assets/c6836594-8099-4d4e-8dca-e3db6e674571" />

#### SSH Key Configuration

I generated an Ed25519 SSH authentication key pair using PuTTY Key Generator. The private key was stored securely on my workstation, while the 
public key was stored on the server.

To organize the public keys, I created a directory named `Authorized_Keys` under `/etc/ssh`.

This directory is intended to store the public keys of all users authorized to access the server. Each user has a separate file named after 
their username, containing their individual public key.

The directory and file permissions were configured as follows:

- The `Authorized_Keys` directory is owned by `root:root`, with permissions set to `755`.
    
- Each user's key file is owned by `root`, while its group ownership corresponds to the user's primary group. File permissions are set to `640`.
    
This permission structure prevents users from modifying or deleting their own login keys. It also makes server auditing easier, since all 
authorized public keys are centralized in a directory exclusively controlled by root.

By default, SSH looks for public keys in the user's home directory, using the `~/.ssh/authorized_keys` path. To use the centralized directory, 
I modified the `AuthorizedKeysFile` directive in `sshd_config` to point to `/etc/ssh/Authorized_Keys/%u`.

I designed this approach based on my current understanding of SSH security and the options available for controlling public key access.

Although users have read access to the directory, they cannot modify its contents. Each user can read their own public key file but cannot 
access the files belonging to other users.

Therefore, if the `voyager` account were compromised, an attacker could access the directory and identify the existence of other users, 
but would only be able to read the public key associated with `voyager`. The attacker would not be able to modify the directory or access the 
other users' public keys.

<img width="631" height="119" alt="image" src="https://github.com/user-attachments/assets/9036b20b-841e-437f-a6d3-bf196e223cf3" />

#### Login Banner Configuration

To make server identification easier, I configured a banner displayed during SSH login.

I stored the banner text in the default `/etc/issue.net` file and created a separate configuration file named `02-ssh_banner.conf` inside 
`/etc/ssh/sshd_config.d`. This file points the SSH banner directive to `issue.net`.

Since `sshd` was already configured to read `.conf` files from this directory, the configuration worked as expected.

I chose to keep the banner configuration separate from `01-ssh.conf` to avoid mixing the main SSH settings with additional configuration 
options.

<img width="934" height="427" alt="image" src="https://github.com/user-attachments/assets/76fdbac2-c211-420e-b54f-cd26623f7575" />

### PAM Configuration

To add another layer of protection against unauthorized privilege escalation, I used the knowledge I acquired while studying PAM to create 
a rule preventing the `voyager` user from using the `su` command to become root.

If the `voyager` account were compromised, an attacker would not be able to use it to escalate privileges to root through `su`.

To implement this restriction, I added a configuration line to the PAM file responsible for controlling the behavior of the `su` command.

The logic is straightforward: if the user executing `su` is `voyager` and the target user is `root`, access is denied.

<img width="944" height="103" alt="image" src="https://github.com/user-attachments/assets/6e657f9b-ae5c-4478-bd0c-ecb4a8c3e336" />

### WireGuard Configuration

I installed WireGuard on the server with the intention of eventually restricting server access to devices connected through the VPN.

For its configuration, I created a directory named `wireguard` under `/etc`. Inside it, I created two additional directories: `private_keys` 
and `public_keys`.

I generated the keys for both the server and the client. In this case, the client is my Windows workstation, which will connect to the server. 
The keys were stored in files inside their respective directories.

The `wireguard` directory, its `private_keys` and `public_keys` subdirectories, and all files inside them are owned by `root:root`.

Directory permissions were set to `700`, while file permissions were set to `600`.

I also created a file named `wg0.conf` inside the `wireguard` directory. It contains the interface and peer settings required by WireGuard, 
including the server's `PrivateKey`, IP address range, and listening port, as well as the client's `PublicKey` and `AllowedIPs`.

The WireGuard network was configured to use the `10.0.0.0` address range. The server was assigned the IP address `10.0.0.1`, while the Windows 
client was assigned `10.0.0.2`.

After completing the configuration, I used the `wg-quick up wg0` command to apply the settings and create the network interface on the server.

<img width="1182" height="622" alt="image" src="https://github.com/user-attachments/assets/89165ec5-c4d6-4804-a4d8-6631eaa5ef47" />

### Nftables Configuration

Rocky Linux comes with Firewalld enabled by default. However, I chose to disable it and manage the server firewall directly through Nftables.

I made this decision because I want to learn how to configure firewall rules directly, without relying on an abstraction layer.

I understand that Firewalld makes everyday tasks easier, such as allowing or blocking ports and managing other firewall settings. Nevertheless, 
I prefer to configure everything manually at this stage to build a solid understanding of how Nftables works.

Once I have gained more experience, I also intend to learn Firewalld and use it for these routine tasks. Since I will already understand 
Nftables directly, I expect to have a better understanding of what Firewalld is doing behind the scenes.

My goal is not simply to memorize commands, but to understand what I am doing. At this stage, I see Firewalld as an abstraction that could get 
in the way of achieving that goal. If I start learning through Firewalld, I believe I may have more difficulty understanding Nftables later. 
By following the opposite approach, I expect to have fewer difficulties learning Firewalld afterward.

Similar to the SSH configuration, the main Nftables configuration file, `nftables.conf`, uses an `Include` directive. By default, this 
directive pointed to another file containing the default Nftables rules, which were all commented out.

To preserve the original configuration structure, I created a new file named `firewall.nft` in the same directory as the original file. I added 
the server firewall rules to this new file and then modified the `Include` directive in `nftables.conf` to point to it.

The following rules were configured:

- Remove all existing Nftables rules.
    
- Drop all traffic that does not match the defined rules.
    
- Allow loopback traffic.
    
- Allow incoming SSH connections on port `22` from IP address `10.0.0.2` through the `wg0` interface.
    
- Allow incoming UDP traffic on port `51820`.
    
- Allow established and related connections.
    

The rules are relatively simple, but I believe they are sufficient to protect the services currently running on the server.

I intend to expand the ruleset as my knowledge improves and as I add new services and features to the server.

<img width="822" height="240" alt="image" src="https://github.com/user-attachments/assets/5ea929ad-135f-4961-b2b2-79ab01f5748f" />
