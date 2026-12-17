# Initial System Configuration

## Objective

Perform the basic operating system configurations after installation.
## Configurations

### User Creation

I decided to create two system users: `voyager` and `octavio`.

The `voyager` account was created as a regular user without administrative privileges. It serves as the initial login account, from which I switch to `octavio`.

The `octavio` account is intended for system administration and has permission to obtain root privileges.

The purpose of this approach is to add an extra layer of security. My intention is to configure OpenSSH to disable direct root login and allow remote access only through the `voyager` account, using key-based authentication.

This way, if the initial login account is compromised, the attacker would still need to obtain access to `octavio` to gain administrative privileges.

The security configuration will be further developed in a later stage.

<img width="732" height="64" alt="image" src="https://github.com/user-attachments/assets/82bcc018-45d8-4cad-bd7e-5baeacd746cc" />

### Hostname

The server hostname was set to `sol`.

I chose this name because I plan to organize the infrastructure based on the Solar System. The main server is named `sol`, while the other servers will use planet names.

The naming convention is:

- `sol` — main server
    
- `Terra` — planned
    
- `Marte` — planned
    
- `Jupiter` — planned

<img width="710" height="319" alt="image" src="https://github.com/user-attachments/assets/512579d1-78a6-4cee-adca-e8c2574527bf" />

### System Updates

I installed the available system updates after the operating system installation.

<img width="873" height="187" alt="image" src="https://github.com/user-attachments/assets/e232d708-aacb-401f-94f2-e8b58bb6454c" />

### Bash Customization

I usually customize the `.bashrc` file for my user accounts.

This customization enables colors in the `ls` command to make files and directories easier to identify. It also displays the current username, hostname, and working directory in different colors within the terminal prompt.

I also added some aliases to make common commands more convenient for daily use.

<img width="857" height="361" alt="image" src="https://github.com/user-attachments/assets/00c6f1fb-a2c1-4b92-8b37-50fed93fc22e" />

### Date and Time Synchronization

RHEL and its derivatives come with Chrony installed and preconfigured by default. The only changes I made were to the time synchronization servers.

I configured the three NTP.br servers (`a.ntp.br`, `b.ntp.br`, and `c.ntp.br`) and added the `iburst` and `nts` options.

<img width="956" height="142" alt="image" src="https://github.com/user-attachments/assets/c6364cbb-7d74-4494-93c2-8fc4ccb20073" />

### Additional Packages

I installed the `epel-release` package, which enables the Extra Packages for Enterprise Linux (EPEL) repository.

I installed it because some software packages are not available in the default Rocky Linux repositories. One example is `htop`, which I wanted to install to make system monitoring more convenient.

I prefer `htop` over `top` because it provides a more comprehensive and easier-to-read interface.

<img width="945" height="181" alt="image" src="https://github.com/user-attachments/assets/753f3fb5-a477-422d-a2e0-77f5af055891" />
