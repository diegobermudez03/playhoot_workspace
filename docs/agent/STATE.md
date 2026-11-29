# State

_Updated: 2026-11-28, closing of T-404 (templates and the game quotas)._

## Next task

**T-405** · model **Opus** · effort **medium** · the frontend of public Discovery: the Discovery
page with its sections and search, the category pages, the public game card, the home page's real
catalog section and the dynamic sitemap, all server-rendered in the three languages. Read
`tasks/T-405.md` first.

## Current milestone

**H4 — Games, versions, publication and Discovery.** Designed 16-nov-2026 by T-400 (D-045…D-051,
V-13/V-14). **T-401 done 28-nov-2026** (versions split, finishing, version choice and history).
**T-402 done 28-nov-2026** (publication as a reviewed combination, moderation's review core, the
offering, unpublish / republish / delete, the administrative block; D-053). **T-403 done
28-nov-2026** (taxonomy, working tags, Discovery search and sections, the public card, recently
played, the sitemap feed, place requirements; D-054). **T-404 done 28-nov-2026**: the template
grant with its permission version and asset confirmation, the provenance and credits chain, the
featured selection, and the holding and creation quotas wired into game creation (D-055).
**The backend of H4 is complete**; what is left is screens. Board: T-405 frontend → T-406 frontend
→ T-407 admin (C) → T-408 close. Site data at 531 entities, validator at 0.

## Open questions for the creator

None to decide. What the creator still has to *do* is in `CREATOR_TODO.md`:

- **P-13** — try the PWA on a real Android phone and a real iPhone (steps in `tasks/T-202.md`).
- **P-14 / P-15** — real app icons and the final mascot; drop-in replacements, nothing blocks.
- **P-16** — recreate the local `playhoot` database once. **Now overdue for T-401…T-404.** One
  recreation covers all four. The command is under "Running a live backend".
- **P-23** — the real acceptance texts, published from `/admin/texts`. The `template-permission`
  text is now one of them: its draft is seeded, and nobody can enable a template outside local
  builds until a real version is published.

## Notes for the next session

- **What T-404 left for the frontend (T-405/T-406)**:
  - `GET /v1/games` no longer answers an array. It answers
    `{"games": [...], "capacities": {games_held, saved_games, creations_allowed, window_days}}`,
    and `capacities` is absent when Plan could not answer — the screen then shows the list without
    the "X of Y games" line rather than a guessed number.
  - Creating a game can now refuse with `game_limit_reached` or `creation_limit_reached`. T-406
    gives both their wording; there is **no upsell** until H6 exists (D-049).
  - `POST /v1/games/{g}/template` takes `{"language", "assets_confirmed"}` and answers
    `{"enabled", "permission_text_version"}`; `POST /v1/games/{g}/template/disable` takes no body.
    Refusals: `not_offered` (publish first), `assets_not_confirmed`, `permission_unavailable`
    (the creator has not published the text), `game_blocked`.
  - `GET /v1/templates` and `/v1/templates/search` changed shape: an entry now carries
    `category`, `tags`, `academic` and `devices`, and lost `categories`, `aspect_ratio`,
    `uses_keyboard`, `uses_pointer_hover` and `featured`; the search takes `language` instead of
    `players`. Categories answer `{slug, names, templates}`.
  - `GET/POST /admin/v1/featured-templates` is T-407's panel: the current rows with `live`, the
    removed ones, and the actions `add` / `reorder` / `remove`, each with a reason.
- **What T-404 decided while building** (full reasoning in D-055):
  - **The legacy `discovery` domain is gone.** Template browse and search read game's one catalog
    with the template filter forced on. There is one answer to "may this be copied", not two.
  - **A copy starts from the offered publication's version**, never from the latest published
    edition: that is the only thing P05§3 allows, and it makes a withdrawn or blocked game stop
    being a template by itself.
  - **Capacity counts run before the idempotency claim**, so a refusal leaves no
    `game_create_requests` row and spends nothing.
  - **Game Management keeps its own ceiling** beside the plan's (`quota.Own`): 500 games, 200
    creations per 30 days. The stricter window is the longer one.
  - **The featured selection recommends, it never permits.** A row whose grant lapses stays in the
    table marked not live.
- **Migration edits in place** (METHOD §6): T-404 dropped `games.template_allowed` and
  `games.template_featured`, added `game_featured_templates`, a unique index on
  `game_provenances (game, source game, source version)` and an owner-and-date index on
  `game_create_requests`. Say in each Result that the creator must recreate the local DB.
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
  test's expected catalog, which is ordered by operation name. T-404 added
  `MANAGE_OWN_TEMPLATE` (account) and `MANAGE_FEATURED_TEMPLATES` (admin). The per-route
  request-metric guard is at 4000 series (D-039).
- **The play package layout after T-401** (D-052): `play/versions` (drafting, building, previews,
  freezing, the version reads) and `play/session` (Sessions, and the Runtime's reads of a pinned
  version) never import each other's packages. Everything both use is in `play/internal` or in the
  public `play/storage` and `play/gametoolchain`.
- **`npm install` fails in this workspace** (npm 10.5.1 crashes reifying, clean checkout too). The
  installed tree works; a new workspace package must be linked by hand (`New-Item -ItemType
  Junction` under `node_modules/@playhoot/`), like `@playhoot/feature-account`. Avoid new packages
  where an existing one serves.
- **The frontend is four releases behind the backend**: `POST /v1/games/{g}/publish` is gone, the
  card answers `category`, `tags` and `academic`, `GET /v1/games` answers the composed my-games
  shape above, the template endpoints are new, and the whole `/v1/discovery*` surface plus
  `GET /v1/compliance/requirements` are new. T-405/T-406 catch it up; until then the web publish
  button fails and the games list will not parse.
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
  from the workspace root (531 entities at 0 after T-404). The data files are plain JavaScript —
  an unescaped apostrophe breaks the whole file (`node --check <file>` finds it) — and the frontend
  ones must pass `prettier` (part of `npm run check`).
- `.claude/usage.json` does not exist: ask the creator to check `/usage` at pause points.
- The workspace repository has a remote (`origin`); commit and push it like the other two.
