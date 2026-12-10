# Data Literacy 2026/2027
<!-- LTeX: language=en -->
[GitHub repository](https://github.com/SvenHagenbusch/DataLiteracy)

## Main idea

Artificial light can alter the behavior of migrating birds: radar observations in New York showed birds concentrating and circling around an illuminated installation ([Van Doren et al., 2017](https://doi.org/10.1073/pnas.1708574114)). We will combine Movebank GPS tracks with satellite nighttime-light data to examine whether flight speed and paths vary with the brightness of the landscape.

### Research question and hypothesis

We hypothesize that flight speed and location choices decrease more with increasing radiance at night than during the day. We will interpret the result as an association, not a causal effect.

### Datasets and scope

The primary sample is Eurasian curlews from the German Wadden Sea, lesser black-backed gulls provide a second test at coarser temporal resolution. Both species have documented migratory flights in daylight and darkness. [White stork soaring](https://doi.org/10.1098/rstb.2017.0011), [Curlew migration timing](https://doi.org/10.1111/acv.12817), [Gull migration timing](https://doi.org/10.1093/beheco/arr150).

| Movebank dataset | Coverage | GPS sampling during migration and intended use |
| --- | --- | --- |
| Eurasian curlews, German Wadden Sea | 23 birds, 42 migrations, 2014-2020 | Eleven Ornitela tags recorded positions every 1-15 min, with 1-min fixes in the coastal study corridor. At that spacing the tracks resolve speed along a flight leg, so they carry the main test. [Movebank data package](https://datarepository.movebank.org/entities/datapackage/aa260e37-8ff6-4366-9918-91346785b8f9), [Tracking methods](https://doi.org/10.1186/s40462-021-00252-y) |
| Lesser black-backed gulls, southern North Sea (LBBG_ZEEBRUGGE) | 162 birds tagged in Belgium and the Netherlands, 2013-2023 | In the published 2013-2017 cohort, tags were set to 10-30 min outside the breeding season. At this spacing most landscape variation is averaged out between fixes, so these tracks support mean speed per flight leg rather than speed against local brightness. [Movebank study](https://www.movebank.org/cms/webapp?gwt_fragment=page=studies,path=study985143423), [GPS files by year](https://doi.org/10.5281/zenodo.3540799), [Tracking methods](https://doi.org/10.1038/s41598-018-23605-x) |

Each fix will be matched to corrected annual VIIRS nighttime radiance for its pixel and year, 2012-2024, from the European product, and to the global annual or monthly product for tracks outside Europe. [European radiance data](https://doi.org/10.5281/zenodo.18183306), [Global EOG VIIRS products](https://eogdata.mines.edu/products/vnl/)

### Verified day and night flights

The GPS files contain the following spring flights. The sample is four flights from two birds, enough to confirm that both periods occur in the archives, not enough for the within-bird comparison. [Curlew data package](https://datarepository.movebank.org/entities/datapackage/aa260e37-8ff6-4366-9918-91346785b8f9), [Gull GPS archive, 2021 file](https://doi.org/10.5281/zenodo.3540799)

| Individual | Flight window (UTC) | GPS fixes | Median gap | Displacement |
| --- | --- | ---: | ---: | ---: |
| Curlew-4163161-Cuxhaven | 26-27 Apr 2020, night | 373 | 1 min | 432 km |
| Curlew-4163161-Cuxhaven | 27 Apr 2020, day | 518 | 1 min | 540 km |
| Gull L914275 | 22-23 Mar 2021, night | 28 | 20 min | 269 km |
| Gull L914275 | 23 Mar 2021, day | 23 | 20 min | 265 km |

### Proposed analysis

1. **Select migratory flights.** Keep fixes during sustained displacement and drop stopovers and local foraging, identified as runs of consecutive fixes that stay within a few kilometres of one another. Report the number of birds, flight hours and radiance range for day (solar elevation above 0°), twilight (0° to −6°) and night (below −6°). Count the individuals with both day and night flights over an overlapping radiance range; that count sets the size of the within-bird comparison.
2. **Build segments.** Split each track at gaps longer than the scheduled interval of the tag and at stopovers. Compute ground speed from consecutive positions (great-circle distance over elapsed time) so that both tag types enter the model the same way, then assign each segment the radiance of its pixel and year.
3. **Model speed.** Fit ground speed in km/h as a function of log radiance, period (day or night) and their interaction, with a random intercept per individual and per flight. A mixed model separates the day/night contrast from individual differences only if enough birds fly in both periods. If they do not, we drop the interaction and report where and when tracked birds meet brighter areas.
4. **Test the result.** Refit with twilight removed, with one GPS interval per species, and with wind support from ERA5 added through Movebank Env-DATA. Report how far the radiance coefficient moves between these fits.
5. **Show the coverage.** Plot flight hours per radiance bin and the radiance range covered by day and night flights, so that the overlap between the two periods is visible.

### Limitations

- Annual radiance is a cell-year mean, not the light a bird met on a flight. Day and night flights of one individual are compared across cells and years, not within a single night.
- Ground speed also responds to wind support, topography and flight mode. Without these covariates the radiance coefficient carries their effect; ERA5 wind through Movebank Env-DATA is the covariate we add in the sensitivity fit.
- Daytime and nighttime flights differ in bird state (fuel load, position in the migration, departure or arrival), so a day-night difference in slope is not evidence of light on its own.
- At 10-30 min spacing the gull positions skip the landscape between fixes, and gaps of several hours hide whole sections of a route.

---

### Further project Ideas

#### 1. Citizen Science vs. GPS Telemetry (Sampling & Observer Bias)

* **Concept:** Compare birdwatching sightings from GBIF or eBird with GPS tracks from Movebank for the same migrating birds, region, and timeframe. For example, use white storks.
* **Data Literacy focus:** Sampling bias. Compare actual migration routes with observations concentrated near roads, lookout towers, and urban areas.
* **Falsifiable hypothesis:** Citizen-science records overestimate migration route use near roads and settlements relative to GPS tracking data. The hypothesis is falsified if spatially normalized distances to infrastructure do not differ beyond the chosen significance threshold.

#### 2. The "Weekend Effect" in Birdwatching (Effort Normalization)

* **Concept:** Analyze birdwatching checklists from GBIF or eBird across weekdays to measure how work and free-time schedules affect biodiversity metrics.
* **Data Literacy focus:** Measurement bias and confounding. Correct for uneven observation effort, including the number of observers, survey duration, and distance traveled on weekends.
* **Falsifiable hypothesis:** The apparent weekend increase in rare-species sightings disappears after normalization by checklist count, duration, and distance traveled. The hypothesis is falsified if a weekend increase remains beyond the chosen significance threshold.

#### 3. GPS Sampling Gaps & Weather Drift (Missing Data Mechanisms)

* **Concept:** Analyze Movebank trajectories annotated with meteorological data from ECMWF through Env-DATA. Examine crosswind drift alongside telemetry dropouts.
* **Data Literacy focus:** Missing not at random (MNAR). Solar-powered GPS trackers may transmit less frequently during overcast or stormy weather, omitting wind-driven detours from the data.
* **Falsifiable hypothesis:** Intervals between consecutive GPS fixes increase during cloud cover or storms, causing unadjusted trajectory calculations to underestimate flight distances. The hypothesis is falsified if sampling rates do not vary with weather conditions.

#### 4. Is climate change affecting bird migration (timing, routes)?
* **Concept:** Search moving data from 2-3 bird species in Movebank over 10-15 years and see if there are changes.
* How have the migration timing and geographical routes of selected migratory bird species changed over the past 10-15 years, and to what extent are these changes associated with climate conditions?
* Also get some historical climate data
* Birds: White stork (Ciconia ciconia); Common cuckoo (Cuculus canorus); Barn swallow (Hirundo rustica); European honey buzzard (Pernis apivorus)
* Spatial analysis of changes in migration routes, Start and arrival time of migration, What was temperature at the times...

#### 5. How much of animal behaviour do we miss when we don't collect data continuously?
- **Concept:** pick several dataset of distinct animals from Movebank and analyse their movement (distance, movement speed, activity patterns, rout complexity etc.) for each of them we how would our conclusions about their movement change if we only tracked them every $x$ minutes for a few values of $x$
- How well are we able to approximate the missing data?
- We can take any datasets with movement data, for example Noctural Bats, Manta or any of the other species

#### 6. How much do we loose by averaging animals?
- **Concept:** pick any dataset, preferably more for more species (Elephants, Bats, Mantas etc.), what happens when we analyse a population as one average animal, or clusters of similar animals, instead of looking at each individual
- are there any clusters in the data? There should be (young animals probably move more than old, male vs female, food-rich area vs food-poor area...)
- what about outliers? 

---
### AI Disclaimer
We used the following tools:

| **Model**          | **Access**   | **User**        | **Reason** | **Verification**                                            |
|--------------------|--------------|-----------------|------------|-------------------------------------------------------------|
| Gemini 4 Neon High | Subscription | Sven Hagenbusch | Ideation   | Own research, giving inputs, checking any mentioned sources |
| GPT-6.1 Terra      | Subscription | Sven Hagenbusch | Ideation   | Own research, giving inputs, checking any mentioned sources |
|                    |              |                 |            |                                                             |