# Data Retention and Privacy

Rational Health is designed so that **your health data lives on your device**. Calculated
metrics, scan results, advisor chats and lesson progress are stored in your browser and are
not stored in our account database as health records. To produce a reply or a scan result,
your messages, your current metrics snapshot, or a scan photo are sent to our backend (and,
for scans, to the reading service) for that request. What our servers *keep* is what runs
your account and the Advisor: your user ID, email, plan, aggregated usage, and operational
tool traces — which, for debugging and observability, may include tool inputs and results.

This page explains the mixture behind that promise: two browser storage technologies with
different jobs, the small set of things that legitimately live server-side, and precisely
what crosses the network to get an answer.

## The three places data can live

| Where | What goes there | Examples |
|---|---|---|
| **IndexedDB** (in your browser) | Larger, structured records that need histories and lists | Advisor chat threads; scan history versions (extracted metrics + date + basic file details) |
| **Local Storage** (in your browser) | Small, simple values read and written often | Your calculated-metrics snapshot; small preferences such as reminder settings and interface choices |
| **Our servers** (Supabase) | Account operation only — no health records stored | User ID, email, plan, usage allowance and dated usage totals (plus debugging tool traces) |

A third browser store, session storage, is used only for transient per-tab flags (for example,
"don't warm up the advisor twice in one visit") and holds nothing personal.

On-device stores never sync anywhere as stored records. What does cross the network, per
request, is: a scan photo (read once, then discarded by the server), the chat messages and
your current metrics snapshot needed to produce a reply (not stored as chat history or a
metrics profile in the account database, though operational tool traces may be retained for
debugging), and your session token (proving who you are). Scan results also flow back into
your on-device metrics snapshot, which is how the Advisor sees your latest numbers in later
chats — still without syncing them anywhere.

## Why two browser stores?

IndexedDB and Local Storage are both "storage in the browser", but they suit different data:

- **IndexedDB** is a proper little database inside the browser: structured records, many of
  them, that can be listed, completed and deleted individually. Chat threads (one record per
  conversation) and scan histories (one version per scan, newest first) are exactly that
  shape — and they can grow large, which IndexedDB handles comfortably while Local Storage
  would choke.
- **Local Storage** is a simple key-value drawer for small values: your latest calculated
  metrics (so calculators and the Advisor share one picture of you), reminder preferences,
  whether the chat sidebar is collapsed. It is synchronous and instant, which suits tiny,
  frequently-read settings.

Splitting by shape rather than forcing everything into one store keeps both fast and keeps
the sensitive, bulky records (chats, scans) in the store designed for record-level control —
including deleting them thread-by-thread or version-by-version from the app.

## Lifecycle: validation, cleanup, deletion

On-device data is treated as *untrusted input* by the app itself:

- **Validated on read.** Stored records are checked when loaded; anything malformed (corrupt,
  hand-edited, or left over from an older format) is dropped instead of crashing the page or
  feeding nonsense to a chart.
- **Upgraded deliberately.** When storage formats changed historically — chats once lived in
  Local Storage before moving to IndexedDB — the upgrade path removes the old copy, so stale
  health data does not linger in two places.
- **Deletable by you.** Chat threads can be deleted individually; scan histories can be
  cleared. Clearing browser site data removes everything at once, as with any website.
- **Graceful when unavailable.** In a private-browsing window or over quota, storage writes
  may fail. The app detects this and keeps working in memory for the session — a scan still
  returns its result, a chat still works — rather than breaking.

## The honest boundary

Browser storage is protected by your device and browser profile — the same protection as
anything else a website keeps locally — not by app-level encryption. Anyone with unlocked
access to your browser profile can read it, which is why the strongest protections are the
structural ones: scan photos are not kept after reading, chats and metrics are not stored as
records in the account database, and the server never becomes a honeypot of health records
in the first place. The exceptions to be aware of are operational: messages, metrics
snapshots and scan images are transmitted to process each request, and debugging tool traces
may retain tool inputs and results.

## See also

- [About the Project](About-the-Project) — the privacy promise in product terms
- [Report Scanning Functionality](Report-Scanning-Functionality) — why the scan photo itself is not persisted
- [Backend Architecture](Backend-Architecture) — the server-side categories
