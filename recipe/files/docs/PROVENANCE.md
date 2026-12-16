# Provenance — Miniflux (`2.3.6-CE-ubuntu24.04-r3`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/miniflux/v2
- Revision built: `2.3.6` (commit `a5ff7e7430ac37b1586fc1497ce640cf74ac258c`)
- Source tree: `d815def79fca2a90c638de2b301a566353ff443b5409a8e4012bce06c434b1e3` over 736 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1797377128` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/miniflux:2.3.6-CE-ubuntu24.04-r3` — index digest `sha256:173f3dd7b2afdc0d741545d79bf256257d40577087f98ba17044dfc6655527a0` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:3ea12f3d2dfca1de47aa4a14caa0b3c49148e6d1c3a6db8609b4371f1aa23701` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/miniflux:2.3.6-CE-ubuntu24.04-r3`

## Pinned inputs, and why

- 30 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 3, dependency versions readystack sets 4, pins in the kit's dockerfiles 8, readystack's build engine 5, dependencies upstream chose 2, services the release checks run beside 3).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-miniflux-2.3.6-CE-ubuntu24.04-r3.trail.json`, published beside this archive and signed with the release key (`ReadyStack-miniflux-2.3.6-CE-ubuntu24.04-r3.trail.json.sigstore`), and readable at https://readystack.dev/products/miniflux/trail/2.3.6-CE-ubuntu24.04-r3.

