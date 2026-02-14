## 🎬 Plex Media Server Docker Guide

This guide covers the deployment of Plex Media Server using Docker Compose. It is designed to be modular: choose the **Standard** path for local storage or the **Advanced** path for external/NTFS mounts.

---

### 📦 0. Install Docker & Docker Compose

Before starting, ensure Docker is installed. Here are the commands for the main distributions:

#### **Arch Linux**

```bash
sudo pacman -S docker docker-compose
```

#### **Debian / Ubuntu**

```bash
sudo apt update
sudo apt install docker.io docker-compose-v2
```

#### **Fedora**

```bash
sudo dnf install moby-engine docker-compose-v2
```


#### **Enable and fix permissions**
```bash
sudo systemctl enable --now docker
sudo usermod -aG docker $USER  # Log out and back in after this
```


---

### 📂 1. Project Structure

```bash
mkdir -p /opt/stacks/plex/config
mkdir -p /opt/stacks/plex/transcode
cd /opt/stacks/plex

```

---

### ✍️ 2. The docker-compose.yml

1. **Create the file:** `nano docker-compose.yml`
2. **Configuration Template:**

```yaml
services:
  plex:
    image: lscr.io/linuxserver/plex:latest
    container_name: plex
    network_mode: host
    environment:
      - PUID=1000 
      - PGID=1000 
      - TZ=America/Fortaleza
      - VERSION=docker
    volumes:
      - ./config:/config
      - ./transcode:/transcode
      # --- CHOOSE YOUR PATH ---
      # OPTION A: Local Directory (Standard)
      # - ~/videos:/videos
      # OPTION B: Mounted Drive (Advanced - see Step 5)
      # - /mnt/hdd_storage/animes:/animes_external
    restart: unless-stopped

```

---

### 🚀 3. Deploy

```bash
docker compose up -d

```

---

### ⚠️ 4. Local vs. Mounted Storage: What you need to know

It is crucial to distinguish between these two scenarios to avoid data loss or library errors:

#### **Scenario A: Local Directory**

* **Complexity:** Low.
* **Steps needed:** Steps 1, 2, and 3 only.
* **Risk:** None. If the folder exists, Plex sees it.

#### **Scenario B: External/Mounted Drive (NTFS/Extra HDD)**

* **Complexity:** Medium.
* **Steps needed:** Must include **Step 5 (Systemd Dependency)**.
* **Risk:** **High.** If Docker starts before the drive is mounted, it might create a "fake" empty folder on your SSD. Plex will think your files were deleted and might wipe your metadata/posters.

---

### 🛠️ 5. Advanced: Critical Mount Dependency

**Skip this if you are using Local Storage.** If using an external drive, force Docker to wait for the mount:

1. **Edit Docker Override:**

```bash
sudo systemctl edit docker.service

```

2. **Add the Dependency:**
Replace `mnt-hdd_storage.mount` with your specific mount unit (use `systemctl list-units --type=mount` to find yours).

```ini
[Unit]
After=mnt-hdd_storage.mount
Requires=mnt-hdd_storage.mount

```

3. **Reload:**

```bash
sudo systemctl daemon-reload

```

---

### 🧪 6. Troubleshooting

* **Permission Denied:** Run `id` in your terminal and ensure `PUID` and `PGID` in the YAML match your user's ID.
* **Transcoding:** For better performance, keep the `./transcode` folder on an SSD, even if the library is on an HDD.
