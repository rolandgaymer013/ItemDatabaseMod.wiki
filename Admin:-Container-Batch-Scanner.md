# Admin Dashboard — Container Batch Scanner Screen

The **Container Batch Scanner** provides administrators with a bulk staging tool to scan chests, barrels, or shulker boxes, automatically parse item NBT and display data, assign target crates or groups, and batch-upload entries directly to the server database.

---

## Accessing the Admin Scanner

When an administrator with a valid `api_token` opens any storage container (Chest, Double Chest, Barrel, or Shulker Box), two action buttons appear docked above the title bar:

<img alt="Container Action Header" src="https://github.com/user-attachments/assets/36329070-c452-4f59-9525-0f6381e5223a" style="max-width: 100%; height: auto;" />

* **`🎁 Collect`:** Standard player action button to update personal checklists.
* **`⚡ Admin`:** Administrator action button (hidden for non-admin players). Clicking this scans the container inventory and opens the **Review Scanned Container Items** staging dashboard.

---

## Review Scanned Container Items Screen

<img alt="Review Scanned Container Items Screen" src="https://github.com/user-attachments/assets/065d9d27-d254-41fd-a923-4b556746ce1d" style="max-width: 100%; height: auto;" />

---

## Target Destination & Classification Controls

### 1. Classification Mode Toggles
* **Crate Items:** Staged items will be assigned and uploaded into a specific seasonal or side-crate pool.
* **Misc Items:** Staged items will be routed to miscellaneous categories (e.g., vouchers, collectibles, furniture).

### 2. Destination Selector & Crate Creation
* **`+ Create New Crate`:** Opens a quick creation prompt to define a new crate record without exiting the scanner.
* **Target Dropdown (`Add to Crate: <Name>`):** Selects which registered crate the scanned items will be imported into (e.g., `Add to Crate: Season 1: Legacy`).
* **Quick Cycle Arrows (`◀` / `▶`):** Quickly cycle through registered target crates in chronological order.

---

## Scanned Items Registry List

The central panel lists every valid item parsed from the container:

* **Item Preview:** Displays the item sprite/model, formatted display name, stack quantity multiplier (e.g., `(x2)`), and series number tags if present (e.g., `[Number: 15/19]`).
* **Vanilla Identifier:** Displays the base Minecraft material type extracted from NBT (e.g., `minecraft:netherite_pickaxe`, `minecraft:netherite_boots`, `minecraft:paper`).
* **`✓ Include` / `Exclude` Toggle:** Clicking any item row toggles whether that specific item is included in the batch upload payload.

---

## Batch Upload Controls

* **`Toggle All`:** Inverts the selection state of all rows currently displayed in the list.
* **`Upload (X/Total)`:** Dispatches the bulk JSON payload containing all selected items to the backend administrative route (`/api/admin/batch_add_items`), writing the records and base NBT to the database (e.g., `Upload (17/17)`).
* **`Cancel`:** Discards the staged container scan and returns to standard container interaction without uploading.