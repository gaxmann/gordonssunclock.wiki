# Gordon’s Sun Clock & Light Calendar

This wiki documents the 1. **Sun Clock** and the included 2. **Light Seasons / Light Calendar**. 

## 1. Sun Clock / Astronomical Clock

The Sun Clock currently has two implementations with nearly the same function set.

(i) **Gordon's Sun Clock** is the Android/Python implementation of the clock. It uses Skyfield and JPL DE440 ephemerides for high-precision astronomical calculations.

(ii) **Astronomical (Sun) Clock** is the browser/PWA implementation (it is also available as a separate Android app). It performs the astronomical calculations (locally in JS) using VSOP87 & IAU 2000B. This makes it lighter and faster, and allows live time travel through past and future dates. Most functions of Gordon's Sun Clock are also available in the web version (Sun-based alarms are still missing).

Both implementations use the same basic clock concept. The dial changes with location, date and the actual path of the Sun, while the displayed numeric time remains the official civil time for the selected time zone.

## 1b. FAQ – Sun Clock

Answers to recurring questions about the clock and its display.

## 2. Light Seasons & Light Calendar

The **four Light Seasons** are based on the annual course of day length. Each is divided into **three named subphases**: **Waxing Light / Strong Waxing / Waxing Light**, **Arrival in light / Light repose / Departure from light**, **Waning Light / Strong Waning / Waning Light**, and **Arrival in darkness / Dark repose / Departure from darkness**.

Their astronomical reference is the Sun's apparent ecliptic longitude. The main boundaries are **315°, 45°, 135° and 225°**; equinoxes and solstices lie near the centres of the four parts. The names describe the way **day length** changes, not temperature or weather. See [Four Light Seasons](Four-Light-Seasons) for the complete sequence and the `Wax`, `L`, `Wan`, `D` notation.

The **Light Calendar** gives the same annual cycle a civil-date representation, beginning with the UTC day of the **315°** crossing, and includes **twelve Light Months**, a date notation and an optional lunar index.

## Why?

The Sun Clock and the Light Seasons make it possible to see when true local noon occurs, how much daylight remains, whether day length is changing slowly or rapidly, where the year stands within the annual light cycle, and how lunar cycles run alongside the solar year.

They add the astronomical cycle as a visible layer alongside ordinary clocks and calendars.

---
# Start Exploring

For navigation, see the section on the right/below or use the following links:

→ **[1. Sun Clock](Sun-Clock)**

→ **[1b. FAQ Sun Clock](FAQ)**

→ **[2. Light Seasons & Light Calendar](Light-Calendar)**
