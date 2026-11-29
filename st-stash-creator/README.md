# ST Stash Creator

Professional in-game stash management and creation system for FiveM (ESX, QBCore, Qbox) with dark glassmorphic NUI interface.

***

#### 📦 Key Features

* **Modern Glassmorphic NUI**: Clean interface with search bar, real-time metrics, and live editor.
* **Job & Password Stashes**: Create private password-protected personal stashes or rank-restricted job stashes.
* **Physical 3D Props**: Spawns persistent 3D props (safes, crates, lockers) facing the player's heading.
* **Dual Interaction**: Full support for `ox_target` / `qb-target` and `ox_lib` / `ST-textui`.

***

#### 📋 Requirements & Dependencies

| Dependency     | Type     | Description           |
| -------------- | -------- | --------------------- |
| `oxmysql`      | Required | Database storage      |
| `ox_lib`       | Required | UI & notifications    |
| `ox_inventory` | Required | Inventory integration |
| Framework      | Auto     | Qbox, QBCore, or ESX  |

***

#### 🚀 Installation Guide

1. Place `ST_stashcreator` in your `resources/[admin]/` folder.
2. In your `server.cfg`, start the resource after the dependencies:

```cfg
ensure ox_lib
ensure ox_inventory
ensure oxmysql
ensure ST_stashcreator
```

3. Restart server or run `ensure ST_stashcreator` in console.

***

#### ⚙️ In-Game Usage & Controls

* **Admin Command:** `/createstash`
* Opens the NUI management menu:
  * Create new stashes (set weight, slots, password or job/grade).
  * Teleport to any stash location.
  * Relocate stash to your current player coordinates.
  * Edit or delete stashes safely with modal confirmation.
