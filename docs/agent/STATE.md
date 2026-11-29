# State

_Updated: 2026-11-29, closing of T-405 (the frontend of public Discovery)._

## Next task

**T-406** · model **Opus** · effort **medium** · the creator's own side of a game: my games
redesigned with the capacity line, the game workspace, the Versions section, the reshaped publish
section, the quota refusals and the template switch, and the declaration naming the exact age.
Read `tasks/T-406.md` first.

## Current milestone

**H4 — Games, versions, publication and Discovery.** Designed 16-nov-2026 by T-400 (D-045…D-051,
V-13/V-14). **T-401 done 28-nov-2026** (versions split, finishing, version choice and history).
**T-402 done 28-nov-2026** (publication as a reviewed combination, moderation's review core, the
offering, unpublish / republish / delete, the administrative block; D-053). **T-403 done
28-nov-2026** (taxonomy, working tags, Discovery search and sections, the public card, recently
played, the sitemap feed, place requirements; D-054). **T-404 done 28-nov-2026** (the template
grant with its permission version and asset confirmation, the provenance and credits chain, the
featured selection, and the holding and creation quotas wired into game creation; D-055).
**T-405 done 29-nov-2026**: the public face of the catalog — Discovery with its sections and its
whole search in the address, the category pages, the approved public card, the home teaser and the
sitemap index whose dynamic half the host fills from the backend (D-056).
**The backend of H4 and its public screens are done**; what is left is the creator's own side and
admin. Board: T-406 frontend → T-407 admin (C) → T-408 close. Site data at 531 entities,
validator at 0.

## Open questions for the creator

None to decide. What the creator still has to *do* is in `CREATOR_TODO.md`:

- **P-13** — try the PWA on a real Android phone and a real iPhone (steps in `tasks/T-202.md`).
- **P-14 / P-15** — real app icons and the final mascot; drop-in replacements, nothing blocks.
- **P-16** — recreate the local `playhoot` database once. **Now overdue for T-401…T-404, and it
  is what kept T-405 from checking its pages against a real catalog.** One recreation covers all
  of it. The command is under "Running a live backend".
- **P-23** — the real acceptance texts, published from `/admin/texts`. The `template-permission`
  text is now one of them: its draft is seeded, and nobody can enable a template outside local
  builds until a real version is published.

## Notes for the next session

- **What T-405 left for T-406**:
  - `GET /v1/games` **parses again**. `gamesApi.listGames()` answers
    `{ games, capacities }`: each game carries `category`, `tags`, `published`, `offered`,
    `withdrawn`, `blocked`, `editing`, `publishing`, `updatedAt` (`visibility` is gone), and
    `capacities` is `null` when Plan could not answer — the screen then shows the list with no
    "X of Y games" line rather than a guessed number. The my-games screen itself is untouched and
    still wears its old layout; one message (`myGames.published`) lost its `{visibility}` value.
  - The public card links to `gameWorkspacePath(gameUUID)` for the owner, and to
    `newGamePathWith('', { gameUUID, name })` for "create a game based on this". Both land on
    screens T-406 redoes.
  - Everything about the catalog a creator's screen might need is already there:
    `services.discovery` (browse / search / taxonomy / card / sitemap) and
    `features/discovery/catalogText.ts`, which turns a category slug, a tag slug, a device value
    and a language code into words in the page's language.
- **What T-405 decided while building** (full reasoning in D-056):
  - **The home page is no longer prerendered.** Its catalog section shows real games, so only
    `robots.txt`, `/sitemap.xml` and `/sitemap-pages.xml` are written out at build time; every
    other page is rendered per request. A route added to `prerender` from now on must have content
    that a deployment really does fix.
  - **`/sitemap.xml` is an index of two.** `/sitemap-pages.xml` is the build's own pages;
    `/sitemap-discovery.xml` is filled by the host from `GET /v1/discovery/sitemap`.
  - **The server reads the catalog as nobody**, through
    `apps/web/src/server/catalog.server.ts`. A `.server.ts` module is how a route keeps the
    backend's address out of the browser bundle; the address comes from `PLAYHOOT_API_BASE_URL`
    (or `PLAYHOOT_BACKEND_URL`, or `http://localhost:8081`).
  - **A searched address is `noindex, follow`; a category page is the indexable one.**
  - **An unknown category is the site's own 404 page with a 404**; a game that is not offered is
    its own "not available" page with a 404; a catalog that could not be read is a 503.
- **Running the public pages without a backend**: every loader degrades honestly — the page keeps
  its heading, its metadata and its search, and says the catalog cannot be read. That is what
  T-405 could check, and it is why `verify:seo` now skips its catalog checks (and says so) when
  the backend does not answer. With a live database, re-run it with
  `--card <an offered game> --category <a live category>`.
- **Backend DB tests**: export `TEST_DATABASE_*` from `playhoot/.env` (Postgres container up),
  `TEST_DATABASE_NAME` pointing at any existing database — the suite creates and drops its own.
  `TestH1Walkthrough`, `TestH3Deletion`, `walkthrough_h3_test.go`, `TestH4Publication`,
  `TestH4Discovery` and `TestH4Templates` must stay green through H4. The walkthroughs share one
  database, so a person signed in under the same name is the same person in all of them: give new
  walkthroughs their own names. Package-level integration tests share one database too and truncate
  what they read.
- **The market gates**: create-game asks for a declaration locally (unknown country); joining asks
  nothing (C-01, D-044) — admission uses `marketgate.Gate.Admit`, adult functions use `Require`.
  Enabling a template uses `Require` with `publish-games`, like the publication request.
- **A new backend operation** goes in `identity/internal/business/operationlevel` **and** in its
  test's expected catalog, which is ordered by operation name. The per-route request-metric guard
  is at 4000 series (D-039).
- **The play package layout after T-401** (D-052): `play/versions` (drafting, building, previews,
  freezing, the version reads) and `play/session` (Sessions, and the Runtime's reads of a pinned
  version) never import each other's packages. Everything both use is in `play/internal` or in the
  public `play/storage` and `play/gametoolchain`.
- **Migration edits in place** (METHOD §6): T-404 dropped `games.template_allowed` and
  `games.template_featured`, added `game_featured_templates`, a unique index on
  `game_provenances (game, source game, source version)` and an owner-and-date index on
  `game_create_requests`. Say in each Result that the creator must recreate the local DB.
- **`npm install` fails in this workspace** (npm 10.5.1 crashes reifying, clean checkout too). The
  installed tree works; a new workspace package must be linked by hand (`New-Item -ItemType
  Junction` under `node_modules/@playhoot/`), like `@playhoot/feature-account`. T-405 added no
  package for that reason: its screens live in `apps/web/src/features/discovery/` and its clients
  in the existing `protocol` and `communication` packages.
- **Frontend `npm run check` must run from PowerShell**; no DOM test environment — rendering is
  checked in the browser and by the re-runnable `scripts/verify/` scripts (`verify:seo` needs the
  build made with `PLAYHOOT_SITE_URL` set to its `--origin`; `verify:a11y` takes the screen lists —
  new screens join them in the task that builds them; add `--totp-secret`/`--account` for admin).
  `--urls` splits on commas, so an address carrying `tags=a,b` must be audited another way.
  After changing `routes.ts`, build clean (remove `apps/web/.react-router` and `apps/web/build`).
  `/design` cannot be audited by `verify:a11y`: the gallery animates forever and the audit waits
  for animations to settle.
- **Frontend conventions that bind H4's screens**: screens never wrap themselves in `AppShell`;
  public SEO routes carry the language in the path and are server-rendered (D-019/D-024); app
  routes are client-rendered under `ClientLayout`; every new screen names itself with `appMeta`;
  new core components go into the `/design` gallery in the same task; styles pass `npm run styles`
  (tokens only). Admin panels follow the T-206 checklist, one responsive implementation (D-023).
  A `Dialog` focuses the element marked `data-autofocus` (D-044).
- **A browser is available** (Chrome over DevTools, `scripts/verify/chrome.mjs`). Chrome starts in
  Spanish: set `localStorage['playhoot.locale.v1'] = 'en'` first. Clearing localStorage is not a
  sign-out; a second person needs its own `launchChrome` port. A `<TextField>` renders `<input>`
  with no `type` unless one is passed.
- **Admin mode is a second credential**: set `IDENTITY_ADMIN_USER_UUID`, restart, enroll at
  `/admin/second-factor`; the token lives in a closure, a reload ends it.
- **Driving the email code by hand**: recover it from `identity_email_codes.code_sha256` by trying
  000000–999999; the limiter is in memory, restarting the backend clears it.
- The documentation site: `docs/system/index.html`; validate with `node tools/validate-docs.mjs`
  from the workspace root (531 entities at 0 after T-405). The data files are plain JavaScript —
  an unescaped apostrophe breaks the whole file (`node --check <file>` finds it) — and the frontend
  ones must pass `prettier` (part of `npm run check`).
- `.claude/usage.json` does not exist: ask the creator to check `/usage` at pause points.
- The workspace repository has a remote (`origin`); commit and push it like the other two.
