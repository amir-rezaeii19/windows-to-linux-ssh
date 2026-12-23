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

Start the SSH service:

```bash
sudo systemctl enable --now ssh
```

Check the SSH service status:

```bash
sudo systemctl status ssh
```

Find the Linux machine's IP address:

```bash
hostname -I
```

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
ssh amir@192.168.1.103
```

If this is your first connection, Windows may ask you to confirm the server's fingerprint.

After confirmation, enter your Linux password when prompted.

## 6. Conclusion

SSH provides a secure way to remotely access and manage Linux systems from Windows.

This is a basic example of remote system administration using SSH.
## 7. Connection Test

After configuring SSH on both systems, the connection can be tested using Windows PowerShell.

Run the following command:

```powershell
ssh username@192.168.1.100
```

If the connection is successful, you will be prompted to enter your Linux password.

After authentication, you can access the Linux terminal remotely from Windows.
