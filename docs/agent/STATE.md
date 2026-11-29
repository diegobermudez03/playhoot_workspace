# State

_Updated: 2026-11-28, closing of T-401 (versions split and lifecycle)._

## Next task

**T-402** · model **Opus** · effort **medium** · publication, review, withdrawal and block:
snapshot combinations, moderation's review core, the offered publication, unpublish / republish /
delete, the administrative block and the creator's notifications. Read `tasks/T-402.md` first.

## Current milestone

**H4 — Games, versions, publication and Discovery.** Designed 16-nov-2026 by T-400 (D-045…D-051,
V-13/V-14). **T-401 done 28-nov-2026**: the versions split, finishing apart from publishing, the
version choice and history, version resolution at create-session, builds on txqueue (D-052 records
what the split actually shares). Board left: T-402 → T-403 → T-404 backend → T-405/T-406 frontend
→ T-407 admin (C) → T-408 close. Site data at 530 entities, validator at 0.

## Open questions for the creator

None to decide. What the creator still has to *do* is in `CREATOR_TODO.md`:

- **P-13** — try the PWA on a real Android phone and a real iPhone (steps in `tasks/T-202.md`).
- **P-14 / P-15** — real app icons and the final mascot; drop-in replacements, nothing blocks.
- **P-16** — recreate the local `playhoot` database once. **Now overdue for T-401** (dropped
  `games.visibility`, `game_histories.visibility`, `game_releases.visibility` and
  `play_games.current_version_id`; new `games.chosen_version_uuid`, `game_version_choices` and the
  `play_versions` queue table). T-402 edits migrations in place again, so recreating after T-402
  covers both at once if nothing is run locally meanwhile. The command is under "Running a live
  backend".
- **P-23** — the real acceptance texts, published from `/admin/texts`. H4 adds the
  template-permission text to this list (T-404 seeds its draft).

## Notes for the next session

- **What T-401 left for T-402 to finish** (the rest of the H4 design is D-045…D-051):
  - `game.resolve-playable-version` exists and answers the owner's chosen version, but a non-owner
    is still allowed by the **old `games.published_at` mark**, not by an approved publication.
    T-402 replaces that single branch with `offered_publication_id` and adds the block.
  - `game.choose-version` records the choice only. **Recomputing the offering** when the choice
    changes (P04§4-5, D-045) is T-402's, inside the same use case.
  - `games.published_at` is still written by `CompletePublication` (finishing a version). T-402
    moves it to the first approval, as the design says.
  - The three endpoints are authorized by the new `MANAGE_GAME_VERSIONS` identity operation.
- **What the H4 design fixed that implementers must hold onto** (full reasoning in D-045…D-051):
  - The four P15§2 conditions: in editing / ready = `play_game_versions.status` (play.versions);
    chosen = `games.chosen_version_uuid`; approved = `game_publications` + `offered_publication_id`
    (both game); pinned = `play_sessions.game_version_id`.
  - **Non-owners always play the offered approved version**; the owner plays the chosen one.
    `game.resolve-playable-version` answers it and create-session passes the version to play.
  - Discovery shows **approved snapshots only**, never the working card; card edits reach Discovery
    only through a new publication request; unpublish keeps the approval (re-offering unchanged
    content needs no review); unpublish ≠ delete ≠ block.
  - Migration edits in place (METHOD §6): T-401 dropped `games.visibility`,
    `game_histories.visibility`, `play_games.current_version_id` and `game_releases.visibility`;
    T-404 drops the two template booleans. Say in each Result that the creator must recreate the
    local DB.
  - Convention used in the site data: new entities are `planned`; changed existing entities keep
    their status with the change marked "H4 (planned, T-40x)" in the affected rules/notes — the
    implementing task rewrites them cleanly and flips status.
- **`npm install` fails in this workspace** (npm 10.5.1 crashes reifying, clean checkout too). The
  installed tree works; a new workspace package must be linked by hand (`New-Item -ItemType
  Junction` under `node_modules/@playhoot/`), like `@playhoot/feature-account`. Avoid new packages
  where an existing one serves.
- **Backend DB tests**: export `TEST_DATABASE_*` from `playhoot/.env` (Postgres container up),
  `TEST_DATABASE_NAME` pointing at any existing database — the suite creates and drops its own.
  `TestH1Walkthrough`, `TestH3Deletion` and `walkthrough_h3_test.go` must stay green through H4.
- **The market gates**: create-game asks for a declaration locally (unknown country); joining asks
  nothing (C-01, D-044) — admission uses `marketgate.Gate.Admit`, adult functions use `Require`.
  H4's publish/template gates use `Require` with the new function `publish-games` (T-402 seeds the
  matrix rows). The seeded matrix enables Colombia and Mexico (and US/Canada per state).
- **A new backend operation** goes in `identity/internal/business/operationlevel` **and** in its
  test's expected catalog. The per-route request-metric guard is at 4000 series (D-039).
- **The play package layout after T-401** (D-052): `play/versions` (drafting, building, previews,
  freezing, the version reads) and `play/session` (Sessions, and the Runtime's reads of a pinned
  version) never import each other's packages. Everything both use is in `play/internal` or in the
  public `play/storage` and `play/gametoolchain`. A new shared rule goes there, not under either
  subdomain's `internal`.
- **The frontend is one release behind the backend**: `POST /v1/games/{g}/publish` is gone and the
  card no longer answers `visibility`. T-405/T-406 catch it up; until then the web publish button
  fails.
- **Frontend `npm run check` must run from PowerShell**; no DOM test environment — rendering is
  checked in the browser and by the re-runnable `scripts/verify/` scripts (`verify:seo` needs the
  build made with `PLAYHOOT_SITE_URL` set to its `--origin`; `verify:a11y` takes the screen lists —
  new screens join them in the task that builds them; add `--totp-secret`/`--account` for admin).
  After changing `routes.ts`, build clean (remove `apps/web/.react-router` and `apps/web/build`).
- **Frontend conventions that bind H4's screens**: screens never wrap themselves in `AppShell`;
  public SEO routes carry the language in the path and are server-rendered (D-019/D-024); app
  routes are client-rendered under `ClientLayout`; every new screen names itself with `appMeta`;
  new core components go into the `/design` gallery in the same task; styles pass `npm run styles`
  (tokens only). Admin panels follow the T-206 checklist, one responsive implementation (D-023).
  A `Dialog` focuses the element marked `data-autofocus` (D-044).
- **A browser is available** (Chrome over DevTools, `scripts/verify/chrome.mjs`). Chrome starts in
  Spanish: set `localStorage['playhoot.locale.v1'] = 'en'` first. Clearing localStorage is not a
  sign-out; a second person needs its own `launchChrome` port. A `<TextField>` renders `<input>`
  with no `type`.
- **Admin mode is a second credential**: set `IDENTITY_ADMIN_USER_UUID`, restart, enroll at
  `/admin/second-factor`; the token lives in a closure, a reload ends it.
- **Driving the email code by hand**: recover it from `identity_email_codes.code_sha256` by trying
  000000–999999; the limiter is in memory, restarting the backend clears it.
- The documentation site: `docs/system/index.html`; validate with `node tools/validate-docs.mjs`
  from the workspace root (532 entities at 0 after T-400). The data files are plain JavaScript —
  an unescaped apostrophe breaks the whole file (`node --check <file>` finds it) — and the frontend
  ones must pass `prettier` (part of `npm run check`).
- `.claude/usage.json` does not exist: ask the creator to check `/usage` at pause points.
- The workspace repository has a remote (`origin`); commit and push it like the other two.
