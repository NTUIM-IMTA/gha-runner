# Appendix: Building the runner image

The runner image `ghcr.io/ntuim-imta/gha-runner:go1.27-node26` is **already
built and public** on GHCR, so a fresh cluster install can skip this entirely —
[README](README.md) step 6 pulls it directly. You only need this page when
**creating a new Go/Node combo** or **rebuilding** an existing tag.

Routine bumps (newest Go / Node / pnpm / golangci-lint plus a refreshed action
cache) are scripted in the `runner-image-update` skill under `.agents/skills/`;
this page is the background for what that skill does.

The runner and Verdaccio S3 images also have separate GitHub Actions workflows.
They build and push on `main` when their corresponding Dockerfile or workflow
changes, and can be started manually from the Actions tab. The runner workflow
publishes both the floating toolchain tag and the immutable patch tag. The
Verdaccio workflow publishes its rolling and versioned tags. Both builds share
a concurrency group with the GHCR cleanup workflow so cleanup cannot inspect a
package while an image is being pushed.

One folder per Go/Node combo lives at the repo root (e.g. `go1.27-node26/`),
each holding a `Dockerfile` driven by `GO_VERSION` / `NODE_VERSION` /
`PYTHON_VERSION` build args. (Only Go and Node are in the folder name; Python
is pinned by one consumer, ws-management's ansible job.)

> **Note:** `go1.27-node26` also bakes in chromium's system libraries
> (`playwright install-deps`) and qpdf + ghostscript. The consumer e2e jobs
> run `playwright install chromium` **without** `--with-deps` on the
> self-hosted target, so they depend on a runner image built from the current
> Dockerfile — re-push this tag before merging CI changes that drop
> `--with-deps`.

## 1. Log in to GHCR (once per machine)

```bash
GH_USER=eric2969
gh auth login -h github.com -s write:packages,read:packages
gh auth token | docker login ghcr.io -u "$GH_USER" --password-stdin
```

## 2. Build & push

The normal path is CI: push the Dockerfile change to `main` and
`Build runner image` builds and pushes both tags. The manual build below is
the fallback when CI is unavailable.

Versions must match the latest patch in
[actions/go-versions](https://raw.githubusercontent.com/actions/go-versions/main/versions-manifest.json)
[actions/node-versions](https://raw.githubusercontent.com/actions/node-versions/main/versions-manifest.json)
and
[actions/python-versions](https://raw.githubusercontent.com/actions/python-versions/main/versions-manifest.json).
Set them as the Dockerfile `ARG` defaults (CI passes no build args), then:

```bash
df=go1.27-node26/Dockerfile
GO=$(sed -n 's/^ARG GO_VERSION=//p' $df); NODE=$(sed -n 's/^ARG NODE_VERSION=//p' $df)
docker buildx build go1.27-node26 \
  --platform linux/amd64 \
  -t ghcr.io/ntuim-imta/gha-runner:go${GO%.*}-node${NODE%%.*} \
  -t ghcr.io/ntuim-imta/gha-runner:go${GO}-node${NODE} \
  --push
```

The floating tag (`go1.27-node26`) is what `values.yaml` pins. With
`imagePullPolicy: Always`, re-pushing the same tag goes live on the next job
with no helm change. Pre-pull it on both runner hosts right after the push
(`.agents/skills/runner-image-update/references/commands.md` §3c); otherwise
the first burst of jobs downloads the ~1 GB image into every new pod at once
and waits about 10 minutes in `PodInitializing`.

## Bumping Go / Node

1. Look up the latest patch in the actions/*-versions manifests linked above.
   The Python tarball is also per-Ubuntu-release: the Dockerfile picks the file
   whose `platform_version` matches the base image's `/etc/os-release`, so a
   base-image OS bump needs no edit here.
2. Create a new folder `goX.Y-nodeZ/` and copy/edit the `Dockerfile` ARGs.
   Point `.github/workflows/build-runner-image.yml` (`paths`, `dockerfile=`,
   `context:`) at the new folder, or CI will not build it.
3. Push to `main`; CI pushes both the floating tag (`goX.Y-nodeZ`) and the
   immutable tag (`goX.Y.Z-nodeA.B.C`).
4. Update `template.spec.containers[0].image` in `values.yaml`, then run the
   `helm upgrade` from the README's tuning section.
5. Keep the old folder until no workflow pins it.

# Appendix: Building the Verdaccio S3 image

Verdaccio's storage backend is the in-cluster SeaweedFS S3 store (see
[README](README.md#object-storage-seaweedfs)). The `verdaccio-aws-s3-storage`
plugin is **not** in the stock image, so `verdaccio/Dockerfile` bakes it into a
custom image. Rebuild this only when bumping the Verdaccio or plugin version.

The plugin requires Verdaccio >= 7. The Dockerfile pins the selected stable 7.x
release by both its version tag and digest.

```bash
# Log in to GHCR first (see step 1 above).
docker buildx build verdaccio \
  --platform linux/amd64 \
  --provenance=false \
  -t ghcr.io/ntuim-imta/verdaccio-s3:7.x-next \
  -t ghcr.io/ntuim-imta/verdaccio-s3:7.2.0-s3plugin12.1.3 \
  --push
```

The package is public on GHCR, so the cluster pulls it without a secret. The
manifest (`verdaccio/verdaccio.yaml`) pins this tag with `imagePullPolicy: Always`,
so re-pushing the same tag goes live on the next pod restart. To bump: update
the pinned base tag + digest (and/or plugin version) in `verdaccio/Dockerfile`,
then rebuild with the command above. Look up the current digest with
`docker buildx imagetools inspect verdaccio/verdaccio:7.x-next`.

On the build host `docker` is a podman shim without buildx. The existing
versioned `7.1.3-s3plugin12.1.3` tag keeps the pre-update image; build and
push the new versioned tag plus the floating tag, then restart the pods:

```bash
podman build --pull=always --platform linux/amd64 \
  -t ghcr.io/ntuim-imta/verdaccio-s3:7.x-next \
  -t ghcr.io/ntuim-imta/verdaccio-s3:7.2.0-s3plugin12.1.3 verdaccio
podman push ghcr.io/ntuim-imta/verdaccio-s3:7.2.0-s3plugin12.1.3
podman push ghcr.io/ntuim-imta/verdaccio-s3:7.x-next
kubectl -n verdaccio rollout restart deploy/verdaccio
```

Rollback tags on GHCR: `7.1.3-s3plugin12.1.3` (previous release),
`7.1.1-s3plugin12.1.3` (the one before). **Clean up GHCR images** deletes all
but the newest tagged version, so do not run it until the new image is verified.
To roll back, point the floating tag at the old image and restart:

```bash
docker buildx imagetools create -t ghcr.io/ntuim-imta/verdaccio-s3:7.x-next \
  ghcr.io/ntuim-imta/verdaccio-s3:7.1.3-s3plugin12.1.3
kubectl -n verdaccio rollout restart deploy/verdaccio
```
