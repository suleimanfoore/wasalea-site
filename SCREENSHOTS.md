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
