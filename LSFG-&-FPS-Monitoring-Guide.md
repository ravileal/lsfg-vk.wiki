# 🚀 **Vulkan Layers: LSFG & FPS Monitoring Guide** 🚀

---

### 🟢 Step 1: Prepare the Environment

Before starting, ensure you have the necessary tools installed on your system (like **MangoHud**, **LSFG-VK**, and **Steam**).

1. Open your terminal.
2. Consolidate your Vulkan layer manifests to a single system directory to avoid duplicates:

> `sudo mv ~/.local/share/vulkan/implicit_layer.d/* /usr/share/vulkan/implicit_layer.d/`

3. Install the Vulkan Development development tools:

> `sudo pacman -S vulkan-devel` (Arch/CachyOS)

---

### 🟢 Step 2: Unlock and Open Vulkan Configurator

If the configurator is stuck or "already running" in the background:

1. Run this "sniper" command to clear any ghost processes:

> `kill -9 $(pgrep -i vkconfig-gui) && vkconfig gui`

2. The **Vulkan Configurator** window will open. ✅

---

### 🟢 Step 3: Organizing the Layer Order

In the bottom-left box, **"Vulkan Layers Selection and Execution Order"**, you need to drag and drop the layers to control the "Data Flow".

#### 🧪 **Option A: Monitor Real Game Performance**

*Use this to see how many FPS your hardware is actually producing.*

1. **Top:** `VK_LAYER_VALVE_MANGOHUD_overlay*` 🟢
2. **Middle:** `VK_LAYER_LS_frame_generation` 🚀
3. **Bottom:** `VK_LAYER_VALVE_steam_*` 🔵

* **Result:** **MangoHud** shows the **Original FPS**. **Steam Overlay** shows the **Generated FPS**.

#### 🧪 **Option B: Monitor Final Fluidity**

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

---

### ❗ Quick Tips for Dyslexia Reading

* 🟢 **Green Layers:** Usually represent monitoring/HUDs.
* 🚀 **Rocket (LSFG):** This is the "Engine" that changes the data flow.
* ⚠ **Important:** The layer at the **TOP** reads the data first (Raw data). The layers below read what the top layers have already modified.
* ✅ **Troubleshoot:** If the FPS looks wrong, run `vkconfig reset --hard` and start over.

---

**Ficou do jeito que você imaginava? Se precisar, posso gerar o arquivo `.md` prontinho para você subir no seu GitHub ou documentação pessoal.**