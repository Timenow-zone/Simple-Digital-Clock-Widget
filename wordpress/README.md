# WordPress plugin

This repository contains two independently versioned components:

| Component | Source | Version | License |
| --- | --- | --- | --- |
| JavaScript widget | `../src/` | `../package.json` (`0.8.4`, production CDN verified on 2026-11-14) | MIT, as declared in the widget package |
| WordPress plugin | `simple-digital-clock/` | Plugin header and `readme.txt` (`1.1.6`, RC19 locally tested on WordPress 7.2-RC3; WordPress.org publication pending) | GPLv2 or later; see `simple-digital-clock/LICENSE` |

The existing widget build, demo, and release scripts retain their current paths.
The WordPress directory is the installable plugin root, including its bundled widget.
Do not move PHP files into the widget's `src/` or use the widget package version as the plugin version.

The [published 1.1.5 source](../docs/releases/1.1.5/README.md) retains the exact [widget 0.8.1 artifact](../docs/releases/0.8.1/README.md) shipped by published 1.1.4. The last verified WordPress.org version is 1.1.5; see its [publication record](../docs/releases/1.1.5/PUBLICATION-2026-11-11.md). The retained WordPress 1.1.3 ZIP remains unchanged with widget 0.7.1; its earlier publication preparation remains a separate historical record.

## Imported baseline

On 2026-10-27, all 14 files were imported unchanged from the official release:

- ZIP: https://downloads.wordpress.org/plugin/simple-digital-clock.1.1.1.zip
- Public SVN: https://plugins.svn.wordpress.org/simple-digital-clock/
- Bundled widget source: https://github.com/Timenow-zone/Simple-Digital-Clock-Widget/tree/v0.7.0
- ZIP and per-file SHA-256 hashes: [`upstream-1.1.1.json`](upstream-1.1.1.json).

The official ZIP was also byte-compared with the existing local SVN trunk; all files matched.
The manifest records the imported baseline. Future fixes should intentionally differ from it.
No `.svn` metadata is imported. SVN remains read-only during ordinary local development. Explicitly authorized release preparation may stage changes in a local checkout; remote SVN commits and Git pushes require separate publication authorization.
The imported baseline has known findings documented in the [2026-10-27 LocalWP investigation](../docs/investigations/2026-10-27-localwp/README.md).
The published 1.1.2 release fixes timezone parsing, post/widget KSES filtering, HTML5 and numeric caption entities, custom locale input and first-click Auto/Reset behavior. It also preserves caption JSON through the new KSES in WordPress 7.2 Beta 2. Time Zone Reset retains the string format understood by 1.1.1. No database migration or new saved-block format is introduced.

The [1.1.2 patch report](../docs/patches/1.1.2/README.md), [KSES/compatibility acceptance](../docs/patches/1.1.2/KSES72-VERIFICATION.md) and [release manifest](../docs/releases/1.1.2/manifest.json) identify the accepted runtime and release artifacts. The [publication report](../docs/releases/1.1.2/PUBLICATION.md) records SVN r3772502, Git tag `wordpress-v1.1.2` and public delivery verification. The 1.1.2 functional acceptance covers 12 contexts, 18,336 PHP assertions, 1,309,248 entity DOM comparisons, upgrade/resave/rollback, LocalWP, multisite, themes/caches and native HTTPS on a private loopback port. `Tested up to: 7.1` remains unchanged; Beta 2 does not certify the final WordPress 7.2 release.

## Local development

The published WordPress.org Live Preview is maintained separately in `preview/`
and generated into `wporg-assets/blueprints/blueprint.json`. See the
[preview workflow](../docs/preview/README.md). Preview assets and their development
tools are excluded from the installable plugin ZIP.

The retained [1.1.3 candidate](../docs/releases/1.1.3/README.md) introduced invalid numeric caption preservation and automatic container sizing with widget 0.7.1. The published [1.1.4 release](../docs/releases/1.1.4/README.md) retains those fixes and bundles widget 0.8.1: Preact 11 with explicit CSS units, ordinary AM/PM fitting, delayed-font refitting and quantized font-width correction, plus local-theme-font recovery after a failed Google stylesheet and stable single-line time layout. The release also preserves terminal-backslash captions and nondefault settings on WordPress 6.3. The original JSON caption schema and static save markup remain unchanged; narrowly recognized malformed Core 6.3 caption tokens and clock-specific metadata handling are corrected without a database migration. Full MIT dependency notices ship in `THIRD-PARTY-NOTICES.txt`; the WordPress wrapper retains its GPL license. The package declares WordPress 6.3 and PHP 7.0 minimum requirements in both the main PHP header and readme.

Earlier widget releases remain available at their versioned CDN URLs. The current production demo/CDN uses [widget 0.8.4](../docs/releases/0.8.4/PUBLICATION-2026-11-14.md); this does not publish or update the WordPress plugin.

Edit the WordPress wrapper here. Keep the bundled production JavaScript unchanged until an explicit widget update is tested.
`npm run build` only builds the standalone widget; it does not replace files inside the plugin.
Before deliberately copying a new widget bundle, verify its version and hash, then test the block editor, saved block validation, and frontend.

An isolated Docker investigation lives in [`../tools/wordpress-lab/`](../tools/wordpress-lab/).
Its runtime files, database data, logs, ZIPs, and credentials belong under ignored `.local/`.
Do not run experiments against existing WordPress containers or user sites.

The [1.1.6 remediation](../docs/releases/1.1.6/README.md) restores native Core
enqueue, explicit helper semantics and legacy preview iframe assets. Its external
bootstrap defines a lightweight custom-element shell; the default bundled 0.8.4
renderer loads on actual use, including first clocks after `whenDefined()` and
inside closed shadow roots. Opaque URL overrides load eagerly, including on empty
pages, under the [approved compatibility policy](../docs/releases/1.1.6/OVERRIDE-POLICY.md).
No polling, browser API replacement or full-response buffer
is used. Saved blocks and raw HTML retain their settings and schema. See the
[asset contract](../docs/WORDPRESS-ASSET-CONTRACT.md).

The [RC19 candidate](../docs/releases/1.1.6/ACCEPTANCE-RC19.md) retains the exact widget 0.8.4
and adds the accepted Classic stale-save and comment-preservation corrections.
The [prepublication record](../docs/releases/1.1.6/PREPUBLICATION-2026-11-14.md)
binds all twenty files to the frozen archive and records current Plugin Check,
public-predecessor rollback and the inherited diagnostic boundaries.
Earlier candidates, manifests, ZIPs and rejected results remain preserved.
Both required checks passed on the [PR #20 main merge](https://github.com/Timenow-zone/Simple-Digital-Clock-Widget/actions/runs/43624328841).
Subsequent PRs require their own exact-HEAD checks. Production CDN delivery of
0.8.4 is verified; WordPress.org publication of 1.1.6 remains pending.
The approved eager-override policy remains valid; WordPress
publication also requires a separate owner command. The
[candidate lab](../tools/wordpress-lab/candidate/README.md) takes an explicit ZIP,
frozen manifest and SHA and never repurposes old pinned lab entry points.

The last verified public release is **1.1.5**, published in **SVN r3797104**
at 2026-11-11 21:17:24 UTC. Pinned trunk/tag exports and both official ZIPs
match all 17 accepted files; plugin information reports 1.1.5. At 21:20 UTC,
twelve anonymous update checks on 2026-11-11 still described 1.1.4: installed 1.1.2 received
a 1.1.4 offer, while installed 1.1.4/1.1.5 received no offer. Target 1.1.5 offers
were 0/8. File publication is confirmed; update distribution remains pending
in this dated sample. See the [publication record](../docs/releases/1.1.5/PUBLICATION-2026-11-11.md).
The later [2026-11-14 check](../docs/releases/1.1.6/PREPUBLICATION-2026-11-14.md)
confirms that sampled 1.1.2/1.1.4 installations are offered public 1.1.5;
installed 1.1.5/1.1.6 are offered no update.

`node --test tests/wordpress-package.test.mjs` checks the current plugin against its release manifest, its exact versioned widget, the header/readme/POT/script-cache/source-reference versions, matching nonempty WordPress/PHP minimum requirements, and complete MIT notices for the exact bundled dependency versions. Required Repository checks run this guard; it does not install a ZIP or replace upgrade acceptance.

`node --test tests/wordpress-i18n.test.mjs` checks editor dictionary parity, gettext/POT coverage and text/attribute output contexts. Repository checks run this guard too. It uses PHP registration doubles; actual inline JSON transport, translated controls and save/reopen behavior require the separate disposable WordPress browser acceptance.

At the initial publication in SVN r3772502, the public [WordPress.org 1.1.2 ZIP](https://downloads.wordpress.org/plugin/simple-digital-clock.1.1.2.zip) had a different archive SHA-256 from the local candidate; all 15 extracted files matched the original manifest. The historical hashes remain in the publication report.

The later readme-only publication r3772710 is synchronized separately: [report](../docs/releases/1.1.2/README-PUBLICATION.md), [recorded file hashes](../docs/releases/1.1.2/readme-publication-evidence.json). At that publication, the readme matched the approved bytes and the other 14 plugin files retained the original manifest hashes. These are historical 1.1.2 results; the current 1.1.6 source intentionally differs. Public-package results are saved snapshots, not fresh network checks. Original manifests and Git release tags remain unchanged. The r2 acceptance uses genuine Core upgrades with forced local package offers; it does not establish public update-API delivery of 1.1.5.

The [final prepublication snapshot](../docs/releases/1.1.5/PREPUBLICATION-2026-11-11.md)
uses `.local/packages/simple-digital-clock-1.1.5-final.zip`, a byte-identical copy
of accepted r2. The plugin provides Gutenberg blocks and no built-in shortcode;
custom PHP shortcode fixtures are additional integration coverage.
For separate development work, a ZIP can be created from the repository root:

```bash
set -euo pipefail
mkdir -p .local/packages
archive_path="$(pwd)/.local/packages/simple-digital-clock-local-$(date +%Y%m%d-%H%M%S).zip"
(cd wordpress && zip -qrD "$archive_path" simple-digital-clock)
printf 'Local package: %s\n' "$archive_path"
```

The `-D` option omits directory entries required to be absent by the exact package verifier.
Install the ZIP only in the isolated test site. A local ZIP is not a WordPress.org release.
Packaging does not publish a WordPress.org release or change CDN delivery. The historical [PR #18](https://github.com/Timenow-zone/Simple-Digital-Clock-Widget/pull/18) retains the earlier integration; [PR #20](https://github.com/Timenow-zone/Simple-Digital-Clock-Widget/pull/20) merged exact RC18 into main. WordPress.org publication still requires separate authorization.

## Rollback

The [RC18 prepublication check](../docs/releases/1.1.6/PREPUBLICATION-2026-11-14.md)
executes RC18 → official public 1.1.5 → RC18 through Core on both primary
WordPress/PHP environments: four file transitions retain activation, all eight
content-table hashes per site and stable options. The old 1.1.5 writer retains
known editing risks. Pause editorial saves, preserve unsaved text and backups,
replace the complete plugin directory, purge relevant caches and reopen tabs
when recovering an affected site. Changing Stable tag does not automatically
downgrade already installed 1.1.6; a public corrective update needs a separately
accepted higher version. No old tag or immutable runtime may be overwritten.

Historical 1.1.5 r2 acceptance covers physical rollback to public 1.1.4 and Core reupdate on
WordPress 6.3.14/PHP 7.0.33 and WordPress 7.1.4/PHP 8.3.35. It preserves the tested
stored data during file transitions; it does not certify old-writer editing or
restore metadata already discarded before the upgrade. Other Core/PHP pairs do
not inherit that rollback result.

For the published 1.1.4 release, the separately versioned local
[1.1.2.1 rollback package](../docs/releases/1.1.2.1/README.md) backports the safe
writer/reader and conditional asset wrapper while retaining widget 0.7.0. Its
report records the exact archive and acceptance status. Original public 1.1.2
remains unchanged and can still damage terminal-backslash metadata when saved
through Core 6.3 and the newly tested 6.4.14 through 6.8.12 references; it is not
the editable rollback target. The reserve's existing acceptance does not establish
a remedy for the REST metadata failures fixed by r14. The historical 1.1.4 r8
archive remains unchanged. The editable 1.1.2.1 reserve and historical 1.1.4 r8
archive retain their streaming HTML observer; render-r9 removes it. These rollback
archives remain unpublished.

The historical 1.1.2 acceptance cycle replaced only plugin files: official 1.1.1 → candidate 1.1.2 → resave → official 1.1.1 → candidate again. Existing records, widget/sidebar settings and rendering remain compatible in the tested matrix; no database restore was used. A rollback does not repair content already damaged before the fix, and editing with 1.1.1 reintroduces its known defects.

To undo a repository change, inspect the relevant commit and restore or revert only its intended files. Preserve lab evidence, source snapshots and unrelated work; do not delete the imported WordPress directory or reset the entire checkout. The [release preparation report](../docs/releases/1.1.2/README.md) identifies saved payloads and the local SVN preparation.

All acceptance sites are stopped after testing. Stop only the matching lab when running new tests; `docker compose --env-file .local/wordpress-lab/env -f tools/wordpress-lab/compose.yaml stop` retains its containers and data. Do not remove volumes or touch unrelated sites.
