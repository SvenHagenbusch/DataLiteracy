# Nighttime radiance and spring migration paths of Eurasian curlews
<!-- LTeX: language=en -->

[GitHub repository](https://github.com/SvenHagenbusch/DataLiteracy)

## Research question

Radar observations showed that migrating birds circled an illuminated installation in New York and dispersed after the lights went out. [Van Doren et al. (2017)](https://doi.org/10.1073/pnas.1708574114). GPS tracking of Cory's shearwater fledglings found more tortuous flights over brighter areas at night. [Rodríguez et al. (2022)](https://doi.org/10.3389/fevo.2021.786557).

**How is artificial light at night associated with the flight paths of spring-migrating Eurasian curlews, and does this association differ between day and night and across years?**

We study spring migration from the German Wadden Sea through the coastal corridor toward the western Baltic Sea. We describe flight paths with path straightness (straight-line distance divided by flown distance over a fixed window as primary outcome), ground speed and flight altitude. If artificial light disrupts nocturnal navigation, paths over brighter areas should be less straight at night than over dimmer areas. We expect a smaller or no difference during daylight. We also test whether this night-day difference changes across the tagging years (2014 to 2020) and follows the annual radiance at the route. This year test is exploratory because only 12 birds have repeat migrations and the subset with 1-minute fixes is smaller.

## Data sources

| Input | Files, coverage, and use |
| --- | --- |
| Eurasian curlew GPS tracks | The Movebank archive for *Migrating curlews on schedule* contains GPS timestamps, coordinates, altitude and bird IDs. The source study reports 42 spring migrations from 23 birds with data, tagged between 2014 and 2020. 12 birds performed repeat migrations in consecutive years. Eleven birds carried Ornitela tags, which recorded fixes every minute inside the coastal geofence from the German Wadden Sea to the western Baltic Sea (otherwise 1 to 15 minutes), 12 carried Skua tags with a maximum resolution of 15 minutes. The 1-minute Ornitela fixes support the flight-path metrics, the repeat birds support the year comparison. [Dataset DOI](https://doi.org/10.5441/001/1.715k46g2), [Movebank archive](https://datarepository.movebank.org/entities/datapackage/aa260e37-8ff6-4366-9918-91346785b8f9), [Tracking methods and study area](https://doi.org/10.1186/s40462-021-00252-y) |
| Nighttime radiance | Moravec et al.'s European VIIRS Day/Night Band dataset, version 1.0.0, provides annual median radiance grids for 2012 to 2024 in nW/cm²/sr. Use the GeoTIFFs in `VIIRS_DNB_EUROPE_DOS_MW_v1.zip` for the years represented in the retained tracks. Match each flight window to the radiance of its midpoint pixel in that year; use the same grid for day and night fixes. [Zenodo data and file documentation](https://zenodo.org/records/18183306) |

A pilot check found daylight and nighttime flight segments for the same curlew in April 2020, with a median interval of one minute. The number of birds with comparable tracks in both periods is still open. [Movebank data](https://doi.org/10.5441/001/1.715k46g2)

If the 1-minute curlew subset is too small for the year comparison, the open Eurasian oystercatcher GPS archive (202 birds, 2008 to 2021, 6.0 million fixes at 5 to 15 minutes or hourly. Dutch Wadden Sea to Scandinavia and Russia) is a coarser multi-year fallback. [Data paper](https://doi.org/10.3897/zookeys.1123.90623), [Vlieland dataset (largest of the six)](https://doi.org/10.5281/zenodo.5653891)

## Subgoals and analysis

1. **Label flight windows.** Sort GPS fixes by bird and UTC timestamp, remove duplicates, and separate sustained migratory flights from stopovers and local movements. Calculate solar elevation at each fix. Define daylight as above 0° and night as below -6°, and exclude twilight and windows that span both periods. Split the 1-minute Ornitela flights into fixed windows (for example 10 minutes) that meet the interval rule.

2. **Measure flight paths and match radiance.** For each window, calculate path straightness (straight-line distance between the first and last fix divided by summed step distance), ground speed from consecutive positions (km/h) and mean altitude (m). Match each window to the radiance of its midpoint pixel and year, flag missing altitude or radiance. Count birds, flights and windows by period, brightness and year.

3. **Compare brighter and dimmer areas within birds.** Group windows into 25 km squares in an equal-area projection. Within each bird and square, keep the radiance range shared by day and night, split it at the pooled median, and keep squares with observations in both brightness groups during both periods. Calculate the brighter-dimmer difference in median path straightness for each period, with ground speed and altitude as secondary outcomes. Subtract the daytime difference from the nighttime difference, average across qualifying squares within each bird, and plot one estimate per bird. Repeat with the grid shifted by half a cell and with alternative window lengths.

4. **Compare years.** For birds with qualifying day and night flights in more than one year, calculate the night-day contrast for each bird-year. Plot it against year and against the mean annual radiance of the squares used. Separately, plot mean annual radiance along the tracked corridor for 2012 to 2024 to show whether exposure changed.

If only one bird qualifies for step 3, report its result as a case study. If no bird qualifies, map track coverage and plot flight hours by radiance and period. Report the median and range of the bird estimates when available, including estimates near zero.

## Limitations

Annual satellite radiance describes typical nighttime brightness at a location and year. An annual median smooths over short-term changes in lighting, including holiday lights, and our analysis uses spring migration only (April to May). The light a bird encounters also depends on conditions during the flight, including cloud cover, moon and altitude. Coastlines, crosswinds and flight mode can affect path metrics and may differ between the sampled routes or time periods. The day-night and year contrasts are observational comparisons within and across individuals, so the analysis estimates associations rather than a causal effect.

## Work plan and deliverables

| Weeks | Deliverable |
| --- | --- |
| 1 to 2 | Clean and label GPS tracks; compute flight-path windows and radiance values; count the qualifying sample. |
| 3 to 5 | Calculate the within-bird day-night contrasts and the exploratory year comparison, and check sensitivity to the grid and window length. |
| 6 to 8 | Prepare a figure with a route map and the main comparison or coverage plot. Coordinate the report and defense rehearsal. |




### AI Disclaimer
We used the following tools:

| **Model**          | **Access**   | **User**        | **Reason** | **Verification**                                            |
|--------------------|--------------|-----------------|------------|-------------------------------------------------------------|
| Gemini 4 Neon High | Subscription | Sven Hagenbusch | Ideation   | Own research, giving inputs, checking any mentioned sources |
| GPT-6.1 Terra      | Subscription | Sven Hagenbusch | Ideation   | Own research, giving inputs, checking any mentioned sources |
