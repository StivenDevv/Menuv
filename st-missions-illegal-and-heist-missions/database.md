# Database

`ST_missions` handles cooldowns and active contract state in server memory by default, with optional `oxmysql` logging/persistence.

### Database Notes

* No manual SQL import is required for standard installation.
* If persistent player contract cooldowns or leaderboards are enabled in `config.lua`, ensure `oxmysql` is running before `ST_missions`.
