# Year Start and Leap Logic

This page describes the civil-calendar rules used by the Light Calendar representation.

The astronomical definition comes first; the calendar date is derived from it.

## Year start

The Light Year begins when the Sun reaches **315° apparent ecliptic longitude**.

In the current Gregorian calendar, this normally occurs around **3–4 February**. The exact instant, and therefore the corresponding local civil date, varies slightly from year to year and with time zone.

This is the boundary at which **Waxing light** begins in the Northern Hemisphere. In the Southern Hemisphere the Light Season names are shifted by half a year, but the calendar representation keeps the same 315° year boundary.

The year start is therefore not defined as the temporal midpoint between the winter solstice and the March equinox. The two descriptions are close in the calendar, but they are not mathematically identical.

## Mapping the event to a civil day

The 315° crossing is an astronomical instant.

For the Light Calendar's civil-day representation, the implementation maps that instant to a UTC calendar day by flooring it to **00:00 UTC**. That day is **1 New February**.

The exact instant and the displayed civil date should therefore be kept conceptually separate:

- **315° solar longitude** defines the astronomical boundary;
- **1 New February** is the calendar day assigned to that boundary.

## Length of the Light Year

The next year's 315° crossing is calculated in the same way.

The interval between the two resulting UTC civil dates is either **365 or 366 days**. This determines the length of the Light Year.

There is no separate arithmetic Light Calendar leap-year rule comparable to the Gregorian 4/100/400 rule.

Instead, the extra civil day follows from mapping successive astronomical year boundaries to whole UTC dates.

## Placement of the additional day

The astronomical calculation determines only whether the civil Light Year contains 365 or 366 days. It does not prescribe where the additional calendar day has to be placed.

The **current implementation** places it at the end of **New January**, making that month 31 days instead of 30. The next year then starts normally with **1 New February**.

This placement is a calendar convention rather than an astronomical requirement. Moving the additional day to another month would not change the solar-longitude boundaries themselves.

## Why this distinction matters

The astronomical cycle is continuous, while a calendar has to divide it into whole days.

The leap logic belongs to that civil representation. It should not be confused with the Light Season boundaries themselves, which are defined directly by solar longitude and do not require a leap-year concept.

[Lunar Structure >](Lunar-Structure)
