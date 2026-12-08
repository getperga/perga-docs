FROM postgres:16.16-bookworm@sha256:ce3efec6bc404f6b15ebf5d9bed6b45a9d4655aea238d7dacc3467ccb05a1175

ARG PAM_SECURITY_VERSION=1.5.2-6+deb12u3
ARG ZSTD_SECURITY_VERSION=1.5.4+dfsg2-5+deb12u1
ARG ZLIB_SECURITY_VERSION=1:1.2.13.dfsg-1+deb12u1

# apply Debian security fixes without changing PostgreSQL or its entrypoint
RUN apt-get update \
    && apt-get install -y --no-install-recommends --only-upgrade \
        libpam0g="$PAM_SECURITY_VERSION" libpam-modules="$PAM_SECURITY_VERSION" \
        libpam-modules-bin="$PAM_SECURITY_VERSION" libpam-runtime="$PAM_SECURITY_VERSION" \
        libzstd1="$ZSTD_SECURITY_VERSION" zlib1g="$ZLIB_SECURITY_VERSION" \
    && rm -rf /var/lib/apt/lists/*
