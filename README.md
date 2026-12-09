[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fminiflux-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/miniflux) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/miniflux)](https://hub.docker.com/r/readystack/miniflux)

# Miniflux: ReadyStack build kit

The offline build kit for the Docker image `readystack/miniflux:2.3.6-CE-ubuntu24.04-r2`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [2.3.6-CE-ubuntu24.04-r2](https://github.com/readystack-dev/miniflux/releases/tag/2.3.6-CE-ubuntu24.04-r2)
- Image: [`docker.io/readystack/miniflux:2.3.6-CE-ubuntu24.04-r2`](https://hub.docker.com/r/readystack/miniflux/tags), manifest digest `sha256:17ccf8fdd368513191eaa2a13995928ef7224ad3eaf586c653308a6d77b7a2c0`
- Product page: https://readystack.dev/products/miniflux
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=miniflux

## The image

ReadyStack Miniflux Community Edition build kit.

## Who uses Miniflux and why

Individuals and small teams who follow news, blogs and podcasts through feeds and want a simple self-hosted reader.

Miniflux is a minimalist, self-hosted feed reader designed for readability. It can fetch the full original article and removes pixel trackers and tracking parameters.

A typical use: A developer follows many blogs, release notes and news sites. Miniflux checks every feed, shows unread articles in a clean layout that works from the keyboard, fetches the full text when a feed carries only a summary, and strips trackers along the way.

From the upstream project's own description: https://github.com/miniflux/v2, https://miniflux.app/.

Miniflux is distributed under its upstream licence (Apache-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [2.3.6-CE-ubuntu24.04-r2 release](https://github.com/readystack-dev/miniflux/releases/tag/2.3.6-CE-ubuntu24.04-r2): `ReadyStack-miniflux-2.3.6-CE-ubuntu24.04-r2.tar.gz` (434.9 MB), SHA-256 `97e525bba0a142d6adb669b697c4022e3ad89f6cb6af0295b2cc02c08e54b48a`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-miniflux-2.3.6-CE-ubuntu24.04-r2.rebuild.json.sigstore ReadyStack-miniflux-2.3.6-CE-ubuntu24.04-r2.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-miniflux-2.3.6-CE-ubuntu24.04-r2.tar.gz
cd 2.3.6-CE-ubuntu24.04-r2
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-miniflux-2.3.6-CE-ubuntu24.04-r2.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/miniflux/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
