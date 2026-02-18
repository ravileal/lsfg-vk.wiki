# 🚀 **Vulkan Layers: LSFG & FPS Monitoring Guide** 🚀

---

### 🟢 Step 1: Prepare the Environment

Before starting, ensure you have the necessary tools installed on your system (like **MangoHud**, **LSFG-VK**, and **Steam**).

1. Open your terminal.
2. Consolidate your Vulkan layer manifests to a single system directory to avoid duplicates:

```bash
sudo mv ~/.local/share/vulkan/implicit_layer.d/* /usr/share/vulkan/implicit_layer.d/
```

3. Install the Vulkan Development development tools:

```bash
sudo pacman -S vulkan-devel
```

---

### 🟢 Step 2: Unlock and Open Vulkan Configurator

If the configurator is stuck or "already running" in the background:

1. Run this "sniper" command to clear any ghost processes:

```bash
kill -9 $(pgrep -i vkconfig-gui) && vkconfig gui
```

2. The **Vulkan Configurator** window will open. ✅

---

### 🟢 Step 3: Organizing the Layer Order

In the bottom-left box, **"Vulkan Layers Selection and Execution Order"**, you need to drag and drop the layers to control the "Data Flow".

#### 🔴 **Original State (Default)**

<img width="730" height="535" alt="image" src="https://github.com/user-attachments/assets/39cd0937-f1b4-4dab-a7d8-5f9a3d6e0888" />

*In this order, layers often conflict or show redundant information.*

1. `VK_LAYER_LS_frame_generation` 🚀
2. `VK_LAYER_VALVE_steam_*` 🔵
3. `VK_LAYER_VALVE_MANGOHUD_overlay*` 🟢

<img width="1600" height="146" alt="image" src="https://github.com/user-attachments/assets/982ad36e-0781-46f1-8868-68cf3a1b3315" />


#### 🧪 **Option A: MangoHud > LSFG > SteamOverlay**

<img width="730" height="535" alt="image" src="https://github.com/user-attachments/assets/6222aa5f-b317-453a-9889-16f459ea51d9" />

*Use this to see how many FPS your hardware is actually producing.*

1. **Top:** `VK_LAYER_VALVE_MANGOHUD_overlay*` 🟢
2. **Middle:** `VK_LAYER_LS_frame_generation` 🚀
3. **Bottom:** `VK_LAYER_VALVE_steam_*` 🔵

* **Result:** **MangoHud** shows the **Original FPS**. **Steam Overlay** shows the **Generated FPS**.

<img width="1600" height="151" alt="image" src="https://github.com/user-attachments/assets/7890e707-0eb7-4e63-a731-b98f1fa56adc" />


#### 🧪 **Option B: SteamOverlay > LSFG > MangoHud**

*Use this to see the total FPS after Frame Generation.*

1. **Top:** `VK_LAYER_VALVE_steam_*` 🔵
2. **Middle:** `VK_LAYER_LS_frame_generation` 🚀
3. **Bottom:** `VK_LAYER_VALVE_MANGOHUD_overlay*` 🟢

* **Result:** **Steam Overlay** shows the **Original FPS**. **MangoHud** shows the **Generated (High) FPS**.

---

### 🟢 Step 4: Apply and Test

1. Click the **Apply** or **Fully Enabled** button.
2. Launch your game or a test app like `vkcube`.
3. Verify if the FPS numbers match your chosen configuration.




