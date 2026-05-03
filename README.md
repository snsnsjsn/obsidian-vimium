# Obsidian Vimium (Enhanced Version)

Provides keyboard shortcuts for clicking buttons and navigating links in Obsidian.

This repository is an **enhanced fork** of the original [obsidian-vimium](https://github.com/snsnsjsn/obsidian-vimium). It introduces several critical improvements for power users who demand a seamless, all-keyboard workflow.

---

## ✨ Why this version? (Enhanced Features)

While the original plugin provides basic marker functionality, this version addresses several pain points for Vim enthusiasts:

*   **⚡ Mode-Independent Triggering**: Fixed the issue where Vimium could only be activated while in Vim's *Insert Mode*. Now, it responds instantly regardless of your current mode.
*   **🌍 Global Link Jumping (Alt+F)**:
    *   Introduced a global shortcut `Alt+F` to trigger markers.
    *   Supports jumping to links **outside the editor**, including the **File Explorer (Sidebar)**, Tab headers, and other UI buttons.
*   **🎯 Smarter Focus Management**: You no longer need to ensure your cursor is inside a note to start jumping. It works as long as the Obsidian window is active.
*   **🔗 Deep Navigation**: Better support for clicking page links and UI elements simultaneously, significantly reducing mouse reliance.

---

## 🛠 Features (Original & New)

- **Vimium: Show markers**: Press `Alt+F` (or your custom command) to overlay markers on clickable elements.
- **Dynamic CSS Selectors**: Fully customizable CSS selectors to define what counts as a "clickable" element.
- **Customizable UI**: Adjust the font size and styling of markers to fit your theme.

## 🚀 Installation & Usage

### Method 1: Manual Installation (Recommended for this Fork)
Since this version contains optimized logic in the `main.js`:

1.  Download `main.js`, `manifest.json`, and `styles.css` from this repository.
2.  Go to your vault's plugin folder: `.obsidian/plugins/obsidian-vimium/`.
3.  Replace the existing files with the downloaded ones.
4.  Reload the plugin in Obsidian settings.

### Method 2: Standard Installation
1.  Search for "Vimium" in the Obsidian Community Plugins browser.
2.  Install and enable it.
3.  *Note: To get the "Enhanced" features, you must manually replace the `main.js` as described in Method 1.*

---

## 📖 Version History

### 1.2.0-enhanced (Current)
- **New**: Global `Alt+F` shortcut for link hints.
- **Fix**: Removed Vim Insert Mode dependency.
- **Improvement**: Extended marker support to File Explorer and sidebars.

### 1.0.0 (Original)
- Initial release with `Vimium: Show markers` command.

---

## 📝 Acknowledgments & License
- Inspired by the [Vimium](https://chromewebstore.google.com/detail/vimium/dbepggeogbaibhgnhhndojpepiihcmeb?hl=en) Chrome extension.
- Based on the original code by [snsnsjsn](https://github.com/snsnsjsn/obsidian-vimium) and [karstenpedersen](https://github.com/karstenpedersen/obsidian-vimium).
- Distributed under the **MIT License**.

---
*Maintained by a Vim & Automation enthusiast. Designed to make Obsidian feel like a true extension of your keyboard.*
