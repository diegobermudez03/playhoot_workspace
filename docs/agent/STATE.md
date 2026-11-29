# State

_Updated: 2026-11-28, closing of T-402 (publication, review, withdrawal and block)._

## Next task

**T-403** · model **Opus** · effort **medium** · the Discovery catalog: the admin taxonomy over the
tables T-402 shipped, the starter tags, the working tags on the card, search and filters over the
approved snapshots, usage-fed popularity, the public card read, recently played, the anonymous
endpoints and the public place-requirements read. Read `tasks/T-403.md` first.

## Current milestone

**H4 — Games, versions, publication and Discovery.** Designed 16-nov-2026 by T-400 (D-045…D-051,
V-13/V-14). **T-401 done 28-nov-2026** (versions split, finishing, version choice and history).
**T-402 done 28-nov-2026**: publication as a reviewed combination, moderation's review core, the
offering, unpublish / republish / delete, the administrative block, and resolve-playable-version
finished (D-053 records what building it decided). Board left: T-403 → T-404 backend → T-405/T-406
frontend → T-407 admin (C) → T-408 close. Site data at 530 entities, validator at 0.

## Open questions for the creator

None to decide. What the creator still has to *do* is in `CREATOR_TODO.md`:

- **P-13** — try the PWA on a real Android phone and a real iPhone (steps in `tasks/T-202.md`).
- **P-14 / P-15** — real app icons and the final mascot; drop-in replacements, nothing blocks.
- **P-16** — recreate the local `playhoot` database once. **Now overdue for T-401 and T-402.**
  T-402 added `games.category_id/academic/offered_publication_id/discovery_withdrawn_at/blocked_at/
  blocked_reason_code`, `game_histories.category_id/academic`, the publication, offering, block and
  taxonomy tables, and the whole moderation schema with its queue. One recreation covers both tasks.
  The command is under "Running a live backend".
- **P-23** — the real acceptance texts, published from `/admin/texts`. H4 adds the
  template-permission text to this list (T-404 seeds its draft).

## Notes for the next session

- **What T-402 left for T-403** (the rest of the H4 design is D-045…D-051):
  - `game_categories` exists with the **ten V-14 categories seeded**, and `game_tags`,
    `game_game_tags` and `game_taxonomy_changes` exist **empty**. T-403 seeds the starter tags,
    builds `admin-taxonomy` and `read-taxonomy`, and adds the working tags to `UpdateCard` (the
    category and the academic claim are already there, on `PATCH /v1/games/{g}`).
  - `game_publications` has **no Discovery indexes yet**: the trigram on the snapshot name and the
    category and language indexes are T-403's, with the queries that need them.
  - `games.popularity_score` and `game_usage_days` are **not built at all** — the column is not in
    the migration either. T-403 adds both with the `game-usage` delivery type (D-048).
  - The publication snapshot already carries everything Discovery shows: card text, image object
    keys, category, tags, languages, players, devices, grade support. Search reads **only** approved
    rows of offered, unwithdrawn, unblocked, undeleted games.
- **What T-402 decided while building** (full reasoning in D-053):
  - **The moot guard runs before the decision**, because `cancel-review` only moves a PENDING task:
    `review-publication` reads the game first, and a dead or blocked game is cancelled, not decided.
    The same read gives `block-game` the owner its restriction notice goes to.
  - Two columns the design lacked: `moderation_review_tasks.owner_uuid` and
    `moderation_measures.idempotency_key`. Both are in the site data.
  - **One offering rule, four callers**: `game/internal/storage/offering.Recompute`, called inside
    the transaction of approving, choosing a version, withdrawing and unblocking. A new caller that
    can change what Discovery shows goes through it too.
  - `analytics.EventTypes` must list every event a domain emits — an unknown type turns the task
    dead. `OpenEdition` now asks for a finished version, not `games.published_at`.
- **Migration edits in place** (METHOD §6): T-401 dropped `games.visibility`,
  `game_histories.visibility`, `play_games.current_version_id` and `game_releases.visibility`;
  T-402 added the columns listed under P-16; T-404 drops the two template booleans. Say in each
  Result that the creator must recreate the local DB.
- **`npm install` fails in this workspace** (npm 10.5.1 crashes reifying, clean checkout too). The
  installed tree works; a new workspace package must be linked by hand (`New-Item -ItemType
  Junction` under `node_modules/@playhoot/`), like `@playhoot/feature-account`. Avoid new packages
  where an existing one serves.
- **Backend DB tests**: export `TEST_DATABASE_*` from `playhoot/.env` (Postgres container up),
  `TEST_DATABASE_NAME` pointing at any existing database — the suite creates and drops its own.
  `TestH1Walkthrough`, `TestH3Deletion`, `walkthrough_h3_test.go` and the new
  `TestH4Publication` must stay green through H4.
- **The market gates**: create-game asks for a declaration locally (unknown country); joining asks
  nothing (C-01, D-044) — admission uses `marketgate.Gate.Admit`, adult functions use `Require`.
  The publication request uses `Require` with `publish-games`, which is in the seeded matrix
  (Colombia and Mexico, and US/Canada per state). Enabling a template uses the same function (T-404).
- **A new backend operation** goes in `identity/internal/business/operationlevel` **and** in its
  test's expected catalog. H4 added `PUBLISH_GAME` (account), `REVIEW_PUBLICATIONS`,
  `MANAGE_GAME_BLOCKS` and `MANAGE_TAXONOMY` (admin). The per-route request-metric guard is at 4000
  series (D-039).
- **The play package layout after T-401** (D-052): `play/versions` (drafting, building, previews,
  freezing, the version reads) and `play/session` (Sessions, and the Runtime's reads of a pinned
  version) never import each other's packages. Everything both use is in `play/internal` or in the
  public `play/storage` and `play/gametoolchain`. A new shared rule goes there, not under either
  subdomain's `internal`.
- **The frontend is two releases behind the backend**: `POST /v1/games/{g}/publish` is gone, the
  card no longer answers `visibility` and now answers `category` and `academic`, and the publication,
  unpublish, republish and delete endpoints are new. T-405/T-406 catch it up; until then the web
  publish button fails.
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
  from the workspace root (530 entities at 0 after T-402). The data files are plain JavaScript —
  an unescaped apostrophe breaks the whole file (`node --check <file>` finds it) — and the frontend
  ones must pass `prettier` (part of `npm run check`).
- `.claude/usage.json` does not exist: ask the creator to check `/usage` at pause points.
- The workspace repository has a remote (`origin`); commit and push it like the other two.
