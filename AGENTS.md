# Agent Guidelines

This repository runs VeeCode DevPortal 3.x locally with Docker Compose. It is
VeeCode-owned, not a fork of `rhdh-local`, and it builds no image: it runs the
image the pinned `devportal-chart` release points at.

Read [README.md](README.md) for the user-facing flows: first start, the
marketplace walkthrough and proof 2 with a locally exported plugin.

## Invariants

- `.chart-pin` names a `devportal-chart` release tag. The image digest in every
  compose file is the digest that release pins, and `CATALOG_INDEX_IMAGE` is
  that release's `global.catalogIndex.image`. Move them with
  `scripts/bump-chart-pin.sh`, never by hand.
- The files under `config/` and `dynamic-plugins.yaml` come from the chart at
  `.chart-pin`: three are byte copies, and the two rendered ones carry a
  `DERIVED FILE` header. Copy or re-render them from the chart instead of
  editing them. `scripts/check-config-drift.sh` byte-compares the three copies
  with the chart, but only checks that the rendered ones exist; re-render them
  by hand when the chart's template changes.
- `DEVPORTAL_IMAGE` is an explicit opt-in to another image, such as `:edge`.
  `latest` is never valid: it is the 2.x line.

## Verify a change

```bash
scripts/check-config-drift.sh   # needs git and network; compares config/ with the chart at .chart-pin
docker compose config -q        # parses the compose files
(set -e; for t in scripts/test-*.sh; do sh "$t"; done)   # the script tests; stops at the first failure, as CI does
```

Booting the stack is heavy; run `docker compose up` on a machine meant for it.
The `nightly-health` workflow boots the default stack on a schedule and on pull
requests that touch the pin or the config.

## Release path

`chart-bump.yml` runs daily, reads the newest stable tag
(`chart-vX.Y.Z`) of `veecode-platform/devportal-chart` with the same major
version as `.chart-pin`, and opens a pull request that moves `.chart-pin` and
the digest. It ignores release candidates such as `chart-v1.0.0-rc.1` and other
majors such as `chart-v4.0.0`: to follow a new major, edit `.chart-pin` by hand.
A person merges the pull request.
