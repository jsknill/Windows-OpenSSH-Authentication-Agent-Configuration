# Windows-OpenSSH-Authentication-Agent-Configuration
all users/ ip's are examples and not the real IP/user.

## Skills Demonstrated

- Windows Administration
- OpenSSH
- Windows Services
- SSH Key Authentication
- Public Key Infrastructure (PKI)
- PowerShell
- Service Troubleshooting
- Remote System Administration
- 
# Objective

Configure the Windows OpenSSH Authentication Agent (ssh-agent) to securely store my decrypted SSH private key in memory. This allows me to authenticate to my OpenMediaVault server using SSH key-based authentication without entering my key passphrase for every connection while maintaining strong security.

# Background

When I first configured SSH key authentication, Windows prompted me for my SSH key passphrase every time I opened a new SSH session.

Although secure, repeatedly entering the passphrase became inconvenient when managing servers.

The Windows OpenSSH Authentication Agent solves this problem by storing the decrypted private key only in system memory (RAM) after the user unlocks it once.

The original encrypted private key remains safely stored on disk.

Because RAM is cleared during shutdown or reboot, the key must be unlocked again after restarting Windows.

This provides a balance between convenience and security.

# Environment
Component	Value
Client OS	Windows 11
SSH Client	Windows OpenSSH
SSH Agent	Windows OpenSSH Authentication Agent
Remote Server	OpenMediaVault 7
Authentication	Ed25519 SSH Key Pair
Remote User	User x

# Problem

The Windows OpenSSH Authentication Agent was installed but could not be started. Initial troubleshooting suggested the service existed but was not correctly configured.

Attempting to start it produced:

Start-Service ssh-agent

# Result:

Cannot start service ssh-agent on computer '.'

This indicated the service was installed but not enabled.

# Investigation

Initially I attempted to verify the service using:

Get-Service ssh-agent

This confirmed that the service existed but did not provide enough information to determine why it would not start.

I then gathered additional information by checking the service status and startup type:

Get-Service ssh-agent | Select-Object Status, StartType, Name

This showed:

Status: Stopped
Startup Type: Disabled

# Implementation
# Enable the SSH Agent
Because the SSH Agent service was disabled, Windows prevented it from starting.

Set-Service -Name ssh-agent -StartupType Automatic

# Start the service
After enabling automatic startup, the service could be started normally

Start-Service ssh-agent

# Verify operation
Confirm that the service is running.

Get-Service ssh-agent | Select-Object Status, StartType, Name

Output:

Status     Running
StartType  Automatic
Name        ssh-agent

# Load the SSH Key

Load the encrypted private key into the running SSH Agent.

ssh-add $env:USERPROFILE\.ssh\id_ed25519

The SSH key passphrase was requested one final time.

After entering it successfully, the key was loaded into memory.

Verify:

ssh-add -l

This confirmed the agent was holding my Ed25519 identity.

# Verification
# Test 1 – OpenSSH over the Local Network

Connected to the OMV server using its local IP address.

ssh User x@192.168.x.x

Result

Connected successfully.
No SSH key passphrase was requested.
Logged directly into the OpenMediaVault shell.

This confirmed that the Windows SSH Agent successfully supplied my decrypted private key to the OpenSSH client.

# Test 2 – Tailscale SSH

Connected to the server using its Tailscale IP.

ssh Jordan@100.xxx.xxx.xxx

Result

Tailscale required browser-based identity verification.
After completing the authentication check, access to the server was granted.
Authentication was handled by Tailscale SSH rather than the local OpenSSH server.

# Lessons Learned
# SSH Agent is a Windows Service

The SSH Agent runs independently of any SSH session.

It is not started only when SSH is used.

# RAM vs Disk

The decrypted key is stored only in RAM.

The encrypted private key always remains on disk.

After a reboot, RAM is cleared, requiring the key to be loaded again with:

ssh-add
# Host Keys vs User Keys

During the first SSH connection Windows prompted:

Are you sure you want to continue connecting?

This was not asking about my personal SSH key.

Instead, Windows was asking whether to trust the server's host key, which was then stored in:

C:\Users\User x\.ssh\known_hosts

This verification only occurs the first time a new hostname or IP address is contacted.

# Tailscale SSH vs OpenSSH

I learned that these are separate technologies.

| OpenSSH                            | Tailscale SSH                                   |
| ---------------------------------- | ----------------------------------------------- |
| Uses SSH keys stored on the server | Managed by Tailscale                            |
| Uses the Windows SSH Agent         | Can require browser-based identity verification |
| Works over LAN or VPN              | Uses Tailscale access policies                  |
| Standard OpenSSH authentication    | Tailscale-managed authentication                |

Understanding the distinction helped explain why connections using my Tailscale IP behaved differently than connections to my local IP.

# Final Result

✔ Windows SSH Agent automatically starts with Windows.

✔ My private key remains encrypted on disk.

✔ I unlock my key only once after each reboot.

✔ Future SSH sessions authenticate without repeatedly entering my passphrase.

✔ I now understand the difference between SSH transport, SSH authentication, host keys, user keys, SSH Agent, OpenSSH, and Tailscale SSH.
