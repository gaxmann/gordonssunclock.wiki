## What are the “light seasons” and how does the moon calendar work?

The Light Seasons follow the annual change in the **duration of daylight**. They form **four main parts, each with three subphases**: Waxing, Light, Waning and Dark. This gives **twelve named light phases**, with the equinoxes and solstices near the centres of the main parts. The boundaries are based on the Sun's apparent ecliptic longitude, so their Gregorian dates can shift slightly from year to year. The notation identifies the main part and subphase (for example `Wan3·33` means the third Waning subphase at 33% progress).

The **Waxing** and **Waning** parts are divided into **7.5° + 75° + 7.5°**, and the **Light** and **Dark** parts into **15° + 60° + 15°**. The calendar year begins at the UTC day containing the 315° solar-longitude crossing and also provides twelve Light Months and an optional lunar index.

The moon calendar counts nights instead of days and follows the actual lunar cycle. For details see:
- [[Four Light Seasons]]
- [[Light Months]]
- [[Lunar Structure]]

## What are temporal hours?

The historical daylight system divides the time from sunrise to sunset into twelve unequal hours. The night was traditionally divided into four night watches. Gordon's Sun Clock can show both this four-watch night system and, optionally, a twelve-part unequal night-hour display.

Because day and night length change through the year, the duration of these units changes as well. See also:
- [[Temporal Hours]]

## Why do temporal hours appear as “6.2ἡ ≈ ¼7”?

Temporal hours in Sun Clock are counted from **0.0 to 11.9**. The full number shows the most recently completed, or announced, hour, and the decimal part shows the progress towards the next one.

Thus “the sixth hour” corresponds to **6.0**, while **6.1–6.9** describe the approach towards **7.0**. The notation (≈ ¼7, ½7, ¾7) names the next hour and indicates how far the current hour has advanced. The same counting logic still exists in German dialects and, for example, in Russian: “half three” means 14:30, “quarter three” means 14:15, and “three quarters three” means 14:45, all referring to the approach towards the next completed hour.

So **6.2ἡ ≈ ¼7** means shortly after **6.0**, about a quarter of the way from **6** to **7**.

## How do I use Sun Clock as a wall clock?

Sun Clock works especially well as a wall clock on an Android tablet. See [[Wall Clock]] for setup and recommendations.

## What is the circle with a letter on the dial?

The circle indicates that one of the major meteor showers is currently active. The letter identifies the shower, such as P for the Perseids or G for the Geminids.

The circle marks the **radiant**, the point in the sky from which the meteors appear to originate. 

**A red circle means that favourable astronomical viewing conditions are expected during at least one of the coming nights.** Actual visibility also depends on the weather!

## What is the dashed area?

During major meteor showers, Sun Clock marks the part of the sky where meteors are especially likely to appear. The dashed area marks the part of the sky where meteors are especially likely to appear. It may currently be shown in grey because observing conditions are unfavourable. 

When conditions improve, taking into account the positions of the Sun and Moon, the altitude of the radiant and other factors, the dashed area turns red as well.

Meteors can also appear outside this area. (More information about the shower is available on page 3.)

## Why does the Sun detach from its pointer near the horizon, and why do Sun and Moon cross so quickly?

Sun Clock draws the Sun and Moon around five times larger than they appear in the real sky, so that rise and set remain clearly visible on the dial. The pointer marks the astronomical position of the object's centre. Near the horizon, however, the enlarged disc is moved separately and slightly delayed, allowing its visible edge to touch and cross the horizon at the correct rise or set moment according to its depicted size, instead of sinking halfway through the horizon.

The underlying astronomical calculation is unchanged; only the enlarged visual disc is adjusted near the horizon.

## Why is Gordon's Sun Clock so large?

The Android/Python implementation includes its own runtime and astronomical data so that it can work offline. The JPL build contains, among other things:

- the Python runtime and Kivy framework through Python-for-Android;
- Skyfield, NumPy and jplephem;
- the JPL DE440s ephemeris;
- global timezone geometry data;
- planet images and several font sets.

The browser/PWA implementation, **Astronomical Clock**, does not carry DE440s. It calculates locally with VSOP87 and IAU 2000B and is therefore much lighter and faster, with lower astronomical precision than the JPL build but sufficient precision for normal clock use.

## I do not have an Android device.

Use [Astronomical Sun Clock / Astronomical Clock](https://astronomicalclock.eu/). It runs in the browser on phones, tablets and computers and can be installed as a PWA. Its function set is nearly the same as Gordon's Sun Clock, it supports live time travel, and Sun-based alarms are currently the main missing function.

## Can I use Sun Clock to observe the real sky?

Yes. If you face south in the Northern Hemisphere and hold the device in front of you, the sky on the dial corresponds to the real sky. Objects shown higher on the screen are higher above the horizon; objects on the left and right correspond to the respective sides of the view.

The dial shows the sky as a cylindrical silhouette. Because a three-dimensional sky is mapped onto a flat screen, distances near the left and right edges appear compressed compared with reality.

## What is the red dot on the dial?

The dot indicates the direction in which the back of your mobile device is pointing, including its altitude above the horizon.

A very small grey square indicates whether the direction is towards the front or back of the dial (same as with the stars). Optionally, a grey line shows the corresponding azimuth across the sky.

You can change the display under **Settings → Functions → Compass**:

- **Automatic:** The app devices the mode.
- **On:** Displays the azimuth line additionally to a dot.
- **Dot:** Shows only the dot and square.
- **Off:** Disables the compass.

This feature requires orientation sensors and may need your permission. Compass accuracy depends on the device and can be affected by nearby magnetic fields. If reliable sensor readings are unavailable, the marker disappears.

## Why are no weather singularities shown for my location?

Weather singularities are recurring weather patterns associated with particular times of the year, such as regional cold spells or warm periods.

These rules for local events are not yet available for every region (currently Germany only). But advanced users can [create their own](https://github.com/gaxmann/gordonssunclock/wiki/Create-Your-Own-Rules) regional rule sets.

Even where a rule set exists, an event is only displayed when the relevant period and weather conditions match. On page 4 of the app you can see in the status log when the next event is approaching for your current location (if there is any).

## Why is phenology not available at my location?

[Phenology](https://github.com/gaxmann/gordonssunclock/wiki/Phenological-Seasons) describes the biological seasons based on recurring events in nature, such as flowering, fruit ripening and leaf fall.

Astronomical Clock currently only uses observation data from the **German Weather Service (DWD)**. Consequently, this feature is geographically limited to Germany.

If I receive support and well-organised links or data, I’d be happy to extend the listing to include other countries.


[The Dial >](The-Dial)
