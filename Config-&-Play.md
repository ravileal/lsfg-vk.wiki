## 🛠️ Installation and Configuration Guide

This guide covers the installation of **Lossless Scaling**, **MangoHud**, and the **LSFG-VK** Vulkan layer for Linux/Steam Deck.

---

### 📦 Lossless Scaling Installation

Choose one of the two methods below to install the core files.

#### Method 1: Via Steam

1. Open **Steam** and search for **Lossless Scaling**.
2. Purchase, download, and install.

#### Method 2: Manual (ZIP)

If you have the standalone archive, extract it directly to your Steam common directory:

```bash
unzip "Lossless Scaling.zip" -d ~/.local/share/Steam/steamapps/common/

```

#### ✅ Verification

Ensure the files are in the correct location:

```bash
ls ~/.local/share/Steam/steamapps/common/Lossless\ Scaling

```

*The output should display the installed binaries and resource files.*

---

### 📊 Performance Monitoring (MangoHud)

Install MangoHud to monitor frame rates and frame generation impact:

```bash
sudo pacman -S mangohud lib32-mangohud

```

---

### 🚀 LSFG-VK (Frame Generation Layer)

1. **Download:** Go to the [[LSFG-VK Releases](https://github.com/PancakeTAS/lsfg-vk/releases)](https://github.com/PancakeTAS/lsfg-vk/releases) and download the latest `.tar.zst` package.
2. **Install:**
```bash
sudo pacman -U lsfg-vk-x.x.x.x86_64.tar.zst

```


3. **Locate Layer:** Find the generated JSON configuration:
```bash
find /usr -name "*frame_generation.json"

```


*Example output:* `/usr/share/vulkan/implicit_layer.d/VkLayer_LS_frame_generation.json`

4. **Symlink:** Create a symbolic link to your local Vulkan directory:
```bash
ln -s /usr/share/vulkan/implicit_layer.d/VkLayer_LS_frame_generation.json ~/.local/share/vulkan/implicit_layer.d/

```



---

### 🎮 Steam Launch Options

To enable the layer for a specific game, follow these steps:

1. Open **Steam Library**.
2. **Right-click** your game > **Properties** > **General**.

<img width="384" height="216" alt="image" src="https://github.com/user-attachments/assets/30751e23-627b-4ba0-8618-099605b6f011" />

3. In **Launch Options**, use the following template:

#### Template

`LSFG_PROCESS=<GAMENAME> MANGOHUD=1 %command%`

Ps.: <GAMENAME> is only a identifier to select process of game on LSFG-VK

<img width="864" height="504" alt="image" src="https://github.com/user-attachments/assets/8758276d-7097-43a5-a496-256a3f03956f" />


#### Example (Arc Raiders)

`LSFG_PROCESS=ARCRIDERS MANGOHUD=1 %command%`

---

### 📝 LSFG-VK Profile Configuration

When configuring your profile within the tool:

* **Profile Name:** Match the `<GAMENAME>` used in your launch options (e.g., `ARCRIDERS`).

<img width="1090" height="564" alt="image" src="https://github.com/user-attachments/assets/a390d2d1-1631-4db4-8f71-c792f4b81625" />

