# Upstream (github.com/jopsis/mcp-server-oci) ships no Dockerfile or
# published image and cuts no releases, so this builds it from source at a
# pinned commit -- same shape as backstage-mcp-server/Dockerfile, tracked by
# the same kind of git-refs customManager in renovate.json.
#
# The commit is from OUR FORK, github.com/tnoff/mcp-server-oci: upstream plus
# list_objects and get_object (upstream PR jopsis/mcp-server-oci#21), which let
# an agent read the ci_failures records. Point it back at jopsis/ when the fork
# retires (the fork's FORK.md, "Retiring the fork").
#
# --no-deps on the package itself, deliberately: its pyproject pulls
# `mcp @ git+main` unpinned, and that isn't just occasionally stale, it can
# be flatly unresolvable -- verified 2026-09-21, pip couldn't find a
# distribution for the dev snapshot it demanded. requirements.txt pins every
# real dependency (mcp included) to a version confirmed to work, so the
# build never depends on what upstream's git HEAD currently resolves to.
#
# Multi-stage: python:3.15-slim has no prebuilt wheels yet for crc32c and
# python-pkcs11 (pulled in by oci), so pip compiles them from source. The
# compiler toolchain stays in the builder stage; only the venv is copied over.
FROM python:3.15-slim AS builder
RUN apt-get update && apt-get install -y --no-install-recommends git gcc python3-dev libffi-dev \
    && rm -rf /var/lib/apt/lists/*
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
ARG MCP_SERVER_OCI_REF=ec8ea5d35db1258d414dd135a7da4704cfb82eee
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
    && pip install --no-cache-dir --no-deps "git+https://github.com/tnoff/mcp-server-oci.git@${MCP_SERVER_OCI_REF}"
# Upstream still imports mcp.server.fastmcp, which mcp 2.x renamed to
# mcp.server.mcpserver (MCPServer, same Context/tool/run API for what it uses).
# Patch the one import line so we can track current mcp. The grep fails the
# build if upstream changes that line, so the patch can't silently no-op.
RUN f=$(echo /opt/venv/lib/python3.*/site-packages/mcp_server_oci/mcp_server.py) \
    && sed -i 's/^from mcp\.server\.fastmcp import FastMCP, Context$/from mcp.server.mcpserver import MCPServer as FastMCP, Context/' "$f" \
    && grep -q "mcp.server.mcpserver" "$f"

FROM python:3.15-slim
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
ENTRYPOINT ["mcp-server-oci"]
