# Installation & Requirements

### 📋 Prerequisites
Ensure your client environment meets the following requirements before installing:
- **Minecraft**: `26.1.2`
- **Fabric Loader**: `>= 0.19.5`
- **Fabric API**: Installed in your `.minecraft/mods` directory.
- **Java Runtime**: Java 25 or newer.

---

### 📥 Installation Steps
1. Navigate to the [Releases](https://github.com/rolandgaymer013/ItemDatabaseMod/releases) tab (or CurseForge).
2. Download `ItemDatabaseMod-1.5.0.jar`.
3. Locate your Minecraft game directory:
   * **Windows**: `%appdata%\.minecraft\mods`
   * **macOS**: `~/Library/Application Support/minecraft/mods`
   * **Linux**: `~/.minecraft/mods`
4. Place `ItemDatabaseMod-1.5.0.jar` inside your `mods` folder.
5. Launch Minecraft using your Fabric profile.

---

### 🚀 First Launch & Updates
- **Preloading**: On startup, the mod initiates an asynchronous background request to preload database entries and stream required texture sprites to your local disk cache. This prevents freezing or hitching when opening the database screen in-game.
- **Automatic Update Checker**: Upon connecting to the server, the mod queries GitHub Releases in the background. If a newer build is available, a non-intrusive chat message will appear with an interactive **[DOWNLOAD]** link.