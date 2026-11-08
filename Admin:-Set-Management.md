# Admin Dashboard — Set Management Screen

<img src="https://github.com/user-attachments/assets/6933dce9-ed15-484f-bb2a-7fb0cd111d20" alt="Set Management" style="max-width: 100%; height: auto;"/>

The **Set Management** screen provides staff with an administrative interface to configure collectible item sets, assign member item IDs, define full-set bonus perks, and manage set display ordering across the web database and mod client.

---

## Screen Overview

The interface is divided into two primary panels:
* **Left Panel (Set Directory & Sorting):** Create, reorder, and select registered item sets.
* **Right Panel (Set Attributes & Item Cards):** Edit set metadata, assign item IDs, define perk bonuses, and inspect assigned item cards.

---

## Set Directory & Sorting (Left Panel)

* **`+ New Set` Button:** Initializes a blank configuration form in the right panel to register a new set.
* **Set Directory List:** 
  * Displays all registered sets alongside their release dates in parentheses (e.g., `Cosmic Armor (6/1/2021)`, `Odyssey Set (5/1/2022)`).
  * The currently active set is marked with an arrow and highlight (`▶ Sakura Set`).
  * Individual positional shift buttons (`▲` Up / `▼` Down) allow manual adjustment of individual set positions.
* **`Auto-Sort by Date`:** Automatically organizes all sets in chronological order based on their assigned release dates.
* **Status Bar:** Confirms ordering state (e.g., `Set Order Saved`).

---

## Set Attributes Editor (Right Panel)

Selecting a set from the directory loads its configuration into the editor form:

* **Set Name:** The full display name of the collection set (e.g., `Sakura Set`).
* **Set Type:** Classification tier or category (e.g., `Armor Set`, `Tool Set`, `Cosmetic Set`).
* **Item IDs:** Comma-separated list of database item primary keys belonging to the set (e.g., `1133, 1134, 1135, 1136`).
* **Auto-Detect Button:** Scans player inventory or recent database entries to automatically match and populate corresponding set item IDs.
* **Perk/Bonus:** Text area describing the full-set passive effects or perks granted when wearing/holding all items (e.g., `Grants user Resistance II and Bonus Particles.`)[cite: 8]. Supports up to 512 characters.
* **Footer Info:** Displays the internal database set index (e.g., `Editing set #32.`).

---

## Action Buttons

* **Save Changes:** Dispatches an authenticated update payload to `/api/admin/edit_set`, saving all metadata, IDs, and perk definitions to the database.
* **Delete:** Permanently removes the set definition from the database without deleting the individual items.
* **Cancel:** Discards pending text changes and reverts the form to the last saved database values.

---

## Member Item Cards & Lore Inspection

The bottom of the right panel dynamically renders interactive cards for each item assigned in the **Item IDs** field:

* **Origin & Release Header:** Displays where the set items originate and when they launched (e.g., `Origin: Akumas Citadel (Released: N/A)`).
* **Item Cards:** Shows the resolved item sprite, formatted display name, and database ID (e.g., `Akuma's Helmet #1133`, `Akuma's Chestplate #1134`).
* **Click Lore:** Clicking any card opens a pop-up dialog displaying that specific item's in-game lore lines and data components.