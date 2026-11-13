<img src="https://github.com/user-attachments/assets/b892d5fa-c27d-4e93-8c5b-54f01b30614b" alt="1" style="max-width: 100%; height: auto;" />

The **Item Display Card** is the core inspection viewport of the mod, rendering detailed metadata, stats, and animated previews for any selected server item.

---

## Card Components & Display Features

| Component | Description |
|---|---|
| **Sprite Renderer** | Renders custom 2D textures, 3D model exports, and multi-frame animated GIFs inside an illuminated frame. |
| **Color Gradients** | Parses server NBT components to display per-character hex color gradients across item names and lore lines. |
| **Metadata & Traits** | Identifies base vanilla item IDs, protection tiers, armor values, custom passives, and flight counters. |
| **Source & Win %** | Displays originating crate names, rarity tiers (`IMMORTAL`, `MYTHIC`, `RARE`, etc.), and roll probabilities. |

---

## Interactive Card Controls

- **`[Own]` Button:** Click directly to mark the item as collected in your personal tracker.

- **`[Wish]` Button:** Click to toggle the item on your wishlist for container aura highlighting and crate drop alerts.

- **Navigation & Viewport Hotkeys:**

  * `A` / `D` — Step backward/forward through items in the active category.
  * `Tab` — Quick-switch between Crates and Misc tabs.
  * `Drag` — Click and drag the card anywhere on screen to reposition it.
  * `F` — Open the **Fitting Room** to preview how the selected wearable item looks equipped on your player model.
  * `C` — Toggle the slide-out navigation tree drawer.
  * `Ctrl + Scroll` — Zoom and scale the card viewport.
  * `Scroll` — Scroll multi-line item lore descriptions.
  * `R` — Reset zoom and position offsets back to default.