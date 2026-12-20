# Report Scanning Functionality

Rational Health can read two kinds of health reports from a photo:

- **BCA scan** — a body-composition report (for example from a weighing/body-analysis device),
  giving weight, body fat mass, skeletal muscle mass, resting energy expenditure (BMR),
  visceral fat rating, and total body water.
- **Cholesterol scan** — a laboratory lipid panel, giving LDL cholesterol (the headline
  number), total cholesterol, HDL cholesterol, triglycerides, VLDL cholesterol, non-HDL
  cholesterol, and the total-to-HDL ratio.

Both features require sign-in and Premium. Under the hood they are **one pipeline with two
configurations**: capture, extraction, checking, and storage are shared code; only the list of
numbers to read and the per-report clean-up rules differ. This page walks through that shared
pipeline.

## The shared pipeline

```mermaid
flowchart TD
    Pick["Choose scan type<br/>and photograph the report"] --> Send["Photo sent to the<br/>scan endpoint"]
    Send --> Gate{"Signed in and<br/>on Premium?"}
    Gate -->|No| Deny["Access denied<br/>(nothing is read)"]
    Gate -->|Yes| Image{"Usable image?"}
    Image -->|No| Retry1["Explain the problem<br/>and ask again"]
    Image -->|Yes| Extract["Cloudflare Clairic reads<br/>the report — System 1"]
    Extract --> Check{"Numbers plausible<br/>and complete?"}
    Check -->|"Unreadable or<br/>implausible"| Retry2["Ask for a clearer<br/>photo — never guess"]
    Check -->|Yes| Normalise["Units normalised,<br/>report date captured"]
    Normalise --> Show["Results shown"]
    Show --> Save["Saved on your device<br/>as a new scan version<br/>(the photo is not kept)"]
```

Step by step:

1. **Capture.** You photograph or upload the printed report. In-browser image compression is
   supported, so an image larger than 2 MB does not throw an error: the application
   recursively compresses it in the browser until it is below the 2 MB threshold, and only
   then sends it to the backend. The image is checked before it travels (right kind of
   upload, sane size) — a bad upload is rejected in the browser without touching the
   network, and the server checks it again before reading it.
2. **Gate.** The scan endpoint verifies your session token and checks your plan entitlement in
   the database, exactly like the Advisor endpoint. Not signed in, or not Premium, and nothing
   is read at all.
3. **Extraction (System 1).** The image goes to **Cloudflare Clairic**, a document-reading
   model family running on Cloudflare Workers AI, configured for structured report values.
   It is asked for a fixed set of values from the page — this is fast, one-pass perception:
   pixels in, numbers out. The server only ever accepts approved Clairic models.
4. **Plausibility gate.** Extracted numbers are checked before they are believed: values must
   sit in sensible ranges, and relationships between them must hold. A report photograph is a
   messy input — glare, blur, a cropped corner — and a confident wrong number is worse than no
   number. If the core values are missing or implausible, the scan fails with an explanation
   ("this looks unreadable, try a clearer photo") rather than storing garbage. Scan responses
   are marked non-cacheable, and image bytes are never written to server logs.
5. **Normalisation.** Reports mix units and layouts (some labs print mmol/L, most patients
   expect mg/dL). Values are standardised to a single convention for display before anything
   is shown to you, and scans are filed by report date where available.
6. **Save (on-device).** The extracted metrics are saved in your browser as a new *scan
   version* — a history entry you can revisit and compare over time. The photo itself is
   deliberately **not** persisted: the version keeps the extracted numbers, the timestamp,
   and the file's name, type and size (not the image itself), which is enough to chart change
   over time without keeping an image of your medical report lying around. See
   [Data Retention and Privacy](Data-Retention-and-Privacy).

## System 1 vs System 2: two kinds of thinking

<Rational Health's AI features split, deliberately, into two thinking styles — a framing
borrowed from Kahneman's *Thinking, Fast and Slow*:

- **System 1 — fast perception (scanning).** Clairic does one quick pass over the page and
  returns structured numbers. It does not reason, explain, or chat. It is the right tool for
  "read these digits", and keeping it narrow keeps it fast, cheap, and testable: the same
  photo always goes through the same checks.
- **System 2 — deliberate reasoning (the Advisor).** The Advisor (powered by a switchable
  model behind the AI SDK's generic OpenAI provider) thinks in
  *steps*: it can read a lesson, run a calculator, search the web, then reason over what came
  back before answering. Slower, more expensive per message, and far better at "what does
  this mean for me?".

```mermaid
flowchart LR
    Photo["Photo of a<br/>health report"] --> S1["System 1<br/>Clairic extraction<br/>(fast, one pass)"]
    S1 --> Metrics["Structured metrics<br/>checked and normalised"]
    Metrics --> Saved["Saved on your device<br/>as scan history"]
    Saved -.->|"available as context"| S2["System 2<br/>Rational Advisor<br/>(reasoning, tool-using)"]
    Question["Your question"] --> S2
    S2 --> Answer["Explained answer:<br/>lessons + calculators +<br/>your saved numbers"]
```

The two systems compose: scanning (System 1) turns paper into trustworthy numbers once, and
your latest saved numbers then become context the Advisor (System 2) can reason about — so
"what does my latest LDL mean?" is answered from your own results, not from a fresh guess.
(Scan *history* charts live in the app itself; the Advisor works from your most recent
snapshot.) Each system is only asked to do what it is good at.

## See also

- [Agentic AI Architecture](Agentic-AI-Architecture) — how the Advisor's tools work
- [Backend Architecture](Backend-Architecture) — where the scan endpoints live
- [Data Retention and Privacy](Data-Retention-and-Privacy) — what happens to a scan afterwards
