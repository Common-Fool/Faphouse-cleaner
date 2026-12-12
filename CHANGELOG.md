# Changelog

## 1.14 — 2026-12-12
- The lists take about 30% less space. A watched or ignored video with a code no longer keeps its link: `/videos/<code>` opens the same video. Stand-in titles ("Untitled", "Imported from history") and milliseconds in dates aren't stored either. Existing lists are converted once, on the first page after the update. **Export** still writes the same fields, with full links.
- Less work on every page: the windows with the lists, and the sorting of the watched list, now happen when a list is first opened instead of on every page load.
- The file is smaller: the styles are written more compactly and the donation QR code is stored as 232 characters instead of about 3,000.
- The script file has plain line endings again: 1.13 had switched it to Windows ones, with a stray extra one in the `@name` line.

## 1.13 — 2026-12-11
- The script's name and description are now also in Russian, Ukrainian, German, Spanish, Portuguese (Brazil), French, Italian, Polish, Turkish, Japanese, Chinese (Simplified) and Korean. Sleazy Fork and userscript managers show them in the reader's language. No changes in behavior.

## 1.12 — 2026-12-04
- New **Ultra** filter: hides videos with the Ultra badge. Off by default ([#1](https://github.com/Common-Fool/Faphouse-cleaner/issues/1)).

## 1.11 — 2026-10-26
- Added `@license MIT` to the script header. No functional changes.

## 1.10 — 2026-10-25
- Match faphouse.com and all its language subdomains with one pattern (`https://*.faphouse.com/*`).

## 1.9 — 2026-10-25
- Weekly donation banner and a "Support the project" link in the panel.

## 1.8 — 2026-10-25
- Script classes renamed to the `fhc-` prefix so they no longer hide the site's own `.fh-modal`.

## 1.7 — 2026-10-25
- UI translated to English.

## 1.6 — 2026-10-25
- First release on GitHub, with README and auto-update URLs.
