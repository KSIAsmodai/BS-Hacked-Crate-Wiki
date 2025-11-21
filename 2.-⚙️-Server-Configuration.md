# ⚙️ Server Configuration

All configuration files are located in your server profile folder:
`$profile:\Bastardo_HC\`

## 1. Global Settings (`BS_Global_settings.json`)
This file controls the general behavior of the mod at the server level. It affects all dynamic crates.

| Parameter | Type | Description |
| :--- | :---: | :--- |
| `ServerStartGracePeriod` | `int` | Minutes to wait after server restart before the system starts the spawning logic. (Ex: `5` = Wait 5 min). |
| `PeriodicTickIntervalSeconds` | `int` | Frequency (in seconds) at which the server checks if it should spawn new crates to refill the map. (Ex: `300` = Check every 5 min). |
| `MaxGlobalDynamicCrates` | `int` | **Hard Global Limit:** Maximum number of dynamic crates allowed to exist on the ENTIRE map simultaneously, summing up all types. If this limit is reached, the system stops spawning crates (silently) until one is cleared. Set to `-1` to disable this limit. |

## 2. Crate Configuration (`BS_Dynamic_crates.json` & `BS_Static_crates.json`)
These files define the specific event types.
* **Dynamic:** Spawns at random locations picked from a list.
* **Static:** Always spawns at fixed coordinates (e.g., Safe Zones, Military Bases).

### A. Identification & Quantity
| Parameter | Description |
| :--- | :--- |
| `ConfigUniqueID` | Unique identifier for this config (Ex: `"Military_Event_Tier1"`). Must be unique. |
| `CrateType` | Class name of the crate object (Ex: `"BS_Hacked_Crate"`). |
| `ActiveCrateCount` | How many crates **of this specific type** should be active simultaneously. |
| `StaticSpawns` | `1` = Uses fixed coordinates. `0` = Chooses randomly from the `CrateLocations` list. |

### B. Timers & Duration
| Parameter | Description |
| :--- | :--- |
| `CountdownTime` | Hacking duration in seconds (Ex: `900` = 15 min). |
| `WarningTimeMinutes` | Warning time before physical spawn to alert players. (Ex: `10` = Warns 10 min before spawning). If `0`, spawns instantly without warning. |
| `AutoDespawnTimeMinutes` | Time in minutes to delete the crate **after** being hacked and looted (cleanup). |
| `MaxLifetimeMinutes_NotTouched` | Maximum time a dynamic crate lasts on the map if no one touches/starts it. |
| `AutoRefresh` | `1` = If the crate disappears/is completed, automatically attempt to spawn another one to replace it. |

### C. Requirements & Restrictions
| Parameter | Description |
| :--- | :--- |
| `MinPlayersToSpawnCrate` | Minimum players online required for this event to happen. |
| `EnablePlayerNearbyCheck` | `1` = Does not spawn if a player is within the radius of the spawn point. |
| `PlayerNearbyCheckRadius` | Radius in meters for the nearby player check (Ex: `15.0`). |
| `IgnorePlayerCheckOnWarnedSpawn` | `1` = If there was a prior warning (`WarningTimeMinutes`), the crate will spawn even if players are nearby (prevents intentional blocking). |

### D. Map Markers & UI
| Parameter | Description |
| :--- | :--- |
| `UseExpansionMapMarker` | `1` = Enables Expansion Mod markers. |
| `ExpansionMarkerColor` | Marker color in ARGB format (Ex: `"255,255,0,0"` is Red). |
| `MarkerEnable2D` / `3D` | Enables the marker on the map (2D) or in the visible world (3D). |
| `EnableMarkerHackingProgress` | `1` = Marker text updates to show hacking progress %. |
| `EnableMarkerUnlockedStatus` | `1` = Marker changes to "Unlocked" upon completion. |
| `RequireAccessAction` | `1` = Player must press "F" on the crate to unlock inventory after hacking. |

### E. Notifications (Chat/UI)
| Parameter | Description |
| :--- | :--- |
| `EnableSpawnNotification` | Alerts when the crate physically spawns. |
| `EnableStartNotification` | Alerts when someone starts the hacking process. |
| `EnableEndNotification` | Alerts when hacking completes successfully. |
| `EnableDespawnNotification` | Alerts when the crate despawns/cleans up. |
| `ShowLocationInNotifications` | `1` = Shows location name (Ex: "Crate at Airfield"). `false` = Only says "Crate has spawned". |
| `EnableMaxCrateNotification` | `1` = Global alert if no more crates can spawn because the limit was reached. Prevents spam (alerts only once per cycle). |

### F. AI System (Zombies/Animals)
Controls the enemies defending the crate. The system respects height (Y-axis) for modded map structures.

| Parameter | Description |
| :--- | :--- |
| **Initial Spawn** | |
| `SpawnAIOnCrateSpawn` | `1` = Spawns AI immediately when the crate appears (before hacking). |
| `SpawnAIOnHackStart` | `1` = Spawns AI when the player starts the hack. |
| `AISpawnTypes` | List of enemy class names (Ex: `["ZmbM_SoldierNormal", "Animal_Bear"]`). |
| `MinAIToSpawn` / `Max` | Random quantity range of initial enemies. |
| `AISpawnRadiusMin` / `Max` | Distance from the crate where enemies appear. |
| **Waves** | |
| `UseAIWaves` | `1` = Enables periodic waves during the hacking timer. |
| `NumberOfAIWaves` | Total number of waves to spawn. |
| `TimeBetweenAIWavesSeconds` | Time (in seconds) between each wave. |
| `AIWaveSpawnTypes` | Specific enemy types for waves. |

### G. Loot Linking
| Parameter | Description |
| :--- | :--- |
| `LootCategoriesToUse` | List of category names defined in `loot_pools.json` that this crate will use (Ex: `["High_Tier_Weapons", "Medical"]`). |
| `lb_preset_name` | (Optional) If using **LBMaster**, put the preset name here. The mod will ignore native loot and use LBMaster instead. |