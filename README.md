# Data Literacy 2026/2027
<!-- LTeX: language=en -->
[GitHub repository](https://github.com/SvenHagenbusch/DataLiteracy)

## Main idea

Artificial light can alter the behavior of migrating birds: radar observations in New York showed birds concentrating and circling around an illuminated installation ([Van Doren et al., 2017](https://doi.org/10.1073/pnas.1708574114)). We will combine Movebank GPS tracks with satellite nighttime-light data to examine whether flight speed and paths vary with the brightness of the landscape.

### Research question and hypothesis

We hypothesize that flight speed and location choices decrease more with increasing radiance at night than during the day. We will interpret the result as an association, not a causal effect.

### Datasets and scope


| Dataset | Coverage and intended use |
| --- | --- |
| [LifeTrack white storks](https://doi.org/10.5441/001/1.4192t2j4_2) | Europe, 2015–2023: 108 birds and 12,789,862 location records. |
| [Greater white-fronted geese](https://doi.org/10.5441/001/1.31c2v92f) | Western Europe to the Russian Arctic: 65 birds and 81,401 location records. |
| [Wood storks](https://doi.org/10.5441/001/1.r0h6725k) | Southeastern United States, 2004–2019: requires global light data. |
| [European nighttime lights](https://doi.org/10.5281/zenodo.18183306) | Corrected annual VIIRS radiance for 2012–2024. |
| [EOG VIIRS nighttime lights](https://eogdata.mines.edu/products/vnl/) | Global annual and monthly products for tracks outside Europe. |

### Proposed analysis

We will identify migration and flight segments, calculate speed from consecutive GPS fixes, and match locations and years to radiance. If enough comparable day and night flights exist, we will model speed using radiance, time of day and their interaction, accounting for repeated observations from each bird. Maps and plots will show track coverage, radiance and estimated associations.

White storks use daytime thermals for soaring ([Nagy et al., 2018](https://doi.org/10.1098/rstb.2017.0011)), so nighttime flight coverage needs checking. If a day–night comparison is not feasible, we will instead describe where and when tracked birds encounter brighter areas.

### Limitations

Annual radiance does not measure the light experienced during a particular flight. Weather, terrain, habitat and flight behavior can affect speed and routes, and daytime and nighttime flights may not be comparable. Sampling gaps can also hide movement between fixes.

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
* How have the migration timing and geographical routes of selected migratory bird species changed over the past 10–15 years, and to what extent are these changes associated with climate conditions?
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