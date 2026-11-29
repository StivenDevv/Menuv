# Database

`ST_startpackV2` uses `oxmysql` to prevent duplicate starter pack claims per character/identifier.

### Database Notes

* Database table/column tracking is handled automatically via `oxmysql` (or import the included `.sql` file if provided in the resource folder).
* Ensure `oxmysql` starts **before** `ST_startpackV2` in `server.cfg`.
