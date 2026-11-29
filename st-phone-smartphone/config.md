# Config

#### ⚙️ Permissions (server.cfg)

Add ACE permissions for administrators to access `/phoneadmin` and admin commands:

```cfg
add_ace group.admin ST_phone.admin allow
```

***

#### 🎒 Inventory Items (ox\_inventory)

Add the smartphone and accessory items to `ox_inventory/data/items.lua`:

```lua
['pear_phone_18'] = {
    label = 'PearPhone 18 Pro Max',
    weight = 190,
    stack = false,
    close = true,
    description = 'Flagship PearOS smartphone.',
    client = {
        image = 'nui://ST_phone/inventory_images/pear_phone_18.png'
    }
},
['nova_s26'] = {
    label = 'NOVA S26 Ultra',
    weight = 200,
    stack = false,
    close = true,
    description = 'Flagship Nova UI smartphone.',
    client = {
        image = 'nui://ST_phone/inventory_images/nova_s26.png'
    }
},
['airbuds'] = {
    label = 'AirBuds',
    weight = 40,
    stack = false,
    close = true,
    description = 'Wireless earbuds with 3D prop.',
    client = {
        image = 'nui://ST_phone/inventory_images/airbuds.png'
    }
}
```

***

#### 🛠 General Configuration (`config.lua`)

* **Dual OS Support**: Configure PearOS 27 devices (PearPhone 18 Pro Max, PearPhone Fold) and Nova UI 8.5 devices (NOVA S26 Ultra, NOVA Fold8).
* **Framework & Voice**: Auto-detected by default; override manually in `config.lua` if using custom resource names.
* **3D Phone Shop & eSIM**: Configure shop ped/target locations, pricing, and QR eSIM activation settings.
