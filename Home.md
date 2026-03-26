# <p align="center">🐧 Linux-NA Dashboard</p>
<p align="center"><i>A curated collection of aesthetic Ubuntu configurations and automated deployment scripts.</i></p>

<p align="center">
  <img src="https://img.shields.io" />
  <img src="https://img.shields.io" />
  <img src="https://img.shields.io" />
</p>

---

### 🛠️ Configuration Suite
*Everything you need to customize your desktop environment.*


| Component | Functionality | Source Code |
| :--- | :--- | :--- |
| **Waybar** | Minimalist status bar for Wayland | [📁 View Config](https://github.com/Ghosthx-Code/Linux-NA/tree/WayBar) |
| **Rofi** | Modern App launcher & Switcher | [📁 View Config](https://github.com/Ghosthx-Code/Linux-NA/tree/Rofi) |
| **ZSH** | Powerlevel aliases & prompt setup | [📁 View Config](hhttps://github.com/Ghosthx-Code/Linux-NA/tree/zshrc) |
| **NeoVim** | Hyper-fast Lua-based IDE config | [📁 View Config](https://github.com/Ghosthx-Code/Linux-NA/tree/NeoVim) |

---

### 🎨 Aesthetics & Personalization
*Visual elements to elevate your Linux experience.*

*   **System Themes:** [🎨 Custom GTK & Icon Themes](https://github.com/Ghosthx-Code/Linux-NA/tree/Themes)
*   **Wallpaper Gallery:** [🖼️ High-Res Wallpapers](https://github.com/Ghosthx-Code/Linux-NA/tree/Wallpapers)

---

### 🚀 Deployment
Ready to transform your system? Follow the automated setup guide.

> [!IMPORTANT]
> Running the setup script will modify your `~/.config` files. It is **highly recommended** to backup your data before proceeding.

*   **Main Setup Script:** [⚡ INSTALLATION GUIDE](https://github.com/Ghosthx-Code/Linux-NA/tree/Setup)
*   **Source Repository:** [🏠 MAIN BRANCH](https://github.com/Ghosthx-Code/Linux-NA/tree/main)

---

### ❓ Need Assistance?
If you run into issues or have questions about the configs:
*   **Documentation:** Check the [README](https://github.com/Linux-NA/blob/main/README.md)
*   **Issue Tracker:** [Open a Ticket](https://github.com)
# 🚀 Getting Started with Linux-NA

The `setup.sh` script is designed to be a "one-and-done" solution. It automatically generates your `~/.config` directories and populates them with the correct files. No manual folder creation required!

---

### 📦 Quick Installation

To get your environment running in seconds, simply copy and paste the command block below into your terminal:

```bash
# 1. Download the setup script
curl -O https://raw.githubusercontent.com

# 2. Make it executable
chmod +x setup.sh

# 3. Run the magic
./setup.sh
