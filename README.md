# Andorra — OpenStreetMap places and cities

The named places and the cities of **Andorra** (AD), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 1,712 places in 1 part(s) of this repository
- 180 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **8 towns** and 172 smaller settlements, 180 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Andorra la Vella | town | 42.5069 | 1.5212 |
| Canillo | town | 42.5668 | 1.5978 |
| Encamp | town | 42.5360 | 1.5836 |
| La Massana | town | 42.5442 | 1.5164 |
| les Escaldes | town | 42.5090 | 1.5404 |
| Ordino | town | 42.5562 | 1.5335 |
| Sant Julià de Lòria | town | 42.4669 | 1.4923 |
| Sornàs | town | 42.5648 | 1.5276 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
