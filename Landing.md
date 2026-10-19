# Landing

**Purpose:** Review landing attempts detected inside the flight windows of one ArduPlane DataFlash BIN. Landing Analysis separates approach, preflare, flare, optional rangefinder evidence, and landing or rollout termination.

[← Wiki Home](Home)

## What you need

- One ArduPlane DataFlash `.bin` or `.BIN` log.
- Logged flight and landing-controller evidence for the approaches you want to examine.
- The APT desktop GUI. See the [README installation instructions](https://github.com/nflyernz/ArduPlaneTools#readme) if needed.

The GUI analyses every detected flight in the selected BIN. It does not require a separate file for each landing.

## Run Landing Analysis

1. Click **Choose BIN…** beside **Source BIN:**.
2. Select the aircraft BIN.
3. Open **Landing** from **Overview** or select the **Landing** tab.
4. Click **Analyse**.
5. Review each flight and landing attempt in the report panel.
6. Click **Docs** for the in-app description and glossary.

<!-- Screenshot to add: Landing tab with a selected BIN and the first detected flight/attempt visible. Suggested file: images/landing-01-attempt-overview.png. Insert using the clickable full-resolution convention in AUTHORING.md. -->

## Read the report

### Flights, landing windows and attempts

APT first scopes evidence to detected armed-flight windows. Within each flight it finds bounded landing-controller windows, then extracts individual landing attempts. A flight can contain no landing attempt, one attempt or several attempts.

**No landing attempts detected** means the log did not contain the required supported evidence inside that flight window. It does not automatically mean that no physical landing occurred or that a landing failed.

### Approach

For each attempt, the report identifies its logged time window and duration. The **APPROACH** section can include approach altitude and calculated glide-slope angle. These values describe samples retained within the detected evidence window. Terrain, wind, sensor quality and configuration affect their interpretation.

### Preflare and flare

The **PREFLARE** section can report the event time, height, airspeed, GPS groundspeed and sink rate associated with the logged preflare transition.

The **FLARE** section can report the flare-timing event, height, sink rate, airspeed, GPS groundspeed and distance to the landing target. A logged flare transition is controller evidence; it is not proof of physical touchdown.

### Optional rangefinder evidence

When supported rangefinder data exists, a separate section reports the first non-zero observation and distance, the first observation inside the configured usable range, and the point from which usable observations became continuous.

The section is omitted when suitable evidence is absent. A missing rangefinder section is not a zero-height measurement.

### Landing and rollout completion

The final section identifies how the attempt ended. Current report labels include:

- **GPS stop** — the detector observed its low-groundspeed endpoint.
- **Landing aborted** — the controller evidence indicates an aborted attempt.
- **Flight ended before landing stop detected** — the flight window ended first.

When a GPS stop is available, the report can show flare-to-stop time and distance from the target. GPS stop is rollout evidence based on groundspeed; it is not necessarily the touchdown time and does not prove wheel contact.

<!-- Screenshot to add: one complete Landing attempt showing preflare, flare, optional rangefinder evidence if available, and the termination reason. Suggested file: images/landing-02-attempt-details.png. Insert using the clickable full-resolution convention in AUTHORING.md. -->

## Limitations

Landing Analysis reports logged evidence, not a landing-quality score. Missing preflare, flare, rangefinder or stop evidence remains unavailable and is not automatically classified as a failed landing.

The analysis cannot certify touchdown quality, runway suitability, wheel contact or landing safety. Sampling rate, sensor accuracy, wind, terrain, configuration and detector boundaries can all affect the reported values.

## Related information

- [Back to the Wiki Home](Home)
- [Events](Events) — inspect landing-stage changes and flight-mode records in time order.
- [Battery Analysis](Battery-Analysis) — inspect electrical evidence for the same detected flights.
- [APT project README](https://github.com/nflyernz/ArduPlaneTools#readme)
- [Landing in-app Help source](https://github.com/nflyernz/ArduPlaneTools/blob/main/Docs/gui_help/landing/README.md)
- [Landing glossary](https://github.com/nflyernz/ArduPlaneTools/blob/main/Docs/gui_help/landing/glossary.md)
