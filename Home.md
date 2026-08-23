# Gordon’s Sun Clock & Light Calendar

This wiki documents the **Sun Clock** and the related **Light Seasons / Light Calendar**. The Sun Clock currently has two implementations with nearly the same function set.

## 1. Sun Clock / Astronomical Clock

**Gordon's Sun Clock** is the Android/Python implementation. It uses Skyfield and JPL DE440 ephemerides for high-precision astronomical calculations.

**Astronomical Sun Clock**, usually shortened to **Astronomical Clock**, is the browser/PWA implementation and is also available as a separate Android app. It performs the astronomical calculations locally in JavaScript, using VSOP87 and IAU 2000B instead of DE440. This makes it lighter and faster, and allows live time travel through past and future dates. Most functions of Gordon's Sun Clock are also available in the web version; Sun-based alarms are still missing.

Both implementations use the same basic clock concept. The dial changes with location, date and the actual path of the Sun, while the displayed numeric time remains the official civil time for the selected time zone.

## 1b. FAQ – Sun Clock

Answers to recurring questions about the clock and its display.

## 2. Light Seasons & Light Calendar

The **Light Seasons** grew out of looking at the annual day-length curve and, in particular, at how quickly daylight is changing. The familiar solstices and equinoxes are important astronomical fixed points, but on the day-length curve they occur at characteristic points within a phase: the solstices at the long- and short-light extrema, where the daily change is close to zero, and the equinoxes near the inflection points, where daylight is increasing or decreasing most rapidly. The Light Seasons place their main boundaries at the transitions between these modes instead.

The **Light Calendar** is a secondary experiment built around that structure. It expresses the light year as months and dates and adds an optional lunar index. The Light Seasons themselves can be used and observed without adopting the calendar representation.

## Why look at the year this way?

Civil time and the Gregorian calendar are practical standards, but they do not show much of the changing solar context directly. The Sun Clock and the Light Seasons make it possible to see when true local noon occurs, how much daylight remains, whether day length is changing slowly or rapidly, where the year stands within the annual light cycle, and how lunar cycles run alongside the solar year.

They add the astronomical cycle as a visible layer alongside ordinary clocks and calendars.

---

# Start Exploring

For navigation, see the section on the right/below or use the following links:

→ **[1. Sun Clock](Sun-Clock)**  
→ **[1b. FAQ Sun Clock](FAQ)**  
→ **[2. Light Seasons & Light Calendar](Light-Calendar)**
