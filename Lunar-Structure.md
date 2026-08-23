# Lunar Structure (M0–M14)

The Light Calendar also includes an optional lunar index.

This lunar structure is separate from the Light Seasons and from the twelve Light Months. It does not turn the Light Calendar into a lunar calendar; it is a notation layer for locating the current lunar cycle alongside the solar year.

A lunar cycle can be indexed relative to either the **Gregorian year** or the **Light Year**.

## The lunar cycle

Each cycle runs from one astronomical new moon to the next.

For the displayed calendar notation, the new-moon event has to be assigned to a civil night. The implementation uses a **12:00 UTC threshold** for this assignment:

- a new moon before 12:00 UTC is assigned to the preceding day/night;
- a new moon at or after 12:00 UTC is assigned to the same day/night.

The resulting lunar cycle contains **29 or 30 nights**.

The night counter itself is presented in relation to sunrise; see [Moon-Night-Notation](Moon-Night-Notation).

## Assigning a moon to a year

For numbering purposes, a lunar cycle belongs to the reference year in which its **full moon** occurs.

The regular moons of that year are numbered **M1, M2, ... M13** as required.

This year assignment is independent of civil calendar months. A lunar cycle can begin in one month and end in another.

## M0 at the beginning of a year

At the start of a reference year, part of the preceding lunar cycle may still be in progress.

If that cycle's full moon belongs to the previous year, it is displayed as **M0** while its final nights overlap the new year.

M0 therefore does not represent an additional astronomical lunar month. It is an overlap marker that keeps the notation continuous across the year boundary.

## M14 at the end of a year

In the opposite situation, the first lunar cycle assigned to the next year may already have begun before the current year ends.

The implementation can display that forward overlap as **M14**.

Like M0, M14 is a boundary marker. The normal yearly sequence remains centred on M1–M13.

## Example

**Μ11·19 (16/30)**

This means:

- **Μ11** – the 11th lunar cycle assigned to the reference year;
- **·19** – the 19th night of that cycle;
- **(16** – the full moon falls on night 16;
- **30)** – the cycle contains 30 nights in total.

The notation is described in more detail on [Moon-Night-Notation](Moon-Night-Notation).

## Real-time display

The astronomical events are calculated as instants, while the notation is displayed in nights.

For real-time use, Gordon's Sun Clock lets a lunar night end at **sunrise**. Where a fixed boundary is needed instead, **06:00 local time** can be used as a practical night boundary.

This display rule is separate from the 12:00 UTC rule used to assign the astronomical new-moon event to the first calendar night of a cycle.

## Purpose

The lunar index provides an additional way to follow the Moon without changing the solar basis of the Light Calendar.

It can be ignored completely when only the Light Seasons or Light Months are of interest.

[Moon-Night Notation >](Moon-Night-Notation)
