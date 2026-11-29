# State

_Updated: 2026-11-28, closing of T-403 (the Discovery catalog)._

## Next task

**T-404** · model **Opus** · effort **medium** · templates and the game quotas: the recorded grant
with its permission text and asset confirmation, the provenance and credits chain, the featured
selection, disabling without destroying, and the plan's holding and creation capacities wired into
game creation and template copies. Read `tasks/T-404.md` first.

## Current milestone

**H4 — Games, versions, publication and Discovery.** Designed 16-nov-2026 by T-400 (D-045…D-051,
V-13/V-14). **T-401 done 28-nov-2026** (versions split, finishing, version choice and history).
**T-402 done 28-nov-2026** (publication as a reviewed combination, moderation's review core, the
offering, unpublish / republish / delete, the administrative block; D-053). **T-403 done
28-nov-2026**: the taxonomy management and its starter tags, the working tags and the my-games
filters, usage-fed popularity, the Discovery search and sections, the public card, recently played,
the sitemap feed and the public place requirements (D-054). Board left: T-404 backend →
T-405/T-406 frontend → T-407 admin (C) → T-408 close. Site data at 531 entities, validator at 0.

## Open questions for the creator

None to decide. What the creator still has to *do* is in `CREATOR_TODO.md`:

- **P-13** — try the PWA on a real Android phone and a real iPhone (steps in `tasks/T-202.md`).
- **P-14 / P-15** — real app icons and the final mascot; drop-in replacements, nothing blocks.
- **P-16** — recreate the local `playhoot` database once. **Now overdue for T-401, T-402 and
  T-403.** T-403 added `games.popularity_score` with its Discovery indexes, the `pg_trgm` extension
  and the trigram, category and language indexes on `game_publications`, the 24 starter tags,
  `game_usage_days`, `game_usage_events`, `game_template_grants` and `game_provenances`. One
  recreation covers all three tasks. The command is under "Running a live backend".
- **P-23** — the real acceptance texts, published from `/admin/texts`. H4 adds the
  template-permission text to this list (T-404 seeds its draft).

## Notes for the next session

- **What T-403 left for T-404**:
  - `game_template_grants` and `game_provenances` **exist and are read** — the catalog answers the
    template mark from the latest grant row and the public card's credits from the provenance
    rows — but **nothing writes them yet**. T-404 fills tables it does not have to create.
    `game_featured_templates` is still not in any migration; T-404 creates it.
  - The two dropped booleans `games.template_allowed/template_featured` are **still in the games
    migration**: T-404 drops them and moves every caller onto the grant rows.
  - The composed `my-games` read is still T-404's: `ListGames` already takes the H4 filters and
    answers the public state of each game, so the step left is joining `plan.get-user-limits`.
- **What T-403 decided while building** (full reasoning in D-054):
  - **One catalog scan**, `game/internal/storage/catalog`, is the only place that says what
    Discovery may show. A new public answer goes through it, like a new offering caller goes
    through `offering.Recompute`.
  - **`game_usage_events` is what makes counting idempotent** — a counter cannot remember. Any
    future aggregate fed from another domain needs the same kind of row.
  - **game signs its own card images.** The design routed them through
    `play.session.frontend-access`; card images are game's, so `read-public-card` presigns them.
  - **Recently played is filtered through the public card**, so a game that stopped being offered
    leaves the section by itself.
  - The anonymous Discovery answers carry `public, max-age=60`; the signed one carries `no-store`,
    because only it holds the caller's own games.
- **Anonymous endpoints**: `BROWSE_DISCOVERY` and `READ_PLACE_REQUIREMENTS` are the first identity
  operations at level `anonymous`, registered with `auth.Optional` — no token is fine, a token sent
  must still be valid, and `auth.Caller` then names the signed caller.
- **Migration edits in place** (METHOD §6): T-401 dropped `games.visibility`,
  `game_histories.visibility`, `play_games.current_version_id` and `game_releases.visibility`;
  T-402 added the publication, offering, block and taxonomy tables; T-403 added what P-16 lists
  above; T-404 drops the two template booleans. Say in each Result that the creator must recreate
  the local DB.
- **Backend DB tests**: export `TEST_DATABASE_*` from `playhoot/.env` (Postgres container up),
  `TEST_DATABASE_NAME` pointing at any existing database — the suite creates and drops its own.
  `TestH1Walkthrough`, `TestH3Deletion`, `walkthrough_h3_test.go`, `TestH4Publication` and
  `TestH4Discovery` must stay green through H4. The walkthroughs share one database, so a person
  signed in under the same name is the same person in all of them: give new walkthroughs their own
  names. Package-level integration tests share one database too and truncate what they read.
- **The market gates**: create-game asks for a declaration locally (unknown country); joining asks
  nothing (C-01, D-044) — admission uses `marketgate.Gate.Admit`, adult functions use `Require`.
  The publication request uses `Require` with `publish-games`, which is in the seeded matrix
  (Colombia and Mexico, and US/Canada per state). Enabling a template uses the same function (T-404).
- **A new backend operation** goes in `identity/internal/business/operationlevel` **and** in its
  test's expected catalog, which is ordered by operation name. The per-route request-metric guard
  is at 4000 series (D-039).
- **The play package layout after T-401** (D-052): `play/versions` (drafting, building, previews,
  freezing, the version reads) and `play/session` (Sessions, and the Runtime's reads of a pinned
  version) never import each other's packages. Everything both use is in `play/internal` or in the
  public `play/storage` and `play/gametoolchain`.
- **`npm install` fails in this workspace** (npm 10.5.1 crashes reifying, clean checkout too). The
  installed tree works; a new workspace package must be linked by hand (`New-Item -ItemType
  Junction` under `node_modules/@playhoot/`), like `@playhoot/feature-account`. Avoid new packages
  where an existing one serves.
- **The frontend is three releases behind the backend**: `POST /v1/games/{g}/publish` is gone, the
  card now answers `category`, `tags` and `academic`, `GET /v1/games` takes filters and answers
  each game's public state, and the whole `/v1/discovery*` surface plus
  `GET /v1/compliance/requirements` are new. T-405/T-406 catch it up; until then the web publish
  button fails.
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
  from the workspace root (531 entities at 0 after T-403). The data files are plain JavaScript —
  an unescaped apostrophe breaks the whole file (`node --check <file>` finds it) — and the frontend
  ones must pass `prettier` (part of `npm run check`).
- `.claude/usage.json` does not exist: ask the creator to check `/usage` at pause points.
- The workspace repository has a remote (`origin`); commit and push it like the other two.
