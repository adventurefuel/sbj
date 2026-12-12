# Sum-Bourbon Joe — sbj

A static, no-build-step site: the landing page (`index.html`), Joe's price
checker (`bourbon.html`), the Wine/Bourbon Events page (`events.html`), the
watch page (`watch.html`), the story-submission form
(`tell-your-story.html`), and a gated admin panel (`admin.html`) — all
reading and writing directly to Supabase via `@supabase/supabase-js` in the
browser. No custom backend server; Supabase (Postgres + Auth) is the
backend, deployed on Render as a static site.

## Structure

- `index.html` — landing page. Hero, the four "what brought you here" cards
  (Tell Your Story / Watch / Bourbon Price Checker / What's Pouring
  Locally), the Proof Pack ticket tile, the "want to be on the show" steps, and the Tell Your Story CTA box.
- `episodes.html` + `episode-s4eN-*.html` + `hosts.html` + `robots.txt` + `sitemap.xml` — **search & AI-search pages.**
  Every full episode has its own page (YouTube embed, show notes, listen links, prev/next, follow buttons) with
  `PodcastEpisode` + `VideoObject` structured data; `episodes.html` lists them; `hosts.html` is "Meet the Hosts" with
  `Person` data and an FAQ (`FAQPage` data). The home page carries `PodcastSeries` data. All canonical/og tags use
  `https://sbjmacomb.com` (never the onrender.com address). **Credits (keep consistent everywhere):** Tarmale Daniel is the creator
  and a producer (with Marcel Brown) and co-hosts with Joe Russo; Adventure Fuel is the production company that facilitates
  production, publishing and marketing. This is stated on `hosts.html` and in every page's `PodcastSeries`/`Person` JSON-LD. **To add an episode:** copy the newest `episode-s4e*.html`,
  change the file name, title/description/canonical/og tags, the JSON-LD block (name, dates, duration as ISO like PT23M13S,
  YouTube id, thumbnail), the embed id, and the show notes; add its card at the top of `episodes.html` and the home
  page's "The Show" section (keep three), and add its URL to `sitemap.xml`.
- `blog.html` + `blog-*.html` — **The SBJ Blog** (menu label "Blog"). `blog.html`
  lists posts as cards; each post is its own page. First post:
  `blog-womans-perspective.html` (Marci DuBay, "A Woman's Perspective on
  Sum-Bourbon Joe"); second post: `blog-show-some-love-macomb-mall.html` (Marci,
  "Show Some Love: Local Shop #1", Macomb Mall / Dragonfly Clayworks). Each post has a share bar at the top and a share panel at
  the bottom (Share sheet on phones, Facebook, X, LinkedIn, Email, Copy link),
  wired by `assets/blog.js`. Shared links always use the post's canonical
  `sbjmacomb.com` address plus `utm_source=<network>&utm_medium=share&utm_campaign=blog`,
  and each click fires a `share` event (GA4 `share`, Meta custom `Share`).
  Link-preview tags (og/twitter) and a BlogPosting JSON-LD block are in each
  post's head; the 1200x630 preview card lives in `assets/blog/`. Photos come
  from `assets/collage/`. **To add a post:** copy `blog-womans-perspective.html`
  to `blog-<short-name>.html`, change the title/description/canonical/og tags,
  the `data-slug`/`data-title` on both `.share-row`s, the byline and the body,
  add a share card image, then copy the card in `blog.html` above the existing
  one. Blog styles are the "Blog" section at the end of `assets/styles.css`.
- `holiday-recipes.html` — **The Holiday Pour** (menu label "Recipes"). Ten
  festive bourbon cocktails with photos, ingredients, steps and serve notes,
  built from the SBJ Holiday Pour PDF. Warm Christmas look (string lights,
  falling snow, Playfair Display) is scoped to `body.page-holiday` in the
  page's own `<style>`; snow respects reduced-motion settings. Photos are in
  `assets/holiday/` (960x640 JPEGs, AI-generated, disclosed on the page);
  share image is `assets/holiday-share.jpg`. To edit a drink, change its
  `<article class="drink" id="drink-N">` block.
- `bourbon.html` — **Sum-Bourbon Joe Price Check**. *Hidden:* no longer in the
  menu, footer or home page, and marked `noindex` so search engines skip it.
  It still works at its direct address and the admin Price Check Log is
  unchanged. To bring it back, restore the `Bourbon` nav/footer links and the
  home-page card. Type a bottle name, Joe
  looks it up against his seeded price sheet and shows the known
  MSRP/secondary range, you log what you paid, and it computes a verdict in
  Joe's voice ("Joe says: Score" / "Fair Play" / "Overpaid" / "Ouch" /
  "Logged") that's added to the public "Joe's Verdicts" feed. Uses its own
  comic-badge theme (`assets/bourbon-badge.css`, loaded only on this page) —
  mustard gold / brick red / warm brown, black-outline badge cards and
  buttons, Luckiest Guy display type, Baloo 2 body type — layered on top of
  the shared dark styles without touching them.
- `events.html` — **Wine/Bourbon Events** ("What's Pouring Locally?"). Reads
  events from Supabase; launches empty with a friendly placeholder until
  real events are added. (Was `detroit.html` — `_redirects` forwards the
  old path.)
- `watch.html` — Subscribe call-to-action (centered, emphasized) plus Joe's
  videos. The "Now Playing" player is the channel's uploads playlist, so it
  always starts with the newest upload on its own. The "Recent Episodes" grid
  below it is a fixed list of video IDs, titles and durations written
  directly in the page (`class="ep-card"` blocks): it does NOT update itself,
  so refresh it when new episodes drop. Clicking a card plays it in the main
  player. Channel: `https://www.youtube.com/@SumbourbonJoe`.
- `tell-your-story.html` — the "want to be on the show" submission form
  (name, email, optional phone, story). After sending, the guest sees a
  thank-you panel explaining what happens next.
- `sponsor-kit.html` — **Sponsors page** ("Pull Up A Chair" sponsor kit), the
  one page behind the menu's Sponsors link. Built from the SBJ Sponsor Media
  Kit PDF: the four packages with prices (Episode Sponsor $100 / episode,
  Macomb Minute $250 / month, Hometown Founding $400 / month, Event /
  Spotlight $300 one-time), the Macomb Minute segment, the clip formats, and
  the **sponsor inquiry form** at the bottom (`#inquiry`). Form entries are
  saved to `sbj_sponsor_inquiries` (hidden honeypot field drops bots) and show
  a thank-you panel; track them on the **Sponsor Inquiries** card in
  `/admin.html`. The prices are written directly in the HTML, and the
  downloadable PDF is `assets/sponsor-media-kit.pdf` (replace it to update).
- `sponsors.html` — only a forwarder to `sponsor-kit.html` (plus `_redirects`
  rules), so old links and shares keep working.
- `guest-questionnaire.html` — private questionnaire page. Reached only
  through a per-guest link (`?t=<token>`) that an admin sends from the
  Guest Pipeline; answers are saved through the `sbj_submit_questionnaire`
  function. After submitting, the guest sees the booking link **only if an
  approver (Marci) has approved them**; otherwise they are told Marci will review
  and email them.
- `admin.html` — sign-in gated tool for managing the price sheet, events,
  the guest pipeline, and viewing the price-check log.
- `assets/styles.css` — shared design tokens (Ink/near-black background,
  Gold/Rust accents, Anton + Archivo + JetBrains Mono — same font family
  convention as the 4DRIP Design Guide).
- `assets/supabase-client.js` — Supabase client + socials helpers (the
  old WhatsApp link helper is still in there but no longer used on public pages). **Only holds the public anon key** — safe to expose in client
  code; every write is enforced server-side by Postgres Row Level Security.
- `assets/site.js` — shared nav/footer behavior (mobile menu with open/close
  icon, Escape and tap-a-link to close; socials, year). The menu collapses into the
  hamburger below 1040px so the labels never wrap. The
  big full-width phone menu is styled in `assets/styles.css` (`mobile-open`).
- `assets/bourbon.js` — price-checker logic.
- `assets/bourbon-badge.css` — page-scoped badge theme for `bourbon.html`
  only (everything nested under `body.page-bourbon`).
- `assets/collage/` — the photo tiles (small, compressed JPEGs) behind the home-page hero. The wall is the `.hero-collage` block in `index.html`, styled in `assets/styles.css` (tilted grid, low opacity). Swap a photo by replacing its file, keeping the 420x315 size.
- `assets/share-preview.jpg` — the 1200x630 image shown when a page link is
  shared (iMessage, WhatsApp, Facebook, LinkedIn, X, Slack). Every public page
  has a `share-preview` block of Open Graph / Twitter tags in its `<head>`.
  The tags use the full address `https://sbjmacomb.com`; if the site
  moves to its own domain, find-and-replace that address in the HTML files.
  Link apps cache previews, so after changing the image or text, refresh a
  link with Facebook's Sharing Debugger or LinkedIn's Post Inspector.
- `assets/dashboard.js` + `assets/dashboard.css` — the **Audience Dashboard**
  card at the top of `/admin.html` (admin only): website visits first, then a
  big YouTube subscribers-toward-2,000 card (goal set in `GOALS` at the top of
  `dashboard.js`), growth line, new subscribers per day/week/month, and a log
  of recent entries, all filtered by the Timeframe dropdown. The YouTube number
  updates itself (see "Automatic YouTube subscriber count"); **Log YouTube by
  hand** is only a fallback. Facebook and Instagram are not tracked. Charts
  are plain SVG; no outside libraries.
- `assets/analytics.js` — lightweight, self-hosted pageview tracker. Loaded
  on every public page (not `admin.html`); logs one row per page load to
  `sbj_page_views`. Viewable on the **Site Analytics** card at the top of
  `/admin.html`.

## Supabase project

This site shares the **`ADventure Fuel's Project`** Supabase project
(`cjixvpcoivfipmgmvomi`, org "ADventure Fuel", region us-west-2) rather than
getting its own — the org was already at its 2-project free-tier limit
(4DRIP + the internal command center). Every SBJ table is prefixed `sbj_`
and has its own Row Level Security policies, so SBJ code can only ever
touch `sbj_*` rows. If SBJ later needs true isolation, pause/upgrade one of
the other two projects and create a dedicated one, then point
`assets/supabase-client.js` at it and re-run the schema below.

- URL: `https://cjixvpcoivfipmgmvomi.supabase.co`
- Anon key: baked into `assets/supabase-client.js` (already done).

Schema (see migrations `init_sbj_schema` and `seed_sbj_price_sheet` in the
Supabase dashboard for the exact SQL):

- `public.sbj_admins` — allowlist of `auth.users.id` who may manage SBJ
  content. See "Admin users" below.
- `public.sbj_price_sheet` — bottle_name, msrp, secondary_low/high, notes.
  Public read; admin-only write. Seeded with the bottles from Joe's logo,
  since expanded with real Michigan Liquor Control Commission minimum
  shelf prices for several bottles (see `notes` per row — sourced via
  liquorli.st, which mirrors the official MLCC Price Book).
- `public.sbj_price_checks` — the public "Joe's Verdicts" log. Public read
  and insert (with basic sanity checks); admin-only delete.
- `public.sbj_events` — "What's Pouring Locally" events. Public read;
  admin-only write. An event can have one date or several — `dates` is a
  jsonb array of `{date, time}`, used for a repeating listing (e.g. a
  standing weekly pour) instead of one row per occurrence. The legacy
  single `event_date`/`event_time` columns stay for older rows; the app
  falls back to them when `dates` is empty.
- `public.sbj_story_submissions` — "Tell Your Story" entries. Public
  insert only (shape-checked: must arrive as status `new` with no pipeline
  fields set); admin-only read/update (so submissions aren't publicly
  browsable). Pipeline columns: `status` (new, reviewing, invited,
  scheduled, recorded, passed), `notes`, `last_contacted_at`, `q_token`,
  `q_sent_at`, `q_submitted_at`, `q_answers`, plus `notified_at` /
  `confirmation_sent_at` used by the email function.
- `public.sbj_sponsor_inquiries` — Sponsors page form entries. Public insert
  only (shape-checked, must arrive as status `new`); admin-only read/update.
  Statuses: new, contacted, in_talks, sponsor, passed. A trigger calls the
  same `sbj-notify` edge function (with `kind: "sponsor"`) to email the team.
- `public.sbj_settings` — key/value settings for the guest workflow:
  `booking_url` (public, shown to guests), `team_emails` and `from_email`
  (private). Edited in **Guest Workflow Settings** on `/admin.html`.
- `sbj_get_questionnaire(token)` / `sbj_submit_questionnaire(...)` —
  SECURITY DEFINER functions that let a guest with a valid token (and only
  after the team has sent it) read their first name and submit answers once.
- `public.sbj_audience_snapshots` — one row per date + platform with that
  day's follower count (only `youtube` is used now). Admin-only read/write.
- `public.sbj_daily_visits` — one row per day with total page views, filled
  by `sbj_rollup_visits()` (admin-only, run each time the dashboard loads and
  before "Clear Log"), so visit history survives clearing the raw log.
- `public.sbj_page_views` — one row per page load (page, path, referring
  hostname, coarse device type, timestamp). Public insert (shape-checked,
  no free text); admin-only read/delete — the raw log isn't publicly
  browsable, only the aggregated counts shown on `/admin.html`.

## Automatic YouTube subscriber count

The **Audience Dashboard** pulls the YouTube subscriber count by itself, using
the official YouTube Data API through the `sbj-audience-sync` edge function.
It runs the first time an admin opens the dashboard each day (if today's
YouTube number isn't saved yet), or any time from **Sync YouTube now**.
Facebook and Instagram are intentionally not tracked.

One-time setup (done by the account owner; never paste the key in chat or code):

1. Google Cloud Console: create a project (or use an existing one), then
   **APIs & Services > Library > YouTube Data API v3 > Enable**.
2. **APIs & Services > Credentials > Create credentials > API key**. Under
   "API restrictions" limit it to **YouTube Data API v3**.
3. In Supabase, add the key as the edge function secret `YOUTUBE_API_KEY`
   (Edge Functions > Secrets). Optional: `YOUTUBE_CHANNEL_ID` (defaults to
   UC0X1ZPXuBwicXtndB7G1SgQ).

Notes: YouTube rounds public subscriber counts above 1,000 to three
significant digits, so the number can be slightly off the exact figure in
YouTube Studio. The function only answers a signed-in SBJ admin (or a request
with the optional `SBJ_SYNC_KEY` secret in an `x-sync-key` header, kept for a
future scheduler). It does not run when nobody opens the dashboard.

## Guest workflow

1. A guest submits the form. A database trigger calls the `sbj-notify`
   edge function, which emails the team (`team_emails`) and sends the guest
   a confirmation (needs the email setup below; otherwise it quietly does
   nothing and the submission still lands in the pipeline).
2. **Approval gate:** nobody gets the booking link until an approver (Marci)
   clicks **Approve for booking** on the guest's card. Until then the guest shows a
   "Needs approval" badge (and a "needs approval" tab), **Invite to record** is
   disabled, and the questionnaire page does not reveal the link. The rule is
   enforced in the database: the `booking_url` setting is private, only
   `sbj_get_questionnaire` hands it out (for approved guests), and a trigger lets
   only people listed in `sbj_approvers` set or clear `approved_at`. To add or
   change an approver, insert/delete a row in `sbj_approvers` (admin id + label)
   from the Supabase SQL editor. A booking link that was already emailed to a
   guest cannot be revoked.
   Then, in **Guest Pipeline** on `/admin.html`, open the guest, read the story,
   and either **Send questionnaire** (opens an editable message with their
   private link; send by email, WhatsApp, or copy) or **Invite to record**
   (same, with the booking link). Statuses, notes, and last-contacted date
   are tracked there.
3. When the guest submits the questionnaire their answers appear on their
   card with a "Questionnaire in" badge.

Email setup (one time, done by the account owner):

- Create a Resend account, verify a sending domain, and create an API key.
- In Supabase, add the key as the edge function secret `RESEND_API_KEY`.
- In **Guest Workflow Settings**, fill in the send-from address (on the
  verified domain), the team alert emails, and the booking link.

## Admin users

Admin sign-in is Supabase Auth: each person's **email is their username**
and they choose their own password (stored hashed by Supabase — there is
no list of passwords anywhere, and none can be stored in a static site).
A brand-new account has **no access** until an existing admin approves it:

1. The new person opens `/admin.html`, clicks **Create an account**, and
   signs up with their email + a password (Supabase may send a
   confirmation email — click it, then sign in).
2. They land on "Account Pending Approval". That automatically files an
   access request (`sbj_access_requests`).
3. An existing admin opens `/admin.html` → **Admin Users** → **Access
   Requests** and clicks **Approve** (or **Dismiss**). Admins can also
   **Remove** other admins from **Current Admins** (never themselves).
4. The new admin refreshes `/admin.html` — the management tools unlock.

**Bootstrapping the very first admin** (only needed on a fresh project —
`tarmale.daniel@gmail.com` is already one): sign up as above, then run
this once in the Supabase SQL editor:

```sql
insert into public.sbj_admins (id, email)
select id, email from auth.users where email = 'the-persons-email@example.com';
```

`public.sbj_access_requests` — one row per person waiting for approval
(own-row insert only; admin-only read/delete). Policies on `sbj_admins`
use the `sbj_is_admin()` helper function so they don't recurse.

## Local development

No build step. Any static file server works:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/index.html`.

## Deployment (Render)

Deployed as a Render **Static Site** from this GitHub repo
(`adventurefuel/sbj`), publish directory `.` (repo root), no build command
— plain HTML/CSS/JS. `_redirects` sends unmatched paths to `index.html`.

## Header button and messaging

The gold header button on every public page is **Join the Proof Pack** (shortened to "Join the Pack" on phones). On the homepage it scrolls to the Proof Pack tile; everywhere else it opens `proof-pack.html`. The old WhatsApp buttons were replaced: "message Joe" links now open Messenger (`m.me/sumbourbonjoe`, which resolves to the SBJ Facebook Page), and the homepage CTA box points to Tell Your Story. Menu labels: Home, Watch, Recipes, Events, Your Story, Sponsors.

Render does not read `_redirects`, so it has no effect on the live site (the file is kept for reference). Old addresses (`sponsors.html`, `detroit.html`) are small forwarding pages instead. For a clean short link like `/proof-pack`, add a Rewrite in the Render dashboard (source `/proof-pack`, destination `/proof-pack.html`).

## Socials

Instagram and Facebook are live (`instagram.com/sumbourbonjoe`,
`facebook.com/sumbourbonjoe`). TikTok is set to `#` in
`assets/supabase-client.js` (`SOCIALS.tiktok`) until there's a handle —
update it there once one exists.

## Tracking and alerts

**Tags (installed on every public page, never on admin):** `assets/tracking.js` loads Google Analytics 4 (`G-8LEQ5MR5RJ`) and the Meta Pixel (`2749134455489442`). To turn one off, set its ID to `""` at the top of that file. Events sent: page views (both), `generate_lead` / Meta `Lead` on a sponsor inquiry, GA `generate_lead` / Meta `Contact` on a guest story, and a `youtube_click` / Meta `YouTubeClick` whenever someone clicks a link to the YouTube channel. The built-in pageview counter (`analytics.js`) stays cookieless and separate.

**Ownership:** both assets belong to SBJ-owned accounts (Meta Business portfolio and Google account), with Adventure Fuel added as admin partner. If the agency relationship changes, SBJ keeps the data.

**UTM rule.** Tag every link you post (bio, captions, newsletters, ads) with all three of these, lowercase, hyphens for spaces:

| Field | What it means | Examples |
|---|---|---|
| `utm_source` | where the link lives | `instagram`, `facebook`, `youtube`, `newsletter`, `qr` |
| `utm_medium` | type of placement | `bio`, `post`, `story`, `paid`, `email`, `print` |
| `utm_campaign` | the push it belongs to | `holiday-pour`, `pull-up-a-chair`, `macomb-minute` |

Optional: `utm_content` (which version, e.g. `reel-1`). Example: `https://sbjmacomb.com/sponsor-kit.html?utm_source=instagram&utm_medium=bio&utm_campaign=pull-up-a-chair`

The site remembers the most recent UTM tags for 30 days (browser storage), saves them on each sponsor inquiry (shown as "Came from" in admin and in the alert email), and records source/medium/campaign on pageviews. Untagged visits show as direct.

**Sponsor inquiry alerts (Gmail):** a database trigger calls the `sbj-notify` edge function, which emails everyone in `sbj_settings.team_emails` from the Gmail address in `sbj_settings.from_email` (currently talktoadventurefuel@gmail.com). It sends over Gmail SMTP (port 465) and needs one Supabase secret, `GMAIL_APP_PASSWORD`: sign in to that Gmail account, turn on 2-Step Verification, then Google Account > Security > App passwords > create one named "SBJ site" (16 letters). Guest-story confirmations and Proof Pack welcome emails use the same sender. The function still works with a `RESEND_API_KEY` instead if the site later moves to a verified domain. Without either secret it quietly sends nothing.

## Proof Pack (The Pour Sheet)

The loyalty sign-up: a ticket-style tile on the homepage (right under the hero) and a standalone page at `/proof-pack` (`proof-pack.html`). Both use `assets/proofpack.js`, which saves first name + email (plus any UTM tags and the page it came from) to the `sbj_proof_pack` table. Public can insert only; admins read and edit. A repeat email is silently treated as success so the form can't be used to see who is already on the list, and a hidden honeypot field catches bots.

Each new row fires a database trigger that calls `sbj-notify` with `kind: "proof_pack"`, which sends the welcome email from the SBJ Gmail (subject: "You're in the Proof Pack. First pour's on us.", opening line: "This right here is your backstage pass..."). It sends once per sign-up (`welcomed_at`) and stops at 40 welcome emails per hour so the form can't be abused to spam other people. The email body lives in `proofPackWelcome()` in the edge function.

Admin has a Proof Pack panel: active / new-this-week / unsubscribed counts, the latest 100 sign-ups with a one-click Unsubscribe, and Download CSV for the full list. Unsubscribe requests come in as replies to the welcome email; mark them in that panel. Before sending Pour Sheet blasts to the list from an email tool, add an unsubscribe link and a mailing address to the footer (CAN-SPAM).
