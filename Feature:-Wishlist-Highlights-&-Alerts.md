<img src="https://github.com/user-attachments/assets/c553e11d-c39c-474b-93e3-13f12cc6be1b" alt="6" style="max-width: 100%; height: auto;" />

The mod integrates directly into standard container screens and chat to help players identify target items and track market rolls in real time.

---

## Container & Auction House Highlighting

<img src="https://github.com/user-attachments/assets/a5da7e9f-08dc-42e9-8798-df9e6099c793" alt="7" style="max-width: 100%; height: auto;" />

When browsing standard inventories, chests, or the Auction House (`/ah`), any item on your wishlist is highlighted:

- **Pulsing Gold Aura:** Wishlisted slots render an animated breathing gold background.
- **Double High-Contrast Border:** Outlines the slot to distinguish it from standard container selections.
- **Corner Diamond Badge:** A `5×5` gold diamond glyph marks the upper-right corner of the slot for peripheral visibility.

---

## Live Crate Roll Alerts

- **Audio Chime & Chat Notice:** Plays a client notification tone and posts a chat message whenever another player rolls an item on your wishlist from a server crate.
- **Interactive Chat Actions:** Clickable chat links let you immediately inspect the item card or run a pre-filled `/msg` whisper command to contact the winner.

---

## Clickable Crate Roll Links

- **Chat `[📖]` Inspect Badge:** Whenever any player rolls an item from a crate in chat (e.g., `Player got ✦ Item ✦ from CRATE!`), the mod verifies whether that item exists in the database and appends a clickable **`[📖]`** icon.
- **Live Ownership Hover:** Hovering over **`[📖]`** previews the item's clean name and your **`✔ Owned` / `✖ Unowned`** status without overriding the server's native item tooltip.
- **One-Click Jump:** Clicking **`[📖]`** runs `/idb id <id>` and opens the Item Database straight to that exact item and parent crate.