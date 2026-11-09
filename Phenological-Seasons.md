# Phenological Seasons

**Currently available only for Germany** in *Astronomical Sun Clock* (web/PWA). The German regional data do not provide a phenological assessment for other countries.

Astronomical seasons follow the Sun. Phenological seasons follow recurring developments in nature: flowering, leaf emergence, fruit ripening and leaf fall. Their timing depends on weather, local climate and the plants themselves, so the biological year does not necessarily keep pace with astronomical or calendar seasons.

## Ten seasons of the natural year

In Central Europe, the phenological year is divided into ten seasons: Winter, Pre-spring, Early spring, Full spring, Early summer, Midsummer, Late summer, Early autumn, Full autumn and Late autumn. Pre-spring may begin while the landscape still looks wintry: hazel and snowdrops can already be flowering.

The app shows a short sentence naming the season. Expanding it reveals a description of the corresponding changes in nature, a brief explanation of the ten-season scheme and a link to the DWD source. The text is descriptive; it does not mean that every named plant is at that stage at the selected location.

## Where the information comes from

The [German Weather Service (DWD)](https://www.dwd.de/DE/leistungen/phaeno_uhr/phaenouhr.html?nn=575800) publishes a current phenological season and reporting figures for seven German regions: North-west, North-east, West, Centre, East, South-west and South-east. The app reads these values from the DWD website.

The location is assigned to a region using a set of geographical rectangles. These are approximate climatic areas, **not exact state or national borders**; their coverage deliberately extends slightly beyond Germany to avoid gaps near its borders. The information is not a precise phenological measurement for an individual garden or town.

## What the percentage means

The DWD percentage is a *reporting figure*, not the percentage of time elapsed within a season. The app derives its own approximate progress indicator from that figure.

In version 1.1.8.18, a regional DWD figure of **30% or more** selects the season currently reported by the DWD. Below 30%, the app still displays the preceding season. The displayed percentage is adjusted from the reporting figure and rounded to steps of five percentage points. It should be read as an orientation aid, **not a measured duration or a prediction of the season's end**.

The progress indicator may stay at the same value for some time, and a later DWD update can alter it. It is not designed to advance evenly from day to day.

## Updates and data availability

When the function is enabled and the location is covered, the app can retrieve the DWD data while it is open. The regular daily check is scheduled at a randomly selected time between **11:05 and 11:54, German time**; older or missing data can prompt an earlier attempt. The app does not monitor the DWD website continuously while closed.

If a retrieval fails, previously stored data may still be displayed. Once the data are more than **25 hours old**, the app omits the percentage but can continue to show the season. After **seven days**, the phenology display is suppressed until valid data become available again. A changed DWD page structure can also prevent new values from being read.

The feature is optional and depends on the DWD website. It is intended as a broad regional comparison with the astronomical annual cycle, not a substitute for local observation.

## Other countries

**This function currently works only with German DWD data.** Phenological observations are organised differently in other countries: the season classifications, indicator plants, reporting regions and available data sources may differ. The German system therefore cannot simply be transferred to another country.

I would like to add support for other countries. If you can help with reliable national or regional phenology data sources, their access conditions, or the local definitions of the seasons, please [get in touch through the project on GitHub](https://github.com/gaxmann/gordonssunclock).

[GPS Synchronisation >](GPS-Synchronisation)
