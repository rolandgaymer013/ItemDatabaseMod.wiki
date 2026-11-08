# Admin Dashboard — Manage Item Order Screen

<img src="https://github.com/user-attachments/assets/9fc15f32-49c6-41a4-9467-c22066586657" alt="Manage Item Order" style="max-width: 100%; height: auto;" />

The **Manage Item Order** screen provides staff with an administrative ordering interface to re-sequence how items are displayed within crates or miscellaneous categories across both the in-game GUI and the web database.

---

## Screen Overview

The interface is divided into two primary operational panels:
* **Left Panel (Group Selector):** Select target crates or miscellaneous item pools to re-sequence.
* **Right Panel (Item Reordering Table):** Reorganize the positional order of items using drag-and-drop, directional shift buttons, shortcut key combinations, or direct numeric input].

---

## Group Selection (Left Panel)

* **Pool Toggles:** Switch between **Crates** (seasonal, side, and event crates) and **Misc** (quest rewards, collectibles, cosmetics).
* **Directory List:** Displays all registered crates with their active item counts in parentheses (e.g., `Season 1: LEGACY (22)`, `Season 5: ELEMENTAL (34)`).
* Selecting a crate immediately populates the right panel with its current item ordering.

---

## Item Reordering Table (Right Panel)

| Column | Description |
|---|---|
| **Pos** | Numeric display order position (editable input field). |
| **Icon** | Rendered item sprite or fallback graphic. |
| **ID** | Internal database item identifier (e.g., `#1`, `#2`, `#14`). |
| **Item Name** | In-game formatted display name with rarity tier coloring. |
| **Move** | Interactive directional buttons (`▲` Up / `▼` Down) to shift positions]. |

---

## Navigation & Reordering Controls

The instruction banner highlights three methods to modify an item's display sequence:

1. **Directional Arrow Buttons (`▲` / `▼`):**
   * Click `▲` to move an item up one position.
   * Click `▼` to move an item down one position.
2. **Keyboard Shift-Click Shortcuts:**
   * **Shift + Click `▲`:** Instantly jumps the item to the very top (Position 1).
   * **Shift + Click `▼`:** Instantly jumps the item to the very bottom (Last Position).
3. **Direct Numeric Input:**
   * Click directly into any **Pos** text box and type the desired target position index to swap or shift entries immediately.

---

## Action Buttons

* **Save Order:** Dispatches the revised sequence payload to the backend API (`/api/admin/reorder_items`), updating the ordering index across the database.
* **Cancel:** Discards all pending positional changes and restores the last saved order from the database.