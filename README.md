# Google Calendar Weather Forecast

Weather forecasts directly in Google Calendar to help plan free days, vacations, or what ever events with the weather.

---

## Motivation

Many planning decisions depend on the weather:
- choosing which day to take off
- scheduling outdoor activities
- planning private events or trips

While weather apps already exist, the **decision-making context is the calendar**.
This project aims to bring weather forecasts *into* Google Calendar so users can
see relevant conditions **at a glance**, without switching apps.

The focus is *planning*, not replacing a full weather application.

---

## Core Idea

The core idea is to **overlay upcoming weather forecasts alongside calendar days**
in Google Calendar, so users can visually compare days and decide whether to keep
or move planned free time or events.

Key principles:
- passive and glanceable information
- works on mobile and web
- no UI hacks or browser extensions
- privacy-friendly

---

## Baseline Integration Approach

The planned baseline approach is:

1. Use the **Google Calendar API / Google Apps Script**
2. Fetch forecast data from a weather API
3. Write forecast information into a **dedicated overlay calendar**
4. Display forecasts as:
   - all‑day events or short time blocks
   - clear icons and concise text

This keeps the user’s main calendar untouched while allowing an additional
calendar layer to be enabled or disabled at any time.

---

## Why an Overlay Calendar

Using a separate weather calendar provides several advantages:
- works reliably on mobile devices
- no modification of existing events required
- easy visual comparison between days
- simple unsubscribe / opt‑out
- avoids fragile UI injection techniques

---

## Planned Scope (Initial)

The first iteration will focus on:
- daily weather forecasts (limited forecast horizon)
- single primary location
- automatic updates (e.g. daily refresh)
- clear, compact event formatting

Advanced features (e.g. per‑event locations, multiple calendars, UI add-ons)
are intentionally **out of scope** for the initial version.

---

## Project Status

🚧 **Early concept / repository reserved**

This repository currently documents the idea and planned direction.
Development will start later once:
- scope is finalized
- a weather data source is selected
- initial structure is defined

Contributions, feedback, and discussions are welcome.

---

## License

MIT
