# Welcome to the Bastardos Hacked Crate (BSHC) Wiki

**Bastardos Hacked Crate** is a premium event mod for DayZ Standalone that introduces a "Hackable Crate" mechanic similar to Rust. Players must locate crates, initiate a hacking sequence, defend the area from AI waves during the countdown, and finally loot the unlocked crate.

## 🌟 Key Features
* **Hybrid Event System:** Supports both **Static** (fixed location) and **Dynamic** (random location) spawning events.
* **Interactive Hacking:** Requires player interaction to start a real-time countdown. Visual indicators on the crate show the remaining time.
* **Advanced AI Integration:**
    * Spawn zombies/animals when the crate spawns.
    * Trigger defensive AI waves during the hack.
    * **Expansion AI Support:** Assign specific loadouts to AI guardians directly from the config.
* **Map Integration:** Native support for:
    * **DayZ Expansion Map** (2D/3D markers).
    * **BasicMap**.
    * **LBmaster Advanced Groups**.
    * *Real-time updates:* Markers change to show "Hacking... X%" or "Unlocked".
* **Robust Loot System:** Custom weighted loot pools with recursive attachments, quantity control, and item health settings. Alternatively, supports **LBmaster** loot presets.
* **Admin Tools:** Live reload command (`!hcreload`) and detailed server-side logging for debugging.

## 📦 Requirements
* **CF (Community Framework)**
* *(Optional)* DayZ Expansion (for AI loadouts and Markers).
* *(Optional)* BasicMap (for markers).
* *(Optional)* ExpansionMap (for markers).
* *(Optional)* LBAdvancedGroup (for markers).

---
## 🚀 Quick Start
1.  Install the mod on your server and client.
2.  Start the server once to generate the default configuration files in:
    `$profile:Bastardo_HC/`
3.  Edit the JSON files to customize your event.
4.  Add your Steam64ID to `admins.txt` inside the config folder to use admin commands.

Explore the sidebar to learn more about configuration!