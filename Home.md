# Welcome to the mCORE Wiki

**mCORE** (**M**ail **C**arrier **O**perational **R**esource & **E**ncyclopedia) is a free, privacy-focused, and open-source web application designed specifically for USPS mail carriers. It provides a centralized hub for schedules, pay periods, forwarding management, operational guides, and quick-reference tools.

[**Live App**](https://mailman-sam.github.io/mcore/) | [**Source Code**](https://github.com/mailman-sam/mcore) | [**Release Notes**](https://github.com/mailman-sam/mcore/releases)

This wiki serves as the complete user manual and technical guide for the application.

---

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
   - [Import, Export & Backup](#import-export--backup)
   - [AI-Powered OCR Import](#ai-powered-ocr-import)
5. [Carrier Tools & Guides](#carrier-tools--guides)
   - [PS Form 3971 — Leave Request Tool](#ps-form-3971--leave-request-tool)
   - [PS Form 1260 — LIVE Time Conversion Table](#ps-form-1260--live-time-conversion-table)
   - [Mail Management Guide](#mail-management-guide)
   - [Pay Period Tracker](#pay-period-tracker)
   - [Acronyms Database](#acronyms-database)
6. [The Tool-Badge System](#the-tool-badge-system)
7. [Technical Details & Architecture](#technical-details--architecture)
8. [Privacy & Data Storage](#privacy--data-storage)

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

At the top of the Resources page, four **featured tool cards** sit in a responsive 2×2 grid (single column on mobile). Each card is a full-area link — tap anywhere on it to open the tool.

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
- **Stop Filter** — View a single CBU stop at a time.
- **Status Filter** — Show All, Active only, or Inactive only.
- **Color-coded expiry** — Red = expired or within 7 days, Yellow = within 30 days.
- **Edit** — Click any forward's edit button to modify its details, mark it inactive, or delete it.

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

### AI-Powered OCR Import

Instead of typing each forward manually, you can photograph your pink forwarding cards and have an AI read the stickers:

1. Take a clear photo of your PS Form 3982 card.
2. Open any AI chatbot that can read images (most free versions work).
3. Attach your photo and paste the built-in OCR prompt (available in the **Guide** tab, with a one-click copy button).
4. Copy the JSON array the AI returns.
5. Go to **Import / Export**, paste it, and click **Import JSON**.

The prompt is pre-formatted to extract all sticker fields into the exact JSON structure the app expects. Duplicates are auto-skipped by Only ID.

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

A searchable, sortable table of **800+ postal acronyms**, union terminology, endorsements, and form numbers. Search filters in real-time as you type — A-Z 