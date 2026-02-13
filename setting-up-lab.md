# Setting Up Lab Environment

## Initial Setup

### 1. Download and Extract

1. **Download** `lab01.zip` to any folder
2. **Extract** it - will create `lab01` folder
3. **Open** the folder
4. **Right click** on `lab01.vmx` file and open with VMware Workstation
5. If asked, choose **"I copied it"**

---

## Cloning an Existing VM

### Step-by-Step Process

#### 1. Stop Existing VM

```bash
# Shutdown the running VM first
shutdown -h now
```

Or use VMware Workstation to power off the VM.

---

#### 2. Copy VM Folder

```bash
# Copy the entire VM folder
cp -r lab01 lab02
```

Or use Windows Explorer to copy the folder.

---

#### 3. Edit VMX File

1. **Open** `lab02` folder
2. **Open** `lab02.vmx` file with **Notepad** (or any text editor)
3. **Find** the line:
   ```
   displayName = "lab01"
   ```
4. **Change** to:
   ```
   displayName = "lab02"
   ```
5. **Save and Close** the file

---

#### 4. Open VMX in VMware

1. **Open** `lab02.vmx` file with **VMware Workstation**
2. If asked, choose **"I copied it"** (important!)
   - This generates a new MAC address
   - Prevents network conflicts

---

#### 5. Change Hostname (Inside the VM)

Since it's a cloned copy, change the hostname to match:

```bash
# Set new hostname
hostnamectl set-hostname lab02

# Verify
hostnamectl

# Reboot to apply changes
reboot
```

---

## VM Credentials

**Username:** `root`
**Password:** `rac123`

---

## Post-Clone Configuration

After cloning and changing hostname, you may need to:

### 1. Update `/etc/hosts`

```bash
vi /etc/hosts

# Add or update:
192.168.169.140 lab01
192.168.169.141 lab02
192.168.169.142 lab03
```

---

### 2. Verify Network Configuration

```bash
# Check IP address
ip addr show

# Check if network is up
ping -c 3 google.com
```

---

### 3. Update PostgreSQL Configuration (if needed)

If you have PostgreSQL installed, you may need to update:

```bash
# pg_hba.conf - Update IP addresses if using IP-based authentication
vi /u01/pgsql/17/pg_hba.conf

# Restart PostgreSQL
pg_ctl restart -D /u01/pgsql/17
```

---

## Creating Multiple Lab VMs

Follow the same process for lab03, lab04, etc.:

```bash
# Create lab03
cp -r lab01 lab03

# Edit lab03.vmx
# Change displayName to "lab03"

# Open in VMware, choose "I copied it"
# Boot and change hostname
hostnamectl set-hostname lab03
reboot
```

---

## Troubleshooting

### Issue: VM Won't Boot After Cloning

**Solution:** Make sure you selected "I copied it" not "I moved it"

---

### Issue: Network Not Working

**Solutions:**
1. Check VMware network adapter settings
2. Verify MAC address is unique (should be auto-assigned if you chose "I copied it")
3. Restart network service:
   ```bash
   systemctl restart NetworkManager
   ```

---

### Issue: Hostname Not Changing

**Solution:**
```bash
# Set hostname
hostnamectl set-hostname lab02

# Edit /etc/hostname manually if needed
echo "lab02" > /etc/hostname

# Reboot
reboot
```

---

## Network Topology Example

```
lab01: 192.168.169.140
lab02: 192.168.169.141
lab03: 192.168.169.142
```

Update each VM's `/etc/hosts` file with all lab machines for easy connectivity.

---

## Best Practices

✅ Always **power off** the source VM before copying
✅ Always choose **"I copied it"** when opening cloned VM
✅ **Change hostname** immediately after first boot
✅ **Update /etc/hosts** on all VMs for inter-VM connectivity
✅ **Take snapshots** after initial setup for easy reset
✅ **Document** IP addresses and hostnames for each lab VM

---

## VMware Snapshots (Recommended)

After setting up each VM:

1. **Take a snapshot** for easy rollback:
   - VM menu → Snapshot → Take Snapshot
   - Name it: "Fresh Install" or "Initial Setup"

2. **Revert to snapshot** when needed:
   - VM menu → Snapshot → Revert to Snapshot

This allows quick reset of lab environment without reconfiguration.
