# Mori Documentation

Mori OS documentation is currently written in [mori-os](https://github.com/Morii-OS/mori-os). This repository is the reserved destination for a documentation site of its own; it holds no migrated content yet.

**Status: intentionally empty. No content has been migrated into this repository.**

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

## Options, not yet decided

1. **Docs-as-code here:** move `docs/` content into this repository, keep `mori-os` for
   project and engineering documents, and generate the site from here.
2. **Keep single-sourced in `mori-os`:** leave this repository empty (or archive it) and
   publish the site from `mori-os/docs`.
3. **Migrate the generator separately:** if the upstream site generator is identifiable and
   separable from its output, bring the generator here and leave content in `mori-os`.

Nothing here is referenced by `mori-packaging`, and no component expects this repository to
exist. See `REPOSITORY_MAP.md` in
[`mori-os`](https://github.com/Morii-OS/mori-os) for the full mapping.
