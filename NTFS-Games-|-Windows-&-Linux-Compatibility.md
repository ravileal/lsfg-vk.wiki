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

---

### ✍️ 3. Configure fstab (Auto-Mount)

Edit the `/etc/fstab` file to ensure the drive mounts automatically on boot.

> ⚠️ **Note:** Use the `ntfs3` driver for better performance on modern kernels.

#### Template:

`UUID=<PARTITION_UUID>  <MOUNT_DIR>  ntfs3  uid=1000,gid=1000,fmask=000,dmask=000,iocharset=utf8,nocase,force,nofail  0  0`

#### Example:

`UUID=180A8A430A8A1DBE  /mnt/windows  ntfs3  uid=1000,gid=1000,fmask=000,dmask=000,iocharset=utf8,nocase,force,nofail  0  0`

---

### 🎮 4. Steam Proton & Anti-Cheat Fix (NTFS)

If you are using an NTFS partition for Steam games, you **must** link the `compatdata` folder to a Linux-native partition (like BTRFS or Ext4) to avoid "Operation not permitted" errors and Anti-Cheat (EAC/BattlEye) failures.

1. **Ensure the local directory exists:**

```bash
mkdir -p ~/.steam/steam/steamapps/compatdata

```

2. **Run the Symlink Fix:**

> ⚠️ **Warning:** Close Steam before running this. This will replace the NTFS `compatdata` folder with a link to your Linux SSD.


Template
`rm -rf /mnt/games/SteamLibrary/steamapps/compatdata && rm -rf ~/.steam/steam/steamapps/compatdata/* && ln -s ~/.steam/steam/steamapps/compatdata <MOUNT_DIR>/<STEAM_PATH>`

Example:
```bash
rm -rf /mnt/games/SteamLibrary/steamapps/compatdata && rm -rf ~/.steam/steam/steamapps/compatdata/* && ln -s ~/.steam/steam/steamapps/compatdata /mnt/games/SteamLibrary/steamapps/compatdata

```

---

### 🧪 5. Verify Configuration

Before rebooting, always verify your syntax to avoid boot loops.

* **Check Syntax:**

```bash
sudo findmnt --verify

```

* **Test Mount:**

```bash
sudo mount -a

```

---

### 🛠️ 6. Advanced: Fix NTFS "Dirty Bit" (Windows Hibernation)

If Windows was not shut down completely, Linux may refuse to mount the partition. Create a systemd service to clear the "dirty bit" automatically.

1. **Create the service file:**

```bash
sudo nano /etc/systemd/system/fix-ntfs.service

```

2. **Paste the following configuration:**

> ❗ **Note:** Use the `<DEVICE_PATH>` identified in **Step 1** (e.g., `/dev/nvme0n1p3`).

```ini
[Unit]
Description=Clear Dirty Bit from NTFS Disks
Before=local-fs.target

[Service]
Type=oneshot
# Add one line per partition using the device NAME identified in Step 1
# ExecStartPre=-/usr/bin/ntfsfix --clear-dirty <DEVICE_PATH>
ExecStartPre=-/usr/bin/ntfsfix --clear-dirty /dev/nvme0n1p3

ExecStart=/usr/bin/true
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target

```

3. **Enable and Start:**

```bash
sudo systemctl daemon-reload
sudo systemctl enable fix-ntfs.service
sudo systemctl start fix-ntfs.service

```
