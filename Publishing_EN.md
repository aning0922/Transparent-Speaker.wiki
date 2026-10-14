# Publishing and maintenance

[简体中文](https://github.com/aning0922/Transparent-Speaker/wiki/Publishing) · [Wiki home](https://github.com/aning0922/Transparent-Speaker/wiki/Home_EN)

Repository: [aning0922/Transparent-Speaker](https://github.com/aning0922/Transparent-Speaker). Downloads: [GitHub Releases](https://github.com/aning0922/Transparent-Speaker/releases). The versioned `wiki/` directory is the documentation source; the hosted GitHub Wiki is generated from it.

## Get and verify a version

```sh
git clone https://github.com/aning0922/Transparent-Speaker.git
cd Transparent-Speaker
git checkout v0.1.0-alpha.1
python3 scripts/check_release.py
```

The initial prototype pre-release is `v0.1.0-alpha.1`. This version identifies the public software/design snapshot; it does not promote V26 to manufacturing approval. For a Release ZIP, download its `.sha256` file too and verify them in the same directory:

```sh
# macOS
shasum -a 256 -c Transparent-Speaker-v0.1.0-alpha.1.zip.sha256
# Linux
sha256sum -c Transparent-Speaker-v0.1.0-alpha.1.zip.sha256
```

Use the actual attachment filename. After extraction, run `scripts/check_release.py` from the project root to check file inventory and local documentation paths. Verify the original download before running the application or rebuilding CAD.

## Three distinct records

| File | Purpose | Maintenance |
| --- | --- | --- |
| `release/source-files.json` | Initial engineering-export paths, hashes and transformations | Retain as historical evidence; later contributions are tracked by Git |
| `release/manifest.json` | Current public file sizes and SHA-256 hashes | Review intentional changes before updating with `--write-manifest` |
| `release/VALIDATION.md` | Test, rendering, CAD and physical-evidence boundaries | Record dates, commands, environment, results and uncovered scope |

Matching an inventory proves consistency with that inventory, not source quality or physical qualification. Restored large STEP assemblies, runtime databases, dependencies and caches are outside the source archive.

## Contributor workflow

1. Fork or create a working branch instead of editing a release tag.
2. Keep the change focused. Test software using [Contributing](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/CONTRIBUTING.md); validate CAD in a disposable copy following [Manufacturing](https://github.com/aning0922/Transparent-Speaker/wiki/Manufacturing_EN).
3. Update both Wiki languages, verify examples against real interfaces, and record provenance/licenses for new assets.
4. When changing UI source, rebuild `software/ui/dist/` and commit source and generated assets together.
5. Review inventory differences, check for local data, then refresh and verify:

```sh
python3 scripts/check_release.py
# Intentional edits may report Inventory differs; review each difference first.
python3 scripts/check_release.py --write-manifest
python3 scripts/check_release.py
git diff --stat
git diff --check
```

Explain the change, rationale and validation. Do not delete failing tests or mark untested physical claims as passed to obtain a green check.

## Maintainer release workflow

Wait for GitHub Actions to pass on the target commit before creating Release attachments. Source/dependency changes require backend tests, frontend tests, type checking and a production build. Documentation changes need at least link, inventory and visual review. Never import the original engineering Git history, receipts, account configuration, device data or vendor attachments into this repository.

Create a verifiable source archive:

```sh
python3 scripts/package_release.py \
  --output ../release-artifacts/Transparent-Speaker-v0.1.0-alpha.1.zip \
  --prefix Transparent-Speaker-v0.1.0-alpha.1
```

The packager includes only verified inventory entries, produces a ZIP and `.sha256`, and refuses to overwrite output. Use a new version and filename for later releases. Attach the ZIP, checksum and `release/manifest.json`; retain **Pre-release** while the design is a candidate. Do not move a published tag—publish a new version for corrections.

## Synchronize GitHub Wiki

Maintainers with repository write access can clone the Wiki. The first initialization requires creating a Home page in the web UI; subsequent updates can use Git.

```sh
git clone https://github.com/aning0922/Transparent-Speaker.wiki.git ../Transparent-Speaker.wiki
python3 scripts/export_wiki.py \
  --repo-url https://github.com/aning0922/Transparent-Speaker \
  --ref v0.1.0-alpha.1 \
  --output ../wiki-export-v0.1.0-alpha.1
```

The exporter maps page links to Wiki URLs, pins source links to the selected tag and maps images to raw image URLs. It does not access the network or push. Copy generated Markdown to the Wiki checkout, review `git diff`, inspect Home, the sidebar, language switching, images and downloads, then commit and push. Do not publish absolute local paths.

Use a fresh output directory for each export. If a source page is renamed or removed, explicitly reconcile its old Wiki counterpart. Do not remove unrelated user pages. `_Sidebar.md` and `_Footer.md` provide navigation and the footer.

## When something goes wrong

- **Inventory mismatch:** check whether CAD/UI was rebuilt in the distribution or files from another version were mixed in. Downloading the same release again separates download problems from local edits. Do not overwrite the inventory to conceal a discrepancy.
- **Missing Wiki images:** verify `--repo-url`, `--ref` and that the image exists at that commit. Use the exporter; GitHub `blob` page URLs are not raw images.
- **Passing tests but failing hardware:** record the conditions in the [validation worksheet](https://github.com/aning0922/Transparent-Speaker/wiki/Validation-Worksheet_EN), withdraw the affected printing recommendation, and preserve the failing version and evidence.
- **Private information discovered:** stop further distribution and follow [Security](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/SECURITY.md) for private reporting. Rotate exposed credentials; deleting a current file does not remove Git history.

Official references: [GitHub Wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages) · [Large-file limits](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).
