# Create Your Own Rules

**Available only in Astronomical Clock, the web/PWA version.** Custom weather-singularity rules are not available in the other versions of Gordon's Sun Clock.

You can develop and test a regional rule set (*mod*) without changing the application code. A rule set is a JSON document defining where and when particular weather patterns should be checked and which forecast conditions count as a match.

## Try a rule set

1. Open page 2 in Astronomical Clock and expand section 4, **Functions**.
2. Under **Singularities**, open **Custom Rules**.
3. Paste or edit your JSON in the text area and choose **Check and Save**.

The app checks the JSON with its existing mod validation. If it is valid, the **original JSON text is stored unchanged in your browser's `localStorage`**. When the current location matches your local rule set, it takes precedence over the supplied regional rule set. Nothing is uploaded by this action; the local copy stays in that browser.

## JSON format

A mod specifies its regional coverage and a set of seasonal events with their recognition conditions. Use only fields and conditions supported by the app. The full specification and an example are in the **[rule-set JSON format reference](https://github.com/gaxmann/astronomicalclock/blob/master/mod/weather-singularities-mod-api-1.md)**.

## Developing a rule from historical weather

A good starting point is a traditional local weather saying. Compare it with about **20+ years of historical weather data**, check whether the claimed pattern actually stands out, and only then derive thresholds for a forecast-based rule. The [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) is one possible data source. An LLM can help with the investigation and prepare a JSON file. Numerical findings must come from real data.

See the **[LLM example prompt: January midwinter](https://github.com/gaxmann/astronomicalclock/blob/master/mod/LLM-example-prompt.md)** for a step-by-step method from the initial hypothesis to a testable rule set.

When sharing a mod, please include the region, source of the original weather rule, data source, years examined, number of matching years and the results of any independent validation. A rule that cannot be confirmed (or can be, if the period is stretched) is also a useful finding.

[GPS Synchronisation >](GPS-Synchronisation)
