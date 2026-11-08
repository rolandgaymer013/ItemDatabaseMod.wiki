# Admin Dashboard — Item List Screen

<img src="https://github.com/user-attachments/assets/f33ec4af-bdc9-4e04-87cd-a7e2d1ea416e" alt="Item List" style="max-width: 100%; height: auto;" />

The **Item List** screen provides staff with a searchable, paginated registry of all items currently cataloged in the BlossomCraft Item Database. It allows administrators to review metadata, verify image associations, and launch edit dialogues.

---

## Screen Overview

* **Search & Filter Controls:**
  * **Search Bar:** Real-time query matching against plaintext item names, internal IDs, and tags.
  * **Type Filter:** Quick-toggle between Crate items and Miscellaneous (non-crate) items.
  * **Rarity Filter:** Filter views by tiers (`Common`, `Uncommon`, `Rare`, `Epic`, `Legendary`, `Mythic`).
  * **Crate / Group Selector:** Narrow the table to items assigned to a specific seasonal crate or collection pool.

---

## Registry Table Columns

| Column | Description |
|---|---|
| **Icon** | Displays the resolved item texture (`.png` sprite, animated `.gif`, or missing placeholder). |
| **Item Name** | Formatted in-game display name with rarity tier coloring. |
| **Internal ID / Group** | Database primary key identifier and corresponding crate or collection category ID. |
| **Tags** | Active primary through septenary classification tags attached to the entry. |
| **Win %** | Recorded roll probability percentage for crate items. |
| **Actions** | Quick-access management triggers (**Edit**, **Reorder**, **Delete/Hide**). |

---

## Administrative Actions

### 1. Editing an Existing Item
* Clicking the **Edit** button on any table row loads the entry's full metadata back into the **Add/Edit Item** form.
* Allows updating win percentages, correcting display lore, modifying classification tags, or replacing missing/broken sprite uploads.
* Dispatches update payloads to `/api/admin/edit_item` upon submission.

### 2. Deleting or Archiving Items
* Items removed via the interface are flagged in the database to prevent orphaned records in player collection logs.
* Changes reflect immediately across connected client mods upon the next cache invalidation cycle.