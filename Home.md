# Welcome to the mCORE Wiki

**mCORE** (Mail Carrier Operational Resource & Encyclopedia) is a free, privacy-focused, and open-source web application designed specifically for USPS mail carriers. It provides a centralized hub for schedules, pay periods, operational guides, and quick-reference tools.

This wiki serves as the complete user manual and technical guide for the application.

---

## Table of Contents
1. [Getting Started & Installation](#getting-started--installation)
2. [The Dynamic Calendar](#the-dynamic-calendar)
   - [Rotating Schedules (Color, Letter, T6)](#rotating-schedules)
   - [NALC Pay Periods & Events (NEW)](#nalc-pay-periods--events)
   - [Color Customization](#color-customization)
3. [Carrier Tools & Guides](#carrier-tools--guides)
   - [Time Conversion Table](#time-conversion-table)
   - [Mail Management Guide](#mail-management-guide)
   - [Pay Period Tracker](#pay-period-tracker)
   - [Acronyms & Resources](#acronyms--resources)
4. [Technical Details & Privacy](#technical-details--privacy)

---

## Getting Started & Installation

mCORE is a Progressive Web App (PWA). This means you can use it entirely in your web browser, or you can "install" it to your mobile device or desktop for an app-like experience that works completely offline.

**To install on a mobile device:**
1. Open the [live demo](https://mailman-sam.github.io/mcore/) in your mobile browser (Safari on iOS, Chrome on Android).
2. Look for the "⬇ Install App" button in the top navigation bar, OR use your browser's native menu to select **"Add to Home Screen"**.
3. mCORE will now appear on your home screen and function offline without needing an internet connection.

---

## The Dynamic Calendar

The heart of mCORE is the dynamic calendar. It is fully interactive and customizable to match your specific station's rotation.

### Rotating Schedules

Open the **Display Options** menu to configure how the calendar tracks your days off.

* **Color Schedule:** Standard 6-color rotation (Black, Yellow, Blue, Green, Brown, Red). Select your color to highlight your rotating non-service days automatically across all months and years.
* **Letter Schedule:** If your station uses a letter-based rotation (e.g., A, B, C, D, E, F), expand the "Letter Schedule" section and input your letters. This will overlay the letters on the calendar days and override the standard color highlights.
* **T6 Route Rotation:** Expand the "T6 Route Rotation" panel to input your 5-route string. The calendar automatically applies the official 42-day USPS cycle, placing the correct route number on the bottom-left of each day.

### NALC Pay Periods & Events

The calendar automatically tracks federal holidays, solstices, seasons, and Daylight Saving Time. Click on any day with an icon to open a pop-up with details about that event.

**NEW in v1.01:** mCORE now includes native **NALC Pay Period Overlays**. 
* **What it does:** Displays the official NALC pay period and week number (e.g., "5-1", "5-2") at the top-center of every Saturday. Paydays are marked with a green money stack icon.
* **Why it's useful:** Provides exact "PP-Week" formatting required for union grievance documentation and leave scheduling. 
* **How to toggle:** Open **Display Options > Filter Events** and toggle the "NALC" button. 

### Color Customization

Don't like the default shades of the carrier colors? Need higher contrast?
1. Open **Display Options > Color Schedule > Customize**.
2. Click the color button you want to change (e.g., Blue).
3. Use the HSL sliders to adjust the exact hue, saturation, and lightness.
4. Toggle the text color for the buttons and the calendar day numbers (Light/Dark) so the text remains readable on your custom background. Your NALC numbers and date numbers will adapt automatically.

---

## Carrier Tools & Guides

Beyond the calendar, mCORE includes a suite of operational tools accessible from the main navigation menu.

### Time Conversion Table
Navigating USPS hundredths can be confusing. This tool provides a static conversion table for Minutes-to-Hundredths and Ordinary-to-24-Hour time.
* **Live Tracking:** The table highlights the current hour and current minute in real-time, allowing you to glance at the screen and instantly see the correct hundredth conversion for the current moment.

### Mail Management Guide
A quick-reference digital encyclopedia for daily carrier duties. It contains collapsible sections detailing the rules, durations, and official PS Forms for:
* Change of Address (COA) / Forwarding
* Hold Mail Service
* Informed Delivery
* Common Delivery, Administrative, and Safety Forms (e.g., 3996, 1767, 3849).

### Pay Period Tracker
A continuous, scrollable table detailing the exact start date, end date, and pay date for every pay period. 
* The system automatically highlights the **Current Pay Period** based on today's date.
* Use the navigation arrows to view past or future years indefinitely.

### Acronyms & Resources
* **Acronyms Database:** A highly searchable and sortable table of hundreds of postal acronyms, union terminology, and form numbers. 
* **Resources:** A curated list of direct, safe links to official postal resources and union portals.

---

## Technical Details & Privacy

mCORE is built on a philosophy of speed, simplicity, and absolute privacy.

* **Zero Tracking:** The app contains no analytics, no cookies, no user tracking, and no advertisements.
* **Local Storage:** All of your personal settings—including your route colors, T6 string, theme preferences, and toggle choices—are saved strictly in your device's local browser storage. No data is ever sent to a server.
* **Service Worker Cache:** mCORE uses a cache-first service worker. Once the page is loaded once, all assets (images, CSS, JS, JSON data) are saved locally. This ensures the app opens instantly, even if you are out on a route with zero cell service.
* **Tech Stack:** Pure HTML5, CSS3, and Vanilla JavaScript (ES6). No bloated frameworks.