# Admin Dashboard — Missing Images Screen

<img src="https://github.com/user-attachments/assets/13455f51-037d-4a21-88c9-28dfaa2e6141" alt="Missing Images" style="max-width: 100%; height: auto;" />

The **Missing Images** screen is an audit and asset-sync tool that identifies items registered in the database that are currently lacking custom web textures, animated render sprites, or fallback graphics.

---

## Screen Overview

The interface automatically scans the database registry against cached local and remote assets, categorizing missing textures into two primary audit panes:

* **Left Pane (Missing Crate Icons):** Displays all seasonal and side-crate items missing web textures, along with the total missing count (e.g., `Missing Crate Icons (1)`).
* **Right Pane (Missing Misc Icons):** Displays all miscellaneous, event, cosmetic, and non-crate items lacking textures, along with the total count (e.g., `Missing Misc Icons (2)`).

---

## List Display & Direct Upload Flow

Each entry displays the item's internal database ID alongside its full formatted display name:
* **Crate Item Entry:** Displays ID and formatted item name (e.g., `▶ #1223 - ✦ Elytra Upgrade - BLOSSOM ELYTRA ✦`).
* **Misc Item Entries:** Displays ID and formatted item name (e.g., `▶ #1340 - ✥ Field Windmill ✥`, `▶ #1344 - ✥ Field Lantern ✥`).

### Uploading a Missing Texture
1. Click on any item row in either pane.
2. A system file picker dialog automatically opens to select the corresponding `.png` sprite or animated `.gif` file.
3. Upon selecting a file, the mod packages the texture, dispatches it to `/api/admin/upload_image` with the item ID, and updates the local cache.
4. The resolved item is automatically removed from the missing audit list upon successful upload.

---

## Screen Controls

* **Refresh (`⟳ Refresh`):** Re-queries the `/api/admin/missing_images` endpoint to re-audit texture states across the server and clear newly resolved entries.