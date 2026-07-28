# Build TBD Resources

Public, agent-consumable resources published by [Build TBD](https://buildtbd.com).

This repository is the **canonical reference location** for Build TBD's published specifications, mini apps, and samples. URLs here are stable: agents and tooling can fetch the latest version from `main`, or pin a specific version by tag or commit. A future MCP server will serve these resources live from this repository.

## Resources

| Resource | Version | Latest (main) | Machine index |
| --- | --- | --- | --- |
| **The Sensory Gate** — a better-than-best-practice web design specification for neurodivergent users and users with sensory sensitivities | 0.1.0 (public draft) | [`sensory-gate/SENSORY_GATE_SPEC.md`](sensory-gate/SENSORY_GATE_SPEC.md) | [`index.json`](index.json) |

More to come: mini apps, scripts, and reference implementations from the Build TBD tool crib.

## For agents

- **Latest:** fetch the raw file from `main`, e.g.
  `https://raw.githubusercontent.com/CoryNation/buildtbd-resources/main/sensory-gate/SENSORY_GATE_SPEC.md`
- **Pinned:** replace `main` with a release tag (e.g. `sensory-gate-v0.1.0`) or commit SHA.
- **Discovery:** [`index.json`](index.json) is a machine-readable catalog of every resource, its current version, path, and license class.
- Each resource carries its own document-control block (semver, changelog, provenance-tagged thresholds). Trust the in-document version over any external label.

## Workflow

Resources are authored and reviewed in Build TBD's private working repository; released versions are published here. Issues and discussion on published resources are welcome in this repository — the Sensory Gate specification, in particular, is a public draft with [open questions inviting comment](sensory-gate/SENSORY_GATE_SPEC.md#8-open-questions-for-public-comment).

## License and use

Unless a resource states otherwise in its own license section:

- **Free for individuals, nonprofits, and education** — read, apply, and share with attribution ("Build TBD, buildtbd.com").
- **Commercial or corporate adoption, certification, or redistribution requires a license** from Build TBD — contact via [buildtbd.com](https://buildtbd.com).
- Short excerpts with attribution are welcome in any context.

Each resource's own license/disclaimer section is authoritative for that resource.
