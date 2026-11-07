# Create Your Own Rules

**Available only in [Astronomical Sun Clock](Web-app), the web/PWA version.** Custom weather-singularity rules are not available in the other versions of Gordon's Sun Clock.

You can develop and test a regional rule set (*mod*) without changing the application code. A rule set is a JSON document defining where and when particular weather patterns should be checked and which forecast conditions count as a match.

## Try a rule set

1. Open page 2 in Sun Clock and expand section 4, **Functions**.
2. Under **Singularities**, open **Custom Rules**.
3. Paste or edit your JSON in the text area.
4. Below the text area, choose whether to enable **Use Rule Set Exclusively** (checked by default), then select **Check and Save**.

The app checks the JSON with its existing mod validation. If it is valid, the **original JSON text is stored unchanged in your browser's `localStorage`**. The checkbox setting is also saved locally. Nothing is uploaded by this action; the local copy stays in that browser.

When the current location matches your custom rule set, the checkbox determines how rules are evaluated:

- **Checked:** Only your custom rule set is used, replacing any automatically selected catalogue rules for that location area.
- **Unchecked:** Your custom rules are evaluated first, followed by the automatically selected catalogue rules (if available). An event key under `events` in your JSON **completely replaces** the catalogue event with the same key, including all variants and message texts. This applies even if your custom rule produces no match: the catalogue event with that key is not evaluated as a fallback. New event keys supplement the catalogue.

## JSON format

A mod specifies its regional coverage and a set of seasonal events under `events`, with their recognition conditions. The limit is **32 events per JSON file**. The full specification and an example are in the **[rule-set JSON format reference](https://github.com/gaxmann/astronomicalclock/blob/master/mod/weather-singularities-mod-api-1.md)**.

I have always enjoyed observing and analysing the weather, particularly the phenological seasons and recurring weather singularities. Over many years, I have developed a set of rules for Germany based on these observations and analyses. You can find it here: [Weather singularities for Germany in 10 languages](https://github.com/gaxmann/astronomicalclock/blob/master/mod/de-gaxmann.json).

## Developing a rule from historical weather

A good starting point is a traditional local weather saying. Compare it with about **20+ years of historical weather data**, check whether the claimed pattern actually stands out, and only then derive thresholds for a forecast-based rule. The [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) is one possible data source. An LLM can help with the investigation and prepare a JSON file. Numerical findings must come from real data.

See the **[LLM example prompt: January midwinter](https://github.com/gaxmann/astronomicalclock/blob/master/mod/LLM-example-prompt.md)** for a step-by-step method from the initial hypothesis to a testable rule set.

When sharing a mod, please include the region, source of the original weather rule, data source, years examined, number of matching years and the results of any independent validation. A rule that cannot be confirmed (or can be, if the period is stretched) is also a useful finding.

[GPS Synchronisation >](GPS-Synchronisation)
