# Upgrading from Postgres 18 to 19

This moves a running `ghcr.io/joszz/vchord-postgres:pg18` server to `:pg19`
(Postgres 19, VectorChord 1.5, Debian trixie). It is written for Unraid, where
the containers come from Docker templates, but every command is plain `docker`
and works anywhere.

## The approach

The new server runs **next to** the old one, in a new container with its own
data folder. The data moves with `pg_dumpall` and a restore. The old container
and its data folder are not changed, so rolling back means stopping the new
container and starting the old one.

The downtime is the time a dump and a restore take. A rehearsal (step 4)
measures it while your apps keep running.

Why not `pg_upgrade`:

- It needs the binaries of both majors in one container, and this image only
  has one.
- The 19 image is built on trixie and the 18 image on bookworm. That's a new
  glibc, so every text index would need a `REINDEX` after `pg_upgrade`. A
  restore rebuilds every index anyway.
- VectorChord changes from TensorChord 1.1.1 to pgsty 1.5.0. A restore creates
  the extension fresh at 1.5.0 and rebuilds the vector indexes with it.

`pg_dumpall` carries over all roles with their passwords, all databases with
their owners, grants, extensions and per-role and per-database settings
(`ALTER ROLE ... SET`, `ALTER DATABASE ... SET`). It does **not** carry over
server settings: `postgresql.conf`, `postgresql.auto.conf` (`ALTER SYSTEM`) and
`pg_hba.conf`. Step 5.4 covers those.

## Variables

Every command below uses these. Set them in the Unraid terminal (or over SSH)
before you start, and again in every new terminal:

```sh
OLD=PostgreSQL18                        # the running Postgres 18 container
NEW=PostgreSQL19                        # the Postgres 19 container you'll create
SU=postgres                             # superuser: POSTGRES_USER of the old container
NET=my-network                          # the Docker network both containers are on
OLD_APPDATA=/mnt/user/appdata/postgresql18   # host folder mounted at /var/lib/postgresql
NEW_APPDATA=/mnt/user/appdata/postgresql19

# The databases to move (all except templates)
dbs() { docker exec "$OLD" psql -X -U "$SU" -d postgres -Atc \
  "SELECT datname FROM pg_database WHERE datallowconn AND NOT datistemplate ORDER BY 1"; }
```

The values above are examples: set your own. `SU` in particular is only
`postgres` if the old container doesn't set `POSTGRES_USER`. Check them:

```sh
dbs    # must list your databases; "role ... does not exist" means SU is wrong
```

`docker exec ... psql` connects over the Unix socket inside the container, and
the official image trusts local socket connections. Those commands need no
password.

## 1. Prepare

### 1.1 Publish the image

Merge the PR that adds `pg19/`. CI then pushes `ghcr.io/joszz/vchord-postgres:pg19`.
Pull it on the server:

```sh
docker pull ghcr.io/joszz/vchord-postgres:pg19
```

### 1.2 Check your apps

Most apps don't care about the Postgres major version. Check the ones that do,
and update them first if needed:

- **Immich** checks the VectorChord version at startup. Check its release notes
  for support of vchord 1.5 (the pgsty fork) and Postgres 19. Immich moved to
  the pgsty fork, but an older Immich release may refuse a vchord version it
  doesn't know.
- **Nextcloud** lists supported database versions per release. An unlisted
  version shows a warning in the admin overview.
- Any app that runs its own `pg_dump` (backup containers, for example) needs a
  `pg_dump` of version 19 or newer. `pg_dump` 18 refuses to dump a 19 server.

### 1.3 Check disk space

The new data folder ends up a little smaller than the old one, because the
restore builds indexes and tables without bloat. The dump file is roughly the
size of the data without indexes. Make sure the pool has room for both, plus
the old data folder that stays behind:

```sh
du -sh "$OLD_APPDATA"
df -h "$(dirname "$NEW_APPDATA")"
```

### 1.4 Note the container settings

Server settings are not in the dump. Step 5.4 finds them by comparing the old
and new server, once the new one exists. For now, note the container's own
settings: environment variables, extra parameters (such as `--memory`) and any
`command` override. Step 2 copies them.

### 1.5 Check vector indexes that use an external build

vchord 1.3 and later want the table in `build.external.table` to be
schema-qualified (`public.centroids`, not `centroids`) before an index is
rebuilt, and a restore rebuilds it. Most setups, Immich included, use the
internal build and have nothing to change. This lists every VectorChord index
and its options:

```sh
for db in $(dbs); do
  docker exec "$OLD" psql -X -U "$SU" -d "$db" -Atc "
    SELECT current_database(), c.oid::regclass, c.reloptions
    FROM pg_class c JOIN pg_am am ON am.oid = c.relam
    WHERE am.amname IN ('vchordrq', 'vchordg')"
done
```

If an option contains `[build.external]` with a table name without a schema,
fix it on the old server first:
`ALTER INDEX <index> SET (options = '<same options, with schema.table>');`.

### 1.6 Back up

Make sure your last backup of the old data folder is recent. During the
migration, don't let the scheduled backup jobs run: they stop and start
containers, which would also start your apps again.

## 2. Create the new container

In Unraid: **Docker → Add Container**, pick the template of the old container,
and change only these fields:

| Field | Value |
|---|---|
| Name | `PostgreSQL19` (`$NEW`) |
| Repository | `ghcr.io/joszz/vchord-postgres:pg19` |
| AppData (`/var/lib/postgresql`) | `$NEW_APPDATA` |
| Socket (`/var/run/postgresql`), if you share the socket with apps | `$NEW_APPDATA/socket` for now. Step 5.5 changes it. |
| Port 5432 | Remove the host port for now, or use `5433`. The old container keeps `5432`. |

Keep the network, `POSTGRES_USER`, `POSTGRES_PASSWORD` and the extra
parameters the same. The new container creates an empty cluster in
`$NEW_APPDATA/19/docker` on first start.

```sh
docker logs "$NEW" 2>&1 | tail -n 5     # ends with "database system is ready to accept connections"
docker exec "$NEW" psql -X -U "$SU" -d postgres -c "SELECT version()"
```

## 3. Check that the new server has every extension

```sh
for db in $(dbs); do
  docker exec "$OLD" psql -X -U "$SU" -d "$db" -Atc "SELECT extname FROM pg_extension"
done | sort -u > /tmp/pg-needed

docker exec "$NEW" psql -X -U "$SU" -d postgres -Atc \
  "SELECT name FROM pg_available_extensions" | sort -u > /tmp/pg-available

wc -l /tmp/pg-needed /tmp/pg-available       # neither may be 0, or the check below means nothing
comm -23 /tmp/pg-needed /tmp/pg-available    # prints what's missing; must print nothing
```

If a file is empty, a command failed (usually a wrong `SU` or container
name): fix the variables and run the block again.

Every extension the image provides (contrib, pgvector, VectorChord, PostGIS)
is available. Anything this prints would make the restore of that database
fail. Add it to the image, or drop it on the old server if it's unused.

## 4. Rehearse (your apps keep running)

This runs the real dump and restore against live data, to find errors and to
measure how long the cutover will take. Afterwards the new cluster is reset.

### 4.1 Dump with the new `pg_dumpall`

The Postgres docs recommend the newer major's `pg_dumpall` for an upgrade. This
runs it in a throwaway container from the 19 image. That container connects to
the old server through the old server's socket folder, the same way apps that
mount the socket do. It needs no network and no password, because the image
trusts socket connections:

```sh
OLD_SOCKET="$OLD_APPDATA/socket"     # host folder the old container mounts at /var/run/postgresql
time docker run --rm --network none \
  -v "$OLD_SOCKET":/var/run/postgresql \
  -v "$NEW_APPDATA":/out \
  ghcr.io/joszz/vchord-postgres:pg19 \
  pg_dumpall -U "$SU" -f /out/pg18.sql
```

The dump lands in `$NEW_APPDATA/pg18.sql`, which the new container sees as
`/var/lib/postgresql/pg18.sql`.

If the old container doesn't mount its socket folder on the host, use the
network instead. Run `pg_dumpall` inside the new container with
`-h <old container name or host IP> -p 5432`, and give the password with
`docker exec -e PGPASSWORD=...`.

### 4.2 Restore

```sh
time docker exec "$NEW" psql -X -U "$SU" -d postgres -f /var/lib/postgresql/pg18.sql \
  > "$NEW_APPDATA/restore.out" 2> "$NEW_APPDATA/restore.err"
grep -E 'ERROR|FATAL' "$NEW_APPDATA/restore.err"
```

Expect exactly these errors, because the new container already created them:

```text
ERROR:  role "<SU>" already exists
ERROR:  database "<SU>" already exists
```

(The second only appears if the old server has a database named after the
superuser, which the official image creates by default.) Look into anything
else before the cutover.

The restore also sets every role's password, the superuser's included, to what
it was on the old server.

### 4.3 Compare

```sh
docker exec "$NEW" vacuumdb -U "$SU" --all --analyze-in-stages

# Exact row count of every table, on both servers; prints only the differences
q="SELECT format('%I.%I', schemaname, relname) || ' ' || (xpath('/row/c/text()',
     query_to_xml(format('SELECT count(*) AS c FROM %I.%I', schemaname, relname), false, true, '')))[1]::text
   FROM pg_stat_user_tables ORDER BY 1"
for db in $(dbs); do
  docker exec "$OLD" psql -X -U "$SU" -d "$db" -Atc "$q" > /tmp/pg-old-counts
  docker exec "$NEW" psql -X -U "$SU" -d "$db" -Atc "$q" > /tmp/pg-new-counts
  echo "== $db: $(wc -l < /tmp/pg-old-counts) tables old, $(wc -l < /tmp/pg-new-counts) new"
  diff /tmp/pg-old-counts /tmp/pg-new-counts
done
```

This reads every table, so it takes a few minutes on large databases. Don't
compare `n_live_tup` from `pg_stat_user_tables` instead: on the old server
those are running counters that start over after a crash or a stats reset, so
they can be far off.

In the rehearsal your apps keep writing, so tables they write to differ a
little (`<` is old, `>` is new). At the cutover (step 5.3), with the apps
stopped, `diff` must print nothing.

Check the extension versions in the databases that use them:

```sh
for db in $(dbs); do
  docker exec "$NEW" psql -X -U "$SU" -d "$db" -Atc \
    "SELECT current_database(), extname, extversion FROM pg_extension WHERE extname <> 'plpgsql'"
done
```

You should see `vchord 1.5.0`, `vector 1.0.0` or newer, and the PostGIS
version from the image.

### 4.4 Reset the new cluster

```sh
docker stop "$NEW"
rm -rf -- "${NEW_APPDATA:?}/19" "${NEW_APPDATA:?}/pg18.sql"
docker start "$NEW"
```

The `:?` makes the command stop if the variable is empty. On start the
container creates an empty cluster again.

## 5. Cut over (downtime starts)

### 5.1 Stop everything that uses the database

Stop every app container that connects to the old server, including admin
tools (pgAdmin, CloudBeaver) and monitoring. Then check that nothing is
connected anymore:

```sh
docker exec "$OLD" psql -X -U "$SU" -d postgres -c "
  SELECT datname, usename, application_name, client_addr
  FROM pg_stat_activity
  WHERE backend_type = 'client backend' AND pid <> pg_backend_pid()"
```

Anything listed here would keep writing after the dump, and those writes
would be lost. Stop it and check again until the list is empty.

### 5.2 Dump and restore

Run 4.1 and 4.2 again. Check `restore.err` for the same two expected errors
and nothing else.

### 5.3 Update statistics and compare

Run 4.3. With the apps stopped, every database must have the same tables and
`diff` must print nothing.

### 5.4 Apply the server settings

Server settings live in files in the data folder, so the dump doesn't carry
them. Compare the two servers. A fresh 18 and 19 cluster report the same
settings, so every line printed here is a change you made on the old server:

```sh
q="SELECT name || ' = ' || setting || ' (' || source || ')' FROM pg_settings
   WHERE source NOT IN ('default', 'override', 'client', 'session') ORDER BY 1"
diff <(docker exec "$OLD" psql -X -U "$SU" -d postgres -Atc "$q") \
     <(docker exec "$NEW" psql -X -U "$SU" -d postgres -Atc "$q")

hba='grep -v -E "^[[:space:]]*(#|$)" "$PGDATA/pg_hba.conf"'
diff <(docker exec "$OLD" sh -c "$hba") <(docker exec "$NEW" sh -c "$hba")
```

If both print nothing, there's nothing to carry over. Otherwise:

- **A setting** (a `<` line from the first `diff`): set it on the new server
  with `ALTER SYSTEM`, which writes `postgresql.auto.conf` for you. Don't edit
  that file by hand.

  ```sh
  docker exec "$NEW" psql -X -U "$SU" -d postgres -c "ALTER SYSTEM SET work_mem = '16MB'"
  ```

  `pg_settings` shows some values in units (for example `shared_buffers` in
  8 kB pages), so write the value with its unit. A setting that shows
  `(command line)` comes from the container's `command`, not from a file: copy
  that into the new container's template instead. Editing
  `$NEW_APPDATA/19/docker/postgresql.conf` works too, but don't copy the old
  file over it whole: it was written for Postgres 18.
- **`pg_hba.conf`** (a `<` line from the second `diff`): add your line to
  `$NEW_APPDATA/19/docker/pg_hba.conf`, above the final
  `host all all all scram-sha-256` line.

Then restart and check that both `diff` commands print nothing:
`docker restart "$NEW"`.

### 5.5 Give the new container the old one's address

Apps find the old server by its container name on the Docker network, or by
the socket folder they mount. Make the new container answer on both, so no
app needs changing:

1. Stop the old container and turn off its autostart:

   ```sh
   docker stop -t 120 "$OLD"
   ```

   A clean stop removes its socket and lock file from the shared socket folder.
   Never run both containers on the same socket folder.

2. Edit the new container:
   - **Socket**: the host folder the *old* container mounted at
     `/var/run/postgresql` (for example `$OLD_APPDATA/socket/`).
   - **Port**: `5432`.
   - **Extra Parameters**: add `--network-alias=PostgreSQL18` (the old
     container's name) to what's already there.

3. Apply, then check that both ways apps connect now reach Postgres 19. Both
   checks run in a throwaway container, as an app would:

   ```sh
   # Through the shared socket folder: must print 19.x
   docker run --rm --network none -v "$OLD_APPDATA/socket":/var/run/postgresql \
     ghcr.io/joszz/vchord-postgres:pg19 psql -X -U "$SU" -d postgres -Atc "SHOW server_version"

   # By the old container's name on the Docker network: must say "accepting connections"
   docker run --rm --network "$NET" ghcr.io/joszz/vchord-postgres:pg19 \
     pg_isready -h "$OLD"
   ```

   The second check needs no published port: containers on the same
   user-defined network reach each other by name. The host can't, which is
   fine, because nothing here connects from the host.

If you'd rather use a version-neutral name (say `postgres`) from now on,
change the database host and socket folder in each app's template instead.
That takes longer during the downtime, so you can also do it later, one app at
a time, while the alias keeps the old name working.

### 5.6 Start the apps

Start them one by one and read each one's log for database errors. For Immich,
also try a smart search and check the logs for VectorChord messages. Immich may
reindex its vector indexes on its first start.

The downtime ends here.

## 6. After the cutover

- **Backups**: the backup tool sees a new container. Give it the settings the
  old container had (for example: stopped first and started first). Exclusions
  that name the socket folder still apply, because the folder didn't change.
  Run a backup by hand and check that it contains `$NEW_APPDATA`.
- **Leave the old container stopped**, autostart off, and keep `$OLD_APPDATA`
  until you're sure you won't roll back.
- **Clean up later**: remove the old container and its cluster with
  `rm -rf -- "${OLD_APPDATA:?}/18"`. If you kept the shared socket folder inside
  `$OLD_APPDATA` (step 5.5), keep that folder: the new server uses it. Also
  delete `$NEW_APPDATA/pg18.sql` and the restore logs.

## 7. Rolling back

**Before the apps have written anything important to the new server:**

1. Stop the apps and the new container.
2. In the new container's template, set the socket back to
   `$NEW_APPDATA/socket`, remove the host port and the `--network-alias`.
3. Start the old container, turn its autostart back on, and start the apps.

Nothing is lost: the old data folder was never touched.

**After the apps have run on 19 for a while**, a rollback loses what they
wrote since the cutover. Loading a dump from 19 into 18 is not supported and
may fail. So test the important apps right after the cutover, while rolling
back is still free.
