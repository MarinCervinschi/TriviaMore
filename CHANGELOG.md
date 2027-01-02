# Changelog

Notable changes to TriviaMore, written for people working on the code. The user-facing release
notes are separate: they live in `src/content/changelogs/` and are published at
[/news](https://www.trivia-more.it/news).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with one rule borrowed
from [Common Changelog](https://common-changelog.org/): every entry carries the issue or PR it came
from, so a line here leads back to the reasoning behind it. There is deliberately **no `Unreleased`
section** — an entry is written when `preview` merges into `prod`, which is the moment a change
reaches users, and the git history covers everything before that.

Versions follow [Semantic Versioning](https://semver.org/).

## 3.9.2 — 2027-01-02

Fixes, dependency updates and a build that no longer reads secrets. Nothing changes for students. One
migration, applied after the deploy.

### Changed

- The Docker build reads no secrets: the three `VITE_*` values arrive as build arguments, and the image
  verifies the Infisical CLI it downloads before installing it (#243).
- CI pins every action by commit SHA and fails on a critical advisory in the production dependencies
  (#245).

### Fixed

- A downloaded request attachment is named with the extension it was stored with (#241).
- The syllabus import decodes only valid character references, and a class that fails no longer stops
  the run (#241).
- The admin console accepts writes only from its own origin, and serves what its source proxy returns as
  an inert attachment, to `fetch` only (#242).

### Removed

- The `fts` columns of `catalog.courses` and `catalog.classes`, with their indexes. BM25 search replaced
  them in 3.9.0 (#239).

### Security

- `vite` 7.3.8, `zod` 4.6.7, `nodemailer` 11.4.1 and `better-auth` 1.7.32, with the transitive packages
  that could move. `nodemailer` ships its own types, so `@types/nodemailer` is gone (#246).

### Migrations

- `0006_drop_fts`: drops `courses_fts_idx`, `classes_fts_idx` and both `fts` columns. Destructive. Apply
  it after this release is deployed, not before: 3.9.1 still returns `fts` when the admin creates or
  updates a course or a class.

## 3.9.1 — 2026-11-17

A fix-only release that updates TanStack Start. No migrations.

### Security

- TanStack Start 1.168.61, the last release that runs on Vite 7, with Router 1.170.42, its plugin 1.168.43 and
  React Query 5.102.8, which its SSR query integration needs. The dependencies on `latest` now name a version.
  (#244)

## 3.9.0 — 2026-11-16

Course and class search moves to BM25 on ParadeDB's `pg_search`: it forgives typos and accents, matches
plural and singular, and ranks by relevance instead of by name. The database now runs on ParadeDB.

### Added

- **BM25 search for courses and classes.** Every word must match, by prefix and with one typo allowed;
  accents are folded and Italian stems match plural and singular. Exact matches rank first, and a course
  code matches exactly or by prefix, in any case. Results are ordered by relevance. The server functions
  take the same input (#236, #239).

### Changed

- Postgres runs on `paradedb/paradedb:0.26.6-pg17` in production, staging, the test database and CI.
  `pg_search` must be in `shared_preload_libraries` (#236).

### Fixed

- A class shared by several courses is served and listed in the sitemap once, under its primary
  course, and the sitemap takes `lastmod` from `updated_at` instead of today's date (follows #238).

### Migrations

- `0004_bm25_search`: creates the `vector` and `pg_search` extensions and the `USING paradedb` indexes
  `courses_search_idx` and `classes_search_idx`. Not destructive, but `pg_search` objects stop
  `postgres:17.11` from starting on the volume (#239).
- `0005_bm25_unstemmed_words`: recreates both indexes with an unstemmed copy of `name` for the fuzzy
  match (#239).
- The `fts` columns and their indexes are no longer read; the next release drops them.

## 3.8.2 — 2026-11-16

Hotfix for the browse pages dropping out of Google's index.

### Fixed

- Department, course, class and section pages declare their canonical URL, `og:url` and JSON-LD
  without a trailing slash. Index routes carry one in `match.pathname`, so every canonical pointed at
  a URL that redirects back to the page, and Search Console reported them as redirects or as
  alternates of that redirect instead of indexing them (#238).

## 3.8.1 — 2026-11-13

The slow-query warnings seen during bursts of page renders were a measuring error: the queries run in a few
milliseconds, and the time came from waiting for a connection and for a busy event loop. No migrations.

### Changed

- **Query events separate the wait from the query.** `Elapsed` and the query span now cover execution only;
  `Waited` is the connection checkout, and `LoopBusy` is how busy the event loop was meanwhile. A query past
  200 ms is logged as `Slow query`, `Query took … on a busy event loop` or `Query waited … for a connection`.
  (#235)
- **The request line carries `UserAgent` and `DbWaitMs`**, to tell a crawler burst from real users. (#235)

### Fixed

- **The pool keeps its connections open** instead of closing them after 10 s idle, so a burst after a quiet
  spell no longer reopens all ten. (#235)
- **Course and class pages resolve their codes in one query** instead of two and three. (#235)

## 3.8.0 — 2026-11-13

Request bodies, submitted content and attachment uploads now have upper bounds, and attachments that no request
names are cleaned up. No migrations.

### Added

- **A rate limit on attachment uploads**, `upload`: 20 per hour per user and 300 per hour in total, in Limitador
  with the in-process fallback. (#233)
- **`pnpm storage:reap-attachments`** and the console job *Cancella gli allegati orfani* delete attachments older
  than a day that no request names; without `--apply` the script only lists them. (#233)

### Changed

- **A user has at most 30 requests `PENDING` or `NEEDS_REVISION`.** `createRequest` counts them under a per-user
  advisory lock, and `uploadAttachment` checks the same cap before storing a file. (#233)
- **The admin request list returns every open request and the 500 most recently handled**, instead of the whole
  history. (#233)

### Security

- **Bodies are checked before they are read.** A body sent with `Transfer-Encoding`, or with a `Content-Type` and
  no `Content-Length`, gets 411; one over its route's cap gets 413: 11 MB for a multipart server-function call,
  2 MB for any other, 256 KB on `/api/auth/*` and `/api/log`. (#233)
- **Submitted request content is capped** by `submissionSchema`, which answers the first limit exceeded in
  Italian; stored rows are still read without caps. Quiz answers are capped at `MAX_SESSION_ITEMS`, and changelog
  read marks keep known versions only. (#233)
- **`/api/log` has a byte budget**: 512 KB per IP and 3,000 batches or 16 MB in total each minute, beside the
  60 batches per IP. (#233)

## 3.7.0 — 2026-11-12

Sign-in, the emails that carry an auth link and the contact form now have rate limits of their own, counted in
Limitador and, while it does not answer, in the app's process. Every rendered response is marked private and
uncacheable. No migrations.

### Added

- **Rate limits on the auth server functions and the contact form**, through a limiter that asks Limitador and
  falls back to in-process counters after 50 ms (`LIMITADOR_TIMEOUT_MS`), then stops asking for 30 s.
  `login-fail` allows 5 wrong passwords per email and 20 per IP every 15 minutes; `auth-mail` allows 3 link
  requests per email, 10 per IP and 200 in total every hour; `contact` allows 3 messages per IP and 30 in total
  every hour. Emails are hashed before they become a key. A refused request gets the same Italian message for
  every address. The settings are `LIMITADOR_URL` and `LIMITADOR_NAMESPACE`; without them only the in-process
  counters decide. At startup the app checks Limitador's limits against its own rules and logs any rule
  Limitador cannot enforce. (#231)

### Security

- **Rendered responses carry `Cache-Control: private, no-store`** — pages, server-function results, redirects and
  `/api/*` — unless the route sets its own, as `/sitemap.xml` and `/api/health` do. (#228)

## 3.6.1 — 2026-11-10

A fix-only release. The logs and the analytics record less, and the client IP comes from one configured
header, so the app can run behind a proxy other than Cloudflare. No migrations.

### Fixed

- The Seq shipper sends at most 100 events and 256 KB per request and keeps sending after a failed batch. Its
  queue is capped at 10 MB, a request gives up after 10 s, and `@x` keeps at most 4 000 characters of each error
  in the cause chain. (#227)
- `/api/log` stamps `Source` and `Version` after the client's properties and rejects the property names the
  server sets. (#227)

### Security

- The password-reset callback is logged as `/api/auth/reset-password/:token`, so the token stays out of the
  request log. (#227)
- Umami loads with `data-exclude-search`: pageviews and referrers carry no query string. (#227)
- **The client IP comes from the one header `CLIENT_IP_HEADER` names**, `cf-connecting-ip` by default. Better
  Auth's rate limiter, the `/api/log` limit and the legal acceptances read no other header: the
  `X-Forwarded-For` and socket-address fallbacks are gone, and a value that is not a single IP counts as
  missing. Behind Traefik the setting is `x-real-ip`; a new value takes a restart. (#229)

## 3.6.0 — 2026-11-07

Sign-up now asks only for a name and an email: the password is chosen from the emailed link, which also
confirms the address, and a password reset signs the user in. The release also tightens access checks
around sessions, content requests, private sections and Better Auth's own routes. No migrations.

### Changed

- **Sign-up chooses the password from the emailed link.** The register form asks for name and email. The
  server creates the user with a random password and mails a link to `/auth/reset-password?from=signup`;
  saving the password marks the address verified and signs the user in on `/onboarding`. Resend, a repeat
  sign-up of an unverified address and a sign-in with the password of an unverified account each mail a
  new link; a verified address gets nothing. Verification links sent before this release stop working, and
  their owners ask for a new link. (#225)
- **A password reset signs the user in** on the device that set it, after revoking every session. (#225)
- **Totals shown to every visitor count public sections only**: the browse overview, the platform totals and
  whether a class has content. (#224)
- Notifications about a request aimed at a private section go to ADMIN and SUPERADMIN only. (#224)
- `db:migrate`, `db:dump` and `db:reset` act on the database in `ADMIN_DATABASE_URL`, and the maintainer's
  commands for staging and production live outside the repo. Removed `dev:prod`, `build:dev`, `preview`,
  `db:studio`, `db:check`, drizzle-kit's `db:migrate`, `db:transfer:prod` and the logo script. (e02aed11)
- The deploy configuration moved out of the repo. (98276d21)
- The pre-push public scan checks every file a push carries. (68d4d2a1)

### Fixed

- A page request that refuses HTML gets 406 instead of 500. (92395886)

### Removed

- `/auth/confirm`, which only received verification links. (#225)

### Security

- `/api/auth/update-user` is disabled; profile edits go through `updateProfile`. (#222)
- An anonymized account can no longer open a session or link a new account, and `authMiddleware`,
  `optionalAuthMiddleware` and `getSession` reject it as `getAuthUser` does. (#222)
- A content request takes its class from its section, and a MAINTAINER handling a request is checked against
  the stored section and class. (#223)
- Section access is checked on every question a quiz serves, on request targets and reported questions, and
  on bookmarks; a bookmark in a section the user can no longer read is hidden, not deleted.
  `getQuizResults` keeps showing the user's own completed attempts. (#224)
- Better Auth's `/sign-up/email`, `/verify-email` and `/send-verification-email` are disabled, and a new
  profile copies its image only from an OAuth provider. (#225)

## 3.5.2 — 2026-10-30

Health checks for the production apps on Coolify, and the first Umami custom events: what students do
in quizzes, flashcards, the career record and the calendar, counted without anything that names them.
Nothing changes for students.

### Added

- **Umami custom events** through `track` in `src/lib/analytics/track.ts`, typed by name and properties:
  quizzes started, completed (with the band of the grade, not the grade) and cancelled, flashcards,
  sign-ups and sign-ins by method, empty searches, requests, bookmarks, favourites, classes,
  onboarding, and in the CRM the course of study, the career record, exam sittings, calendar events
  and tasks. Never an id, an email or text the user typed. (#220)
- **The console answers `/api/health`** without a Cloudflare Access token, and its Coolify resource
  checks it; the app's resource checks its own `/api/health`, set by hand in Coolify. (#219)

### Changed

- `completeQuizFn` also returns the attempt's `score`, which the quiz event turns into a grade band. It
  is absent when another request completed the attempt first. (#220)

## 3.5.1 — 2026-10-30

The last phase of leaving Supabase (#212). Production moved to its own Postgres on 2026-10-29, while
3.5.0 was running, and Supabase was deleted the next day. This release removes what was left of it from
the code and the documentation. Nothing changes for students.

### Added

- **The production Postgres in Terraform** (`infra/envs/prod/database.tf`): a standalone Coolify
  database, dumped every night to the backup store on the staging server, and reached from the tailnet
  through a forwarder bound to the tailnet address only. (#212)
- `pnpm db:transfer:prod [--replace]` rebuilds a database from the migrations, copies the app's data
  into it and checks every table's row count against the source. It moved production. (#212)

### Changed

- `pnpm db:dump` and `pnpm db:dump:prod` write a full `pg_dump` in custom format, from the
  `postgres:17` image instead of the Supabase CLI. (#212)
- The privacy policy names self-hosted Postgres and Garage instead of Supabase. (#212)
- `docs/SECURITY.md` and `docs/DEVELOPMENT_GUIDE.md` are rewritten for the app as it is: Drizzle as
  `trivia_app`, Better Auth, guards in TypeScript, uploads through server functions. (#212)
- Skills come from the `method`, `stack-web-ts` and `platform` plugins, and every push runs
  `scripts/check-public.sh`. (#206)

### Removed

- `@supabase/supabase-js`, the `supabase/` folder, the GoTrue email template, the one-off
  `auth:migrate-users:prod` and `storage:migrate-files:prod` scripts, and `scripts/db/dedicated-role.sql`.
  `VITE_SUPABASE_*` and `SUPABASE_SERVICE_ROLE_KEY` are gone from Infisical. (#212)

No migrations.

## 3.5.0 — 2026-10-29

TriviaMore stops relying on Supabase for sign-in and files (#206). Authentication runs inside the
app on Better Auth, and files live on the self-hosted Garage, served on `media.trivia-more.it`.
Existing passwords and Google and GitHub accounts keep working, but every open session ends once.
The release also brings a staging environment on a server of its own and migrations applied by hand.

### Added

- **Password reset**, from the login page, with a link sent by email. (#211)
- **Staging on its own server**: the app, Postgres, Mailpit and the tunnel behind Cloudflare Access, rebuilt
  from scripts with `pnpm db:reset-staging`. Password sign-up is off there, and OAuth accepts only a
  verified `@trivia-more.it` email. (#208, #211)
- `scripts/db/migrations.ts` applies each migration in its own transaction and prints the statement
  that failed; `--to <tag>` stops at a given migration. (#209)

### Changed

- **Better Auth replaces GoTrue.** Users, sessions, accounts and verifications are our own tables;
  `auth.users` bcrypt hashes are verified as they are, and Google and GitHub identities are relinked.
  The session is cached in a signed cookie, so most checks read no database. Auth emails go through
  `nodemailer` with our own templates. (#211)
- **Files on S3.** Avatars and request attachments go through server functions to Garage; the browser
  never talks to S3. Private attachments are streamed by
  `src/routes/api/requests/$requestId/attachment.ts` after the request's scope check. (#210)
- **Deleting an account from `/admin/users` anonymises it** instead of cascading the delete, as the
  terms and the privacy policy promise: name, email, avatar and sign-in go, while quiz history,
  stats and achievements stay. (#214)
- **The ops console relies on Cloudflare Access alone**, with no login of its own. (#211)
- Migrations are applied by hand, before a release is merged; CI only checks them on an empty
  Postgres. The migration history is squashed into `0000_baseline`. (#207, #209)
- Infisical projects, identities and the staging secrets are managed by Terraform. (#206)

### Fixed

- zod is aligned with Better Auth's, so the client IP check runs. (#211)

### Migrations

- `0001_add_auth_tables`: the Better Auth tables.
- `0002_profiles_reference_users`: `profiles_id_fkey` points at `public.users` instead of
  `auth.users`, and `handle_new_user` also writes `public.users` while GoTrue still runs. It needs
  `pnpm auth:migrate-users:prod` first.
- `0003_profiles_anonymized_at`: a nullable column.

None is destructive. In production the users were migrated between `0001` and `0002`; after the merge,
`auth:migrate-users:prod` and `storage:migrate-files:prod` run once more, and both are idempotent.

## 3.4.1 — 2026-10-11

Pages under `/user` answer faster. A session check cost about 110 ms, because the server reached
Supabase through its public URL and so left the host and came back through Cloudflare; on preview
the median of a server function went from 596 ms to 60 ms once it used the Docker network. The rest
is detail work on the dashboard, the scrollbars and the calendar picker, and logs the ops console can
be told apart by.

### Changed

- **Session checks stay on the host.** The server's Supabase client uses `SUPABASE_INTERNAL_URL`,
  Kong on the Docker network, and falls back to the public URL where it is unset. The session cookie
  keeps the name the public URL gives it, and the Google sign-in, whose URL the browser follows,
  stays on the public client. (`docs/SECRETS.md`)
- **One session check per guarded navigation.** The `/user`, `/admin` and onboarding layouts check
  the session and the accepted terms in a single server call instead of two.
- **The console and its worker log with their own Seq keys**, which attach `Application = console`
  and `console-worker`. Terraform sets them as `SEQ_SERVICE_API_KEY`, a name `infisical run` does
  not overwrite. (`docs/OBSERVABILITY.md`)
- Every scrollbar is thin and shows only while the pointer or the focus is inside its container.
- The calendar's month and year pickers use the app's `Select` instead of the native one.

### Fixed

- The dashboard's career, traguardi and calendar cards appeared from nothing once their queries
  returned. Each now holds its place with a skeleton, and the route's skeleton draws them too.

## 3.4.0 — 2026-10-10

The release that links a student to their degree. The catalogue is now filled from the university's
public CINECA API, with every cohort's study plan, curricula, choice groups and official syllabi.
On top of it sits the first part of the CRM: onboarding to a course, the Carriera page with its
record and forecast, and the Calendario with appelli, personal events and tasks. The data jobs
behind the catalogue run from a separate ops console, deployed with Terraform.

### Added

- **Onboarding.** A three-step wizard at `/onboarding` links an account to a department, a course
  and an enrolment year, saved in `crm.enrollments`. Accounts made before the wizard are reached
  through a prompt on the dashboard. Avatars are generated server-side or uploaded as a photo through
  a one-shot signed URL. (#175, #176)
- **The catalogue follows the official one.** `catalog:diff` compares our data with the CINECA API in
  a read-only transaction. `catalog:sync` plans the field changes, writes them only with `--apply`,
  and plans again to prove nothing is left. It adds the plan classes we lacked (443 rows) and mirrors
  every cohort's study plan, curricula and choice groups from 2021 on. (#178–#183)
- **Official syllabi.** `catalog:syllabi` imports each class's syllabus from its latest offering that
  published one, and the class page shows it in a Programma tab. (#178)
- **The course page by cohort and curriculum.** It opens on the student's own cohort, groups the
  classes by the plan's choice groups, hides what the current offering dropped, and lists the plan's
  other activities (traineeships, final exams, entry checks) apart from the study catalogue.
  (#181, #186)
- **Carriera** — the career record, prefilled from the cohort's mandatory exams, with choice-group
  picks, free entries, exams taken at another university, averages, the graduation base, a forecast
  and a what-if. (#128)
- **Calendario** — exam sittings, personal events and tasks on one calendar, in Italian. A task is
  done or not done, on a day, with an optional time. Events and tasks take a colour. (#129, #199)
- **The dashboard** shows the career and the calendar, and opens an event or a task in place. (#200)
- **Traguardi**: more tiers on the existing metrics, and a Carriera category with its own silhouette
  on four metrics read from the CRM on demand: exams passed, CFU earned, honours earned and tasks
  done. Evaluation runs after a career exam is saved and after a task is ticked. A badge for
  declaring the course of study. (#176, #200)
- **The ops console** in `admin-console/`, a separate app at `admin.trivia-more.it`. It runs the
  catalogue and achievement jobs in a pg-boss worker, with dry runs, schedules that only simulate in
  production, a stop button and a report of every value a run changed. Cloudflare Access sits in
  front, and the console checks the Access token and the owner's Supabase account on every request.
  (`docs/OPS_CONSOLE.md`) (#188, #193–#195, #198, #202)
- **Terraform** in `infra/` for the console's two Coolify services, its DNS record and its Access
  application, with the state on R2. (#203)
- `scripts/db/migrations.ts` applies each pending migration in its own transaction and prints the
  statement that failed. `drizzle-kit migrate` runs them all in one and hides the error.

### Changed

- **Navigation.** The icon rail is replaced by an inset shell: a grouped sidebar, the page in a
  panel, and a header carrying the trail. Analytics, Traguardi and Segnalibri have their own rows,
  notifications sit in the header and the theme moves into the profile menu. (#148, #177)
- **Tables** keep each cell on one line, scroll sideways under a sticky header, and have resizable
  columns by default.
- Sheets open as an inset panel, and forms share one Italian date field.
- The enrolment points to its cohort's curriculum. The hand-written curriculum text is no longer
  read. (#128)
- Class codes have one spelling, without spaces. The class page normalises the code in the URL, so
  older links still resolve, and the lookup stops reading `_` as a wildcard.
- The repository is a pnpm workspace, with the console as its second package.
- Comment lines in `src/` and `scripts/` go from 3412 to 574, one line each. (#184, #185)

### Fixed

- A replayed flashcard session counted its active day again. It now counts once.
- Acknowledging an approved request twice counted it twice; the second call answers Conflict.
- The achievement backfill now removes rollup rows the history no longer justifies, so a rebuild
  converges.
- An `InsetCard` title takes the free width, and its actions wrap.

### Security

- Photos uploaded from the browser go to their own raster-only bucket. The signed upload URL used
  to land in the bucket that accepts SVG, so a client could store active content there.
- `anon` and `authenticated` hold no privilege on the `public` tables created after `0008`.

### Migrations

Forty-one, `0029`–`0069`, all applied to the production database. Two are destructive.

- `0029`–`0034` — the `crm` schema, enrolments, grants, the avatars bucket and the onboarding badge.
  `0033` recreates the `achievement_metric` enum instead of extending it, since a value added to an
  enum cannot be used in the same transaction.
- `0035`, `0037`–`0042` — the official catalogue fields, `is_teaching`, the study plans, curricula,
  choice groups and syllabi, with their triggers.
- **`0036_normalise_class_codes.sql` — destructive.** Rewrites the 90 class codes stored with spaces.
- `0043`–`0048`, `0064`–`0066` — the `ops` schema, pg-boss, schedules, the run report, job texts and
  the stop request.
- `0049`, `0050`, `0052`–`0060` — the career record, exam sittings, calendar events and tasks.
- **`0051_drop_enrollment_curriculum_text.sql` — destructive.** Drops `crm.enrollments.curriculum`,
  replaced by the link to the cohort's curriculum.
- `0061`–`0063` — the new tiers, the CRM metrics and the Carriera badges.
- `0067_advisor_lints.sql` — revokes from `anon` and `authenticated` the tables Supabase's default
  privileges granted them after `0008`, changes those defaults, and pins `search_path` on the six
  pg-boss functions. Not destructive.
- `0068_crm_indexes.sql` — a unique index on a career exam's plan row, so a repeated prefill cannot
  duplicate it, and indexes on three foreign keys. Fails if a record already holds a duplicate.
- `0069_avatar_uploads_bucket.sql` — the raster-only `avatar-uploads` bucket for photos; `avatars` now
  accepts only the SVGs the server generates. Not destructive.

**After the deploy:** from the console, each as a dry run first, run *Schede insegnamento*, which
moves the syllabi that had landed on another course's class, and then *Assegna i traguardi*, so the
new tiers and the Carriera badges reach the accounts that already qualify.

## 3.3.0 — 2026-09-19

Two things a student will notice, and a layer underneath the first of them. Traguardi arrive as a
catalogue kept in the database rather than in code, unlocked from four rollup tables written inside
the transaction that earned them. And a quiz now survives the tab that was closed on it: one attempt
may be open at a time, it is offered back instead of lost, and what was typed into it is kept in the
browser until it is submitted.

### Added

- **Traguardi** — 24 badges across seven categories at `/user/achievements`, each a medal whose
  silhouette follows its category and whose progress ramp shows the distance to the threshold.
  Up to three can be pinned onto a strip on the dashboard, which sits outside the loader and outside
  suspense, so an additive feature cannot take the dashboard down. (#132, #173)
- **The catalogue is data.** `achievements` holds the copy, the icon, the metric, the comparator and
  the threshold; `family` chains the tiers of one rule and `category` is the section the page groups
  it under. A new badge — or a new category — is an `INSERT` from the SQL console, with no deploy.
  (#132, #173)
- **The unlock engine**, evaluated after a completed quiz, a flashcard session and an approved
  request, each run once its own transaction has committed, so a failed evaluation costs an
  announcement rather than the thing that earned it. An unlock raises an `ACHIEVEMENT_UNLOCKED`
  notification. (#132, #173)
- **Four rollup tables** — `user_stats`, `user_section_stats`, `user_question_stats` and
  `user_day_activity` — written incrementally inside the event's transaction, with the raw history
  kept as the authority that proves them right. The fifteen metrics are read from the rollups
  instead of aggregated on demand. (#132, #173)
- **A runbook and three scripts** — `achievements:backfill` rebuilds every rollup from history,
  `achievements:reconcile` reports drift and exits non-zero on it, `achievements:replay` awards what
  a catalogue change left unawarded and is silent unless given `--notify`.
  (`docs/ACHIEVEMENTS.md`, the `achievements` skill) (#132, #173)
- **The unfinished quiz is offered back.** Only one attempt may be open at a time; the dashboard and
  the start dialogs show the open quiz with the two ways out of it, resume or delete, instead of
  letting a forgotten attempt lock the student out of starting another. (#169, #172)
- **The sitting survives a closed tab.** Answers, position and elapsed time go to one `localStorage`
  slot keyed by the attempt and are restored when that attempt is reopened. (#169, #172)
- **Abandoned attempts are reaped** past a 48-hour horizon measured on `last_seen_at`, lazily on
  starting a quiz and on reading the open-attempt banner, so the sweep needs no scheduler and does
  not wait for the start the stale attempt is blocking. Best-effort: a failed sweep never blocks a
  quiz. (#169, #172)
- **Charts**: a tick gauge, an arc and a bar — a threshold is a count, and reads better as marks than
  as a length. (#132)

### Changed

- **One open attempt per user is a database rule**, a unique partial index on the incomplete rows.
  The read gate alone let two concurrent starts through. (#169, #172)
- **The quiz timer counts elapsed rather than remaining**, which is the figure that can be persisted
  and resumed across sittings, and is what `timeSpent` reports. (#169, #172)
- `quiz_attempts` records `started_at` and `last_seen_at`; `cancelQuiz` drops its hand-rolled orphan
  count for the same `deleteOrphanQuizzes`, leaving one path for "drop the quiz nobody holds". (#169)
- The achievement queries moved out of `db/` and into the service, which is the only caller. (#132)

### Fixed

- **Elapsed time is measured on the wall clock.** Counting interval ticks dropped a partial second on
  every answer — the interval was recreated whenever `onTimeUp` changed identity — and a hidden tab
  is throttled to one tick a minute, so `timeSpent` under-reported and an exam countdown could be
  kept from ever firing. (#169)
- **A half-written quiz draft is refused.** A slot without its clock or position reached the page as
  `NaN`: no question rendered, and `timeSpent` failed validation, so the quiz could not be submitted
  at all and the attempt stayed open. (#169)
- **The reaper resolves its horizon in the database**, which is also what writes the timestamps;
  comparing against the app process clock let skew reap a live attempt. Reaped quiz ids are
  deduplicated and a failed sweep is logged with its error, so Seq keeps the SQLSTATE. (#169)
- The start dialogs are gated while the open-attempt check runs — the quiz dialog rendered nothing
  until it returned and its button looked dead, the exam dialog answered with a conflict toast
  instead of the banner. (#169)
- A disconnected request is no longer reported as a server error, and the maintenance page no longer
  rides on one. (`docs/OBSERVABILITY.md`)
- `border-color` utilities are inert under the global `*` rule in `globals.css`, so the medal's edge
  is drawn with a ring.
- **Accessibility**: the locked medal's glyph measured 2.02:1 in light and 2.94:1 in dark against its
  own silhouette — the state a fresh account sees on every medal — and now clears 1.4.11's 3:1, with
  the composite pairs added to the contrast gate. The summary's facts are a real description list.
- Each Storybook story gets its own query cache, so one story's fetch cannot answer another's.

### Migrations

Ten, `0019`–`0028`. One is destructive.

- `0019_add_attempt_started_at.sql` — `quiz_attempts.started_at` and a partial index on the open
  attempts. Not destructive.
- `0020_backfill_attempt_started_at.sql` — dates historical attempts from their completion minus
  `time_spent`, since the column's `now()` default would claim every one of them started today.
  Not destructive.
- **`0021_dedupe_open_attempts.sql` — destructive.** Deletes the superseded open attempts of any user
  who holds more than one, keeping the newest, along with the quizzes no attempt holds any more.
  Nothing enforced uniqueness before, and the next migration's index refuses to build over a
  duplicate.
- `0022_attempt_last_seen_at.sql` — `last_seen_at`, and the open-attempt index becomes unique.
  Not destructive.
- `0023_achievement_notification_type.sql` — `ACHIEVEMENT_UNLOCKED` on `notification_type`.
  Not destructive.
- `0024_add_achievements.sql` — the catalogue and award tables, the metric and comparator enums.
  Not destructive.
- `0025_achievement_catalogue.sql` — the v1 catalogue as reference data, re-runnable, leaving
  `is_active` alone so a badge retired from the console stays retired. Not destructive.
- `0026_achievement_shape.sql`, `0027_achievement_shapes_backfill.sql` — the silhouette per
  category. Not destructive.
- `0028_add_user_rollups.sql` — the four rollup tables. Not destructive.

**After migrating, and before the app is read:** run `achievements:backfill`, then `reconcile`, then
`replay`. Without the backfill every counter is zero and the whole catalogue renders locked; replay
before it awards nothing and reports a confident `0`. The order and the traps are in
`docs/ACHIEVEMENTS.md`.

## 3.2.0 — 2026-08-30

The restyle lands. One frame — `InsetCard` — replaces the surfaces five areas had hand-rolled, the
outcome screens are rebuilt around what a student actually needs after a run, and the analytics hub
gains detail pages and a window that lives in the URL.

### Added

- **`InsetCard`** — the muted frame around a card panel, previously hand-rolled in five places and now
  the surface for browse, the landing, the legal screens, about and contact, search states, the request
  detail, the admin detail panels, the settings and quiz question panels, the stat tiles and their
  skeletons, the data table and the score panels. (#127, #146, #148, #156)
- **The quiz results page, rebuilt.** The grade sits on the five bands with the distance to the next
  one; blank answers are counted apart from wrong ones, which under a penalty are not the same event;
  pace is read against the time limit in a simulation or the student's own average on the section;
  accuracy is split by difficulty; a penalised run shows where its points went. The question review
  moves onto `InsetCard` and opens filtered to what is left to go back to. (#157)
- **The attempt's run on its section** — every completed attempt on the same section in the same mode,
  so a result says whether it is going anywhere. The series stops at the attempt being viewed. (#157)
- **Flashcard results** on the same vocabulary: deck coverage instead of a grade, and the card list
  filtered to what was never turned over. (#157)
- **Starred attempts** — `quiz_attempts.is_favorite`, an optimistic star with an undo toast, and
  favourites as a filter on the history rather than a page of their own. (#147)
- **Analytics detail pages** for course, insegnamento and section on one shared view, with the window
  — period and mode — carried in the URL. (#147)
- **A segmented control**, for a filter whose two or three options are worth showing at once. (#157)
- **The quiz header names the run** — the section, or the class when it is an exam simulation. (#127)
- **Charts**: a scatter plot, donut variants and a frameless heatmap. (#127)

### Changed

- **`/user/progress` is now `/user/analytics`**, the old address redirecting. (#147)
- **One breadcrumb**, built on the `ui/breadcrumb` primitive: semantic markup, a dropdown for the
  collapsed middle, and labels cut at a character budget with the full name in a tooltip. (#127, #148)
- **The question is set apart from its answers.** Both were `prose-sm` and the options carried
  `border-2` against the question's single hairline, so the thing to read looked lighter than the
  things to pick. True/false options are sized as controls rather than as cards. (#157)
- **One table names the grades.** `GRADE_BANDS` carries the name and the mark; the parallel
  six-level `getGradeDescription` contradicted it and is gone. (#157)
- The analytics window and the home progress summary both open on the last year. (#147)
- Mastery exposes every ranked section rather than the two ends, and narrows by window and mode. (#147)
- Every chart goes through `ChartCard`. (#127)
- The browse path helpers moved to a client-safe module, so a breadcrumb can build the same routes a
  query does. (#157)

### Fixed

- **The session sliders cap at the limit the schemas enforce.** `startQuizFn` takes at most 100
  questions, but the number lived only inside the zod schema: a section with more than that — and an
  exam simulation, which draws from every section of a class, reaches it easily — let the slider ask
  for more, and the run died on a validation error the student could do nothing about.
- The breadcrumb tooltip appears only when the label is really clipped, measured rather than counted
  from a character budget in `ch`; its separator sits on the row's centre instead of the text baseline.
- A ratio with no data behind it renders as a gap, not as a zero. (#147)
- The inset panel is always positioned, so its texture cannot escape the panel.
- The toaster renders on our own tokens.

### Removed

- **Code nothing reaches**, found by sweeping every export in `src` for references across the repo:
  the client-side quiz scorer superseded when grading moved server-side, three helpers alive only in
  their own tests, a duplicate family of request submission schemas that nothing validated with, two
  unused query modules, and three admin hooks the course page bypasses by calling the endpoints itself.

### Migrations

- `0018_add_attempt_favorite.sql` — adds `quiz_attempts.is_favorite` and a partial index on the
  starred rows. Not destructive.

## 3.1.0 — 2026-08-25

The server-first rewrite, the progress hub, and the move off Vercel. Everything the app reads now
goes through Drizzle on a direct connection, and what it records about a study session survives the
content it was recorded against.

### Added

- **Progress hub at `/user/progress`** — a metric explorer (four metrics × study/exam split × four
  time windows), a per-course rollup tree, a mastery panel with per-difficulty accuracy and weak/strong
  sections, and a study-rhythm block with streaks, active days and time-of-day. Detail pages per course,
  insegnamento and section, plus the full attempt log at `/user/progress/history`. (#150, #159–#166, #168)
- **Immutable analytics snapshots** — `quiz_attempts.section_id`/`quiz_mode` and
  `answer_attempts.section_id`/`difficulty`/`question_type`/`is_correct` are frozen at submission, so
  deleting a question or a section no longer rewrites a student's history. Quizzes are graded
  server-side. (#159, #160)
- **Flashcard sessions** are recorded and feed the activity heatmap, which previously ignored them. (#161)
- **Structured logging to Seq** — a CLEF shipper, one canonical log line per request, database query
  timing with pool-saturation reporting, and browser errors proxied through `/api/log` so the ingestion
  key never reaches the bundle. (#91, `docs/OBSERVABILITY.md`)
- **One `DataTable`** on TanStack Table v9, with faceted and inline filters, an include/exclude operator
  encoded in the URL, and sorting and pagination in search params. Adopted by all 19 tables.
- **A chart catalogue** on Recharts 3, on the `--chart-*` ramp and its `-ink` text half.
- **Application-layer section access gate** (`src/lib/auth/checks.ts`), replacing the `can_access_section`
  RLS helper. (#89)
- **Two test tiers** — offline unit (`pnpm test`) and database-backed integration in a rolled-back
  transaction (`pnpm test:db`) — plus smoke scripts for every migrated read path and the quiz write
  paths. (#109)
- **Storybook** for every `ui/` primitive and shared component, including those behind a server function.

### Changed

- **Server-first architecture.** Data access is `createServerFn` → service → `db/`, on Drizzle over a
  persistent `pg` pool. supabase-js is now only auth and storage; the browser never queries the database.
  (#87, #88)
- **RLS no longer filters reads.** The app connects as a privileged role, so every narrowing a policy
  used to do is now an explicit where clause or an authorization call. (#89)
- **Secrets moved from the Infisical SDK to the CLI.** `loadSecrets()` ran on the first request and
  cached its promise, so an outage at that moment left a listening container serving 500s forever.
  `docker-entrypoint.sh` now exchanges machine-identity credentials for a short-lived token and execs
  through `infisical run`, failing the start instead. (#106)
- **The sitemap became a route** instead of a build-time snapshot, so it no longer goes stale on a
  catalog change and the build no longer reaches the database. (#106)
- **Hosting moved from Vercel to the VPS** — Coolify builds the Dockerfile and deploys on push to
  `prod`, behind Cloudflare, co-located with Postgres. (#106)
- **Restyle** — DM Sans with a display serif, the radius ladder at `1rem`, card texture, a single
  background band, and dark surfaces as a ladder rather than one colour. (#127, #145, `docs/DESIGN_DECISIONS.md`)
- **Leaving a quiz** routes through one confirmation wherever it happens, so an attempt is finished or
  cancelled rather than left open forever.

### Fixed

- Quiz results are scored from the stored verdict rather than re-graded against the question as it
  stands now, so editing a correct answer no longer rewrites past results.
- Completing a quiz whose section was deleted refuses and rolls back, instead of committing a score of 0.
- Daily study stats and mastery agree on what a scope means, which had exam simulations reading 0% accuracy.
- Chart bucket labels are built from their UTC day, and the tick gauge rounds its trig output — both
  were hydration mismatches for viewers outside the server's timezone.
- The attempt history filters on the insegnamento and on the viewer's calendar day, not on the course
  and the database's UTC date.
- Maintainers can no longer reach private sections. (`src/lib/admin/access.ts`)
- Grade colours map onto status tokens, fixing unreadable grades in dark mode. (#118)
- The 404 page is invoked on a nested miss, and the quiz and flashcard misses get the real one.
- A finished flashcard session is recorded once per session id, instead of once per replay of its URL.
- `legal_acceptances` records the Cloudflare client IP rather than the head of `X-Forwarded-For`.

### Removed

- The `progress` table — every figure it held is now derived from `quiz_attempts` and
  `answer_attempts`. (migration `0015`)
- Legacy RLS policies, helper functions and `*_detail` views. (#89)
- `answer_attempts.time_spent`, which was never written or read. (migration `0017`)
- The UniMore network graph. (#158)
- `@infisical/sdk` and `src/lib/secrets`. (#106)

### Security

- Transitional `anon`/`authenticated` grants revoked. (#89)
- PostgREST exposure closed by pointing it at an empty `api` schema. (#92)
- The `protect_profile_role` trigger dropped; role updates no longer error. (#115)

### Migrations

`0000`–`0017`, applied by hand to the production database on 2026-08-25. `0011` and `0014` are
backfills; `0015` and `0017` are destructive and were taken after a dump. Applying a migration is
never automated — see `CLAUDE.md`.
