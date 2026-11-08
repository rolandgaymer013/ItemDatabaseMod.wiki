# Player Guide — Container Auto-Collection Scanner

The **Container Auto-Collection Scanner** allows players to batch-scan any open chest, barrel, or shulker box to automatically register custom items into their personal collection checklist without manually locating each entry in the database.

---

## Accessing the Scanner

When you open any standard storage container (such as a Chest, Double Chest, Barrel, or Shulker Box), scanning action buttons appear docked above the container title bar:
<img alt="Container Header Buttons" src="https://github.com/user-attachments/assets/bd598c17-3a3e-45e4-9d91-c7df678a086f" style="max-width: 100%; height: auto;" />

### Button Visibility & Permissions
* **`🎁 Collect` (All Players):** Visible to all players. Clicking this button scans the contents of the container and launches the **Review Collection Items** staging screen.
* **`⚡ Admin` (Staff Only):** Visible strictly to administrators and database managers with an authorized API token. Standard players will only see the green **`🎁 Collect`** button.

---

## Review Collection Items Screen

Clicking **`🎁 Collect`** processes every item inside the container and opens the review screen:

<img alt="Review Collection Items Screen" src="https://github.com/user-attachments/assets/bbccf4e9-6134-4417-ae65-0e437e89ed38" style="max-width: 100%; height: auto;" />

### Item Status Rows

The scanner inspects each custom item against your saved local and server collection profile:

| State | Badge Appearance | Description |
|---|---|---|
| **Already Collected** | Green `✓ Owned` | The item is already marked as collected in your database. Shows `Already in your collection` beneath the item name. |
| **New Uncollected Item** | Gold `✓ Add` | The item is not yet in your checklist. It is automatically toggled for import into your collection. Shows the source crate or group (e.g., `Crate: 52`, `Misc Group Item`). |

---

## Batch Controls & Action Buttons

* **`Select New`:** Automatically selects every item that is not currently marked as owned in your collection.
* **`Clear`:** Deselects all active `✓ Add` items, allowing you to manually pick specific gear.
* **Row Toggles:** Click any individual item row to toggle its `✓ Add` status on or off.
* **`Add Selected (X)`:** Commits all currently staged items to your personal collection database (e.g., `Add Selected (20)`). Your collection counters, progress meters, and checklist statuses update immediately.
* **`Cancel`:** Closes the review overlay without saving any collection changes.