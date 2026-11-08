# Admin Dashboard — Manage Crates Screen

<img src="https://github.com/user-attachments/assets/48432d26-c251-49a8-acac-19c0d64d52a3" alt="Manage Crates" style="max-width: 100%; height: auto;"/>

The **Manage Crates** screen allows administrators to configure crate definitions, adjust metadata, reorder release listings, register new seasonal or side crates, or remove deprecated crates and their associated item registries directly via the backend API.

---

## Screen Overview

The interface is structured into two primary panes:
* **Left Pane (Crate Browser & Filters):** Filter, select, create, and sort all registered crates across the server.
* **Right Pane (Crate Attributes & Actions):** View and edit the metadata, tags, and classification types for the currently selected crate.

---

## Crate Selection & Filtering Controls

### 1. Master Group Toggle
* **Crates:** Switches the browser to show all crate-based collection pools.
* **Misc:** Switches views to miscellaneous categories and non-crate pools.

### 2. Category Filter Tabs
* **All:** Displays every crate currently registered in the database.
* **Seasonal:** Filters strictly for primary seasonal releases (e.g., Season 1: Legacy, Season 2: Spirit, Season 3: Cosmic).
* **Side:** Filters for companion, mini-event, or themed crates (e.g., Eevee, Concrete, Glass, Warden).
* **Misc:** Filters for non-standard holiday and community crates (e.g., April Fools, Community Crates, Halloween, Christmas).

### 3. List Management Buttons
* **`+ New Crate`:** Opens a blank form in the right-hand panel to register a completely new crate pool in the database.
* **`⇅ Order`:** Toggles manual reorder mode, allowing administrators to reorganize the chronological or display sequence of crates across the web interface and in-game browser.

### 4. Crate Directory List
Displays every crate with its formatted color name and active item count:
* Selection is indicated by a highlighted boundary and arrow marker (`▶`).
* Parenthetical numbers show total registered items assigned to that crate (e.g., `(22)`, `(25)`, `(34)`).

---

## Crate Attributes Editor

Selecting a crate loads its configuration fields into the editor pane:

* **Crate Name:** The full display name of the crate, including season numbering (e.g., `Season 1: Legacy`).
* **Release Date:** The official launch or event date in standard `MM/DD/YYYY` format (e.g., `11/28/2020`).
* **Crate Tag:** The internal identifier or short lookup slug used for filtering and database association (e.g., `Legacy`).
* **Crate Type:** Dropdown selector to set the crate classification (`Seasonal`, `Side`, `Community`, `Holiday`).
* **Status Footer:** Displays the internal database ID and active item count for confirmation (e.g., `Editing crate #1 (22 items).`).

---

## Action Buttons

* **Save Changes:** Validates all modified metadata fields and dispatches an authenticated update payload to `/api/admin/edit_crate`.
* **Delete:** Opens a confirmation dialog to delete the selected crate definition and all database associations for items tied exclusively to that crate.
* **Cancel:** Discards all pending edits and reloads the active crate's saved database values.