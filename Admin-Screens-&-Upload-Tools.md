# Admin Screens & Upload Tools

The BlossomCraft Item Database mod includes integrated administrative tools for server staff to scan staging containers, review extracted NBT components, and batch-upload new crate items or cosmetics directly to the BlossomCraft Supplementary Site API.

---

## 1. Authentication & Setup

Admin functionality requires an active staff API token issued by the supplementary site backend.

1. Open `.minecraft/config/itemdatabase.json` (or configure via the in-game config menu).
2. Set `api_token` to your administrative key:
   ```json
   {
     "api_base_url": "[https://items.blossomcraft.org](https://items.blossomcraft.org)",
     "api_token": "YOUR_ADMIN_TOKEN_HERE"
   }
3. When authenticated, the mod activates the admin exterior tab on supported inventory screens.

---