# Changelog

## [Unreleased]

### Security

- postcss-selector-parser 7.1.6 → 7.2.1 (override floor `^7.1.8`, GHSA-67xj-gfww-g738, build-time CSS tooling under
  @tailwindcss/typography) and parse5 8.0.1 → 8.1.1 (GHSA-wp8c-jm64-5g84, dev, under jsdom). Lockfile; the built
  output is byte-identical, nothing shipped changes.

## 0.2.4 — 2026-12-14

### Fixed

- **An email with no account is shown on the sign-in form**: signing in with an email no account uses showed the
  full-page "Something went wrong" screen with the raw code `UNKNOWN_EMAIL`. The form now says inline "No account
  uses this email address. Check it, or sign in with your username." A wrong password still goes to the error page,
  as before.

## 0.2.3 — 2026-12-14

### Fixed

- **An invalid username is shown on the sign-in form** (B-2026-12-14-35): a username pryv cannot place in an API
  endpoint (anything but letters, digits and hyphens, e.g. `bad user/x`) made pryv throw and the app showed the
  full-page "Something went wrong" screen. The sign-in now checks the username first, with pryv's own rule, and
  says inline that it is not valid (and to enter the full address to sign in with an email). No request goes out.
  A username returned by the registry for an email is checked the same way before the login call.

## 0.2.2 — 2026-12-14

### Security

- **pryv-account-backup 0.10.1** (from 0.10.0): moves its `pryv` dependency to `^3.24.0`, so **pryv 3.24.0** (from
  3.23.0) here too, still one copy through the `overrides` entry. pryv 3.24.0 is additive (request timeout and
  cancellation options, unused here, and two `getEventsStreamed()` fixes). The resource fetchers the app imports
  (`src/methods/*`) are unchanged in 0.10.1, so the ZIP layout is the same and stays restorable with the 0.10.1
  CLI; `toolVersion` in `sync-state.json` is 0.10.1. The other 0.10.1 changes are in the CLI (an invalid username
  stops the backup script with a message) and its README (a restore meets the target's size limits and quotas).
- undici 7.30.5 (dev only, used by the test environment): fixes the open undici advisories. No app change.

## 0.2.1 — 2026-12-11

### Security

- **pryv 3.23.0** (from 3.20.0): picks up the library security fix shipped in pryv 3.22.0 (apiEndpoint host
  parsing). An npm `overrides` entry pins the copy used by `pryv-account-backup` (git pin v0.10.0) to the same
  version, so a single pryv 3.23.0 is installed.

### Changed

- Lint toolchain: eslint 10 and neostandard 0.14.1, with eslint-plugin-react-hooks 7, eslint-plugin-react-refresh 0.5
  and typescript-eslint 8.74 (dev only, no code change). react-hooks 7's new `set-state-in-effect` rule is turned off
  in `eslint.config.js` (one hit, `PriorStatePanel.tsx`; fixing it would change behaviour).

## 0.2.0 — 2026-11-28

### Added

- **Sign in to accounts with multi-factor authentication** (2026-11-28, pryv-account-backup 0.10.0): an account with
  MFA active could not be backed up here; the sign-in stopped and the page sent the person to the CLI. After the
  password, the sign-in form now asks for the code from the authenticator app (TOTP) or the code sent by SMS, with a
  "Send a new code" button for SMS. A wrong code can be retyped (3 attempts), an expired sign-in returns to the
  password step, a network or rate-limit error keeps the code step open. Recovery codes are not accepted (on the
  platform they turn MFA off). Ported from upstream `pryv-account-backup-webapp` 0.3.0 (`src/services/signIn.ts`);
  it uses the library's `isMfaRequired` and `LOST_FACTOR_HINT`. The sign-in now runs on the sign-in screen before the
  progress screen, and `runBackup` takes the signed-in connection.

### Changed

- **pryv-account-backup 0.10.0** (from 0.9.0, 2026-11-28): the resource fetchers the app imports
  (`src/methods/*`) are unchanged, so the ZIP layout is the same and stays restorable with the 0.10.0 CLI (whose
  restore now refuses a folder without `streams.json`; every backup from this app has one). `toolVersion` in
  `sync-state.json` is 0.10.0.
- **pryv 3.20.0** (from 3.18.0): `Service.login` throws `MfaRequiredError`, `Service.mfaVerify` /
  `mfaChallenge`; the version pryv-account-backup 0.10.0 requires (one copy in the bundle).
- **Security note on the sign-in screen**: the backup holds no usable MFA recovery codes (since open-pryv.io
  2.0.0-rc.27), so the note no longer tells the person to rotate them; it says the files hold the whole account.

### Changed

- **Dark mode is the patient dark (teal)** (2026-11-16): the palette script swapped `palette-patient` for
  `palette-dark` alone, which showed the generic blue dark palette; it now keeps `palette-patient` and adds
  `palette-dark`, as hds-webapp does (hds-style 0.5.0+). Light is unchanged.

### Fixed

- **A forgotten saved state stays readable** (2026-11-16, a11y): its card was `opacity-70`, which faded the muted
  "Will be cleared at login." to 2.7:1 and the title to 4.0:1 in light. The red tint and border still mark it; the
  opacity is gone (4.8:1 and 8.8:1).

- **Dark mode survives blocked storage** (2026-11-16): the palette script in `index.html` read `localStorage` without
  a guard; where storage access throws (blocked site data) it stopped before choosing a palette, so the OS dark
  preference was ignored. It now falls back to the OS preference.
- **`deploy-prod.sh` leaves the demo checkout clean** (2026-11-16): the prod build lands in `dist/`, the demo's
  gh-pages checkout, and left it dirty; the script now resets `dist/` to its gh-pages HEAD on exit.

- **Inline links are underlined** (2026-11-15, B-2026-11-15-3, a11y): "CLI version" on the sign-in screen and the
  footer's "source" and "pryv-account-backup" links were told apart from the surrounding text by colour only, at
  1.06:1 in dark with hds-style 0.5.1 (axe `link-in-text-block`).

### Changed

- **hds-style 0.6.0** (2026-11-16, a11y): the error message on the error screen and the upload-error
  alert on the sign-in screen take `--hds-destructive-text` (patient `#B91C1C`, dark `#F8B4B4`) on their 10% red
  tint. Red on that tint was under AA in light: 4.0:1 (`#DC2626`), now 5.3:1. Dark already passed (6.2:1, now
  8.9:1).
- **hds-style 0.5.2** (2026-11-15, plan 121): the sign-in fields' outline (`--hds-input`, `#848C97`) meets WCAG
  1.4.11 at 3:1 (was 1.2:1 on the card in light). No code change.
- **hds-style 0.5.1** (from 0.2.5, 2026-11-15, plan 121): the app's copy of the `@theme` colour map is replaced by
  `hds-style/css/tailwind-map.css`, which also brings the shared radii (`rounded` 1rem, `rounded-md` 0.75rem,
  `rounded-lg` 1rem; was 0.75rem / Tailwind defaults). Patient palette v2 (background `#FAFAFA`, was mint) and lighter
  dark primary with dark text on it (0.5.0, AA). Titles keep Inter Tight through `font-display`, since `font-sans` is
  Inter now; the body's own Inter rule is dropped (the theme default).
- **`?serviceInfoUrl=` no longer takes any server on a deployed page** (2026-11-11, B-2026-11-11-2, security): a
  link to portability.hds.ngo with `?serviceInfoUrl=<any server>` made the page send the username and password typed
  here to that server's API, without ever showing the platform. The override now takes one of the two HDS
  platforms; any http(s) URL only on a local dev host (`*.backloop.dev`). 4 tests.
- **Reads the account app's hand-off** (2026-11-11, B-2026-10-28-11): the account app opens this page with
  `pryvServiceInfoUrl`, `backUrl` and `backLabel`, and it read only `?serviceInfoUrl=`. The header now offers "← Back
  to {label}" with the target's host next to it (http(s) only), and `pryvServiceInfoUrl` selects the platform when it
  is one of the two HDS platforms; any other value is ignored, since a link can come from anywhere and the platform
  decides where the password goes. `src/lib/handOff.ts`, 7 tests.

- **pryv 3.18.0** (from 3.17.0, 2026-11-04), deduped with pryv-account-backup's. `Connection#accessInfo()` now
  rejects a refused token (pryv/lib-js#80); neither this app nor the backup methods it imports call it. Lint,
  typecheck, 29 tests, build.
- **pryv-account-backup 0.9.0** (from 0.8.2, 2026-10-29; upstream `8e11fc6`). Upstream changes are on the restore
  side (a single attachment is uploaded back under its original file name), plus `engines` Node ≥ 20, an ESLint
  gate and a style pass with no behaviour change; the download methods this app imports keep their signatures, and
  the ZIP layout is unchanged. The sync-state `toolVersion` now reads `0.9.0`. Lint, typecheck, 29 tests, build.
- **pryv-account-backup 0.8.2** (from 0.8.1, 2026-10-14). Incremental runs and the audit log are written page by
  page; a run that fails part-way leaves a valid file marked `"incomplete": true` and does not advance its state.
  `onEvents` now gets one batch per page: `pushEventRefs` already handles any batch, keyed per event. The browser ZIP
  writer's `write()` never returns `false`, so the new `'drain'` wait never applies. Lint, typecheck, 29 tests, build. Follow-up `31a6eb6`: the sync-state `toolVersion` now reads `0.8.2` (it still said `0.8.1`), and on demo the full
  and incremental audit and incremental events files written page by page parse as complete JSON with `meta`.

### Security

- `npm audit` 13 → 0 (7 high, all dev/build-time: vite, esbuild, postcss, nanoid, jsdom's undici): vite 5 → 6.4,
  an override pinning `postcss-selector-parser` `^7.1.6` under `@tailwindcss/typography`, and `npm audit fix`. The
  built app was checked in a browser (renders, no console errors).

### Added

- **CI** (2026-10-08): GitHub Actions workflow `.github/workflows/ci.yml` runs `npm ci`, lint, typecheck, test and build on Node 24.x for every pull request and every push to `main`. All five were run on a clean clone with no credentials first; no gate is left out.

### Changed

- **backloop.dev plugin on the dev server only** (2026-10-08): `vite.config.ts` applies `vite-plugin-backloop.dev` only when the dev server runs (`command === 'serve'`, not under Vitest, not in `raw` mode). `npm test` no longer loads the backloop.dev certificate, so tests and CI no longer depend on backloop.dev being reachable. The production bundle is unchanged (`index-DPTUpRkL.js`).
- **pryv-account-backup v0.8.0 → v0.8.1** (2026-10-12): **incremental exports and the audit log are now complete.**
  Up to 0.8.0, a request with no time range and no `limit` got the server's default of 20 rows, so an incremental
  export carried at most 20 changed events and 20 deletions, and every export at most 20 audit rows. 0.8.1 reads them
  in explicit pages. Checked on demo and prod test accounts: incremental events 20 → 161 (deletions 20 → 386), audit
  20 → 695 and 20 → 15 112. An incremental audit run now writes `audit_logs-incremental-<ts>.json`, and incremental
  runs include trashed events. As in upstream's own runner, the next run's `modifiedSince` threshold is taken from
  the server clock (`/access-info` `meta.serverTime`, local clock as fallback) and passed to the audit step too.
  The sync-state `toolVersion` now reads `0.8.1` (it still said `0.7.0`).
- **pryv-account-backup v0.7.1 → v0.8.0** (2026-10-08). No behaviour change here: the seven method modules this app
  imports only gained a `@license` header (the bundle differs by those comments). 0.8.0's changes are on the restore
  side (refusals reported, account fields restored deliberately, incremental backups) and in the CLI (errors no
  longer hang); no runtime dependency changed.
- **hds-lib dependency removed** (2026-10-08, B-2026-10-08-4). The app imported no hds-lib API (it signs in with
  `pryv` directly), so the dependency only cost a commit and a deploy per hds-lib release. The production bundle is
  byte-identical without it (`index-CmYguBlz.js`). `pryv` 3.17.0 stays the exact direct pin, shared by
  `pryv-account-backup`; `vite.config.ts` no longer lists hds-lib in `dedupe` / `optimizeDeps.include`.
- **hds-lib 2.15.0** and **pryv 3.17.0** (2026-10-08): `@pryv/cmc` 3.19.0; `pryv` 3.15.0 → 3.17.0 (exact). Single deduped `pryv` 3.17.0 copy, shared by `pryv-account-backup`. No source change: the app imports no hds-lib API, and it signs in with `Service.login` (username + password), so the pryv 3.16.0 sign-in state events and the 3.17.0 sign-in cookie changes do not apply.
- **hds-lib 2.10.0** and **pryv 3.15.0** (2026-10-05): `@pryv/cmc` 3.17.1; `pryv` 3.14.2 → 3.15.0 (exact). Single deduped `pryv` 3.15.0 copy, shared by `pryv-account-backup`.
- **hds-lib 2.8.0** and **pryv 3.14.2** (2026-10-02): hds-lib pinned to the `2.8.0` tag (was untagged `main`); `pryv` 3.13.0 → 3.14.2 (exact). Single deduped `pryv` 3.14.2 copy, shared by `pryv-account-backup`.
- **hds-lib 2.6.5** (2026-09-30): `@pryv/cmc` 3.17.0 (popup-mode `requestAccept` / `requestScopeUpdate` ignore messages that do not come from their popup; optional `expectedOrigin`; `dataGrantApiEndpoint` dropped from the accept-result types).
- **`backloop.dev` now installs from GitHub instead of npm** (2026-09-07). The service stopped
  being public on 2026-09-04: a certificate authority must revoke any certificate whose private
  key is published, and both did. The two packages also moved into repositories of their own, so
  both are now pinned by tag.

  ```
  backloop.dev             git+https://github.com/perki/backloop.dev-node.git#v5.1.0
  vite-plugin-backloop.dev git+https://github.com/perki/backloop.dev-vite.git#v2.2.0
  ```

  5.1.0 rather than 5.0.0 is deliberate. 5.0.0 fails to start when no secret is configured;
  5.1.0 falls back to a shared self-signed certificate, so local development still works without
  one. That certificate installs once per machine from <https://backloop.dev/public/>, and
  Firefox will not accept it because it ignores the system trust store. To use your own
  certificate instead, point `BACKLOOP_DEV_CERT` and `BACKLOOP_DEV_KEY` at the PEM files.

  **One-time step in every existing checkout.** npm does not replace a package that moved from
  the registry to a git URL: it leaves the old directory on disk while `npm ls` and
  `package-lock.json` both report the new version, so the old code keeps loading.

  ```sh
  rm -rf node_modules/backloop.dev node_modules/vite-plugin-backloop.dev && npm install
  ```

### Fixed

- **A deploy waits until the site serves it** (2026-11-08, B-2026-11-06-12): `scripts/deploy.sh` and `scripts/deploy-prod.sh` used to report success once
  the Pages branch was pushed, even when GitHub's own Pages deploy then failed and the previous build kept serving.
  It now runs `scripts/verify-pages.sh` (same helper as hds-webapp), which waits until the site's `version.json`
  names the commit just built, re-runs a failed `pages-build-deployment` run once, and fails (non-zero, with the
  run link) otherwise. `VERIFY_PAGES_TIMEOUT` (default 900 s).
- `typecheck` now checks the app and node configs (it compiled no file); fixed the 8 type errors it had been hiding in `backupRunner.ts`.

## 0.1.0 — 2026-06-16

Initial release. Live at <https://portability.hds.ngo> (dev: <https://demo-portability.datasafe.dev>).

### What it is

A user-facing self-service web app for **GDPR Art. 15 / Art. 20**, **HIPAA §164.524**, and **Swiss nLPD Art. 25 / Art. 28**. Subjects sign in to their HDS account and download a portable copy of everything in their account (events, streams, accesses, attachments, audit log, time-series, webhooks) as a series of ZIP files.

Modelled on upstream [`pryv/pryv-account-backup-webapp`](https://github.com/pryv/pryv-account-backup-webapp) (BSD-3-Clause, vanilla JS) — reimplemented in the HDS frontend convention and reusing the upstream [`pryv-account-backup`](https://github.com/pryv/pryv-account-backup) library (pinned to `v0.7.0`) for the actual fetcher / restore-format logic.

### Tech stack

- React 19 + Vite + TypeScript strict + Tailwind v4 + [hds-style](https://github.com/healthdatasafe/style-package).
- ESLint (neostandard + semicolons), Vitest + @testing-library/react.
- New Relic Browser agent injected at build time (`hds-dev-portability` / `hds-prod-portability`).

### Lib layer (TS ports from upstream BSD-3-Clause)

- `lib/BrowserBlobZipStorageWriter.ts` — in-memory ZIP fragmentation with a cross-ZIP `backup-index.json` directory in the final ZIP.
- `lib/LocalStorageStateStore.ts` — endpoint-namespaced kv + per-category refs + portable `export()` / `import()` for cross-session incremental.
- `lib/hdsManifest.ts` — HDS-specific provenance manifest written into the final ZIP alongside `backup-index.json`: data-model commit (resolved from `model.datasafe.dev/version.json`), app version, deployment URL, completion timestamp, total bytes.
- `lib/node-stub.ts` — empty stub for Node built-ins (fs / path / https / http / crypto / stream) referenced by upstream at module-eval but never called in the browser. Mirrors upstream's esbuild alias approach via a Vite `resolve.alias`.

### Backup orchestrator

`services/backupRunner.ts` — adapted from upstream `app.js runBackup()`. Pure callback-driven (no DOM coupling). Drives the upstream resource fetchers (`api-resources`, `events-chunked`, `audit-as-events`, `accesses-history`, `attachments`, `hf-data`, `webhooks-export`) and ref-tees attachment / series / webhook refs into the state store from the event + accesses streams.

### Auth

`services/auth.ts` — email-or-username resolver mirroring `hds-webapp` / `app-web-auth3-hds`: if the identifier contains `@`, look it up via `<register>/<email>/uid` and call `Pryv.Service.login(username, password)` with the returned uid. SMS-MFA accounts are redirected to the upstream CLI tool (same caveat as upstream).

Service-info URL is environment-aware (no UI exposure): hostnames under `*.hds.ngo` use `https://reg.api.datasafe.dev/service/info`; everything else uses `https://demo.datasafe.dev/reg/service/info`. Override via `?serviceInfoUrl=` for testing other operators.

### UI

Four screens — Login / Progress / Done / Error — plus a `PriorStatePanel` that replicates the upstream pre-login sync-state UI (resume from prior run, forget endpoints, upload `sync-state.json`). Aligned with the HDS style guide ([style.datasafe.dev](https://style.datasafe.dev)) — CSS-var theming, `shadow-sm` cards, uppercase + `font-light` + `tracking-wide` section headings, primary button + focus rings.

### Tests

29 tests pass: LocalStorageStateStore (12), BrowserBlobZipStorageWriter (7), hdsManifest (6), App (4).

### Manual E2E test plan (run against a populated demo account)

1. Sign in with a demo user that has events + attachments + at least one app-type access.
2. Confirm all 8 progress steps render — `metadata`, `audit`, `events`, `app-profiles`, `access-history` (opt-in → skipped on default), `attachments` (opt-in → skipped on default), `hf-data` (opt-out → on by default), `webhooks` (opt-out → on by default).
3. Toggle each opt-in/opt-out and verify the corresponding step runs / skips accordingly.
4. Confirm one or more ZIP files download (default 100 MB chunk).
5. Open the LAST ZIP and verify it contains: `backup-index.json`, `sync-state.json`, `hds-manifest.json` (with non-null `dataModelCommit`).
6. Re-run with the downloaded `sync-state.json` uploaded — the events / audit steps should fetch only the delta (`events-incremental-<TS>.json` rather than monthly chunks).
7. Confirm NR `PageView` arrives within 30 min (verify on an unfiltered device — many dev machines' DNS blocks `bam.eu01.nr-data.net`).
