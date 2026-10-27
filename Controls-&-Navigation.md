# Controls & Navigation

The Item Database interface supports chat commands, full keyboard navigation, drag repositioning, and dynamic scaling.

### 💬 Chat Commands

| Command | Description |
| :--- | :--- |
| `/idb` | Opens the Item Database interface directly from chat. |

---

### 🎮 Keyboard & Mouse Shortcuts

| Action | Default Input | Description |
| :--- | :--- | :--- |
| **Open Database** | `O` | Toggles the item database card viewer. Rebindable in vanilla controls. |
| **Cycle Items** | `A` / `D` or `←` / `→` | Steps backward or forward through the current item catalog. |
| **Switch Category** | `Tab` | Swaps view mode between Crate items and Misc items. |
| **Toggle Tree Drawer** | `C` | Slides open or closes the left category/crate navigation drawer. |
| **Toggle Owned Status** | `Spacebar` | Flags the currently viewed item as Owned or Unowned in your collection. |
| **Reset Card Position** | `R` | Resets card offset to center screen and restores default 1.0x scale. |
| **Adjust Scale** | `Ctrl + Mouse Wheel` | Smoothly scales the card between 0.6x and 1.5x zoom. |
| **Reposition Card** | `Left-Click Drag` | Click anywhere on the card background to drag it across the screen. |
| **Scroll Viewport** | `Mouse Wheel` | Scrolls through lore descriptions or through drawer navigation lists. |
| **Close Search** | `Escape` | Clears focus from the drawer search box or exits the screen. |

---

### 💾 Automatic State Saving
Card screen coordinates (`cardOffsetX`, `cardOffsetY`) and zoom scaling (`uiScale`) persist across restarts via `.minecraft/config/itemdatabase.json`.