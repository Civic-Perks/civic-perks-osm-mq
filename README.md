# Martinique — OpenStreetMap places and cities

The named places and the cities of **Martinique** (MQ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 11,730 places in 1 part(s) of this repository
- 679 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **15 towns** and 663 smaller settlements, 679 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Fort-de-France | city | 14.6028 | -61.0677 |
| Ducos | town | 14.5743 | -60.9719 |
| Gros-Morne | town | 14.7100 | -61.0060 |
| La Trinité | town | 14.7380 | -60.9646 |
| Le François | town | 14.6150 | -60.9029 |
| Le Lamentin | town | 14.6146 | -61.0018 |
| Le Marin | town | 14.4711 | -60.8702 |
| Le Robert | town | 14.6776 | -60.9390 |
| Le Vauclin | town | 14.5453 | -60.8399 |
| Rivière-Pilote | town | 14.4870 | -60.9033 |
| Rivière-Salée | town | 14.5277 | -60.9788 |
| Saint-Esprit | town | 14.5623 | -60.9327 |
| Saint-Joseph | town | 14.6704 | -61.0385 |
| Sainte-Luce | town | 14.4683 | -60.9215 |
| Sainte-Marie | town | 14.7833 | -60.9930 |
| Schœlcher | town | 14.6169 | -61.1005 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
