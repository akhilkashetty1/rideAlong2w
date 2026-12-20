# Two Wheeler Ride Along Form

Line-manager ride-along assessment for **two wheelers** ([ride-along-form.in](https://ride-along-form.in)).
Sibling of the 4W form ([rideAlong4w](https://github.com/akhilkashetty1/rideAlong4w)) and RoadShield, and built the same way:
**one Next.js app on Vercel, frontend and backend together.** No separate server, no Render.

## The 2W experience

The look is the 2W form's own: white page, black outer / red inner frame, lime `#cedb28` buttons and headings,
orange Previous buttons, the same cover poster, watermark and thank-you image. The screens and interactions are
shared with the 4W form.

| Screen | What it does |
|---|---|
| Cover (`/`) | The poster over a live 3D road (lime lane grid, red centre line) drawn on the white page, and a push-to-start **START** button: the gauges sweep and the warning lamps do a bulb check before it moves on. |
| Guidelines (`/guidelines/vehicle`, `/guidelines/rider`) | The two guideline tables in the original style (lime header, black lines); stacked cards on phones. |
| Assessment (`/assessment`) | One wizard: **Vehicle Assessment** (with HQ / Name / Team / Line Manager at the top) → **Rider Safety** → **Vehicle Details** → **Review**. An instrument cluster shows a speedometer for progress, the three steps, a 3D handlebar that turns as you go, and warning lamps that light for flagged answers. |
| Vehicle Assessment | A 3D **walkaround motorcycle** beside the questions. Every question is a numbered pin on its part (tyres, speedometer, fuel tank, mirrors, brake disc, horn, start button, key, seat, stands, number plate). The bike turns to the question you're on and that part demonstrates itself. Drag to spin. |
| Rider Assessment | The questions sit along a road; a top-view motorcycle rides to the active question, answered checks leave a lime cat's-eye, flagged ones a hazard triangle. |
| Review | A plain summary of every answer (remarks included), then Print, Download as PDF and Submit. |
| Thank you | The same thank-you image. If saving fails the form says so and keeps every answer so Submit can be pressed again (the old form showed "thank you" even when saving failed). |

### Every answer is a deliberate choice

At the client's request nothing is pre-filled (`FORM_META.prefillExpectedAnswers: false`):

- Every Yes/No starts with neither button chosen, and **Next** is refused until all of a step's questions are
  answered. Unanswered cards have a dashed border; on a refused Next they turn red, a banner counts them and the page
  scrolls to the first one. Each step shows "X of Y answered", and a first answer glides to the next unanswered
  question. Remarks stay optional.
- Vehicle Details starts blank: Primary Vehicle and Fuel Type start on "Select…", Manufacturer and Model are
  required, and "Do you use a Secondary Vehicle?" starts with neither Yes nor No. Yes opens the secondary vehicle
  fields, which are then all required. Changing the vehicle type clears a fuel choice that no longer fits.
- **Documents question (last one in Rider Assessment):** "Does the rider have valid 2 wheeler documents? (DL, Insurance &
  Emission)". Answering **Yes** opens two required date pickers, *Driving licence valid till* and *Insurance valid
  till* (`followUp` on the question in `lib/form-content.ts`); a date in the past is refused with "If the document has
  expired, answer No". Dates show on the review and PDF.
- Flagged answers (anything but the expected one: **Yes** normally, **No** for "sleepy", "mobile phone", tyre cuts and seat damage; set per question with `expected` in `lib/form-content.ts`) show red
  on the question, the road, the review and the lamps.

## Closing the form from the hub

An admin can close this form in the submissions hub (Forms). Then every page shows a "Submissions have ended" screen
(`components/ClosedScreen.tsx`) and `POST /api/submit-to-sheets` answers 403 `closed`; a rider part-way through keeps their answers and can
submit once the form is open again. `lib/form-gate.ts` asks the hub at `<HUB_INGEST_URL origin>/api/form-status/2w`
(cached 10 s for page loads, fresh on submit). If the hub can't be reached the form stays open. Uses the existing
`HUB_INGEST_URL`; nothing new to configure.

## Tech stack

| | |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| 3D | three.js (loaded only on the pages that use it; the questions work without WebGL) |
| Backend | `app/api/submit-to-sheets/route.ts` (was the Express server on Render) |
| Saves to | Google Sheet (Apps Script) + submissions hub (database + admin), Brevo email |
| Hosting | Vercel |

## Local development

```bash
npm install
npm run dev      # http://localhost:3000
```

Submitting from a local run writes to the **real** Google Sheet unless `GOOGLE_SHEET_WEBAPP_URL` points
somewhere else (see below). Point it at a test URL, or don't press Submit on real data.

## Environment variables

All are optional. With none set, the form writes to the same Google Sheet the Render backend used. See `.env.example`.

| Variable | Purpose |
|---|---|
| `GOOGLE_SHEET_WEBAPP_URL` | Apps Script Web App (defaults to the existing Sheet) |
| `BREVO_API_KEY` | Notification email; without it no email is sent. **Use a new key.** |
| `BREVO_SENDER_EMAIL` / `BREVO_SENDER_NAME` / `ADMIN_EMAIL_PRIMARY` / `ADMIN_EMAIL_CC` | Email addresses (default to the previous ones) |
| `HUB_INGEST_URL` / `HUB_INGEST_KEY` | Submissions hub: `https://<hub-domain>/api/ingest/2w` and the hub's `INGEST_KEY_2W` |

## How a submission is saved

The review page posts a flat object to `/api/submit-to-sheets`: `{ "<Sheet heading>": "<value>" }`, e.g.
`"Is the horn functioning properly?": "No, Remarks: Sounds weak"`. The route writes to the Sheet and the hub **in
parallel** and sends the email. The entry counts as saved if **either** the Sheet or the hub accepted it, so one
service being down no longer loses data. For the hub it also sends which answers are flagged (red in the hub) and
the time.

**The documents question** (the last rider question) has its own Sheet columns, straight after the last other rider
question and before the vehicle details: `Does the rider have valid 2 wheeler documents? (DL, Insurance & Emission)`
(value `Yes, Remarks: …`), and, only when the answer is Yes, `… — Driving licence valid till` and
`… — Insurance valid till` (text like `05 Mar 2027`).

**Vehicle details.** This is the two-wheeler form, so it asks "Is this two-wheeler your primary vehicle?" instead of
asking for the vehicle type.

- **Yes**: this two-wheeler is the primary vehicle; the rider may also have a secondary vehicle (the old question).
- **No**: this two-wheeler is filed as the secondary vehicle automatically, and the rider is asked whether to add
  their primary vehicle's details (no secondary question). They can **Skip**: the details may already have been given
  elsewhere or not apply, and five forced fields would only invite made-up answers. A skip is saved as `Not Provided`
  in the primary-vehicle columns, never blank.

A field that is not shown is always empty: changing an answer (or restoring a saved draft) clears whatever it hides
(`clearHidden` in `lib/submission.ts`), so a question that appears later never comes back pre-answered.

The Sheet, hub, e-mail and review always speak of a *primary* and a *secondary* vehicle, under the headings they have
always had (`Primary Vehicle Number`, `Do you use a secondary vehicle for field of work?`, …; see `VEHICLE_COLUMNS` in
`lib/form-content.ts`). `lib/submission.ts → resolveVehicles` files each answer under the right one. One column is new,
`Is this two-wheeler your primary vehicle?`, and says which of the two vehicles was assessed.

Column order of the Sheet: details, vehicle assessment, rider assessment (documents last, with its dates), vehicle
details. If the Sheet's Apps Script only fills columns that already have a heading, paste the current header row
(`npm run sheet-headers | pbcopy`) into a new tab, or add the new heading to the existing one; the hub picks
the columns up by itself.

**The headings and value format are the contract with the Sheet and the hub.** The question headings (`sheetLabel` in
`lib/form-content.ts`), the vehicle headings (`VEHICLE_COLUMNS`) and the `"Yes, Remarks: No Remarks"` value format must
not change casually; changing one starts a new column.

## Project structure

```
app/
  layout.tsx, globals.css       theme (the 2W palette), fonts
  page.tsx                      cover + 3D road + START
  guidelines/[section]/         vehicle and rider guideline tables
  assessment/                   the wizard
  api/submit-to-sheets/         the backend (Sheet + hub + email)
components/
  form/                         wizard, question cards, review, rider road, lamps, instrument cluster
  three/                        WalkaroundBike, Handlebar3D, RoadBackdrop (three.js)
  IgnitionButton, FramedCard, GuidelinesTable, Buttons, BikeWheel
lib/
  form-content.ts               EVERY word: questions, guidelines, fields, Sheet headings
  submission.ts                 state, validation, review report, the Sheet payload
  question-visuals.tsx          which lamp icon and which bike part each question uses
  pdf.ts                        Download as PDF
public/images/                  cover, thank-you and watermark (unchanged artwork)
```

**Editing the form:** change questions, guidelines or fields in `lib/form-content.ts`. The guidelines pages, the
form, the review, the PDF and the Sheet row are all generated from it. Keep each `sheetLabel` as it is unless the
Sheet is being changed on purpose.

## Deploying

1. Import this repo into Vercel (framework auto-detected as Next.js) and add the env vars.
2. Check the Vercel preview URL end to end. **A preview submission goes to the same Google Sheet** unless
   `GOOGLE_SHEET_WEBAPP_URL` is set to something else for the Preview environment.
3. `ride-along-form.in` is attached under Vercel → Settings → Domains.

## The Google Sheet's heading row

`scripts/sheet-headers.tsv` is the complete heading row (46 columns) as one tab-separated line, and
`npm run sheet-headers` regenerates it from the current form (add `-- --list` for a numbered list). The first 43 columns are
the ones the Sheet already has; the documents question adds three at the end (AR, AS, AT). To paste only those three:

```bash
cut -f44-46 scripts/sheet-headers.tsv | tr -d '\n' | LC_ALL=en_US.UTF-8 pbcopy   # then click AR1 in the Sheet and paste
```

Use that exact command: without the UTF-8 setting the long dash turns into garbage characters.
