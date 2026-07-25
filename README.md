# Windows-OpenSSH-Authentication-Agent-Configuration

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
Remote User	Jordan

# Problem

The SSH Agent service existed but could not be started.

Attempting to start it produced:

Start-Service ssh-agent

# Result:

Cannot start service ssh-agent on computer '.'

This indicated the service was installed but not enabled.

# Investigation

Verified service status:

Get-Service ssh-agent

but this failed. so i tried verifying like this:

Get-Service ssh-agent |Select-object Status, StartType, Name

The service was:

Stopped

Further inspection showed the Startup Type was disabled.

# Implementation
#Enable the SSH Agent
Set-Service -Name ssh-agent -StartupType Automatic
#Start the service
Start-Service ssh-agent
#Verify operation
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
# Local Network

Connected to the OMV server:

ssh Jordan@192.168.0.2

Result:

Connected successfully
No SSH key passphrase requested
Logged directly into OpenMediaVault

This confirmed the SSH Agent successfully supplied my private key to the SSH client.

# Remote Access

Also tested:

ssh Jordan@100.xxx.xxx.xxx

This produced an unexpected browser authentication.

Investigation showed this was Tailscale SSH, not standard OpenSSH.

After completing Tailscale's identity verification, access to the server succeeded.

This highlighted the difference between:

Standard OpenSSH running over the Tailscale network
Tailscale SSH, which performs its own identity verification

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

C:\Users\Jordan\.ssh\known_hosts

This verification only occurs the first time a new hostname or IP address is contacted.

# Tailscale SSH vs OpenSSH

I learned that these are separate technologies.

# OpenSSH

Uses my configured SSH keys.
Works over either the local network or the Tailscale network.

# Tailscale SSH

Is managed by Tailscale.
Can require browser-based identity verification.
Does not rely on my Windows SSH Agent in the same way.

Understanding the distinction helped explain why connections using my Tailscale IP behaved differently than connections to my local IP.

# Final Result

✔ Windows SSH Agent automatically starts with Windows.

✔ My private key remains encrypted on disk.

✔ I unlock my key only once after each reboot.

✔ Future SSH sessions authenticate without repeatedly entering my passphrase.

✔ I now understand the difference between SSH transport, SSH authentication, host keys, user keys, SSH Agent, OpenSSH, and Tailscale SSH.
