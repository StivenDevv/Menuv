# ST Radio Car (Vehicle Radio)

Interactive in-vehicle radio system allowing drivers and passengers to stream YouTube music, custom URLs, and synced audio with 3D spatial sound.

***

### 📋 Requirements & Dependencies

| Dependency           | Type     | Description                   |
| -------------------- | -------- | ----------------------------- |
| `pma-voice` / Mumble | Required | 3D audio & spatial sound      |
| `ox_lib`             | Required | Context menus and UI controls |
| Framework            | Auto     | Qbox, QBCore, or ESX          |

***

### 🚀 Installation Guide

1. Place `ST_Radiocar` inside your `resources` folder.
2. In `server.cfg`, start the resource:

```cfg
ensure ST_Radiocar
```

3. Command: `/carradio` or interact through the vehicle dashboard wheel.
