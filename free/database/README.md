# 6 levels of databases: the full list

From The Deploy Lab reel "6 levels of databases: one SQLite file to planet scale". Free. Each level fixes what broke the level before.

| Level | What you run | What it fixes | What breaks next |
|---|---|---|---|
| 1 | SQLite: one file next to your app | Zero setup, fast for one process | A second app server can't share the file |
| 2 | A database server (Postgres, MySQL) | Every app server shares one database over the network | Queries slow down as tables grow |
| 3 | Indexes | A lookup reads a handful of rows, not the whole table | One server can't answer all the reads |
| 4 | Read replicas | Copies answer reads, the primary takes writes | Writes still all go to one machine |
| 5 | Sharding | Data and writes are split across servers by a key (e.g. user) | Cross-shard queries are hard; one data center is still one failure |
| 6 | A distributed database (e.g. CockroachDB, Spanner, YugabyteDB) | Each write is copied to several data centers before it's confirmed | (You're at the top. Now it's cost, latency and operations.) |

## Try each level

1. `sqlite3 app.db "create table users(id integer primary key, email text);"`
2. `docker run -d -e POSTGRES_PASSWORD=dev -p 5432:5432 postgres` (local test only)
3. `EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'a@b.c';` then `CREATE INDEX ON users(email);` and run the EXPLAIN again
4. Postgres streaming replication: a primary plus one standby with `hot_standby = on`; send reads to the standby
5. Shard by a key in your app, or use Citus (an extension that shards Postgres)
6. Start a 3-node local cluster of a distributed SQL database and stop one node: queries keep working

## Learn more (official docs)

- SQLite, when to use it: https://www.sqlite.org/whentouse.html
- PostgreSQL indexes: https://www.postgresql.org/docs/current/indexes.html
- PostgreSQL replication: https://www.postgresql.org/docs/current/high-availability.html

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube for one DevOps idea a day.
