# Scout log

## 13 December 2026

Nothing was worth adopting this week.

- Dependencies: postcss 8.5.35 was published on 11 December 2026. Open PR 58 takes 8.5.34 and has been open since 6 December, so a second postcss PR would only conflict with it. A person should merge or close PR 58, and the next scout can then take 8.5.35. No other workspace dependency showed a newer release in `npm outdated`.
- Gulf formats: CLDR 49 was released on 22 October 2026. The search found its ISO week-numbering default change, but did not confirm any change to a Gulf currency symbol. The Saudi riyal sign (U+20C1) and the UAE dirham symbol are still to be checked by a person against the CLDR 49 Arabic currency data before any symbol data changes.
- Open-source candidates: no new or updated repository was checked in depth this week, so none was adopted.

## 20 December 2026

Nothing was worth adopting this week.

- Open PRs: PR 58 (postcss 8.5.34) is now two weeks old and still open and mergeable, and PR 60 (the 13 December scout log) is also unmerged. Both need a person. Postcss 8.5.35 is still the latest release, so a second postcss PR would conflict with PR 58.
- Dependencies: the only newer releases are patch updates that already fit our version ranges (semver 7.8.6, tsx 4.23.16, @modelcontextprotocol/sdk 1.32.3) and need no change to a package file. The other newer releases are major versions (typescript 7, vitest 5, tsup 9, @babel/parser 8, jsdom 31, parse5 8, esbuild 0.28, sharp 0.35, playwright 1.66). Playwright is pinned on purpose, and the rest are large jumps that need a person to decide, so none was taken.
- Gulf formats: the Saudi riyal sign is encoded as U+20C1 in Unicode 17.0. `packages/format/src/currency-sign.ts` already handles it. A search did not confirm whether a CLDR release has made it the default symbol, so no symbol data was changed.
- Open-source candidates: none were checked in depth this week, so none was adopted.
