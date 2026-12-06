# City Tours synthetic activity data

This dataset contains **344 simulated activities** on **22 real walking and cycling routes** in Wuppertal, Germany. It is a snapshot of the *Gesundes Tal* City Tours test, covering **24 October to 4 December 2026**. The 30 simulated participants completed 147 walks and 197 rides. The snapshot was verified on 6 December 2026.

## Files

| File | Records | What it contains |
| --- | ---: | --- |
| [Activities as CSV](data/activities.csv) | 344 | One row per completed activity, including start and finish times, distance and activity-specific estimates. |
| [Activities as GeoJSON](data/activities.geojson) | 344 | The same activities as individual line features. Each carries its route geometry and source credit. |
| [Routes as GeoJSON](data/routes.geojson) | 22 | One feature per route, with geometry, source licence and the route statistics used by the Urban Data Explorer. |
| [Route aggregates as CSV](data/route-aggregates.csv) | 22 | The numerical route statistics, including the number of activities and distinct contributors. |
| [Participants](data/participants.csv) | 30 | Dataset-local participant IDs and six simulated movement profiles, with five participants per profile. |
| [Saved routes](data/saved-routes.csv) | 141 | The routes each simulated participant saved, with creation times. Multiple activities can refer to the same saved route. |

For a map with **one line per route**, open `routes.geojson` in a GIS and style by `activity_count`. To examine a **single trip**, open `activities.geojson` and filter by `activity_id`. Activities on the same route follow the same template and overlap on the map. For example, the **Sambatrasse** feature combines **37 rides by 10 participants** with a mean active time of **31.8 minutes**.

## Reading the data

- **Identifiers.** `participant_id` joins activities and saved routes to the participant table. `saved_route_id` joins an activity to the participant's saved copy. Activity and saved-route IDs are specific to this export. `route_id` identifies the public route template. `route_key` is the geometry-based identifier used to group donations in the Urban Data Explorer.
- **Time and location.** `started_at_utc`, `completed_at_utc` and `saved_at_utc` use UTC. `local_date` is the completion date in `Europe/Berlin`. GeoJSON features use WGS 84 longitude and latitude in `MultiLineString` order.
- **Individual metrics.** The City Tours `solid-tours-demo-v1` model derives `distance_m` (rounded to 100 metres), `active_minutes` (five-minute increments), walking pace in minutes per kilometre, estimated steps and cycling speed in kilometres per hour. The timestamps give simulated elapsed time. The activity summaries give rounded active time.
- **Route statistics.** `activity_count` counts completed activities. `contributor_count` counts distinct participants on that route. `mean_distance_km` is the mean distance per activity. The worker calculates group cycling speed from total geometry-derived distance and total active hours, and walking pace from total active minutes and kilometres. Mean walking steps are rounded to the nearest hundred. Empty CSV cells and GeoJSON `null` denote unavailable values for that activity type.
- **Scope.** The participant profiles, activity schedules, steps and speeds are synthetic. Geometries come from published route templates. The export can be used offline. The route calculations were reproduced from the 344 individual features and matched against the Test Explorer's published aggregates.

## Geometry sources

The `source_credit`, `source_url`, `source_license` and `license_url` properties travel with each GeoJSON feature. City Tours selects routes and route sections from these sources and expresses them as lines. Each simulated trip reuses its selected geometry.

- **13 cycling routes** use the Stadt Wuppertal cycling network, including selected sections and combinations of segments. [Radrouten Wuppertal](https://www.offenedaten-wuppertal.de/dataset/radrouten-wuppertal) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **6 walking routes** use the hiking network of Bezirksregierung Köln, Geobasis NRW. [TFIS Wanderwege](https://ogc-api.nrw.de/tfis/v1/collections/wanderwege) · [Datenlizenz Deutschland – Zero 2.0](https://www.govdata.de/dl-de/zero-2-0)
- **3 routes** use © OpenStreetMap contributors. Their `source_url` values point to the source relations for Radschnellweg Nordbahntrasse, Beyenburger Stausee Rundweg A2 and Rundweg A2 Ronsdorfer Talsperre. [OpenStreetMap attribution](https://www.openstreetmap.org/copyright) · [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1.0/)
