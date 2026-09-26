# Moon-Night Notation

The notation **Μx·y (p/z)** describes a position within the current lunar cycle.

It works like a date expressed in nights rather than civil days:

- **x** = lunar month of the year;
- **y** = night of that lunar month;
- **p** = full-moon night;
- **z** = new-moon night and final night of the lunar month.

A moon night ends at **sunrise**.

## Μx – lunar month of the year

**Μx** identifies the lunar cycle by the full moon assigned to the selected reference year.

**M1** is the cycle containing the first full moon of that year, **M2** the cycle containing the second full moon, and so on.

The reference can be either the Gregorian year or the Light Year. The Light Year begins approximately at the **beginning of February**, not on 1 January.

The normal sequence is **M1–M13**. The boundary markers **M0** and, where required, **M14** are explained on [Lunar Structure](Lunar-Structure).

Because the M-number is year-relative, it can change when a lunar cycle crosses the year boundary even though the astronomical cycle and its night count continue. For example:

`M14·20 → M0·21`

## ·y – night within the lunar month

The number after the dot gives the current moon night.

The astronomical cycle still runs from one new moon to the next, but the numbered nights are defined so that the lunar month **ends with the new moon**:

- the night after the starting new moon is **night 1**;
- the next new moon is the **last night** of the lunar month, night **29 or 30**.

The starting new moon is therefore **not** night 1.

For example:

- **Μ3·1** – first numbered night after the starting new moon;
- **Μ3·8** – eighth night of the same lunar month.

For the displayed notation, a night ends at **sunrise**.

## (p/z) – full moon and new moon

The values in parentheses locate the full moon and the ending new moon within the current lunar month.

**p** is the moon night on which the full moon occurs.

**z** is the moon night on which the next new moon occurs. It is also the final night of the lunar month and is therefore normally **29 or 30**.

For example:

**Μ3·8 (15/29)**

means that the current night is:

- in lunar month **Μ3**, the cycle containing the 3rd full moon of the reference year;
- moon night **8**;
- the full moon is on moon night **15**;
- the new moon is on moon night **29**, which is also the last night of the cycle.

## New-moon boundary

The astronomical new moon is an instant and does not necessarily occur at a civil-day boundary.

For assigning the new-moon event to a civil night, the implementation uses the rule described on [Lunar Structure](Lunar-Structure): a new moon before 12:00 UTC is assigned to the preceding day/night; a new moon at or after 12:00 UTC is assigned to the same day/night.

That assigned new-moon night is the **last numbered night of the ending lunar month**. The following moon night is **night 1** of the next lunar month.

The real-time moon-night counter changes at **sunrise**.

## What the notation is for

The notation answers four questions at once:

- Which lunar month of the year is this?
- Which moon night is it?
- On which moon night is the full moon?
- On which moon night is the new moon and the lunar month complete?

It is an optional companion to the solar Light Calendar rather than a separate calendar system.

[Calendar Representation >](Calendar-Representation)

[Light Calendar >](Light-Calendar)
