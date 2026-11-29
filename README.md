# DataLiteracy

## Project Ideas

### 1. Citizen Science vs. GPS Telemetry (Sampling & Observer Bias)

* **Concept:** Compare birdwatching sightings from GBIF or eBird with GPS tracks from Movebank for the same migrating birds, region, and timeframe. For example, use white storks.
* **Data Literacy focus:** Sampling bias. Compare actual migration routes with observations concentrated near roads, lookout towers, and urban areas.
* **Falsifiable hypothesis:** Citizen-science records overestimate migration route use near roads and settlements relative to GPS tracking data. The hypothesis is falsified if spatially normalized distances to infrastructure do not differ beyond the chosen significance threshold.

### 2. The "Weekend Effect" in Birdwatching (Effort Normalization)

* **Concept:** Analyze birdwatching checklists from GBIF or eBird across weekdays to measure how work and free-time schedules affect biodiversity metrics.
* **Data Literacy focus:** Measurement bias and confounding. Correct for uneven observation effort, including the number of observers, survey duration, and distance traveled on weekends.
* **Falsifiable hypothesis:** The apparent weekend increase in rare-species sightings disappears after normalization by checklist count, duration, and distance traveled. The hypothesis is falsified if a weekend increase remains beyond the chosen significance threshold.

### 3. Light Pollution as a Migratory Trap (Data Fusion & Confounding)

* **Concept:** Combine night-active bird migration paths from Movebank with nighttime light imagery from VIIRS and land-cover maps from CORINE.
* **Data Literacy focus:** Confounding variables and spatial alignment. Separate attraction to artificial light from geographic overlap, such as cities located along river or coastal flyways.
* **Falsifiable hypothesis:** Night-active birds deviate farther from straight-line paths or reduce flight speed in brightly lit corridors more than in dark corridors with comparable topography. The hypothesis is falsified if topography and waterways account for the trajectory patterns.

### 4. GPS Sampling Gaps & Weather Drift (Missing Data Mechanisms)

* **Concept:** Analyze Movebank trajectories annotated with meteorological data from ECMWF through Env-DATA. Examine crosswind drift alongside telemetry dropouts.
* **Data Literacy focus:** Missing not at random (MNAR). Solar-powered GPS trackers may transmit less frequently during overcast or stormy weather, omitting wind-driven detours from the data.
* **Falsifiable hypothesis:** Intervals between consecutive GPS fixes increase during cloud cover or storms, causing unadjusted trajectory calculations to underestimate flight distances. The hypothesis is falsified if sampling rates do not vary with weather conditions.

### 5. Is climate change affecting bird migration (timing, routes)?
* **Concept:** Search moving data from 2-3 bird species in Movebank over 10-15 years and see if there are changes.
* How have the migration timing and geographical routes of selected migratory bird species changed over the past 10–15 years, and to what extent are these changes associated with climate conditions?
* Also get some historical climate data
* Birds: White stork (Ciconia ciconia); Common cuckoo (Cuculus canorus); Barn swallow (Hirundo rustica); European honey buzzard (Pernis apivorus)
* Spatial analysis of changes in migration routes, Start and arrival time of migration, What was temperature at the times...
