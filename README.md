# vchord-postgres

The official [`postgres`](https://hub.docker.com/_/postgres) image with
[VectorChord](https://github.com/pgsty/vchord),
[pgvector](https://github.com/pgvector/pgvector) and
[PostGIS](https://postgis.net/) added, built and published to GHCR by GitHub
Actions.

TensorChord publishes its own `vchord-postgres` image, but a new Postgres patch
release only reaches it once they rebuild. This image starts from the official
`postgres` image instead and copies in the VectorChord files. That way Postgres
updates go out on our own schedule.

There is one image per Postgres major version, each in its own directory:

| Directory | Postgres | VectorChord | Status |
|---|---|---|---|
| [`pg19/`](pg19/Dockerfile) | 19, Debian 13 (trixie) | 1.5.0 from [pgsty/vchord](https://github.com/pgsty/vchord) | Current |
| [`pg18/`](pg18/Dockerfile) | 18, Debian 12 (bookworm) | 1.1.1 from TensorChord | Kept for rollback; still rebuilt monthly |

To move a server from 18 to 19, follow
[Upgrading from Postgres 18 to 19](docs/upgrade-pg18-to-pg19.md).

## Where VectorChord comes from

TensorChord stopped maintaining VectorChord after 1.1.1, which has no build for
Postgres 19. Development continues at
[pgsty/vchord](https://github.com/pgsty/vchord), a drop-in replacement: same
extension name, same SQL objects, same on-disk index format, with upgrade
scripts from every TensorChord release. Its license is AGPL-3.0.

- **pg19** copies `vchord.so` and the extension SQL files from
  `ghcr.io/pgsty/cnpg/vchord:<version>-<major>`. That image is published for
  CloudNativePG, but it holds only the extension files, so it works for any
  Postgres of the same major version. The binaries need glibc 2.35 or newer.
- **pg18** still copies from `tensorchord/vchord-scratch:pg18-v1.1.1`, exactly as
  before the split, so the image you run today doesn't change. That tag will not
  get new releases.

## What's in the images

| Component | pg19 | pg18 |
|---|---|---|
| PostgreSQL | `postgres:19.x-trixie` | `postgres:18.x-bookworm` |
| VectorChord | `ghcr.io/pgsty/cnpg/vchord:1.5.0-19` | `tensorchord/vchord-scratch:pg18-v1.1.1` |
| pgvector | `postgresql-19-pgvector` from the PGDG apt repo in the base image | `postgresql-18-pgvector` |
| PostGIS | `postgresql-19-postgis-3` and `-scripts` from the same PGDG repo | `postgresql-18-postgis-3` and `-scripts` |

pgvector and PostGIS are the latest PGDG packages when the image is built. The
exact Postgres minor version is in each Dockerfile's `FROM` line.

- `shared_preload_libraries=vchord,vector` is set through the image's `CMD`.
  See [Changing server settings](#changing-server-settings) before you override
  `command`.
- PostGIS needs no preloading. The `postgis`, `postgis_raster`,
  `postgis_topology` and `postgis_sfcgal` extensions are available. The
  command-line tools (`shp2pgsql`, `raster2pgsql`) are not included.
- The images are built for `linux/amd64` only.

Everything else behaves the same as the official image: the environment
variables, the `/docker-entrypoint-initdb.d` scripts and the volume layout.

## Tags

Images are pushed to `ghcr.io/joszz/vchord-postgres`.

| Tag | Points to |
|---|---|
| `pg19` | The latest build for Postgres 19. Use this one to receive updates. |
| `pg18` | The latest build for Postgres 18. |
| `19.0-vchord1.5.0`, `18.7-vchord1.1.1`, … | The latest build of that Postgres and VectorChord version. |

Every build overwrites both of its tags, including the monthly security rebuild.
That rebuild can bring in newer Debian packages, pgvector and PostGIS. To pin an
exact image, use its digest (`ghcr.io/joszz/vchord-postgres@sha256:...`).

The package is public, so you can pull it without logging in to GHCR.

## Usage

```yaml
services:
  postgres:
    image: ghcr.io/joszz/vchord-postgres:pg19
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD: change-me
    volumes:
      - pgdata:/var/lib/postgresql
    ports:
      - "5432:5432"

volumes:
  pgdata:
```

From Postgres 18 on, the official image stores data in
`/var/lib/postgresql/<major>/docker`, and the volume is `/var/lib/postgresql`.
Older images used `/var/lib/postgresql/data`. If your existing volume is mounted
at `/var/lib/postgresql/data`, the container stops with an error about the new
layout. To keep the old layout, keep that mount and set
`PGDATA=/var/lib/postgresql/data`.

Enable the extensions in each database that needs them. `CASCADE` also creates
`vector`, which VectorChord depends on:

```sql
CREATE EXTENSION IF NOT EXISTS vchord CASCADE;

CREATE TABLE items (id bigserial PRIMARY KEY, embedding vector(768));
CREATE INDEX ON items USING vchordrq (embedding vector_cosine_ops);
```

PostGIS is enabled the same way, per database:

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
-- Only if you need them:
CREATE EXTENSION IF NOT EXISTS postgis_raster;
CREATE EXTENSION IF NOT EXISTS postgis_topology;

CREATE TABLE places (id bigserial PRIMARY KEY, geom geometry(Point, 4326));
CREATE INDEX ON places USING gist (geom);
```

To tune `vchordrq` (lists, probes and so on), see the
[vchord documentation](https://vchord.pgsty.com/docs/vchord/). An index built
with `lists` needs `vchordrq.probes` set at query time, or queries fail with
`need 1 probes, but 0 probes provided`.

### Changing server settings

The image sets the preload libraries on the command line. Command-line settings
take precedence over `postgresql.conf` and `ALTER SYSTEM`, which has two
consequences:

- **Overriding `command` drops the preload.** VectorChord then fails to load.
  Include the preload setting in your own command:

  ```yaml
  command:
    - postgres
    - -c
    - shared_preload_libraries=vchord,vector
    - -c
    - max_connections=200
  ```

- **`ALTER SYSTEM SET shared_preload_libraries = ...` is ignored.** To add a
  library such as `pg_stat_statements`, extend the `-c
  shared_preload_libraries=...` value in `command` instead.

Other settings (`shared_buffers`, `work_mem` and so on) can be set either with
`ALTER SYSTEM` or with extra `-c` flags.

## Updating

### How updates reach the images

- **Dependabot** checks the `FROM` lines in `pg18/` and `pg19/` every week. It
  opens a PR for each new Postgres minor release and each VectorChord release.
  CI builds and smoke-tests both images on the PR without pushing. Merging it
  publishes the new image. Dependabot never proposes a new Postgres major
  version (see below).
- **A scheduled rebuild** runs on the 1st of every month for both images. It
  picks up Debian security fixes in the base image and the current pgvector and
  PostGIS packages.
- **To rebuild by hand**, open Actions, choose **build**, then **Run workflow**.

Dependabot can propose a VectorChord tag for the wrong major version, such as
`1.6.0-18` in `pg19/`. CI fails such a PR because the tag doesn't match the base
image. Close it.

### After deploying a new image

A Postgres minor update only needs a container restart.

When VectorChord, pgvector or PostGIS changes version, the new files are in the
image, but each database keeps using the old extension version until you update
it. Run this in every database that uses the extensions:

```sql
SELECT name, installed_version, default_version
FROM pg_available_extensions
WHERE name IN ('vchord', 'vector', 'postgis', 'postgis_raster', 'postgis_topology');

ALTER EXTENSION vector UPDATE;
ALTER EXTENSION vchord UPDATE;
-- Updates postgis and every installed postgis_* extension
SELECT postgis_extensions_upgrade();
```

PostGIS only installs the shared library of its current minor version
(for example `postgis-3.so`), so after an update from 3.7 to 3.8 the old
version's SQL functions point at the new library. Run
`postgis_extensions_upgrade()` soon after deploying, and check the
[PostGIS release notes](https://postgis.net/news/) for anything that requires
extra steps.

Before you update, read the
[vchord release notes](https://github.com/pgsty/vchord/releases).
Some releases recommend a `REINDEX` of some `vchordrq` or `vchordg` indexes.

### Keep the Debian release fixed

Within one major version, keep the Debian suffix on the `postgres` base image
(`-bookworm` for pg18, `-trixie` for pg19). Switching to another Debian release
changes the glibc version, and with it the sort order of text under libc
collations. B-tree indexes on text columns that were built under the old order
can then return wrong results without raising an error.

A move to a new major version with a dump and restore is the safe moment to
switch, because the restore rebuilds every index. That is why pg19 uses trixie.
If you move with `pg_upgrade` instead, reindex every text index afterwards.

### Moving to a new Postgres major version

A new major version can't start on an older data directory. Plan this upgrade
as a migration, as in
[Upgrading from Postgres 18 to 19](docs/upgrade-pg18-to-pg19.md):

1. Wait until pgsty publishes `ghcr.io/pgsty/cnpg/vchord:<version>-NN` for the
   new major version, and until PGDG has `postgresql-NN-pgvector` and
   `postgresql-NN-postgis-3`.
2. Copy the newest `pgNN/` directory to the new major version and update both
   `FROM` lines. The `-NN` in the vchord tag must match the Postgres major
   version. CI refuses to build if they differ.
3. Add the directory to the `matrix` in
   [`.github/workflows/Build.yml`](.github/workflows/Build.yml) and to
   `directories` in [`.github/dependabot.yml`](.github/dependabot.yml).
4. Migrate the data with `pg_dumpall` and a restore into a fresh volume, or
   with `pg_upgrade`.
5. Change consumers to the new `:pgNN` tag. Keep the old directory while you
   might need to roll back.

## Building locally

```sh
docker build --pull -t vchord-postgres:pg19 pg19
docker run -d --name pg -e POSTGRES_PASSWORD=test vchord-postgres:pg19
docker exec -i pg psql -h 127.0.0.1 -U postgres -v ON_ERROR_STOP=1 < tests/smoke.sql
```

## CI

[`.github/workflows/Build.yml`](.github/workflows/Build.yml) runs on pushes and
PRs that change a Dockerfile, the smoke test or the workflow itself. It also
runs on the monthly schedule and when started by hand. For `pg18` and `pg19`
separately, each run does the following:

1. Reads the Postgres and VectorChord versions from the `FROM` lines, and checks
   that both are for the major version of the directory.
2. Builds the image.
3. Runs [`tests/smoke.sql`](tests/smoke.sql): it creates the extensions, builds a
   `vchordrq` index and checks that a nearest-neighbour query uses it. It then
   creates the PostGIS extensions, runs a coordinate transform and a buffer
   (to check that PROJ and GEOS load), and builds and queries a GiST index.
   It also checks that the installed `vchord` version matches the tag.
4. If this is not a PR, logs in to GHCR and pushes `pgNN` and
   `<postgres>-vchord<vchord>`.

If any step fails, nothing is pushed for that major version, so a broken build
never replaces its current tags.

## Repository layout

| Path | Purpose |
|---|---|
| [`pg19/Dockerfile`](pg19/Dockerfile) | The Postgres 19 image |
| [`pg18/Dockerfile`](pg18/Dockerfile) | The Postgres 18 image, unchanged |
| [`tests/smoke.sql`](tests/smoke.sql) | The smoke test CI runs against each image |
| [`docs/upgrade-pg18-to-pg19.md`](docs/upgrade-pg18-to-pg19.md) | Migration plan for an existing Postgres 18 server |
| [`.github/workflows/Build.yml`](.github/workflows/Build.yml) | Builds, tests and publishes both images |
| [`.github/dependabot.yml`](.github/dependabot.yml) | Weekly base image updates, monthly GitHub Actions updates |
