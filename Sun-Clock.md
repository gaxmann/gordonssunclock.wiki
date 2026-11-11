# Gordon's Sun Clock – Natural Time

Gordon's Sun Clock is the Android/Python implementation of the Sun Clock. It is a single-hand clock whose dial is recalculated for the selected location and date from the actual geometry of the sky.

The clock always displays the **official civil time** of the selected time zone. What changes is the dial on which that time is shown. Sunrise, sunset, solar noon and the Sun's daily path are placed where they actually occur, so 12 o'clock is not automatically solar noon and the shape of the dial changes through the year.

## The dial

The horizon divides the screen. Above it is the visible sky with the Sun, Moon, planets and **22 bright stars**, the 21 brightest stars plus Polaris. Below it are celestial bodies on the other side of the Earth. The Sun moves from east to west along its marked daily path, with the direction reversed where necessary in the Southern Hemisphere; the Moon, planets and stars are shown in the same sky geometry.

The Sun's path also carries the civil hour marks. This allows official time and the natural solar position to be read from the same display. The dial shows how much daylight remains, where the Sun stands in relation to sunrise, noon and sunset, and how the daily path changes with the seasons.

## Functions

- location-dependent astronomical dial, usable worldwide;
- offline operation after setup, apart from optional online functions such as weather;
- time travel through past and future dates;
- **major meteor showers**, with viewing area and radiant;
- optional Agnihotra times with countdown and GPS time correction;
- optional near-term weather analysis and a collapsible nine-day outlook;
- temporal hours, with twelve unequal daylight hours and the historical four night watches, plus an optional twelve-part night display;
- Sun-based one-off alarms for sunrise, sunset, nightfall and Agnihotra times;
- wall-clock mode for permanent display on an Android tablet;
- free of charge, without ads and without user tracking.

The Android version uses Skyfield and, in the JPL build, DE440 ephemerides. The related browser/PWA implementation is [Astronomical Sun Clock / Astronomical Clock](Web-app); it uses VSOP87 and IAU 2000B, is lighter and faster, and provides nearly the same functions.

_The clock uses a modified, elliptically scaled orthographic [projection](https://github.com/gaxmann/astronomicalclock/blob/master/_gitdesign/paris_azi.jpg) of the celestial sphere with transparent rendering._

## Background

The clock has been in development since 2019. The original motivation was simple: ordinary clocks show civil time very well, but they do not show where that time sits within the local solar day. A dial based on the actual sky makes sunrise, sunset, solar noon, changing day length and the motion of celestial bodies visible without giving up civil time.

[The Dial >](The-Dial)
