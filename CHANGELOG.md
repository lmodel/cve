# Changelog

All notable changes to this project are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The `v0.0.0` tag is a baseline, not a release: it marks where versioning starts so the first real release is `0.1.0` rather than `1.0.0`. The schema stays below 1.0.0 until its shape settles, so a breaking change bumps the minor version. See [CONTRIBUTING.md](CONTRIBUTING.md#releasing-maintainers).

## [Unreleased]

### Fixed

- **The shell lint runs the runner image's shellcheck instead of downloading one.**

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.75.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.71.0...v0.75.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-librarian.sh`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/justfile`, `website/assets/css/site.css`, `website/assets/js/site.js`, `website/content/browse/_content.gotmpl`, `website/content/changelog/_content.gotmpl`, `website/content/docs/_content.gotmpl`, `website/content/knowledge/_content.gotmpl`, `website/hugo.toml`, `website/layouts/_markup/render-codeblock-mermaid.html`, `website/layouts/_markup/render-heading.html`, `website/layouts/_partials/icon.html`, `website/layouts/_partials/markdown-file.html`, `website/layouts/_partials/nav-key.html`, `website/layouts/_partials/pager.html`, `website/layouts/_partials/sidebar.html`, `website/layouts/_partials/tools.html`, `website/layouts/_partials/vendor.html`, `website/layouts/baseof.html`, `website/layouts/browse/section.html`, `website/layouts/home.html`, `website/layouts/home.llms.txt`, `website/layouts/home.llmsfull.txt`, `website/layouts/page.html`, `website/layouts/section.html`, `website/pyproject.toml`, `website/scripts/build.sh`, `website/scripts/prepare.sh`, `website/scripts/vendor.sh`, `website/uv.lock`, `.github/workflows/knowledge-website.yaml`, `.lokf/scripts/knowledge-runs.py`, `.lokf/schema/run-record.yaml`, `website/assets/js/browse-worker.js`, `website/assets/js/browse.js`, `website/layouts/_markup/render-table.html`, `website/layouts/_partials/browse-classes.html`, `website/layouts/_partials/browse-named.html`, `website/layouts/_partials/forge.html`, `website/layouts/_partials/quick-start.html`, `website/layouts/_partials/top-sections.html`, `website/layouts/browse/page.html` and `website/scripts/data-db.py` here. The sync also wrote the template over a local edit of `.github/workflows/knowledge-sync.yaml`.

## [0.2.4] - 2026-11-30

### Fixed

- **An upstream-watch report too long for an issue is cut below GitHub's limit, and the whole report goes on the run's summary page.**

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.71.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.66.0...v0.71.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-sync.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-provenance.sh`, `.lokf/scripts/knowledge-feedback.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/m365/ktl-docent-m365.md`, `.lokf/justfile`, `website/assets/css/site.css`, `website/assets/js/graph.js`, `website/assets/js/site.js`, `website/content/_content.gotmpl`, `website/content/knowledge/_content.gotmpl`, `website/.gitignore`, `website/hugo.toml`, `website/layouts/_markup/render-blockquote.html`, `website/layouts/_markup/render-codeblock-mermaid.html`, `website/layouts/_markup/render-heading.html`, `website/layouts/_markup/render-link.html`, `website/layouts/_partials/gendoc.html`, `website/layouts/_partials/heroes.html`, `website/layouts/_partials/icon.html`, `website/layouts/_partials/markdown-file.html`, `website/layouts/_partials/nav-key.html`, `website/layouts/_partials/route.html`, `website/layouts/_partials/schema-file.html`, `website/layouts/_partials/sidebar.html`, `website/layouts/_partials/tools.html`, `website/layouts/_partials/vendor.html`, `website/layouts/baseof.html`, `website/layouts/health.html`, `website/layouts/home.badge.json`, `website/layouts/home.llms.txt`, `website/layouts/page.atom.xml`, `website/layouts/page.html`, `website/layouts/schema/section.html`, `website/pyproject.toml`, `website/scripts/build.sh`, `website/scripts/clean-html.py`, `website/scripts/prepare.sh`, `website/uv.lock`, `.github/workflows/knowledge-website.yaml`, `website/layouts/_partials/own.html`, `website/layouts/_partials/spec.html`, `website/scripts/check-svg.py`, `website/scripts/lokf-export.py`, `website/scripts/site-values.py`, `website/scripts/uv-env.sh` and `website/scripts/vendor.sh` here.

## [0.2.3] - 2026-11-16

### Fixed

- **Each GitHub release carries its changelog section as its body**: semantic-release asks for the notes again after the changelog commit, and `changelog-release.mjs notes` now answers with the promoted section instead of the empty Unreleased one.

## [0.2.2] - 2026-11-15

### Changed

- **The release tools are in `.release/`**, outside `.github/`, where Dependabot's pull requests for them were refused.

## [0.2.1] - 2026-11-15

### Added

- **`scorecard.yml` publishes this repository's OpenSSF Scorecard.**
- **The README shows the CI, licence, OpenSSF Scorecard and KTL scorecard badges.**
- **`codeql.yml` scans the Python, the JavaScript and the workflows with CodeQL.**

### Changed

- **The knowledge website is built with Hugo from the ktl-website templates**, set by `website/site.toml`, in place of the Astro site.
- **The project requires Python 3.11 or later**, since Python 3.10's support ended in October 2026.

### Security

- **The sidecar copies are at Knowledge Trust Ladder [v0.66.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/blob/v0.66.0/CHANGELOG.md), and `.lokf/pyproject.toml` pins `ktl==0.66.0`**, which the librarian installs its skill from.

## [0.2.0] - 2026-11-07

### Added

- **The schema as RDF Turtle and the merged schema**, in `project/rdf/` and `project/linkml/`, from `just gen-rdf` and `just gen-merged-schema`.

### Changed

- **The bundle's schema files sit in `.lokf/schema/`**: `lokf.yaml` and the `lokf adapt` copy `cve.yaml`, as KTL v0.62.0 lays them out.

## [0.1.0] - 2026-11-04

### Added

- **A LinkML rendering of the CVE Record Format 5.2.0, with the CVSS 2.0, 3.0, 3.1 and 4.0 score objects in a module of their own, `cve_cvss`.** Keys and values are the upstream's own, so a real record validates unchanged, and every description is this project's.
- **The upstream's rules**: two kinds of record under one root, a description in English, a product's name and versions, a version entry's shapes, and each severity's score band. What LinkML cannot state, `tests/cve_rules.py` checks.
- **A test that walks the upstream's JSON schemas beside the classes**, and fails on anything missing, added or of another cardinality.
- **A pinned sample of 421 real records**, validated unchanged in a job of its own, and a small extract under the Terms of Use.
- **A weekly upstream watch** that reports a new edition, a changed file or licence, changed Terms of Use, or a check that could not finish.
- **Mappings to SEPSES, SPDX 3.0.1, lmodel/stix, Dublin Core, schema.org and Wikidata**, each held by a test to a pinned term list or a released copy.
- **`.lokf/cve.yaml`, the schema's `lokf adapt` copy, rooted on `CveRecord`.** The knowledge release attaches it as `schema-<tag>-cve.yaml`.
- **The repository's Knowledge Trust Ladder (KTL) knowledge bundle and its sidecar automation**, from the KTL v0.61.0 templates with the lokf floor at 0.9.0, and a knowledge website that replaces the mkdocs site.

### Changed

- **The template moves to linkml-project-copier v0.5.0**, linkml and linkml-runtime are locked at 1.12.1, and the Python project is named `cve-linkml`. PyPI publishing stays off.
- **Slots take the upstream's keys**, such as `cveMetadata`, in place of the old snake_case slots with aliases, and classes take the `Cve` prefix.

### Removed

- **The import of lmodel/vulnerability-core**, whose base classes fit none of the upstream's objects.
- **The hand-kept SSSOM files under `src/cve/mappings/`.** No source confirmed their rows, and the schema is now the one home for mappings.
- **The invented subsets and abstract classes, the patched generator scripts, the PyPI publishing workflow and the mkdocs site.** The knowledge website replaces the site.
