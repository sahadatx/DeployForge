FROM cgr.dev/chainguard/wolfi-base:latest AS runtime-base
RUN apk add --no-cache age aws-cli bash ca-certificates coreutils openssl python-3.13 zlib

FROM runtime-base AS postgres-client-build

ARG POSTGRES_VERSION=16.16
ARG POSTGRES_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a

RUN apk add --no-cache build-base ca-certificates curl openssl-dev perl zlib-dev
WORKDIR /src
RUN curl --fail --silent --show-error --location \
      "https://ftp.postgresql.org/pub/source/v${POSTGRES_VERSION}/postgresql-${POSTGRES_VERSION}.tar.bz2" \
      --output postgresql.tar.bz2 \
    && echo "${POSTGRES_SHA256}  postgresql.tar.bz2" | sha256sum -c - \
    && tar -xjf postgresql.tar.bz2 --strip-components=1 \
    && ./configure --prefix=/usr/local --with-openssl --with-zlib \
      --without-readline --without-icu --without-ldap --without-pam --without-systemd \
      --without-libxml --without-libxslt --without-lz4 --without-zstd --without-gssapi \
    && make -C src/backend generated-headers \
    && make -j4 -C src/bin/pg_dump \
    && mkdir -p /out/bin /out/lib \
    && cp src/bin/pg_dump/pg_dump src/bin/pg_dump/pg_restore /out/bin/ \
    && cp src/interfaces/libpq/libpq.so.5* /out/lib/

FROM runtime-base

COPY --from=postgres-client-build /out/bin/ /usr/local/bin/
COPY --from=postgres-client-build /out/lib/ /usr/local/lib/
COPY scripts/backup-postgres-offsite.sh /usr/local/bin/deployforge-backup
COPY scripts/lib/postgres-url-to-env.py /usr/local/bin/lib/postgres-url-to-env.py
ENV LD_LIBRARY_PATH=/usr/local/lib
RUN ln -sf /usr/bin/python3.13 /usr/local/bin/python3 \
    && chmod 0555 /usr/local/bin/deployforge-backup /usr/local/bin/lib/postgres-url-to-env.py \
    && pg_dump --version \
    && pg_restore --version

USER 70:70
ENTRYPOINT ["/usr/local/bin/deployforge-backup"]
