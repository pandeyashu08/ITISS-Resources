# 🛠️ Other Useful Commands & File Transfer

## 1. 📜 Command History

### 🪟 Windows PowerShell

**View complete saved history (including previous sessions):**

```powershell
Get-Content (Get-PSReadLineOption).HistorySavePath
```

**View current terminal session history:**

```powershell
Get-History
```

**Get history file location:**

```powershell
(Get-PSReadLineOption).HistorySavePath
```

**Clear current session history:**

```powershell
Clear-History
```

> 💡 `Get-History` shows commands from the current session, whereas PSReadLine history contains previously saved commands.

### 🐧 Linux (Bash)

**View command history:**

```bash
history
```

**Display last 20 commands:**

```bash
history 20
```

**Search command history:**

```bash
history | grep ssh
```

**Execute a previous command by number:**

```bash
!<number>
```

**Execute the previous command:**

```bash
!!
```

**View saved history file:**

```bash
cat ~/.bash_history
```

---

## 2. 📂 File Transfer Using SCP

**SCP (Secure Copy Protocol)** allows secure file transfers between Linux VMs, Windows hosts and other machines using SSH.

### 📌 Requirements

- Both machines must have network connectivity.
- SSH server must be installed and running on the destination.
- TCP port `22` must be allowed through the firewall.
- Know the destination IP address and username.

### 🔍 Step 1: Check IP Addresses

**Debian:**

```bash
ip addr
```

**Windows PowerShell:**

```powershell
ipconfig
```

### 🔍 Step 2: Enable SSH on Debian

Install OpenSSH Server:

```bash
sudo apt update
sudo apt install openssh-server -y
```

Start and enable SSH:

```bash
sudo systemctl enable --now ssh
```

Verify SSH service:

```bash
sudo systemctl status ssh
```

Check listening port:

```bash
sudo ss -tlnp | grep :22
```

If UFW is enabled:

```bash
sudo ufw allow 22/tcp
```

### 🔍 Step 3: Test SSH Connectivity

From the source machine:

```bash
ssh username@192.168.50.20
```

Replace the example IP and username with actual details.

---

## 3. 🔄 SCP Transfer Examples

### Example Lab Network

| Machine | IP Address | OS |
|---|---|---|
| VM 1 | `192.168.50.20` | Debian |
| VM 2 | `192.168.50.30` | Debian |
| Host | `192.168.50.1` | Windows |

*These are example addresses. Use your actual VMware network configuration.*

### A. 📤 Debian VM → Another Debian VM

Transfer a file:

```bash
scp file.txt username@192.168.50.30:/home/username/
```

Transfer a directory:

```bash
scp -r myfolder username@192.168.50.30:/home/username/
```

### B. 📥 Debian VM → Windows Host

First, install OpenSSH Server on Windows.

Open PowerShell as Administrator:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

Start SSH:

```powershell
Start-Service sshd
```

Enable automatic startup:

```powershell
Set-Service sshd -StartupType Automatic
```

Allow SSH through Windows Firewall:

```powershell
New-NetFirewallRule -Name sshd -DisplayName "OpenSSH Server" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```

From Debian, transfer the file:

```bash
scp file.txt windows_username@192.168.50.1:/C:/Users/windows_username/Downloads/
```

### C. 📤 Windows Host → Debian VM

Run from Windows PowerShell:

```powershell
scp C:\Users\windows_username\Downloads\file.txt username@192.168.50.20:/home/username/
```

Transfer a directory:

```powershell
scp -r C:\Users\windows_username\Documents\Lab username@192.168.50.20:/home/username/
```

### D. 📥 Download Files From Debian VM to Windows

Run from Windows PowerShell:

```powershell
scp username@192.168.50.20:/home/username/file.txt C:\Users\windows_username\Downloads\
```

Download an entire directory:

```powershell
scp -r username@192.168.50.20:/home/username/Lab C:\Users\windows_username\Downloads\
```

### E. 📥 Download Files From Another Debian VM

Run on the destination Debian VM:

```bash
scp username@192.168.50.30:/home/username/file.txt ~/Downloads/
```

---

## 4. ⚙️ Useful SCP Options

| Option | Description |
|---|---|
| `-r` | Recursively copy directories |
| `-P` | Specify custom SSH port |
| `-v` | Verbose/debug output |
| `-p` | Preserve modification times and permissions |
| `-C` | Enable compression |

**Example: Custom SSH port**

```bash
scp -P 2222 file.txt username@192.168.50.20:/home/username/
```

> ⚠️ Note: SCP uses uppercase `-P` for the port option.

---

## 5. ⚠️ Common Errors & Troubleshooting

| Error | Possible Solution |
|---|---|
| Connection refused | Start SSH service on destination |
| Connection timed out | Check VM networking and firewall |
| Permission denied | Verify username and permissions |
| No such file or directory | Verify destination path |
| Host key verification failed | Verify host identity before updating known_hosts |
| Could not resolve hostname | Check DNS or use IP address |

### Useful Diagnostic Commands

**Debian:**

```bash
sudo systemctl status ssh
```

```bash
sudo ss -tlnp | grep :22
```

```bash
ip route
```

```bash
ping -c 4 <destination-IP>
```

**Windows PowerShell:**

```powershell
Get-Service sshd
```

```powershell
Test-NetConnection 192.168.50.20 -Port 22
```

---

## 6. 💡 Quick Reference

| Task | Command |
|---|---|
| PowerShell saved history | `Get-Content (Get-PSReadLineOption).HistorySavePath` |
| PowerShell session history | `Get-History` |
| Linux history | `history` |
| Debian → Debian | `scp file user@IP:/path/` |
| Debian → Windows | `scp file windows_user@IP:/path/` |
| Windows → Debian | `scp C:\path\file user@IP:/path/` |
| Download from Debian | `scp user@IP:/path/file C:\destination\` |
| Copy directory | `scp -r folder user@IP:/path/` |

---

## 🔐 Important Notes

- SCP encrypts file transfers using SSH.
- Both machines must be able to communicate over the network.
- VMware Bridged, Host-only or appropriately configured NAT networking can be used.
- For Host-only networking, both machines must be connected to the same virtual network.
- Use SSH key authentication for regular lab use.
- Never expose SSH to untrusted networks unnecessarily.
