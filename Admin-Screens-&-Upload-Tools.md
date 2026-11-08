# Admin Screens & Upload Tools

The BlossomCraft Item Database mod provides integrated administration and staging tools for server staff. These screens allow staff members to scan staging containers, inspect raw data components, configure drop parameters, and sync new assets directly with the BlossomCraft Supplementary Site API.

---

## Administrative Tools Directory

* **[Add Item](Admin:-Add-Item)** — In-game interface for creating items, configuring primary through septenary tag taxonomy, setting drop probabilities, and uploading textures.
* **Item List** — Search and review all existing items currently registered in the database.
* **Manage Crates** — Define crate release groups, display metadata, and crate-tier hierarchies.
* **Missing Images** — Audit and identify crate or miscellaneous items lacking render sprites or fallback assets.

---

## Authentication & Requirements

Admin features communicate directly with the site backend and require verified staff credentials:

1. Locate `.minecraft/config/itemdatabase.json`.
2. Ensure your administrative `api_token` is present:
   ```json
   {
     "api_base_url": "[https://items.blossomcraft.org](https://items.blossomcraft.org)",
     "api_token": "YOUR_ADMIN_TOKEN"
   }
3. When authenticated, open any non-blacklisted storage container (e.g., standard chests or shulkers) and click the exterior §d⚡ Admin tab positioned above the GUI to begin.