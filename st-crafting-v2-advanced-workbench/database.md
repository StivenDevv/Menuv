# Database

`ST_craftingv2` tracks player crafting level progression and unlocked blueprints automatically when database persistence is enabled.

### Database Notes

* No manual SQL execution is required if automatic table creation is enabled via `oxmysql`.
* Ensure `oxmysql` is started **before** `ST_craftingv2` in `server.cfg`.
* Crafting XP and blueprint states are stored per character identifier.
