# Change Log

## 2026-12-28

* **Changed**: `knowledge-sync.yaml`'s header comment now says the workflow runs each day, not each week.
* **Changed**: `knowledge-librarian.yaml`'s header comment now says the cron fires daily and a per-repository weekday gate decides whether a scheduled run goes ahead, not a fixed Monday schedule.
* **Changed**: SECURITY.md now names two release assets, the adapt copy and the bundle zip; it no longer names a Copilot skill zip.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The knowledge website workflow, the documentation site and the sources map describe the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `cve.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-03

* **Prose**: reworded 18 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Added**: cve LinkML schema.
* **Added**: Record module.
* **Added**: CVSS module.
* **Added**: Generated artefacts.
* **Added**: Example data.
* **Added**: Sample of real records.
* **Added**: Copy of the upstream.
* **Added**: Mapping term list.
* **Added**: Neighbours' adapt copies.
* **Added**: The schema's adapt copy.
* **Added**: The upstream's basic example, as a concept.
* **Added**: CVE Record Format.
* **Added**: CVSS schemas.
* **Added**: CVE list.
* **Added**: CVE Program Terms of Use.
* **Added**: The upstream's keys and values.
* **Added**: Published or rejected.
* **Added**: Rules the generators lose.
* **Added**: Extension keys.
* **Added**: Mappings.
* **Added**: What the schema leaves out.
* **Added**: CVE record.
* **Added**: CNA.
* **Added**: ADP.
* **Added**: CVSS.
* **Added**: Extension key.
* **Added**: Adapt copy.
* **Added**: Regenerate and test.
* **Added**: Validate a record.
* **Added**: Move to another edition.
* **Added**: Release.
* **Added**: AI covenant.
* **Added**: Licence and attribution.
* **Added**: Security policy.
* **Added**: Documentation site.
* **Added**: Build and test (main.yaml).
* **Added**: Lint and docs (lint-and-docs.yaml).
* **Added**: Upstream watch (upstream-watch.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Knowledge librarian (knowledge-librarian.yaml).
* **Added**: Knowledge registrar (knowledge-registrar.yaml).
* **Added**: Knowledge release (knowledge-release.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: Knowledge sources map.
* **Removal**: the sidecar example service A, which real concepts replace.
* **Removal**: the sidecar example service B, which real concepts replace.
* **Initialization**: Scaffolded the LOKF bundle for cve with placeholder
  services. Real concepts to follow.
