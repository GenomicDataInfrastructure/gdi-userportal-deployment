# SPDX-FileCopyrightText: 2024 PNED G.I.E.
#
# SPDX-License-Identifier: Apache-2.0

FROM docker.io/postgres:17.12-alpine@sha256:69bacad2d537e24ac7f3e54cf875c3f0c2e8a985a40db3f63d27ab777748cd67

# The image's gosu is built with Go 1.24.6, below the CVE-2026-111943 fix (1.26.10 / 1.27.3), and no
# postgres:17 alpine build ships a newer one yet. The entrypoint only runs `gosu postgres ...`;
# su-exec (Alpine, written in C) takes the same arguments. Delete gosu, so image scanners such as Trivy
# see it removed (they keep the base layer's finding behind a file replaced in place), and install su-exec
# as gosu in /usr/local/sbin, which comes first in PATH.
RUN apk add --no-cache su-exec \
 && rm /usr/local/bin/gosu \
 && install -D -m 755 "$(command -v su-exec)" /usr/local/sbin/gosu \
 && [ "$(command -v gosu)" = /usr/local/sbin/gosu ] \
 && gosu postgres true

# Include extra setup scripts (eg datastore)
COPY --chown=postgres:postgres docker-entrypoint-initdb.d /docker-entrypoint-initdb.d
