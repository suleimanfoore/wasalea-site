# Product screenshots

## Rule for this folder

**Open every image and read it before staging or deploying it.** Not the
script that produced it, not the message that delivered it: the image.

Files arrive in this folder from outside this session, and this folder is
both the repository and the deploy directory, so anything dropped here is
published twice over. Stage screenshots **by name**, never with
`git add -A`.

Check the whole frame, including sidebars, footers and counters, not just
the main panel. A placeholder frame costs nothing; the alternative cannot
be undone once it is public.

**Six of the eight slots are filled.** The two still open:

- `restore-points.png` - the Cloud backups card needs S3 credentials, which the
  demo instance deliberately has none of so it cannot touch real customer data.
- `tablet.png` - the Android companion, scoped out of this round.

Both still render as dashed "Screenshot to come" placeholders on the page.

The six in place were captured from a demonstration database: invented
super-agents (WESTLANDS HUB, KAREN AGENTS, THIKA ROAD) and invented agents.
No real customer name, figure or date appears in any of them.

To fill a remaining slot, drop the capture into `public/assets/shots/` and point `public/index.html` at it.

Each slot in the page is currently a dashed placeholder that says
"Screenshot to come". To fill one, replace its inner `<div class="shot-frame
shot-pending" ...>...</div>` with:

    <div class="shot-frame">
      <img src="/assets/shots/<file>.png" alt="<what the screen shows>" width="1600" height="1000" loading="lazy">
    </div>

Expected files, matching the slots in order:

| File                  | Screen                                  |
|-----------------------|-----------------------------------------|
| dashboard.png         | Main desktop dashboard (also the hero)  |
| outstanding.png       | Outstanding agent balances              |
| daily.png             | Daily deployments and collections       |
| statement.png         | Individual agent statement / history    |
| executive-summary.png | Executive summary report                |
| accounts.png          | Account balances and transfers          |
| restore-points.png    | Backup history and restore points       |
| tablet.png            | Android tablet dashboard                |

Capture at a generous window size, PNG, and crop to the application window.
The desktop slots are styled 16:10 and the tablet slot 4:3; anything close
will sit correctly since the frame scales the image.

**Before publishing any screenshot, check it for real customer names, real
phone numbers and real balances.** Use demonstration data, or blur what
should not be public. Once it is on the site it is on the internet.

## DegDeg Agent Monitor shots

Five files, captured 24 Dec 2026 against synthetic data:

| file | screen |
|---|---|
| `degdeg-overview.png` | Network Overview — the hero shot |
| `degdeg-last24h.png` | Last 24 Hours — best and worst performers, commission |
| `degdeg-agents.png` | Agent Network — the full agent list |
| `degdeg-agent-detail.png` | One agent expanded, with a flagged alert |
| `degdeg-suspicious.png` | The five fraud rules, 97 open findings |

No real customer name, till, phone, counterparty or figure appears in any of
them. The footer reads **201 agents · 10,811 txns**; the live network is 245 and
14,113, so the counts are jittered too and disclose nothing about the real
business.

### How they were made, and why it is not "invented from scratch"

`app_data_bundle.json` has fourteen top-level collections and the dashboard
reads fields across all of them. A bundle written as fiction misses fields, and
missed fields render as empty panels or the literal word `undefined` — a
screenshot that silently misrepresents the product, which is worse on a sales
page than one that is merely ugly.

So the bundle is the real one with **every value replaced** through consistent
maps: hubs renamed, tills renumbered at the same digit length, businesses,
phones and counterparties invented from fixed word lists, receipts regenerated,
every figure multiplied by a per-agent factor, then a random slice of agents and
transactions dropped with all their dependent rows and the aggregates
recomputed. The generator scans its own output for every real value it set out
to remove and refuses to write if any survived.

That method is checkable field by field, which is the property that matters. It
also caught a real bug: the agent detail card read `a.flag_type` and `a.details`
when the pipeline writes `type` and `detail`, so any flagged agent displayed
`undefined`. Fixed in DegDeg 1.0.47.

### If these ever need regenerating

The generator and the demo bundle live in a Claude session scratchpad, which is
cleared on reboot. They are **not** durable. Anyone redoing this starts over.

One trap worth knowing. The app resolves its bundle through `desktop\bundle.cfg`
**before** the `BUNDLE_PATH` environment variable, and the repo's own
`bundle.cfg` points at the live book. Setting the environment variable alone
loads real customer data while looking like it worked. Run the app from an
isolated copy with its own `bundle.cfg`, and confirm what the API actually
serves before capturing anything.

### A note on names

The invented names are plausible Kenyan names, because that is the whole point
of them. "Looks like real data" therefore cannot distinguish a synthetic
screenshot from a real one, and reasoning from plausibility will reach the wrong
answer. The check that works is the one at the top of this file, plus grepping a
suspect string against `degdeg_analytics_data/` in the mpesa-agent-automation
repo. An earlier set was taken down on the plausibility reasoning and the strings
turned out to appear nowhere in the live data.

## Agent Monitor web viewer shots

Six files, captured 26 Dec 2026 against synthetic data:

| file | screen |
|---|---|
| `web-dashboard.png` | Overview as an admin — KPI tiles, float movement, transaction mix, busiest tills |
| `web-agents.png` | Agents list — 168 tills, filters, commission with an as-of date |
| `web-agent-detail.png` | One agent — balances, two charts, a reconciling transaction ledger |
| `web-alerts.png` | Open findings — 14 across 3 super agents |
| `web-admin.png` | Access — who sees which super agents |
| `web-member-scope.png` | The same Overview as a restricted member, for contrast |

Organisation "Acacia Retail Group", 168 tills across THIKA ROAD, WESTLANDS HUB
and KAREN AGENTS, invented business names, masked phone numbers, generated
receipt numbers. No real customer identifier appears in any of them.

### How these differ from the desktop set

The desktop shots take the real bundle and replace every value in it. These
start from nothing true at all: a seeded generator in the MABI repo
(`demo/synthetic.js`) writes a bundle in the real schema, and the actual
application serves it — same routes, same templates, same chart code, same
authorization checks. Nothing was stubbed at the view layer, so these are
photographs of the real product pointed at invented data.

The leak check was programmatic as well as visual: the rendered HTML of all
seven pages was grepped for the customer's business name, tenant id, every
super-agent spelling, the bucket name and the live hostnames, with no hits.

### Captioning

`web-alerts.png` is the product's **Alerts** page. The session that owns that
code asked that it be captioned as alerts or findings and nothing stronger —
it surfaces findings the pipeline has already computed. The desktop app's
`degdeg-suspicious.png` is the fraud-rule screen proper. The two look similar
and some rules overlap, so a caption written for one will overclaim if it is
reused for the other.

### Branding, and the one gap left

The six above were recaptured on 26 Dec, after the rename shipped, and they
match the live site: the wordmark reads **Agent Monitor** over **Wasalea**, a
Sign out button sits in the top bar, and the served HTML has no occurrence of
MABI or DegDeg. The data is unchanged - same seed, same figures - so only the
branding and that button differ from the set captured the day before.

**Clerk's hosted sign-in page** at accounts.wasalea.com carries the name
separately, as a dashboard setting rather than anything in the repository, and
it has been changed too - its environment endpoint reports an application name
of "Agent Monitor". Nothing public still shows the old name.

A sign-in screen is the one shot not worth taking yet, for a different reason:
Clerk's logo and favicon fields are still empty, so the card would show the
right name above a blank space where the mark belongs. Those are a manual
upload in the Clerk dashboard.

### Two smaller things, both deliberate

**The footer no longer credits DegDeg Agent Monitor.** It now reads "Read-only
view of the data collected from your M-PESA portals." With the desktop app and
the web viewer both called Agent Monitor, the old credit read as a second
product. It is one line to put back if the two should be presented as a family.

**The Access banner names Clerk** as the identity provider, which tells a
visitor which auth vendor the product uses. Left as captured; crop it if that
matters.

## The sign-in card

`web-sign-in.png` - Clerk's hosted sign-in page at accounts.wasalea.com, the
first thing a customer sees. The mark, "Sign in to Agent Monitor", Continue
with Google, an empty email field, the Continue button, and Clerk's "Secured
by" badge. Captured signed out in an isolated browser: no account, no email,
no organisation, no placeholder standing in for real data.

**It is 586x601, where the other six are 3200px wide.** Cloudflare's bot
protection fronts that hostname, so the headless-Chrome path that produced
everything else returns a security-verification page instead of the card. This
one had to come from a real browser and is cropped from a JPEG. It is fine at
the size a page would draw a sign-in card and will not survive being blown up,
so give it a narrower slot than the dashboards rather than a full-width one.

**The purple Continue button is Clerk's default (#6c47ff), and it stays.**
That is a decision, not an oversight: it is what a visitor actually sees when
they sign in, so the screenshot is accurate. Do not "correct" it to the app's
blue, and do not recapture this file to match the dashboards.

The "Secured by Clerk" badge names the identity provider, as the Access page
banner does. Same consideration, same answer: left as captured.

### A second reason to open the image

The first attempt at this file produced a 2400x1560 PNG of Cloudflare's
"Performing security verification" page, saved under this same filename. Right
format, plausible size, larger than the real capture - it would have passed any
check that did not involve looking at it. It was caught by opening it, deleted,
and never reached this repository.
