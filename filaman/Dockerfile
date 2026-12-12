# Thin wrapper around the published FilaMan image.
#
# The app image knows nothing about Home Assistant: options arrive as
# /data/options.json, while FilaMan reads plain environment variables. The
# entrypoint added here translates one into the other and then hands over to
# the image's own entrypoint (backup + alembic upgrade + gunicorn).
#
# FILAMAN_VERSION is deliberately separate from the add-on version: app tags
# carry a "v" prefix, and an add-on-only fix may ship as 1.3.3-2 without a new
# app release.
ARG FILAMAN_VERSION=v3.10.0
FROM ghcr.io/fire-devils/filaman-system:${FILAMAN_VERSION}

# Every persistent path lives under /app/data (database, backups, uploads,
# manufacturer logos, plugins, logs). Home Assistant persists /data, so point
# one at the other instead of patching the app.
RUN rm -rf /app/data && ln -s /data /app/data

COPY rootfs /
RUN chmod +x /usr/bin/ha-entrypoint.sh

ENTRYPOINT ["/usr/bin/ha-entrypoint.sh"]

# Declaring ENTRYPOINT resets the base image's CMD to empty, so repeat it
# verbatim — nginx (8000) in front of gunicorn (127.0.0.1:8001).
# Keep in sync with the CMD in filaman-system's Dockerfile (worker count comes
# from WEB_CONCURRENCY, inherited from the base image).
CMD ["gunicorn", "--config", "/app/gunicorn.conf.py", \
     "-k", "app.core.gunicorn_worker.FilaManWorker", \
     "--bind", "127.0.0.1:8001", "--timeout", "120", "--keep-alive", "5", \
     "--pid", "/tmp/filaman-gunicorn.pid", "--access-logfile", "-", "app.main:app"]

# The base image probes http://localhost:8000/health, which fails as soon as
# nginx speaks TLS on 8000 (option "ssl"). Probe gunicorn directly instead; it
# is plain HTTP in both modes.
HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
    CMD python3 -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8001/health', timeout=4)"

ARG BUILD_VERSION
LABEL \
    io.hass.type="addon" \
    io.hass.name="FilaMan" \
    io.hass.version="${BUILD_VERSION}" \
    org.opencontainers.image.title="Home Assistant Add-on: FilaMan" \
    org.opencontainers.image.description="Filament management for 3D printing" \
    org.opencontainers.image.source="https://github.com/Fire-Devils/filaman-ha-app" \
    org.opencontainers.image.licenses="MIT"
