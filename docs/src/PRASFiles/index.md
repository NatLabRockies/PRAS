# PRAS I/O

PRASFiles.jl reads and writes system models in the `.pras` format.
Once an assessment is complete, it can also export shortfall results to JSON for analysis outside Julia.

## Loading and saving system models

We load a `.pras` file into Julia with `SystemModel`.
If we change the model, we can save a new copy with `savemodel`.
The [System Model Specification](@ref system_specification) shows both operations and the [.pras File Format](@ref prasfile) describes how the model data are organized in HDF5.

## [Shortfall result exports](@id exporting_shortfall_events)

When an assessment requests `Shortfall()` or `ShortfallSamples()`, [`saveshortfall`](@ref PRASFiles.saveshortfall) writes aggregate shortfall results for the system and each region.
For a `ShortfallEvents()` result, [`saveevents`](@ref PRASFiles.saveevents) writes system-wide and regional event summaries.

To include the individual records from the [Shortfall Events example](@ref shortfall_events) alongside those summaries, we pass `include_events=true`.

```julia
output_dir = saveevents(events, sys, "event_results"; include_events=true)
```

This call writes `pras_event_results.json` in the directory returned as `output_dir`.
In each summary, `total_events` counts all events across the Monte Carlo samples and `lolev.mean` gives the average count per sample.
With the default `include_events=false`, the file reports how many events occurred and leaves the system and regional event lists empty.

When we include individual records, we can find system-wide events in `system_events`.
For regional events, we look up the region by name in `region_results` and read its `events` array.

In this hourly model, the event in the first sample spans the timesteps beginning at midnight and 01:00 on January 1.
Shortfalls of 2 MW in the first hour and 3 MW in the second give 5 MWh of unserved energy and a peak shortfall of 3 MW.

```json
{
  "sample_id": 1,
  "start_timestamp": "2020-01-01T00:00:00.000+00:00",
  "end_timestamp": "2020-01-01T01:00:00.000+00:00",
  "duration_periods": 2,
  "energy": 5.0,
  "peak_power": 3
}
```
