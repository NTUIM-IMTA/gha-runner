# Custom ARC runner image
# - base: ghcr.io/actions/actions-runner (bare Ubuntu)
# - adds build-essential so `go test -race` (cgo) works
# - pre-seeds /opt/hostedtoolcache so actions/setup-go, actions/setup-node and
#   actions/setup-python hit "Found in cache" instead of downloading every run
# - pre-seeds the action archive cache so "Download action repository" steps
#   skip the per-job GitHub download (ephemeral pods re-download otherwise)
FROM ghcr.io/actions/actions-runner:latest

# Link the GHCR package to this repo so it shows up under
# https://github.com/NTUIM-IMTA/gha-runner/pkgs/container/gha-runner
LABEL org.opencontainers.image.source=https://github.com/NTUIM-IMTA/gha-runner

# Must match the exact version setup-go / setup-node resolve to when the
# workflow says `go-version: "1.27"` / `node-version: 26`.
# Check the latest published patch at:
#   https://raw.githubusercontent.com/actions/go-versions/main/versions-manifest.json
#   https://raw.githubusercontent.com/actions/node-versions/main/versions-manifest.json
#   https://raw.githubusercontent.com/actions/python-versions/main/versions-manifest.json
ARG GO_VERSION=1.27.5
ARG NODE_VERSION=26.15.1
ARG PYTHON_VERSION=3.15.3

# Self-hosted runners default RUNNER_TOOL_CACHE to ~/_work/_tool (ephemeral).
# Point it at the persistent toolcache we pre-seed below so setup-go /
# setup-node hit "Found in cache".
ENV RUNNER_TOOL_CACHE=/opt/hostedtoolcache

# Local cache of action tarballs ({owner}_{repo}/{sha}.tar.gz). The runner
# checks this folder before downloading an action; on a miss it falls back to
# downloading from GitHub, so stale SHAs degrade gracefully.
ENV ACTIONS_RUNNER_ACTION_ARCHIVE_CACHE=/opt/action-archive-cache

USER root

# 1) C toolchain + common build deps + docker CLI (the daemon lives in a
#    dind sidecar; this image only needs the client side).
#    qpdf + ghostscript are for the print repo's CI (backend-test /
#    backend-integration / e2e shell out to them); its "Install PDF tooling"
#    steps guard with `command -v`, so baking them here turns those apt-get
#    runs into no-ops.
#    netcat-openbsd provides `nc`, which service-readiness gates use
#    (`nc -z localhost <port>`); the base runner image ships without it.
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      build-essential \
      ca-certificates \
      curl \
      ghostscript \
      git \
      gnupg \
      jq \
      netcat-openbsd \
      pkg-config \
      qpdf \
      unzip; \
    install -m 0755 -d /etc/apt/keyrings; \
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc; \
    chmod a+r /etc/apt/keyrings/docker.asc; \
    . /etc/os-release; \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu ${VERSION_CODENAME} stable" \
      > /etc/apt/sources.list.d/docker.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      docker-ce-cli \
      docker-buildx-plugin; \
    rm -rf /var/lib/apt/lists/*; \
    # yq (mikefarah, Go) — used by build-image workflow to edit Helm chart values
    curl -fsSL https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64 \
      -o /usr/local/bin/yq; \
    chmod +x /usr/local/bin/yq

# 2) Pre-seed toolcache using the exact tarballs setup-go / setup-node /
#    setup-python download.
#    Cluster is linux/amd64; the GitHub toolcache arch label for x86_64 is "x64".
RUN set -eux; \
    # Go
    GO_URL="$(curl -fsSL https://raw.githubusercontent.com/actions/go-versions/main/versions-manifest.json \
      | jq -r --arg v "$GO_VERSION" '.[] | select(.version==$v) | .files[] | select(.platform=="linux" and .arch=="x64") | .download_url' \
      | head -n1)"; \
    test -n "$GO_URL"; \
    mkdir -p "/opt/hostedtoolcache/go/${GO_VERSION}/x64"; \
    curl -fsSL "$GO_URL" \
      | tar -xz -C "/opt/hostedtoolcache/go/${GO_VERSION}/x64" --strip-components=1; \
    touch "/opt/hostedtoolcache/go/${GO_VERSION}/x64.complete"; \
    # Node
    NODE_URL="$(curl -fsSL https://raw.githubusercontent.com/actions/node-versions/main/versions-manifest.json \
      | jq -r --arg v "$NODE_VERSION" '.[] | select(.version==$v) | .files[] | select(.platform=="linux" and .arch=="x64") | .download_url' \
      | head -n1)"; \
    test -n "$NODE_URL"; \
    mkdir -p "/opt/hostedtoolcache/node/${NODE_VERSION}/x64"; \
    curl -fsSL "$NODE_URL" \
      | tar -xz -C "/opt/hostedtoolcache/node/${NODE_VERSION}/x64" --strip-components=1; \
    touch "/opt/hostedtoolcache/node/${NODE_VERSION}/x64.complete"; \
    # Python. Unlike Go/Node, setup-python picks the file whose platform_version
    # matches the runner's Ubuntu release and then runs the tarball's own
    # setup.sh; do both here so the cached layout (symlinks, upgraded pip,
    # x64.complete) is byte-for-byte what setup-python would have produced.
    . /etc/os-release; \
    PY_URL="$(curl -fsSL https://raw.githubusercontent.com/actions/python-versions/main/versions-manifest.json \
      | jq -r --arg v "$PYTHON_VERSION" --arg os "$VERSION_ID" '.[] | select(.version==$v) | .files[] | select(.platform=="linux" and .platform_version==$os and .arch=="x64") | .download_url' \
      | head -n1)"; \
    test -n "$PY_URL"; \
    mkdir -p /tmp/python-installer; \
    curl -fsSL "$PY_URL" | tar -xz -C /tmp/python-installer; \
    (cd /tmp/python-installer && RUNNER_TOOL_CACHE=/opt/hostedtoolcache bash ./setup.sh); \
    rm -rf /tmp/python-installer /root/.cache/pip; \
    test -f "/opt/hostedtoolcache/Python/${PYTHON_VERSION}/x64.complete"; \
    chown -R runner:runner /opt/hostedtoolcache

# 3) Pre-seed the action archive cache with the actions our workflows pin.
#    SHAs are the commits the version tags currently resolve to; when a tag
#    moves, the runner just re-downloads until this list is refreshed.
#    Find the SHA either way:
#      - any job log's "Set up job" step prints it:
#        Download action repository 'actions/checkout@v7' (SHA:3d3c42e5...)
#        (the runner prints that line unconditionally, before it checks this
#        cache; a hit is only visible with ACTIONS_STEP_DEBUG=true as
#        "Copied action archive ... to ...". Compare the SHA with this list.)
#      - resolve it directly: gh api repos/<owner>/<repo>/commits/<tag> --jq .sha
RUN set -eux; \
    seed() { \
      dir="${ACTIONS_RUNNER_ACTION_ARCHIVE_CACHE}/$(printf '%s' "$1" | tr '/' '_')"; \
      mkdir -p "$dir"; \
      curl -fsSL "https://codeload.github.com/$1/tar.gz/$2" -o "${dir}/$2.tar.gz"; \
    }; \
    # actions/checkout@v7
    seed actions/checkout 3d3c42e5aac5ba805825da76410c181273ba90b1; \
    # actions/setup-go@v7
    seed actions/setup-go d8cbb8045d7f43706b9177cceb36c1f91a6644d5; \
    # actions/setup-node@v7
    seed actions/setup-node 8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce; \
    # actions/upload-artifact@v7
    seed actions/upload-artifact cf430e030ddbb5b0abf93d22962f4752f3646cd9; \
    # actions/setup-python@v7
    seed actions/setup-python 6d4fd22b20465ccc0f7354476588e8df7c9ca0e0; \
    # pnpm/action-setup@v6
    seed pnpm/action-setup 73e46992e05b19abd31f2f3c20e0e7370d762115; \
    # golangci/golangci-lint-action@v10.0.0 (no floating v10 tag yet)
    seed golangci/golangci-lint-action 7ea8a6a1a5d2fe712d3dd4b2c555144a110eb5b6; \
    # docker/setup-buildx-action@v4
    seed docker/setup-buildx-action f87e5991a6d7451dcb8d9637bfbc97413f497069; \
    # docker/login-action@v4
    seed docker/login-action 8aa5831fb8d48d8f76594c7ddde61ae58019f550; \
    # docker/metadata-action@v6
    seed docker/metadata-action dc802804100637a589fabce1cb79ff13a1411302; \
    # docker/build-push-action@v7 (consumers' build-image workflows)
    seed docker/build-push-action c3c9e263c25d99ce0380d002d59b67737d91b0dc; \
    # crazy-max/ghaction-github-runtime@v4 (v4.1.0; also SHA-pinned to this commit in all five consumers)
    seed crazy-max/ghaction-github-runtime 878d8b7a6623bf7103d29f99dc61bf060c1253a5; \
    # actions/delete-package-versions@v5 (Delete-Old-Packages workflow)
    seed actions/delete-package-versions e5bc658cc4c965c472efe991f8beea3981499c55; \
    # rjstone/discord-webhook-notify v2.3.2 (SHA-pinned to this commit in all five consumers)
    seed rjstone/discord-webhook-notify f158e0b66f8a590c00711fa246fbcc9b32775680; \
    chown -R runner:runner "$ACTIONS_RUNNER_ACTION_ARCHIVE_CACHE"

# 4) System libraries for Playwright's chromium, so the consumer e2e jobs can
#    run `playwright install chromium` WITHOUT `--with-deps` (no per-job
#    apt-get; the browser binary itself comes through the in-cluster
#    playwright-cache). The library list is stable across Playwright versions;
#    install-deps re-resolves it at build time. Uses the Node seeded in step 2.
RUN set -eux; \
    export PATH="/opt/hostedtoolcache/node/${NODE_VERSION}/x64/bin:${PATH}"; \
    export DEBIAN_FRONTEND=noninteractive; \
    apt-get update; \
    npx --yes playwright install-deps chromium; \
    rm -rf /var/lib/apt/lists/* /root/.npm

USER runner
