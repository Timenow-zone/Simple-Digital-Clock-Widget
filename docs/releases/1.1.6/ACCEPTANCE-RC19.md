# WordPress 1.1.6 RC19 acceptance

**GO for the exact RC19 package through the native WordPress updater.**
This compatibility result covers WordPress 7.2-RC3. Required hosted checks
are tracked on [PR #23](https://github.com/Timenow-zone/Simple-Digital-Clock-Widget/pull/23).
Publication remains a separate step.

## Frozen inputs

| Input | Identity |
| --- | --- |
| Candidate | `simple-digital-clock-1.1.6-rc19.zip`, 20 files, 82,060 bytes |
| RC19 SHA-256 | `cacf78fee72dc848de5cc4e1acc29021030fabd9793a92a69122ef59147295cf` |
| RC18 baseline SHA-256 | `b59adf31cf9b9f8e7826e2540c81a3621d673c44f2eae65145b96a6b2b353429` |
| Source base | `596019b8b4d92444dfe59d0ade903a602b121681`, with the packaged readme change present |
| Widget 0.8.4 SHA-256 | `974ee99ae21ed2b810edcad62fd6a5d137a4f0db48b6bc6c4841d3f648b0d98b` |
| Official WordPress 7.2-RC3 ZIP SHA-256 | `59262c84d871e2cfbad5efd637a09ee5fdf8731e9764324f5df70d26a607fb40` |
| Official WordPress 7.2-RC3 ZIP SHA-1 | `daf5fa865d2fa8a727b200328896292011f94fc8`, equal to the published sidecar |
| Stable transition source | WordPress 7.1.5 ZIP, SHA-256 `cd44160a3fcce179fe170331132fcfc05e84e2f9284e2aad38df2aea6edaeab1` |

Across the two plugin ZIPs, only `readme.txt` differs. It declares
`Tested up to: 7.2`. The production build reproduced the bundled widget
byte-for-byte. Core reports version `7.2-RC3`, database version `64486`,
and minimum PHP `7.4`. Local observations use 7.2-RC3/PHP 8.3.35 and
6.3.14/PHP 7.0.33. The two-site network uses 7.2-RC3/PHP 8.5.12.
The tested browsers are Google Chrome 158.0.8127.89 on macOS, Firefox 153.0
on Linux and WebKit 26.5 on macOS.

[RC19 manifest](manifest-rc19.json) · [RC18 manifest](manifest-rc18.json) ·
[Official RC3 announcement](https://wordpress.org/news/2026/11/wordpress-7-2-release-candidate-3/) ·
[Widget 0.8.4 delivery](../0.8.4/PUBLICATION-2026-11-14.md)

## Local acceptance

| Gate area | Fresh result |
| --- | --- |
| Package and build | ZIP CRC, allowlist, all 20 installed hashes, release checks, preview and loader parity, PHP/JS contracts, lint and all three TypeScript configurations passed. The runtime is identical to the delivered 0.8.4. Plugin Check 2.2.0 ran 31 static and five runtime checks in update mode on 7.2-RC3/PHP 8.3.35 and reported zero findings. |
| Shared runtime | The six required HTML/installed-WP × browser combinations passed for 0/1/6 clocks. There were 90 instrumented observations across ordinary HTML, raw and owned WordPress output, the two Core versions, cold loads and reloads. Exact asset checks, real ticking, isolated settings, and registration and renderer-installation counts passed. The standalone property/lifecycle and independent-instance suites also passed across the three browser engines. |
| Frontend and MIME | 348 scenario cells across two Core versions, block/classic themes and three browsers passed after a targeted repeat of the two minimum-Core dependency cases in Chrome and WebKit. The initial fixture lacked its dependency script. A separate 54-cell pass covered native enqueue, disabled native enqueue, forced empty loading, eager opaque overrides, whenDefined, open/closed shadow insertion and immediate removal. |
| Fault isolation and CSP | 42 native fault-isolation and dynamic-insertion observations passed. All 18 native external-only, valid nonce/SRI and invalid nonce observations passed. The minimum-Core nonce fixture was corrected to use `script_loader_tag` for external tags. Core inline and emoji-worker policy violations remained visible. The separate browser loader fixtures passed 99 tests, including the unmodified 15-second deadline. |
| Native editors | 12 Post Editor site/role/browser workflows passed including lifecycle and reopen, with one minimum-Core Chrome inserter retry. The old post corpus passed 54 Admin/Author resave observations across three browsers. The native Ipsum Header save/reopen passed in the three browsers on RC3. Block Widgets passed six workflows, and legacy Text and Custom HTML passed 12 preview cases across both sites and three browsers. |
| KSES and stored content | 134 scoped assertions passed with the default HTML API KSES on RC3. Another 134 passed with a legacy-parser control in a separate request. A further 42 assertions checked unrelated KSES calls and balanced save scopes. The Author workflows retained ordinary capabilities. |
| Core/plugin order and Classic Editor | Both orders from 7.1.5/public 1.1.5 to RC3/RC19 passed. Eight ordered content tables and plugin files stayed consistent. Core updated `db_version`, `db_upgraded`, and `wp_random_base`. In both Author/Chrome old-tab cases, the stale Visual buffer had zero of four clocks. The real Update returned HTTP 409, preserved post and revision content, and exposed recovery fields. A fresh tab saved all four clocks and their exact attributes. |
| Package transitions and read-only requests | Clean installs, native updater transitions from public 1.1.2/1.1.4/1.1.5, and the explicit same-version RC18 → RC19 stage passed in the recorded environments. Read-only requests preserved all eight tables, stable options and installed files on both primary sites. Files-only rollback to public 1.1.2 and reupdate passed. The bounded healthy corpus passed 14 old-writer saves and 18 reads after reupdate. The old-writer run excluded the known backslash group. |
| Cache | Autoptimize 3.1.17 and WP Super Cache 3.1.5 served the old HTML generation and old aggregate after the plugin update. Both caches were purged, all three browsers received the new aggregate containing the exact 0.8.4 bytes, and all six clocks ticked. The old tabs kept ticking. Six additional empty-page observations confirmed zero main runtime requests with the same cache settings. |
| Multisite | Network upgrade, files-only rollback and reupgrade on the two-site RC3/PHP 8.5.12 installation preserved activation, per-site content tables, stable site/network options and installed file identity. Native Chrome save checks passed for the superadmin and the site administrator on both sites. The site administrator lacked `unfiltered_html`. |

The old Classic test initially opened the saved post through Visual mode before
capturing the Text buffer. The successful retry established Text mode before
opening the old post. The original attempt is retained. Firefox desktop
automation failed to launch reliably on macOS. The successful Firefox passes
used the Linux browser inside Playwright's Docker image.

Local evidence is retained under `.local/rc19-evidence`,
`.local/candidate-rc19-20261128-a/evidence`,
`.local/candidate-rc19-clean-20261128-a/evidence`,
`.local/candidate-rc19-orders-20261128-a/evidence`, and
`.local/rc19-multisite/evidence` on the acceptance machine.

## Final acceptance

- The six-clock Header save, reopen and frontend checks passed on
  Twenty Twenty-Three on 6.3.14 and Ipsum on 7.2-RC3 in all three browsers.
  Chrome, Firefox and WebKit verified the stored clock settings and the exact
  frontend script. A WebKit navigation control recorded 19 Core CSS access
  errors in each fast-navigation run, with the plugin active and inactive.
  The settled-navigation runs each recorded zero.
- Administrator and Author used the Classic Editor with both Core/plugin
  update orders in Chrome, Firefox and WebKit. The 12-cell matrix preserved
  all four clocks on the accepted runs. An initial Administrator Core-first
  CLI run returned HTTP 200 and removed four clocks from a disposable post.
  The same cell passed after a fresh run and via the authenticated HTTP Core
  updater. The initial failure remains in the evidence.
- Chrome, Firefox and WebKit each passed 14 bounded native old-writer saves
  after files-only rollback. Reupdate passed on both primary sites, followed
  by 18 successful reads. The known backslash group stayed outside the
  old-writer save set and was included in the final read.
- WP-CLI regenerated the POT from the extracted RC19 ZIP. All 71 entries
  matched the packaged catalog, including contexts, plurals, references
  and flags.

## Updating from outside the web process

The disposable Apache control isolated the CLI failure. With
`opcache.revalidate_freq=120`, the CLI Core upgrader installed the exact
RC19 files while Apache still executed the cached 1.1.5 entry point. The
HTTP probe saw the new file hash alongside the absent save guard. The
unprotected stale form returned HTTP 200 and removed all four clocks.
The authenticated HTTP Core updater exposed the new save guard in Apache
before the stale form was submitted. The same four-clock form returned
HTTP 409 and preserved the saved post. Under the same setting, recycling
only the HTTP service after the CLI update also loaded the guard and returned
HTTP 409 with all four clocks intact.

For CLI or file-based updates, invalidate or recycle the serving PHP workers'
OPcache before reopening editor writes. Confirm that the serving PHP process
loads the new plugin. Disk identity alone is insufficient for this check.
The earliest data-loss run used the default two-second revalidation interval.
Its serving cache state was not captured. The controlled reproduction
establishes the mechanism and the deployment boundary.

Follow-up evidence is retained under `.local/rc19-closure` and the
`.local/candidate-rc19-final-*` run directories. Final WordPress 7.2
acceptance still requires the exact final Core archive. The archive and
rollback inputs are prepared. No merge, SVN publication or Cloudflare
deployment was performed.
