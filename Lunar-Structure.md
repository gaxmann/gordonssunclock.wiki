# Lunar Structure (M0–M14)

The Light Calendar uses a simple and continuous lunar index. The astronomical lunar cycle remains unchanged: it runs from one **astronomical new moon** to the next. For year assignment and M-numbering, however, the cycle is anchored to its **full moon**.

The lunar cycles can be indexed relative to either the **Gregorian year** or the **Light Year**. The regular moons of a year are numbered **M1–M13**. The boundary markers **M0** and, where required, **M14** keep the notation continuous across a year boundary.

The lunar index is not a separate lunar calendar. It is a notation layer within the Light Calendar.

---

## Basic Structure

The astronomical cycle runs from one new moon to the next. The astronomical calculation itself is not altered by the calendar notation.

For assigning a new-moon event to a civil night, the implementation uses the 12:00 UTC rule:

- a new moon before 12:00 UTC is assigned to the preceding day/night;
- a new moon at or after 12:00 UTC is assigned to the same day/night.

The numbered moon nights are then defined as follows:

- the night **after** the starting new moon is **night 1**;
- the **next new moon** is the **last numbered night** of the cycle, night **29 or 30**.

The cycle therefore still contains **29 or 30 numbered nights**. Only the numbering relative to the new-moon boundary changes.

For example, if the full moon falls on what was previously counted as night 16, it is now displayed as night 15.

---

## Assigning a Moon to a Year

The M-number is determined by the full moon of the cycle.

**M1** is the cycle containing the first full moon of the selected reference year, **M2** the cycle containing the second full moon, and so on.

For the Gregorian system, the reference-year boundary is **1 January**. For the Light Calendar, the Light Year begins approximately at the **beginning of February**.

An astronomical lunar cycle can cross either year boundary. Its moon-night count continues without interruption, while its year-relative M-number can change.

For example:

`M14·20 → M0·21`

The astronomical cycle is the same on both sides of the boundary. Only the year-relative M-label changes; the moon-night number continues.

---

## M0 at the Year Boundary

**M0** represents the remaining part of a lunar cycle whose full moon already occurred in the previous reference year.

It is therefore a partial cycle at the beginning of the new year and contains **no full moon**.

The moon-night count is not restarted when the year changes to M0.

---

## M14 at the Year Boundary

**M14** is an occasional boundary label used at the end of a reference year where required by the continuous lunar sequence.

Like M0, it does not alter the astronomical cycle. A change of M-number at the year boundary does not reset the moon-night count.

---

## Example Notation

`Μ3·8 (15/29)`

This means:

- **Μ3** – the cycle containing the **3rd full moon** of the reference year;
- **·8** – the current night is **moon night 8**;
- **15** – the full moon is on **moon night 15**;
- **29** – the new moon is on **moon night 29**, which is also the **last night of the cycle**.

For real-time display, a moon night ends at **sunrise**.

---

## Purpose

The lunar index provides a compact way to show the current lunar cycle, the current moon night, the full-moon night, and the new-moon night without changing the solar structure of the Light Calendar.

[Moon-Night Notation >](Moon-Night-Notation)
