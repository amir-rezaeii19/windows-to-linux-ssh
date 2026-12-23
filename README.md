# Windows to Linux SSH Connection

A simple step-by-step guide to connect to a Linux machine from Windows using SSH.

## 1. Introduction

SSH (Secure Shell) is a network protocol that allows users to securely access and manage remote computers.

In this guide, we will connect to a Linux machine from a Windows computer using SSH.

## 2. Requirements

- A Windows computer
- A Linux machine
- Both machines connected to the same network
- OpenSSH installed on Linux

## 3. Linux Configuration

First, install the OpenSSH server on Linux:

```bash
sudo apt update
sudo apt install openssh-server
```

![SSH Installation](01-install-ssh.png)

Start the SSH service:

```bash
sudo systemctl enable --now ssh
```

Check the SSH service status:

```bash
sudo systemctl status ssh
```

![SSH Service Status](02-ssh-service.png)

Find the Linux machine's IP address:

```bash
hostname -I
```

![Linux IP Address](03-linux-ip.png)

## 4. Windows Configuration

Open PowerShell on Windows.

Check whether the SSH client is installed:

```powershell
ssh -V
```

## 5. Connect to Linux from Windows

Use the following command in PowerShell:

```powershell
ssh username@linux-ip-address
```

Replace:
- `username` with your Linux username.
- `linux-ip-address` with your Linux machine's IP address.

For example:

```powershell
ssh amir@192.168.1.100
```

If this is your first connection, Windows may ask you to confirm the server's fingerprint.

After confirmation, enter your Linux password when prompted.

![SSH Connection Example](04-ssh-connection.png)

## 6. Connection Test

To verify the connection, try running a Linux command from the Windows SSH session:

```bash
hostname
```

If the command executes successfully, you are connected to the Linux machine.

## 7. Conclusion

SSH provides a secure way to remotely access and manage Linux systems from Windows.

This is a basic example of remote system administration using SSH.
