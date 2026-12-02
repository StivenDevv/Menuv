# Install

## Install

## 📦 Installation | ST-motoresV2

Follow these steps to install **ST Motores V2** on your FiveM server.

***

### 1. Resource Placement

1. Extract **`ST-motoresV2`** into your server's `resources/` folder (e.g. `resources/[st]/ST-motoresV2`).
2. Keep the resource folder named **`ST-motoresV2`** so all client/server events and NUI callbacks resolve properly.

***

### 2. Custom Engine Sounds (Important)

To hear the custom engine sounds configured in `Config.Engines` (such as `brabus850`, `toysupmk4`, `lambov10`, `2jz`, `k20a`, etc.), install the custom engine sound add-on pack on your server:

*   **Download Link**: [Custom Engine Sound Add-on Pack (MEGA)](https://mega.nz/folder/NC9FDKpB#TEALkH6M3GdIFMrKDqvLRQ)


* Place the streamed sound resource in your `resources/` directory and ensure it in `server.cfg` **before** `ST-motoresV2`.

***

### 3. Database Setup

Import `Install/sql.sql` into your database (see the **Database** subpage for the full SQL).

***

### 4. Add Inventory Items

Add the required items to your inventory system (`ox_inventory`, `qb-core/shared/items.lua`, or ESX `items` table):

#### Usable Tools

* `toolbox` — Portable toolbox (`ToolBoxAccess`: oil, nitro, tires, sparkplugs)
* `mechanic_tools` — Mechanic tools (`MechanicToolsAccess`: restricted to `Config.WhitelistedJobs`)
* `mechanic_tablet` — Opens the Mechanic Tablet (diagnostics, servicing, billing, boss menu)

#### Repair & Servicing Materials

* `repair_kit` _(falls back to `repairkit` if not found)_ — Used by `Config.Servicing`
* `iron`, `aluminum`, `rubber`, `piston` — Materials required to repair installed parts

#### Vehicle Parts (from `shared/config.lua`)

* **Engines (`Config.Engines`)**: `stock_engine`, `demonengine`, `2jzengine`, `lambov10`, `musv8`, `shonen`, `rotary7`, `m297zonda`, `m158huayra`, `k20a`, `gt3flat6`, `predatorv8`, `aq2jzgterace`, `evoixsound`, `cammedcharger`, `suzukigsxr1k`, `ktm1290r`, `szkgsxryoshimuraeng`, `918spyeng`, `brabus850`, `f136`, `wrxrllyeng`, `gt3rstun`, `ea888`, `audiea855`, `k20c`, `r34sound`, `r35sound`, `mbnzc63eng`, `b58b30`, `gallardov10`, `aq03ej257`, `aq14nisvq37vhrt`, `aq22honb18c`, `cummins5924v`, `npolchar`, `s65b40`, `aqm275amg`, `f20c`, `lg14c6vette`, `lg30meramgtr`, `m840trsenna`, `n4g63t`, `porsche57v10`, `gt2rx`, `laferrarisound`, `aq32hond16z6`, `aventadorv12`, `bgw16`, `cvpiv8`, `cw2019`, `ecoboostv6`, `f10m5`, `fordvoodoo`, `gresleyh`, `hemisound`, `kc28sr180`, `kc33mitsu4g63t`, `lfasound`, `lg48lexlfa`, `m113k`, `rb26det`, `s15sound`, `s85b50`, `skart`, `subaruej20`, `ta488f154`, `zircoflow`, `ftypesound`, `p60b40`
* **Turbos (`Config.Turbos`)**: `turbo_lvl_1` through `turbo_lvl_6`, `turbo_aisin`, `turbo_comin`, `turbo_garrett`, `turbo_gren`, `turbo_hks`, `turbo_ihi`, `turbo_loader`, `turbo_purple`, `turbo_red`
* **Nitros (`Config.Nitros`)**: `nos`, `nox`
* **Transmissions (`Config.Transmissions`)**: `stock_transmission`, `race_transmission`, `race_transmission_4wd`, `race_transmission_fwd`, `race_transmission_trip`, `race_transmission_cvt`, `race_transmission_pla`
* **Suspensions (`Config.Suspensions`)**: `stock_suspension`, `race_suspension`, `race_suspension_yoyo`, `race_suspension_hy`, `race_suspension_inv`, `race_suspension_gol`, `race_suspension_black`, `race_suspension_blackblo`, `race_suspension_blue`, `race_suspension_cobeblack`, `race_suspension_cobegold`, `race_suspension_emble`, `race_suspension_tuninghks`
* **Stancer (`Config.Stancers`)**: `race_stancer`
* **Oils (`Config.Oils`)**: `stock_oil`, `shell_oil`, `a_oil`, `b_oil`, `c_oil`, `d_oil`, `e_oil`, `sf_oil`, `barfu_oil`, `barred_oil`, `barye_oil`, `corrien_oil`, `eurol_oil`, `helix_oil`, `masterr_oil`, `purple_oil`
* **Tires (`Config.Tires`)**: `stock_tires`, `michelin_tires`, `con_tires`, `dun_tires`, `go_tires`, `apollo_tires`, `bridgestone_tires`, `falken_tires`, `offroade_tires`, `pirelli_tires`, `toyotires_tires`, `vhs_tires`, `racing_tires`
* **Brakes (`Config.Brakes`)**: `stock_brakes`, `race_brakes`, `car_brakes`, `dis_brakes`, `bla_brakes`, `dor_brakes`, `az_brakes`, `ver_brakes`, `brfr_brakes`, `freblu_brakes`, `fregren_brakes`, `frelima_brakes`, `freros_brakes`, `frgr_brakes`, `goldfre_brakes`, `blap_brakes`
* **Spark Plugs (`Config.SparkPlugs`)**: `stock_sparkplugs`, `pun_sparkplugs`, `blu_sparkplugs`, `red_sparkplugs`, `ngk_sparkplugs`, `bluep_sparkplugs`, `critalp_sparkplugs`, `goldep_sparkplugs`, `kob_sparkplugs`, `scerop_sparkplugs`

***

### 5. `server.cfg` Configuration

Add `ST-motoresV2` to your `server.cfg` **after** your database, framework, inventory, and engine sound resources:

```cfg
# Database & Framework
ensure oxmysql
ensure qb-core          # or qbx_core / es_extended
ensure ox_inventory     # if using ox_inventory

# Optional Engine Sound Pack
# ensure custom_engine_sounds

# ST Motores V2
ensure ST-motoresV2
```
