## 🗄️ NTFS Partition Auto-Mount Guide

This guide explains how to identify, configure, and safely mount NTFS partitions on Linux, including a fix for Windows "Dirty Bit" (hibernation) issues and Steam Proton compatibility.

---

### 🔍 1. Identify Partition UUIDs

First, list your block devices to find the **UUID** and **NAME** (e.g., `/dev/sdb1`) of the partition you want to mount.

> ❗ **Note:** The **NAME** found here is the `<DEVICE_PATH>` required in Step 5.

```bash
lsblk -o NAME,SIZE,FSAVAIL,FSUSE%,UUID,MOUNTPOINTS

```

---

### 📂 2. Prepare Mount Points

Create the directory where the partition will be accessed.

```bash
# Template
mkdir -p <MOUNT_DIR>

# Example
mkdir -p /mnt/hdd_storage

```

Here is the corrected section of your tutorial. I replaced the symlink workaround with the **Bind Mount** approach, which is much more robust for NTFS drives, and kept everything in English as requested.

---

### ✍️ 3. Configure fstab (Auto-Mount)

Edit the `/etc/fstab` file to ensure the drive mounts automatically on boot.

> ⚠️ **Note:** Use the `ntfs3` driver for better performance on modern kernels.

#### Template:

`UUID=<PARTITION_UUID>  <MOUNT_DIR>  ntfs3  uid=1000,gid=1000,fmask=000,dmask=000,iocharset=utf8,nocase,force,nofail  0  0`

#### Example:

`UUID=840C13370C1323A8  /mnt/games  ntfs3  uid=1000,gid=1000,fmask=000,dmask=000,iocharset=utf8,nocase,force,nofail  0  0`

---

### 🎮 4. Steam Proton & Anti-Cheat Fix (NTFS)

If you are using an NTFS partition for Steam games, Proton **will fail** to create prefixes due to NTFS's inability to handle Linux symlinks and special characters. Instead of using a fragile symlink, we use a **Bind Mount** to redirect the `compatdata` folder to your Linux-native partition (BTRFS/Ext4) at the kernel level.

1. **Prepare the directories:**
Ensure the source folder on your SSD and the mount point on your NTFS drive exist.

```bash
# Create the source folder on your Linux SSD
mkdir -p ~/.steam/steam/steamapps/compatdata

# Clean up and create the mount point on your NTFS drive
sudo rm -rf /mnt/games/SteamLibrary/steamapps/compatdata
mkdir -p /mnt/games/SteamLibrary/steamapps/compatdata

```

2. **Add the Bind Mount to fstab:**
Add the following line to the **end** of your `/etc/fstab` file (below your drive mount lines). This ensures that while Steam thinks it is writing to the NTFS drive, the files are actually stored safely on your Linux partition.

> ⚠️ **Important:** You must use absolute paths (e.g., `/home/myuser/`) instead of `~`.

#### Template:

`<LINUX_SSD_PATH>  <NTFS_GAMES_PATH>/compatdata  none  bind,nofail  0  0`

#### Example:

```text
/home/myuser/.steam/steam/steamapps/compatdata  /mnt/games/SteamLibrary/steamapps/compatdata  none  bind,nofail  0  0

```

3. **Apply the changes:**

```bash
sudo systemctl daemon-reload
sudo mount -a

```

---

### 🧪 5. Verify Configuration

Before rebooting, always verify your syntax to avoid boot loops.

* **Check Syntax:**

```bash
sudo findmnt --verify

```
