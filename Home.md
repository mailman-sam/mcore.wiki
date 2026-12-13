# Welcome to the mCORE Wiki

**mCORE** (**M**ail **C**arrier **O**perational **R**esource & **E**ncyclopedia) is a free, privacy-focused, and open-source web application designed specifically for USPS mail carriers. It provides a centralized hub for schedules, pay periods, forwarding management, operational guides, and quick-reference tools.

[**Live App**](https://mailman-sam.github.io/mcore/) | [**Source Code**](https://github.com/mailman-sam/mcore) | [**Release Notes**](https://github.com/mailman-sam/mcore/releases)

This wiki serves as the complete user manual and technical guide for the application.

---

**Current version: v2.0.19.** This wiki is kept current with the live app. If something here doesn't match what you see in the app, the app is right and this wiki is stale — please [open an issue](https://github.com/mailman-sam/mcore/issues).

## Table of Contents

1. [Getting Started & Installation](#getting-started--installation)
2. [The Resources Page — Your Tool Hub](#the-resources-page--your-tool-hub)
3. [The Dynamic Calendar](#the-dynamic-calendar)
   - [Rotating Schedules (Color, Letter, T6)](#rotating-schedules)
   - [NALC Pay Periods & Events](#nalc-pay-periods--events)
   - [Color Customization](#color-customization)
4. [Route Forward Manager](#route-forward-manager)
   - [Dashboard — Expiring Soon Assurance](#dashboard--expiring-soon-assurance)
   - [Managing Forwards](#managing-forwards)
   - [Auto-inactivate on expiry](#auto-inactivate-on-expiry)
   - [History view per forward](#history-view-per-forward)
   - [Renaming a CBU stop](#renaming-a-cbu-stop)
   - [Import, Export & Backup](#import-export--backup)
   - [AI-Powered OCR Import (5 photo shapes)](#ai-powered-ocr-import-5-photo-shapes)
5. [mCORE Voice: One-Tap Notes](#mcore-voice-one-tap-notes)
   - [Install and first run](#install-and-first-run)
   - [Recording](#recording)
   - [My notes, backup and restore](#my-notes-backup-and-restore)
   - [Labels and the tamper check](#labels-and-the-tamper-check)
   - [Steward packet](#steward-packet)
   - [Speech-to-text](#speech-to-text)
   - [Protect my notes with a passphrase](#protect-my-notes-with-a-passphrase)
   - [Using it safely and lawfully](#using-it-safely-and-lawfully)
6. [Carrier Tools & Guides](#carrier-tools--guides)
   - [PS Form 3971 — Leave Request Tool](#ps-form-3971--leave-request-tool)
   - [PS Form 1260 — LIVE Time Conversion Table](#ps-form-1260--live-time-conversion-table)
   - [Mail Management Guide](#mail-management-guide)
   - [Pay Period Tracker](#pay-period-tracker)
   - [Acronyms Database](#acronyms-database)
7. [The Tool-Badge System](#the-tool-badge-system)
8. [Verifiable Privacy Mode](#verifiable-privacy-mode)
9. [Technical Details & Architecture](#technical-details--architecture)
10. [Privacy & Data Storage](#privacy--data-storage)

---

## Getting Started & Installation

mCORE is a Progressive Web App (PWA). You can use it entirely in your web browser, or install it to your mobile device or desktop for an app-like experience that works completely offline.

### Install on Mobile

1. Open the [live app](https://mailman-sam.github.io/mcore/) in your mobile browser (Safari on iOS, Chrome on Android).
2. Look for the **Install App** button in the top navigation bar, OR use your browser's native menu to select **Add to Home Screen**.
3. mCORE will appear on your home screen and function offline without needing an internet connection.

### Install on Desktop

1. Open the [live app](https://mailman-sam.github.io/mcore/) in Chrome, Edge, or another Chromium-based browser.
2. Click the **Install App** button in the navigation bar, or look for the install icon in your browser's address bar.
3. mCORE will open in its own window and be available from your applications menu.

### Run Locally

To run mCORE on your own machine for development or personal hosting:

1. Clone the repository:
   ```bash
   git clone https://github.com/mailman-sam/mcore.git
   ```
2. Start any static file server:
   ```bash
   # Python
   python -m http.server

   # Node.js
   npx serve .
   ```
3. Open `http://localhost:8000` (or whichever port your server uses).

---

## The Resources Page — Your Tool Hub

The Resources page is the main hub for every tool mCORE ships with. It's organized in two layers so your built-in tools are never buried under external links.

### mCORE Tools (featured)

At the top of the Resources page, a full-width **mCORE Voice** card (see [mCORE Voice](#mcore-voice-one-tap-notes)) sits above four **featured tool cards** in a responsive 2×2 grid (single column on mobile). Each card is a full-area link — tap anywhere on it to open the tool.

| Card | What it does |
|---|---|
| **Route Forward Manager** | Track every forwarding sticker on your route. Never miss an expiration. |
| **Mail Management Guide** | Quick reference for COA, Hold Mail, Informed Delivery, and common carrier forms. |
| **PS Form 3971 — Leave Request** | Auto-calculates hours in USPS hundredths. Remembers your EIN, Pay Loc., and D/A code. |
| **PS Form 1260 — LIVE Time Conversion Table** | The chart from the back of PS Form 1260 (Non-Electronic Clock Rings), made live — current hour and minute highlighted automatically. |

The two **PS Form** tools are paired together on the bottom row of the grid so they read as a matched set.

**Live attention badges.** If any mCORE tool has items that need your attention (e.g., forwarding stickers expiring within 30 days), a small count badge appears in the top-right corner of that tool's card — and a matching aggregate badge appears on the **Resources** link in the main nav so you see the signal from anywhere in the app. See [The Tool-Badge System](#the-tool-badge-system).

### External Resources (accordion)

Below the featured cards, external links live inside a **collapsed accordion** labeled *External Resources (18)*. Tap to expand. When open, the external links are grouped into four categories:

- **NALC** — NALC website, JCAM, National Agreement, CCA resources, Retirement, Health Benefits, The Postal Record, News
- **NRLCA** — NRLCA website, 2024–2027 National Agreement, Stewards' Quick Reference, magazine
- **Mail Preferences** — ULINE catalog opt-out, DMAchoice, DirectMail
- **Safety & Reference** — USPS Expanded Vehicle Safety Check and related

Every external link opens in a new tab. mCORE is independent and not affiliated with USPS, NALC, NRLCA, or any other entity — always verify with official sources.

---

## The Dynamic Calendar

The heart of mCORE is the dynamic calendar. It is fully interactive and customizable to match your specific station's rotation.

### Rotating Schedules

Open the **Display Options** menu on the Calendar page to configure how the calendar tracks your days off.

- **Color Schedule:** Standard 6-color rotation (Black, Yellow, Blue, Green, Brown, Red). Select your color to highlight your rotating non-service days automatically across all months and years. Select **All** to see every color's schedule overlaid at once, or **None** for a traditional calendar view.
- **Letter Schedule:** If your station uses a letter-based rotation (e.g., A, B, C, D, E, F), expand the **Letter Schedule** section and input your letters. This will overlay the letters on the calendar days and automatically switch to the traditional view.
- **T6 Route Rotation:** Expand the **T6 Route Rotation** panel to input your 5-route string. The calendar automatically applies the official 42-day USPS cycle, placing the correct route number on each working day.

All schedule settings are saved to your device and persist between visits.

### NALC Pay Periods & Events

The calendar automatically tracks federal holidays, solstices, seasons, and Daylight Saving Time. Click on any day with an icon to open a pop-up with details about that event.

**NALC Pay Period Overlays** display the official NALC pay period and week number (e.g., "5-1", "5-2") at the top of every Saturday. Paydays are marked with a green money stack icon.

- **Why it's useful:** Provides the exact PP-Week formatting required for union grievance documentation and leave scheduling.
- **How to toggle:** Open **Display Options > Filter Events** and use the toggle buttons for Holidays, Seasons, Solstices, DST, Pay, NALC, and Misc events.
- **Opacity control:** Adjust the background image opacity slider to make event icons more or less prominent.

### Color Customization

Customize the appearance of any carrier color:

1. Open **Display Options > Color Schedule > Customize**.
2. Click the color button you want to change (e.g., Blue).
3. Use the **HSL sliders** to adjust hue, saturation, and lightness.
4. Set the **Button Font** and **Day Cell Font** to Light or Dark for readability.
5. Optionally rename the color (up to 10 characters).
6. Click **Reset to Defaults** to restore all original colors.

---

## Route Forward Manager

The Route Forward Manager is a complete digital tool for tracking USPS mail forwarding stickers (PS Form 3982). Instead of flipping through a binder of pink cards, carriers can search, filter, and manage all their forwards from their phone or computer.

**Assurance pitch:** The Forward Manager is designed to make sure **no sticker silently expires on your route.** The dashboard leads with an assurance signal you can glance at in under a second, and an aggregate badge surfaces expiring items anywhere in the app via the Resources nav link.

**All data stays on your device** — no server, no login, no cloud, no tracking.

### Dashboard — Expiring Soon Assurance

The Dashboard tab opens with a single headline card that tells you immediately whether anything needs attention on your route. The card's left border and heading color change state based on what it finds:

| State | Border | Meaning |
|---|---|---|
| **Clear** | Green | No forwards expire within 30 days. You're good. |
| **Warn** | Amber | At least one forward expires within 8–30 days. |
| **Urgent** | Red | At least one forward is expired or expires within 7 days. |

Below the headline, the card lists up to 15 upcoming expiries, each with a day count:
- **Red** — expired (shown as "Nd past") or expiring within 7 days
- **Yellow** — expiring within 8–30 days
- **No color** — expiring within 31–90 days (informational lookahead)

Forwards that don't have an explicit expiration date are assumed to be one year from the start date (marked with a subtle "est" tag).

Below the headline card, the Dashboard also shows:

- **Latest Entries** — The most recently added forwards with quick-edit links
- **Active by Stop** — Badge counts showing how many active forwards are at each CBU stop; click a badge to jump to that stop's filtered view
- **Quick Add** — A streamlined form to add a new forward with just the essentials (name, type, address, stop, ext code, start date)

### Managing Forwards

The **Forwards** tab displays all forwards grouped by CBU stop number, with:

- **Search** — Filter by name, address, ext code, or any field.
- **Stop Filter** — View a single CBU stop at a time. Renamed stops show their custom name with the numeric reference in parentheses, e.g., "Allen Apts (23)".
- **Status Filter** — Show All, Active only, or Inactive only.
- **Color-coded expiry** — Red = expired or within 7 days, Yellow = within 30 days.
- **Edit** — Click any forward's edit button to modify its details, mark it inactive, or delete it. Inside the edit form, expand the **History** panel to see every change ever made to that forward.

### Auto-inactivate on expiry

When a forward's expiration date passes, mCORE moves it to **Inactive** automatically on the next app load. The forward is tagged with `inactive_reason: 'auto-expired'` and stamped with the date so the Recently Inactive widget can label it as **"Expired"** (yellow tag) — distinct from forwards you've manually marked inactive (which show a dim "Manual" tag).

This is the assurance pitch in action: you don't have to remember to clean up expired forwards. mCORE does it for you, and tells you what just rolled off your route.

If you reactivate a forward whose expiration date is still in the past (by tapping **Mark Active**), mCORE warns you that the next app load will inactivate it again — so you know to extend the expiration date first.

### History view per forward

Open any forward in edit mode → scroll to the bottom of the form → expand the **History** panel. You'll see every change ever made to that forward, newest first:

- **Created** — when the forward was first added (timestamp)
- **Edited** — when fields changed, with a per-field diff showing the old and new values
- **Marked inactive** / **Reactivated** — manual status changes
- **Auto-inactivated (Expired)** — automatic inactivation on expiry
- **Grandfathered (pre-history record)** — for forwards that existed before mCORE added the event log in v2.0.15. Their actual creation date is unknown; the migration timestamp is the earliest point we can honestly claim to know about.

The History view is your audit trail. It's per-device and stays in your browser; no server, no upload.

### Renaming a CBU stop

CBU stop numbers are the route position (the sort key). The display *name* is a separate optional label you can set yourself. To rename a stop:

1. Open the **Forwards** tab
2. Find the group header for the stop you want to rename — e.g., "Stop 23"
3. Tap the small pencil **✎** icon next to the header
4. The header becomes an inline input. Type the new name (e.g., "Allen Apts", "Latigo Section", "Echo Ridge").
5. Press **Enter** (or tap **✓**) to save. Press **Escape** (or tap **✕**) to cancel.
6. To clear a name and revert to "Stop N", tap the pencil again, delete all the text, and save with an empty input.

The custom name shows up everywhere stops are displayed:
- The Forwards tab group header (with the numeric `(stop 23)` reference shown as a small dim suffix so you always know which physical stop it is)
- The dashboard's **Active by Stop** badges (truncated to ~10 characters with the full name in the tooltip)
- The stop filter dropdown (shows "Allen Apts (23)" so you have both the name and the position)

**Route position is preserved.** Renaming stop 23 to "Allen Apts" doesn't move it. The numeric position (`cbu_stop`) is the immutable sort key — only the display label changes. If you have stops at positions 22, 23, and 34 with a gap, renaming any of them keeps the same gap and the same order.

The **Unassigned** bucket (for forwards with no stop number) is a system bucket and isn't renameable.

#### Fields Tracked

| Field | Description | Example |
|-------|-------------|---------|
| **Name** | LAST, First MI — as printed on the sticker | DOE, John A |
| **Type** | Individual, Family, or Business | Individual |
| **Original Address** | The delivery address on the route | 123 Elm St, Anytown, CO 80000 |
| **Forwarding Address** | Where mail is being sent | 456 Oak Ave, Newtown, CO 80001 |
| **Ext Codes** | Lookup codes (first 4 letters of name + house number) | DOEJ123 |
| **Only ID** | 16-digit identifier from the sticker | 2500690000085410 |
| **Start Date** | When the forward begins | 2025-03-15 |
| **Expiration Date** | When it ends (estimated at 1 year if blank) | 2026-03-15 |
| **Stop Number** | CBU stop number on the route | 7 |
| **Notes** | Optional carrier notes | Apartment complex |

### Import, Export & Backup

The **Import / Export** tab provides data management:

- **Export All (JSON)** — Downloads your entire forwards database as a JSON file. **Export regularly** — clearing browser data erases everything.
- **Import JSON File** — Upload a previously exported JSON file to restore or merge data.
- **Paste JSON Import** — Paste raw JSON directly into a text area for import.
- **Clear All** — Delete all forwards (requires double confirmation).

Duplicate detection is automatic — forwards with matching Only IDs are skipped during import.

### AI-Powered OCR Import (5 photo shapes)

Instead of typing each forward manually, you can photograph your forwarding paperwork and have an AI read it for you. The built-in prompt is designed to handle **any of the real-world shapes** carriers actually photograph:

1. **A single sticker** — close-up of one label, no card
2. **Multiple loose stickers** — several stickers laid out on a desk or page
3. **A pink PS Form 3982 card** with stickers affixed (the most common case)
4. **A handwritten pink card** — old-school card filled out by hand, no stickers
5. **A mixed card** — a pink card with some stickers *and* some handwritten entries

To use it:

1. Take a clear photo of whatever you've got.
2. Open mCORE → Forward Manager → **Guide** tab → scroll to the OCR section.
3. Tap **Copy Prompt** to copy the entire AI prompt to your clipboard.
4. Open any AI chatbot that can read images (most free versions work).
5. Attach your photo and paste the prompt.
6. Copy the JSON array the AI returns.
7. Go to **Import / Export**, paste it into the JSON textarea, and tap **Import JSON**.

The prompt instructs the AI to identify which of the 5 situations it's looking at *before* extracting, then handle each shape appropriately:
- Handwritten dates (often MM/DD/YY) get converted to YYYY-MM-DD
- Missing ext codes default to `[]`
- Missing 16-digit Only IDs default to `null`
- Crossed-out / checked-off entries are flagged as inactive
- Anything illegible goes into the `notes` field as a "needs review" flag

Duplicates are auto-skipped by Only ID, so re-running OCR on the same sticker is safe.

---

## mCORE Voice: One-Tap Notes

mCORE Voice is a voice recorder built for the route. It installs as its **own home-screen icon**, separate from mCORE. Tap the icon and it is already recording. Tap **STOP** and the note is saved with the time from your phone's clock and your location. Use it to capture a delay, an instruction or a route condition the moment it happens, in your own words.

### Install and first run

1. In mCORE, open **Resources** and tap the **mCORE Voice** card, or go straight to `https://mailman-sam.github.io/mcore/voice/`.
2. Read the first screen and tap **I understand. Allow microphone and location**. Your phone asks once for each.
3. Add it to your home screen. Android Chrome: menu, then **Add to Home screen** or **Install app**. iPhone Safari: Share, then **Add to Home Screen**. A red microphone icon appears.

### Recording

- **Tap the icon: recording starts.** A large STOP button, a timer and a sound-level bar fill the screen. The screen stays on while recording.
- **Tap STOP: it's saved.** No naming, no second step.
- **Already open?** Tapping the icon again (Android) starts a new recording. Long-press the icon for **Record** or **My notes**.
- **Location** is read once when you start and once when you stop. There is no tracking between recordings.
- **Nothing is lost.** Audio is saved every second. If the battery dies or the app is closed mid-recording, the note is rebuilt the next time you open Voice and marked "Recovered after the app closed".
- Recordings stop on their own after **10 minutes**. In Settings you can turn on **auto-stop after 8 seconds of silence**, or turn off auto-start.
- **iPhone:** iOS may ask for the microphone again when the app opens, and it cannot relaunch an already-open web app from its icon. On iPhone you may see a **Tap to record** button instead of instant recording.

### My notes, backup and restore

- **My notes** groups recordings by day. Each day is a collapsed section showing how many notes and the total time; today starts open. Inside a day, notes run oldest to newest with play, download, map and delete.
- **Back up to Google Drive** packs every note and its audio into one backup file and opens your phone's share menu. Pick **Drive**, then Save (email and Files work too). There is no Google sign-in: your phone's own Drive app does the upload. My notes shows when you last backed up.
- **Share this day** sends that day's recordings as ordinary audio files plus a short summary of times, lengths and locations.
- **Restore from a backup** (Settings) brings notes back from a backup file, on the same phone or a new one. Notes already on the phone are skipped.
- Browsers can clear website storage when a phone runs low on space, and a deleted app takes its notes with it. **Back up regularly.**

### Labels and the tamper check

- **One-tap labels.** The Saved screen shows four chips: **Delay**, **Instruction**, **Safety** and **Route note**. Tap one and the note is labeled. On My notes, **Label** or **Change label** opens an editor where you can also type a few words.
- **History is kept.** Changing a label does not erase the old one. The note card shows "changed 1x, earlier versions kept", and the steward packet lists the earlier versions.
- **Tamper check.** Every save, label, transcript and delete is written to an append-only log on the phone. Each entry carries a SHA-256 fingerprint of the one before it and of the recording, so changing a recording, its time or location, or a log entry breaks the chain. The top of My notes says **Tamper check: OK** or names the entry that no longer matches.
- **Deleting is recorded.** Deleting a note removes its audio, but the log keeps a record that it existed and was deleted.

### Steward packet

Open a day in My notes and tap **Steward packet (print or PDF)**. You get one page for that day: each note's time, length, location, label with its earlier versions, and transcript, plus any deletions and the tamper check result. Use the browser's Print to print it or save it as PDF. **Hide locations** removes the GPS readings from the page before you print.

### Speech-to-text

Voice can turn a recording into text **on the phone**. The recording is never uploaded.

- **Transcribe** on a note makes a transcript. Turn on **automatic transcripts** in Settings and every new recording is transcribed when you tap STOP.
- **Choose a model** in Settings:
  - **Quick** (default, 32 MB): smallest and fastest. Fine for short notes in a quiet truck. Can trip on numbers and street names in noise.
  - **Balanced**: better with numbers, street names and road noise. A bigger download, a few seconds slower.
  - **Best**: most accurate. Biggest download and the slowest to start. Needs a phone with a strong graphics chip (WebGPU); without one its card says it is not available.
- **Downloads.** The first transcript asks before downloading (it shows the size; use Wi-Fi if you can). Models come from Hugging Face (huggingface.co), the site that publishes them. After that the model works with no signal.
- **Updates.** When there is signal, Voice asks Hugging Face whether a newer version of the model is out. A Transcribe tap asks before downloading it, and **Cancel** uses the one already on the phone. With no signal it always uses what is on the phone. A phone that has never downloaded a model needs signal once.
- **Free up space.** Each model card shows how much it uses and has a **Delete** button. Transcripts you already made stay. The shared speech engine (28 MB) is removed with the last model.
- Transcripts are machine-made and can have mistakes. The steward packet labels them "Machine transcript" and names the model that made them.

### Protect my notes with a passphrase

Optional and **off by default**. Settings shows what it protects and what it costs before you turn it on.

- **What it protects:** recordings, locations, typed notes and transcripts are encrypted on the phone (AES-GCM). Someone who opens the app or copies its storage or a backup file without the passphrase sees only times, lengths and the label chips (Delay, Instruction, Safety, Route note), not the recordings, locations or words. Times stay readable so the app can list your notes and run the tamper check.
- **What it costs:** if you forget the passphrase **and** lose the recovery code, the notes cannot be recovered by anyone. My notes, sharing, the steward packet and restoring ask for the passphrase. Notes lock again after 5 minutes away. It does not stop someone who watches you type the passphrase or who has your recovery code.
- **Turning it on:** choose a passphrase of 8 characters or more and type it twice. Voice then shows a **recovery code** once (24 characters). Write it down and keep it off the phone. Existing recordings and locations are encrypted too. Typed notes and transcripts saved before you turned it on stay readable in the tamper log, because that log is never rewritten.
- **Recording stays one tap.** Automatic transcripts still work.
- **Forgot the passphrase?** Type the recovery code where it asks for the passphrase, then choose a new passphrase. **New recovery code** in Settings replaces the old code.
- **Backups** made while protection is on are encrypted. Restoring one on a new phone brings the protection with it; restoring onto a phone with a different passphrase asks for the backup's passphrase or recovery code.
- **Turning it off** asks for the passphrase or recovery code and stores everything unencrypted again.

### Using it safely and lawfully

- **Only while parked.**
- **Your own notes only.** Do not record other people's conversations without their knowledge. Check your facility's rules on recording.
- **No customer names or tracking numbers.** Say the address or the stop instead.
- mCORE is independent and not affiliated with USPS or any union. This is not legal advice.

**Privacy.** Audio, times, locations, labels and transcripts are stored in this browser's IndexedDB on your phone and nowhere else. Voice has its own strict Content-Security-Policy that allows connections only to mCORE itself and to Hugging Face, which is used only to download speech models and check them for updates. No recording, transcript or location is ever sent. The only way a note leaves the phone is when you share or download it.

---

## Carrier Tools & Guides

### PS Form 3971 — Leave Request Tool

A digital reference tool that mirrors the layout of PS Form 3971 (Request for or Notification of Absence).

- **Persistent fields:** Your EIN, Pay Location, and D/A Code are remembered between visits.
- **Auto-calculated hours:** Enter From and Thru dates/times, and the tool calculates the number of hours requested in both standard and USPS hundredths format.
- **Time conversion:** Each time field displays both Military (HHMM) and USPS (hundredths) formats automatically.

> This is a reference tool only — not an official USPS document. Always verify with official sources.

### PS Form 1260 — LIVE Time Conversion Table

The chart from the back of **PS Form 1260 (Non-Electronic Clock Rings)** — the card carriers already know — reproduced digitally and made live.

- **Minutes to Hundredths** — Full 0–59 minute conversion table
- **Ordinary to 24-Hour Time** — AM/PM to military time conversion
- **Live Tracking** — The current hour and minute are highlighted automatically, so you can glance at the screen and instantly see the correct hundredths conversion for the current moment
- **Same chart, same layout** — Familiar to any carrier who has ever filled out a manual clock ring

### Mail Management Guide

A quick-reference digital encyclopedia for daily carrier duties, organized into collapsible sections:

- **Change of Address** — COA rules, forwarding durations by mail class, carrier and customer perspectives.
- **Hold Mail** — Duration rules, carrier procedures, customer pickup windows.
- **Informed Delivery** — What it is, carrier impact, customer benefits.
- **Common Carrier Forms** — Organized by category: Delivery & Customer Service (3849, 3575, 8076, 4056), Time Management (3996, 1260, 3999, 1813), Personnel (8190, 2480, 2574), Safety (1767, 1778), and Agent Authorization (1583, 3801).

### Pay Period Tracker

A continuous, scrollable table of every pay period with start date, end date, and pay date.

- The **current pay period** is automatically highlighted.
- Click **Today** to scroll to and flash-highlight the current period.
- Use the year navigation arrows to browse past and future years indefinitely.

### Acronyms Database

A searchable, sortable table of **800+ postal acronyms**, union terminology, endorsements, and form numbers. Search filters in real-time as you type — A-Z and Z-A sort buttons sit above the table.

---

## The Tool-Badge System

mCORE surfaces "needs your attention" signals from its tools in two places at once, so you never have to remember to check.

### Where badges show up

1. **On the Resources nav link** — an aggregate count across every registered tool. Click to reach the Resources page.
2. **On the tool's featured card** — the same count painted in the top-right corner of that tool's card on the Resources page.

The two badges always match for a single tool, and the nav badge sums every tool that has items needing attention.

### Severity levels

Each tool reports a count plus a severity level that determines the badge color:

- **Red (urgent)** — at least one item is critical (e.g., an expired forward, or one expiring within 7 days). The badge pulses gently. Respects `prefers-reduced-motion` if your system has it on.
- **Amber (warn)** — at least one item needs attention soon (e.g., forwards expiring within 8–30 days).
- **Hidden** — no items need attention. Badge disappears.

### Today's providers

| Tool | What the badge counts |
|---|---|
| **Route Forward Manager** | Active forwards that are expired, expiring within 7 days (urgent), or expiring within 8–30 days (warn) |

More tools will register badge providers over time. The system is designed so that any future tool can plug in with a single line of code and get both the nav-link aggregate and its own featured-card badge for free.

---

## Verifiable Privacy Mode

mCORE doesn't just claim "your data stays on your device." It **proves** it.

The `/#privacy` page (reachable from the **Privacy** link in the footer) shows a live audit of every network request mCORE has made in your current browser session. The page renders:

- **A green banner: "All data stays on this device"** — turns red if any cross-origin request is ever detected
- **A 4-stat grid:** Requests / Received / **Sent off-device** / **Cross-origin** — the last two are color-coded green when zero, which they always should be
- **A "How to verify this yourself" card** that explicitly tells you *not* to trust the page and to check three independent ways:
  1. Open your browser's DevTools → Network tab — every request mCORE makes appears there, and the URLs should match this page exactly
  2. Read `js/privacy-audit.js` on GitHub — it's about 250 lines, the entire wrapper is auditable
  3. Watch your phone's data usage — after the first install, mCORE running offline should use zero mobile data
- **A "What mCORE *does* store" card** listing every localStorage key the app uses, so you know exactly what's on your device
- **A recent requests log** — every URL the app has fetched, with byte counts, formatted in monospace. Entries from the initial page load (CSS, JS, icons that were fetched before the audit wrapper installed) are tagged `initial` so you can tell them apart from runtime fetches.

### How the audit works

`js/privacy-audit.js` is the **first** module imported in `js/app.js`. ES module evaluation order means it runs before any other code in the app. At module load time, it:

1. Replaces `window.fetch` with a wrapper that records every call (URL, method, bytes, origin, duration, error)
2. Seeds the audit log from `performance.getEntriesByType('resource')` so the initial page load is captured even though it happened before the wrapper installed
3. Stores everything in a session-only ring buffer (last 150 requests)

Every subsequent fetch in the app — for events.json, acronyms.json, the service worker probe, every JSON data file — flows through the wrapper and shows up in the audit. There's nothing the app can do that bypasses it, short of compromising the browser itself.

**The audit is intentionally session-only.** Refreshing the page starts a fresh audit. No persistence, no cumulative state, no localStorage for the audit data itself. This matches the "live, right now" framing — you're auditing what's happening *this session*, not trusting historical claims.

### Why this matters

Most apps that claim "we don't sell your data" are asking you to take their word for it. mCORE's claim is structurally verifiable. Even if the page lies (which would require an attacker to compromise the source on GitHub), three external verification methods will catch it. You don't have to trust mCORE — you can check.

The page is also intentionally **screenshotable**. The clean banner + zero stats + monospace request log is designed to look good in a screenshot a carrier might post to a forum or group chat as proof.

---

## Technical Details & Architecture

### v2.0 Modular Architecture

mCORE is built on a modular ES6 architecture: **13 JavaScript modules** and **5 CSS files**, all loaded natively by the browser. No bundler, no build step, no dependencies.

#### JavaScript modules

| Module | Purpose |
|--------|---------|
| `js/app.js` | Entry point — router, initialization, service worker, nav badge refresh, tool badge registration. Imports `privacy-audit.js` first so the fetch wrapper is in place before any other module runs. |
| `js/privacy-audit.js` | Wraps `window.fetch` at module-load time to log every network request. Seeds from the Performance API to capture the initial page load. Renders the `/#privacy` audit page. **(v2.0.13)** |
| `js/core.js` | Constants, carrier color config, reference dates, shared utilities, app config |
| `js/theme.js` | Light/dark theme, custom carrier color management |
| `js/postal-calc.js` | Postal scheduling math, pay periods, NALC labels, T6 cycle, time conversion. Covered by `tests.html`. |
| `js/calendar.js` | Calendar rendering, events, display options, day-off logic |
| `js/pay-periods.js` | Pay periods page |
| `js/form3971.js` | PS Form 3971 leave request tool |
| `js/forward-manager.js` | Route Forward Manager (dashboard, search, edit form with History panel, OCR import, stop rename UI). Every mutation routes through the event log. Exports `getForwardManagerBadge()`. |
| `js/rfm-events.js` | Append-only event log primitives for the Forward Manager: append, replay, migration, history queries, formatters. Source of truth for `mcore-rfm-events`. **(v2.0.15)** |
| `js/rfm-stops.js` | Per-user custom display names for CBU stops. Storage at `mcore-rfm-stop-names`. The numeric `cbu_stop` is the immutable route position; the name is a separate label. **(v2.0.17)** |
| `js/tool-badges.js` | Badge registry — one-line hook for any tool that needs a "needs attention" count |
| `js/pages.js` | Landing, disclaimer, resources (featured cards + external accordion), acronyms, mail management, time table |

#### CSS modules

The stylesheet is loaded as five files in deliberate cascade order:

| File | Contents |
|---|---|
| `css/base.css` | Variables, reset, layout, typography, primitives, header, nav, lightbox, footer, shared settings-accordion, Resources nav badge, tool-badge keyframes, global media queries |
| `css/calendar.css` | Carrier colors, calendar grid, day cells, customizer UI, T6 / letter inputs |
| `css/forward-manager.css` | All `.rfm-*` rules + Expiring Soon headline card variants |
| `css/form3971.css` | All `.form-3971-*` rules |
| `css/pages.css` | Tables (acronyms, pay, time), featured tool cards + per-card badges, external resources accordion |

### Tech Stack

- **HTML5, CSS3, JavaScript (ES6+)** — No frameworks, no build tools, no npm dependencies.
- **ES Modules** — Native `import`/`export` with `<script type="module">` — no bundler needed.
- **JSON** — Lightweight data storage for events, acronyms, resources, and configuration.
- **Service Worker** — Cache-first strategy ensures instant loading and full offline functionality.
- **Local Storage** — All user data (preferences, schedules, forwards) persists in the browser.
- **PWA** — Installable on mobile and desktop with full offline support.

### File Structure

```
mcore/
├── index.html              Single-page entry point (with Schema.org JSON-LD in <head>)
├── manifest.json           PWA manifest
├── service-worker.js       Offline caching (cache-first)
├── sitemap.xml             Search engine surface map
├── agents.json             Agent-discoverability manifest
├── tests.html              Standalone postal-math test suite (63 vanilla assertions)
├── favicon.ico
├── css/
│   ├── base.css            Core primitives, shared rules
│   ├── calendar.css        Calendar feature
│   ├── forward-manager.css Route Forward Manager feature
│   ├── form3971.css        PS Form 3971 tool
│   └── pages.css           Tables, featured tool cards, accordion, Privacy Audit page
├── js/
│   ├── app.js              Router, init, badge registration
│   ├── privacy-audit.js    Verifiable Privacy Mode (fetch wrapper + /#privacy page)
│   ├── core.js             Constants & utilities
│   ├── theme.js            Theme & custom colors
│   ├── postal-calc.js      Postal math & scheduling
│   ├── calendar.js         Calendar system
│   ├── pay-periods.js      Pay period page
│   ├── form3971.js         Leave request tool
│   ├── forward-manager.js  Route Forward Manager
│   ├── rfm-events.js       Forward Manager event log + history primitives
│   ├── rfm-stops.js        CBU stop display name registry
│   ├── tool-badges.js      Tool badge registry
│   └── pages.js            Static pages & time table
├── data/
│   ├── app-config.json     Version & cache config
│   ├── events.json         Holidays & calendar events
│   ├── acronyms.json       800+ USPS acronyms
│   └── resources.json      Curated resource links
└── icons/                  App icons, holiday/season icons
```

---

## Privacy & Data Storage

mCORE is built on a philosophy of speed, simplicity, and absolute privacy. **And as of v2.0.13, the privacy claim is verifiable, not just asserted.** Visit [`/#privacy`](https://mailman-sam.github.io/mcore/#privacy) — or click the **Privacy** link in the footer — to see a live audit.

- **Zero Tracking** — No analytics, no cookies, no user tracking, no advertisements. Ever.
- **Verifiable** — The Verifiable Privacy Mode page wraps `window.fetch` and shows a live count of every network request the app has made. Sent off-device: always 0. Cross-origin: always 0. The page also tells you how to verify the audit yourself using your browser's DevTools Network tab.
- **Local Storage Only** — Every byte of personal data stays in your browser's local storage on this device. The keys mCORE writes:
  - `mcore-theme` — Light or dark mode preference
  - `mcore-selected-carrier` — Currently selected carrier color
  - `mcore-custom-colors` — Custom HSL tweaks to carrier colors
  - `mcore-t6-routes` — Your 5-route T6 string
  - `mcore-letter-schedule` — Custom letter rotation
  - `mcore-user-controls` — Calendar event filter preferences
  - `mcore-3971-ein`, `mcore-3971-pay-loc`, `mcore-3971-da-code` — PS Form 3971 saved fields
  - `mcore-rfm-events` — Append-only event log for the Route Forward Manager (the source of truth for your forwards data)
  - `mcore-rfm-forwards` — Derived cache (rebuilt from the event log on every load)
  - `mcore-rfm-stop-names` — Custom display names for CBU stops ("Allen Apts", etc.)
  - `mcore-device-id` — Random per-device identifier used as the author of every event in the log
- **mCORE Voice storage:** Voice keeps its recordings in the browser's IndexedDB database `mcore-voice` (stores: notes, chunks, settings, log), on this device only. Downloaded speech models are kept in the browser cache `voice-stt-1`. It uses the microphone only while recording and reads location only at the start and end of a recording.
- **No Server Communication** — The app never sends your data anywhere. JSON data files are fetched once and cached locally by the service worker.
- **Service Worker Cache** — Once loaded, all assets are saved locally. The app opens instantly, even with zero cell service out on a route.
- **Your Data, Your Responsibility** — Since everything is stored in your browser, clearing browser data will erase your settings and forwards. Use the Route Forward Manager's **Export** feature to back up regularly. The exported JSON includes the current state of every forward; it's safe to email to yourself or save to cloud storage.
