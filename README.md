# Mori Documentation

Mori OS documentation is currently written in [mori-os](https://github.com/Morii-OS/mori-os). This repository is the reserved destination for a documentation site of its own; it holds no migrated content yet.

**Status: intentionally empty. No content has been migrated into this repository.**

This is the repository reserved to become the Mori OS website. What that means, what it
will contain and what has to be true before any of it is published is in *The direction*
below; nothing has been built and nothing is online.

## Why it is empty

Upstream splits documentation across two repositories, and neither is a clean source
for a Mori docs repository yet:

| Upstream repository | What it is | Mapped to |
|---|---|---|
| `cutefishos/cutefish` | the written content: `docs/README.md`, `architecture.md`, `building.md`, `design-rules.md`, `translating.md`, `docs/images/` | `mori-os` (its repo also carries the project itself) |
| `cutefishos/cutefishos.github.io` | published site output — an Astro build (`_astro/`, `index.html`, `sitemap-*.xml`, `rss.xml`, `CNAME`, `.nojekyll`), ~21 MB of artifacts, not sources | `mori-documentation` |

The site generator itself is not in either upstream repository, so there is nothing to
migrate that would let Mori build its own site: copying `cutefishos.github.io` would mean
checking in build artifacts with no source to regenerate them from, and moving the written
content out of `mori-os` before deciding where the source of truth lives would fragment the
docs across two repositories. Neither was done.

Mori OS foundation documentation currently lives in
[`mori-os`](https://github.com/Morii-OS/mori-os) — README, project vision, architecture,
repository map, upstream attribution, development setup, migration status and roadmap.

## The direction, as of the Phase 3.5 planning

Three options were written down here: move `docs/` here and generate the site from this
repository; keep everything single-sourced in `mori-os` and publish from there; or migrate
upstream's generator, if it could be separated from its output.

The first one, with one change, is the plan now: **this repository becomes the website, and
it does not become the source of the prose.** `mori-os` keeps `docs/` and each component
repository keeps its own `README.md`; the site reads those files and renders them. A copied
paragraph is a paragraph that goes stale the first time a pull request edits the original, and
the only defence is to not have a second copy.

The third option stayed an option and not a task: the generator was never in either upstream
repository, only its output, and output with no source to regenerate it from is exactly what
this repository must not become.

What that means concretely — the six sections of the site, GitHub Pages rather than a bucket
for HTML, why publishing has to require a human approval, the checks the build runs, and the
order the work goes in — is written up as **`docs/WEBSITE.md` in
[`mori-os`](https://github.com/Morii-OS/mori-os)**, currently open as that repository's
[pull request #5](https://github.com/Morii-OS/mori-os/pull/5). Until that chain lands the plan
lives in the pull request rather than on a `main` branch, which is why this file points at a
PR instead of a path.

**Nothing in this repository has been built, and no site is published.** Being the reserved
repository is not the same as being started.

## Still true

Nothing here is referenced by `mori-packaging`, and no component expects this repository to
exist. See `REPOSITORY_MAP.md` in
[`mori-os`](https://github.com/Morii-OS/mori-os) for the full mapping.

## Status and contributing

**Status.** Mori CI does not run here, and no site or package is published: this repository is reserved and holds no code yet.

**Contributing.** [How to send a change](https://github.com/Morii-OS/.github/blob/main/CONTRIBUTING.md) - [build guide](https://github.com/Morii-OS/mori-os/blob/main/docs/building.md) - [where to ask](https://github.com/Morii-OS/.github/blob/main/SUPPORT.md)
