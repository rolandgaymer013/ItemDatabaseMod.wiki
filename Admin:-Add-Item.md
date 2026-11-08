# Admin Dashboard — Add Item Screen

<img src="https://github.com/user-attachments/assets/75f1125b-b57f-4911-ae73-05f18ac3229b" alt="Add Item" style="max-width: 100%; height: auto;" />

The **Add Item** screen provides staff with a direct in-game interface to register new items into the BlossomCraft Item Database via the backend API, bypassing manual database edits or SQL scripting.

---

## Navigation Tabs

The top menu bar allows administrators to navigate between key management interfaces:

* **Add Item:** Create and register new Crate or Misc items to the database.
* **Item List:** View, search, and edit existing registered database entries.
* **Manage Item Order:** Rearrange the display order of items within crates or categories.
* **Manage Crates:** Configure crate definitions, names, and release groups.
* **Set Management:** Create, configure, and assign items to collection sets.
* **Missing Images:** Audit items currently lacking icon textures or fallback graphics.

---

## Interface Layout & Form Fields

The interface is divided into a real-time **Item Preview** on the left and metadata configuration inputs on the right.

### 1. Item Preview
* **Live Display:** Shows the item name formatted with its designated rarity color as fields are updated.
* **Lore Button (`🏷 Lore`):** Opens a sub-dialogue to review or edit item lore text.
* **Icon Frame (`No Icon`):** Displays the loaded icon graphic or a placeholder if no image has been assigned.

### 2. Item Type Toggle
* **Crate Item:** Configures the item as a standard drop tied to a specific seasonal or event crate.
* **Misc Item:** Classifies the item outside the crate system (e.g., event prizes, quest cosmetics, or seasonal shop items).

### 3. Metadata & Tagging Fields
* **Crate Selection Dropdown:** Assigns the item to a target crate (e.g., `Crate: Season 1: Legacy`).
* **Tag Taxonomy (Primary through Septenary):**
  * **Primary Tag:** Main categorization (e.g., `Misc`, `Armor`, `Weapon`, `Tool`, `Cosmetic`).
  * **Secondary – Septenary Tags:** Granular filtering tags used by the web search engine and in-game filters (`None` by default).
* **Win %:** Sets the base drop percentage chance displayed in the crate roll preview (e.g., `0%`).
* **Rarity:** Dropdown to select the item rarity tier (e.g., `Common`, `Uncommon`, `Rare`, `Epic`, `Legendary`, `Mythic`).
* **Item Name:** Plaintext name or formatted display identifier of the item.
* **Notes:** Internal staff or public supplementary notes regarding acquisition, availability, or version origin.
* **Upload Icon (`Browse...`):** Opens a local file picker to attach a corresponding `.png` sprite or `.gif` animation.

---

## Action Buttons

* **Add to DB!:** Validates form inputs, packages item metadata and texture data, and dispatches the payload to `/api/admin/add_item` via an authenticated `POST` request.
* **Cancel:** Discards all pending form entries and returns to the previous screen without contacting the API.