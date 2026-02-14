## 🎬 Plex Media Server Docker Guide

This guide covers the deployment of Plex Media Server using Docker Compose, optimized for performance and seamless integration with your NTFS mounts on Arch Linux.

---

### 📂 1. Directory Structure

Organize your configuration and media paths. Keeping the `docker-compose.yml` in a dedicated "stack" folder simplifies management and backups.

```bash
# Create project folder structure
mkdir -p /opt/stacks/plex/config
mkdir -p /opt/stacks/plex/transcode

# Navigate to the project directory
cd /opt/stacks/plex

```

---

### ✍️ 2. Configure docker-compose.yml

Plex requires access to your media files and persistent storage for its metadata (posters, watch history).

1. **Create the file:**

```bash
nano docker-compose.yml

```

2. **Paste the configuration (80/20 Template):**

> ❗ **Note:** Ensure the mapped volumes match the `<MOUNT_DIR>` defined in your **fstab**.

```yaml
services:
  plex:
    image: lscr.io/linuxserver/plex:latest
    container_name: plex
    network_mode: host
    environment:
      - PUID=1000 # Must match the UID in your fstab
      - PGID=1000 # Must match the GID in your fstab
      - TZ=America/Fortaleza
      - VERSION=docker
    volumes:
      - ./config:/config
      - ./transcode:/transcode
      # Map your NTFS mount points here:
      - /mnt/hdd_storage/Video/Plex/Anime:/animes
      - /mnt/hdd_storage/Video/Plex/Movies:/movies
    restart: unless-stopped

```

---

### 🚀 3. Deploy the Container

Launch the service. Docker will pull the image and start the server in the background.

```bash
# Start the container in detached mode
docker compose up -d

```

* **Verify status:**

```bash
docker ps | grep plex

```

---

### 🌐 4. Initial Setup & Access

Plex will be available on your local network. Use a web browser to claim your server and link your account.

* **Access URL:** `http://localhost:32400/web` or `http://<SERVER_IP>:32400/web`

---

### 🛠️ 5. Advanced: Mount Dependency (Systemd)

To prevent Plex from starting **before** your NTFS drives are mounted (which could lead to empty libraries or "ghost" folders), add a systemd dependency.

1. **Edit the Docker service override:**

```bash
sudo systemctl edit docker.service

```

2. **Add the mount dependency:**

> ❗ **Note:** Systemd unit names for mounts are the path escaped with hyphens (e.g., `/mnt/hdd_storage` becomes `mnt-hdd_storage.mount`).

```ini
[Unit]
After=mnt-hdd_storage.mount
Requires=mnt-hdd_storage.mount

```

3. **Reload Systemd:**

```bash
sudo systemctl daemon-reload

```

---

### 🧪 6. Common Troubleshooting

* **Permission Denied:** Double-check that the `PUID` in your YAML matches the owner of the files on the NTFS drive.
* **Empty Library:** Inside the Plex Web UI, make sure you add the folder `/animes` (the path inside the container) and not the host path `/mnt/hdd_storage/...`.
* **High CPU / Buffering:** Ensure the `/transcode` volume is located on an SSD to handle temporary video chunks efficiently.
