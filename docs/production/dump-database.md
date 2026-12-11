---
sidebar_position: 4
---

# Dump database

It is a good practice to dump the database after competition so it can be used for future analysis or to restore the database if any data is needed after turning off the server.

## Dumping the database

Run the following command in the directory with the instance's
`docker-compose.yml` file:

```bash
docker compose exec -T database pg_dump -d fkm_time > dump.sql
```

This command will dump the database to the `dump.sql` file on the host machine.

With [FIM](./instance-manager), the instance's `docker-compose.yml` is in
`instances/<name>` inside FIM's data directory. You can also click
**Backup** in the instance's **More** menu to download the whole instance
folder, database and logs included.

You can read about importing the database into development environment in the [Importing database dump](/development/importing-database-dump) section.
