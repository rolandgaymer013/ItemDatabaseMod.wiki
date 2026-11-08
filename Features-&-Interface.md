# Features & Interface

### 1. Item Display Card
<img src="https://github.com/user-attachments/assets/52a676ff-5ec6-41f3-819b-1f4e089328da" alt="1" style="max-width: 100%; height: auto;"/>

- **Sprite Renderer**: Renders custom textures, static 3D exports, and multi-frame animated GIFs centered inside an illuminated artwork frame.
- **Per-Character Gradients**: Renders authentic hex-color gradients across item names and lore components extracted from server NBT data.
- **Metadata & Win Probabilities**: Displays base Minecraft item identifiers, crate win probabilities, group tags, and live cooldown timers.
- **Wishlist & Collection Buttons**: Toggle an item's status directly from the card view.

---

### 2. Slide-out Navigation Drawer (`C`)
<img src="https://github.com/user-attachments/assets/94c477c5-8c6a-4f30-b141-18f52de67ce3" alt="2" style="max-width: 100%; height: auto;"/>

The left drawer provides four distinct exploration views:
- **Crates Tab**: Organizes items into `Seasonal`, `Side`, and `Misc` crates with drop chances and item counts.
- **Misc Tab**: Lists non-crate server collectibles categorized into `Unsorted`, `Voucher`, `Event`, and `Furniture`.
- **Tags Tab**: Filters the catalog by functional categories (Weapons, Tools, Armor, Features, Blocks, etc.).
- **Collection Tab**: Displays overall server item completion percentages, total items collected, and per-crate checklist filters (`All`, `Owned`, `Missing`).

---

### 3. Misc Collections & Custom Sets

<img src="https://github.com/user-attachments/assets/f87f65e8-d251-4b42-b8f6-bbd7218e673e" alt="3" style="max-width: 100%; height: auto;"/>

The Misc tab organizes all non-crate collectibles across the server into dedicated sub-categories:   
- **Category Sub-tabs**: Quickly switch between Unsorted, Voucher, Event, and Furniture to locate specific set releases.
- **Expandable Group Trees**: Collapsible headers display group set names and active item counts (e.g., Legion Armor Upgrade, Music Discs).
- **Group Identification**: Displays the internal server group assignment (Group: 66) alongside base Minecraft item identifiers.
-**Set Browsing**: Cycle through matching set pieces using [A/D] or switch back to crate browsing at any time with [Tab].   

---

### 4. Functional Tag Browser

<img src="https://github.com/user-attachments/assets/146622cd-8666-4271-a032-a764d1a5d52e" alt="4" style="max-width: 100%; height: auto;"/>

The Tags tab lets you explore the entire server item catalog by functional item type rather than release season:
- **Category Carousel**: Use the arrow selectors to switch between major equipment classifications such as Tools, Weapons, Armor, and utility items.
- **Granular Type Filters**: Expand specific sub-types with live item counts—ranging from Pickaxe (73) and Axe (43) to specialized gear like Rod, Shield, and Shears.
- **Cross-Crate Comparison**: View every variant of a tool class regardless of whether it originates from seasonal crates, side crates, or event drops.
- **Provenance Footnotes**: The bottom metadata banner pinpoints the exact source crate or set (e.g., Blossom Crate) alongside rarity, enchantment levels, and custom trait lore.   

---

### 5. Personal Collection & Wishlist Tracker

<img src="https://github.com/user-attachments/assets/c80bf213-15ee-4545-bdce-0fb9f7df8a77" alt="5" style="max-width: 100%; height: auto;"/>

The Collect tab provides an integrated checklist to track your catalog completion and manage your personal wishlist:

- **Server Completion Meter**: The top progress bar displays your total server-wide item collection count and overall percentage (e.g., 23/2820 (0%)).

- **Status Filters**: Toggle between All, Owned, Missing, and Wishlist to instantly isolate uncollected items or review saved targets.

- **Per-Crate Counters**: Expandable crate and set headers display live collection ratios (e.g., (0/22)) so you can track completion per season.

- **Quick Status Checkboxes**: Click Own or Wish directly on the item card to update your personal records without running chat commands.

---

### 6. Owned Items View

<img src="https://github.com/user-attachments/assets/c1cedc2b-b93c-4f44-86e2-d3b2a0bc83c5" alt="6" style="max-width: 100%; height: auto;"/>

The Owned view isolates items already recorded in your collection to review personal gear and crate achievements:
- **Filtered Catalog**: Restricts the navigation tree to display only crates and categories where you possess at least one item.
- **Collection Indicator**: Reflects an active ✔ Owned badge with green accent framing on the display card.
- **Source & Season Lineage**: The bottom metadata banner details the originating crate, season name, and drop rarity (e.g., Blossom Crate — Season 19: EMBERFALL).
- **Direct Navigation**: Step through owned items using [A/D] while retaining the option to mark duplicate wishlist targets with [Wish]

---

### 7. Wishlist Container Highlighting

<img src="https://github.com/user-attachments/assets/a0639cf1-bcdf-437b-b10c-eae66ca31e84" alt="7" style="max-width: 100%; height: auto;"/>

Never overlook target items when browsing chests, inventories, or the Auction House (`/ah`):
- **Pulsing Gold Aura**: Wishlisted items feature a dynamic breathing gold background.
- **Double Border**: A high-contrast outline frames the slot to separate it clearly from default GUI slots.
- **Corner Diamond Badge**: A 5×5 solid gold diamond badge rests on the upper-right corner of the slot for instant peripheral identification.

---

### 8. Live Crate Roll Alerts
- **Audio Chime & Chat Notice**: Plays a notification sound and posts an alert whenever another player rolls an item on your wishlist from server crates.
- **Interactive Action Buttons**: Directly in chat, click to view the item in your Item Database card viewer or open a pre-filled whisper command to message the winning player.

---

### 9. Real-Time Search
Typing into the drawer search bar dynamically filters all crates, groups, and tags, auto-expanding matching entries.