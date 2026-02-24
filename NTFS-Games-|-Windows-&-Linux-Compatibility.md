This guide explains how to identify, configure, and safely mount NTFS partitions on Linux, ensuring high performance with the `ntfs3` driver and fixing Steam Proton compatibility issues via **Bind Mounts**.

---

### 🟢 Option A: Automated Setup (Recommended)

This is the most efficient method. It uses a single command to create and run a script that handles identification, `fstab` configuration, and the Steam Proton fix with built-in validation.

**Run this one-liner in your terminal:**

```bash
cat << 'EOF' > ntfs_fixer.sh && chmod +x ntfs_fixer.sh
```
```bash
#!/bin/bash
set -e
mapfile -t PARTS < <(lsblk -rno NAME,SIZE,UUID,FSTYPE | grep "ntfs")
[ ${#PARTS[@]} -eq 0 ] && echo "❌ No NTFS found" && exit 1
echo "--------------------------------------------------------"
for i in "${!PARTS[@]}"; do
    echo "$i) $(echo "${PARTS[$i]}" | awk '{print $1, "|", $2, "|", $3}')"
done
echo "--------------------------------------------------------"
while true; do
    read -p "👉 ID: " ID
    [[ -n "$ID" && "$ID" =~ ^[0-9]+$ && "$ID" -lt "${#PARTS[@]}" ]] && break
done
SELECTED="${PARTS[$ID]}"
UUID=$(echo "$SELECTED" | awk '{print $3}')
while true; do
    read -p "📂 Mount Point: " MNT
    [[ -n "$MNT" ]] && [[ "$MNT" != /* ]] && MNT="/$MNT" && break || [[ -n "$MNT" ]] && break
done
C_USER=$(id -un)
HOME_DIR=$(getent passwd "$C_USER" | cut -d: -f6)
SSD_CP="$HOME_DIR/.steam/steam/steamapps/compatdata"
NTFS_CP="$MNT/SteamLibrary/steamapps/compatdata"
sudo cp /etc/fstab /etc/fstab.bak
sudo sed -i "/$UUID/d" /etc/fstab
sudo sed -i "\|$NTFS_CP|d" /etc/fstab
{ echo ""; echo "# NTFS: $MNT"; echo "UUID=$UUID $MNT ntfs3 uid=1000,gid=1000,fmask=000,dmask=000,iocharset=utf8,nocase,force,nofail 0 0"; } | sudo tee -a /etc/fstab
read -p "🎮 Steam Fix? [Y/n]: " FIX
if [[ -z "$FIX" || "$FIX" =~ ^[Yy]$ ]]; then
    mkdir -p "$SSD_CP"
    echo "$SSD_CP $NTFS_CP none bind,nofail 0 0" | sudo tee -a /etc/fstab
    sudo mkdir -p "$MNT"
    sudo mount "UUID=$UUID" "$MNT" || true
    sudo rm -rf "$NTFS_CP" && sudo mkdir -p "$NTFS_CP"
fi
sudo systemctl daemon-reload && sudo mount -a
echo "✅ Done: $MNT"
EOF

```
```bash
./ntfs_fixer.sh
```

---

### 🔵 Option B: Manual Setup

Use this method if you want to understand each step or have a very specific partition layout.

#### 1. Identify Partition UUID

List your devices to find the **UUID** of your NTFS partition.

```bash
lsblk -o NAME,SIZE,UUID,FSTYPE,MOUNTPOINTS

```

#### 2. Configure fstab (Auto-Mount)

Edit `/etc/fstab` and add the entry below.

> ⚠️ **Note:** We use `ntfs3` (kernel-level driver) instead of `ntfs-3g` for superior performance.

**Template:**
`UUID=<PARTITION_UUID>  <MOUNT_DIR>  ntfs3  uid=1000,gid=1000,fmask=000,dmask=000,iocharset=utf8,nocase,force,nofail  0  0`

#### 3. Steam Proton Fix (Bind Mount)

Proton fails on NTFS because it cannot create symlinks. Instead of using fragile symlinks, we use a **Bind Mount** to redirect the `compatdata` folder to your native Linux SSD.

* **Prepare directories:**

```bash
# Create source on SSD
mkdir -p ~/.steam/steam/steamapps/compatdata

# Create mount point on NTFS drive
mkdir -p <MOUNT_DIR>/SteamLibrary/steamapps/compatdata

```

* **Add Bind entry to fstab:**
Add this line below your drive mount in `/etc/fstab`:
`/home/<user>/.steam/steam/steamapps/compatdata  <MOUNT_DIR>/SteamLibrary/steamapps/compatdata  none  bind,nofail  0  0`

---

### 🧪 Verification & Application

Before rebooting, verify your configuration to ensure the system boots correctly.

1. **Check for syntax errors:**
```bash
sudo findmnt --verify

```


2. **Reload and Mount all:**
```bash
sudo systemctl daemon-reload
sudo mount -a

```


3. **Verify Bind Mount:**
```bash
findmnt | grep compatdata

```
