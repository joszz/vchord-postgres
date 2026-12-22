# VectorChord on top of the official postgres image, so Postgres patch
# releases don't depend on anyone else rebuilding their image.
#
# TensorChord no longer maintains VectorChord: development continues at
# https://github.com/pgsty/vchord, which is a drop-in replacement. It publishes
# one extension image per release and Postgres major. That image is meant for
# CloudNativePG, but it's just the files: lib/vchord.so and share/extension/.
#
# The -NN at the end of the vchord tag must match the postgres major version.
#
# This image uses trixie (Debian 13). Moving from a bookworm container to this
# one is only safe with a dump and restore, which rebuilds every index under the
# new glibc. With pg_upgrade, text indexes keep the old sort order: reindex them.

FROM ghcr.io/pgsty/cnpg/vchord:1.5.0-19 AS vchord

FROM postgres:19.0-trixie

# PG_MAJOR is set by the postgres base image. pgvector and PostGIS come from
# the PGDG apt repo that the base image already has configured.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      "postgresql-${PG_MAJOR}-pgvector" \
      "postgresql-${PG_MAJOR}-postgis-3" \
      "postgresql-${PG_MAJOR}-postgis-3-scripts" \
 && rm -rf /var/lib/apt/lists/*

COPY --from=vchord /lib/vchord.so /usr/lib/postgresql/${PG_MAJOR}/lib/
COPY --from=vchord /share/extension/ /usr/share/postgresql/${PG_MAJOR}/extension/
COPY --from=vchord /licenses/ /usr/share/doc/

CMD ["postgres", "-c", "shared_preload_libraries=vchord,vector"]
