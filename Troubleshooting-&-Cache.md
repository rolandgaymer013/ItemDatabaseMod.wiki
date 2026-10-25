# Troubleshooting & Cache

### 📂 File Locations

| File / Folder | Location | Purpose |
| :--- | :--- | :--- |
| **Cache Directory** | `.minecraft/.cache/itemdatabase/` | Stores downloaded static sprites and animated texture files. |
| **Mod Configuration** | `.minecraft/config/itemdatabase.json` | Stores card screen position and UI scale factor. |
| **Collection Data** | `.minecraft/config/itemdatabase_collection.json` | Stores your personal item completion status. |

---

### 🛠 Common Solutions

#### Texture appears broken or displays "Loading..." indefinitely
1. Check your internet connection.
2. If an item sprite was recently updated on the server, close Minecraft.
3. Open `.minecraft/.cache/itemdatabase/` and delete its contents.
4. Relaunch Minecraft to trigger a fresh download.

#### Card is lost off-screen
Press `O` to open the interface, then hit `R` on your keyboard to instantly recenter the card and reset zoom to default.

#### Keybind conflict
Navigate to **Game Menu > Options > Controls > Key Binds > Item Database** and reassign the `Open Database` action to another key.