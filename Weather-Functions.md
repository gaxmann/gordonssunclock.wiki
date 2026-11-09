# Weather Functions

The weather functions complement the Sun Clock with information about current and upcoming weather. Unlike the astronomical dial, they depend on external data and an internet connection.

## Weather forecasts and analysis

The web app provides three weather views and up to three additional features:

- **On the dial:** a compact weather outlook for the next **4 hours**
- **Detailed weather:** an hourly forecast covering **48 hours**
- **Long-range weather:** a **9-day forecast** together with **7 days of weather history**

- **Singularity monitoring:** appears when a weather singularity is detected 
- **Ongoing weather analysis:** displays changes in the weather automatically (no rule set required)
- **Phenological seasons:** displays the current phenological season (Germany only)

The last three features are available only in the browser/PWA version, *Astronomical Sun Clock*, and are explained below.

## Weather singularities

[Weather Singularities](Weather-Singularities) checks forecasts against regional rule sets for recurring seasonal weather patterns. An event is displayed only when the relevant rules match. The supplied rule sets **currently cover Germany only,** but you can create your own set for other regions:

### Your own rules

[Create Your Own Rules](Create-Your-Own-Rules) explains how to enter and test a custom JSON rule set in the web app, either exclusively or alongside the supplied regional rules.

## Ongoing weather analysis

Automatically identifies and displays changes in the weather without requiring a rule set.

## Phenological seasons

_Currently Germany only_

[Phenological Seasons](Phenological-Seasons) provides an indication of the development of the biological year in Germany. It uses the current phenological season reported by the German Weather Service (DWD), together with regional reporting figures.

[Weather Singularities >](Weather-Singularities)
