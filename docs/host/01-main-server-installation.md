# Main Server Installation

## Objective

Prepare the main server that will host the lab infrastructure.
## Environment

The lab runs on a VPS provided by Contabo, with the following specifications:

 - **vCPUs:** 4
<img width="694" height="377" alt="image" src="https://github.com/user-attachments/assets/402aef34-1f6a-42a1-9a2b-280d258fd692" />

- **Memory:** 8 GB
<img width="1106" height="103" alt="image" src="https://github.com/user-attachments/assets/b19e200a-285a-4fc8-b0cd-9708efe43c2f" />

- **Storage:** 150 GB
<img width="665" height="210" alt="image" src="https://github.com/user-attachments/assets/584eb59e-f8af-42e6-92be-f65a16aa18e4" />

- **Operating System:** Rocky Linux 9.8 (Minimal)
<img width="709" height="317" alt="image" src="https://github.com/user-attachments/assets/9b661d59-9471-4ff0-9350-0094e62bbf8e" />

## Installation Configuration

|Configuration|Selected Option|
|---|---|
|Installation Type|Minimal Install|
|Partitioning|Automatic|
|Disk Encryption|Disabled|
|Root Account|Enabled|
|Standard User|Not created|

The root password was configured during installation.

## Installation Rationale

Since the main goal of this lab is to develop Linux system administration skills, I chose to perform the system configuration manually 
after installation. This approach reduces the number of components installed initially and keeps the environment closer to a production 
server setup.
