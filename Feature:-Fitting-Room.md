<img alt="FittingRoom" src="https://github.com/user-attachments/assets/e4b3332d-63c7-4f2e-9c28-a603c2c67fc4" style="max-width: 100%; height: auto;" />

The **Fitting Room & Loadout Preview** (`[F]`) lets you try on any custom armor set, elytra, hat, weapon, or accessory on your live 3D player model while automatically calculating combined stats and active passive traits.

---

## Viewport & Loadout Components

| Component | Description |
|---|---|
| **3D Character Frame** | Renders your live player skin wearing the selected loadout. Click and drag horizontally inside the frame to rotate your model 360 degrees. |
| **Equipment Slots** | Interactive slots surrounding the player frame for **Head**, **Chest / Elytra**, **Legs**, **Feet**, **Main Hand**, **Off-Hand**, and **Accessories / Trinkets**. |
| **Loadout Stats** | Real-time attribute totals aggregated across all equipped pieces, including **Armor**, **Armor Toughness**, **Attack Damage**, **Attack Speed**, and **Bonus Health**. |
| **Equipped Traits** | Scrollable breakdown of active passives and potion effects granted by your gear, tagged by trigger condition (such as `[Worn]`). |

---

## Slot Picker (`Select Item`)

<img alt="HeadSlot" src="https://github.com/user-attachments/assets/3b720079-3d61-4ab1-97e7-733d858fdac7" style="max-width: 100%; height: auto;" />

Clicking any equipment slot opens the **Select Item** modal filtered specifically to items compatible with that slot:

- **Live Search Bar:** Type at the top of the modal to filter matching items by name in real time.
- **Clear Slot (`[X]`):** Click the red **`X`** tile in the top-left corner to unequip the currently worn item from that slot.
- **Paginated Grid (`<` / `>`):** Browse multi-page item grids using the bottom arrow buttons and hover over any icon to inspect its full tooltip.
- **`[Cancel]` Button:** Close the picker without changing your currently equipped item.

---

## Bottom Action Controls

- **`[Reset]`:** Clears all previewed slots and restores your character's currently worn equipment.
- **`[Spin: ON/OFF]`:** Toggles automatic continuous 360-degree rotation of your player model.
- **`[Copy Gear]`:** Copies your current in-game equipped armor, weapons, and accessories directly into the Fitting Room preview.
- **`[Presets]`:** Save, load, and manage custom outfit and combat loadout builds.
- **`[Back]`:** Return to the Item Display Card viewport.