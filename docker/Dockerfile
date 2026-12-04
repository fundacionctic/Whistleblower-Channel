FROM debian:12-slim

# Pinned GlobaLeaks version. Change here to upgrade; apt will fail if not found.
ARG GLOBALEAKS_VERSION=5.0.99

ENV DEBIAN_FRONTEND=noninteractive

# Keep the same uid/gid that owns the existing data volume (production: 102/103),
# so the upgraded container can read /var/globaleaks without a chown.
ARG GL_UID=102
ARG GL_GID=103
RUN groupadd -r -g ${GL_GID} globaleaks && \
    useradd -r -u ${GL_UID} -g globaleaks -d /var/globaleaks -s /usr/sbin/nologin globaleaks

RUN apt-get update -q && \
    apt-get install -y --no-install-recommends ca-certificates curl gnupg && \
    curl -sS https://deb.globaleaks.org/globaleaks.asc | gpg --dearmor -o /etc/apt/trusted.gpg.d/globaleaks.gpg && \
    echo "deb [signed-by=/etc/apt/trusted.gpg.d/globaleaks.gpg] https://deb.globaleaks.org bookworm/" > /etc/apt/sources.list.d/globaleaks.list && \
    apt-get update -q && \
    apt-get install -y globaleaks=${GLOBALEAKS_VERSION} && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN mkdir -p /run/globaleaks && chown globaleaks:globaleaks /run/globaleaks

EXPOSE 8080
EXPOSE 8443

USER globaleaks

CMD ["/usr/bin/python3", "/usr/bin/globaleaks", "--working-path=/var/globaleaks/", "-n"]
