# Istanbul Emergency Assembly Zones

Boundaries, names and addresses of the designated emergency assembly areas (*acil toplanma alanları*) in Istanbul, Türkiye.

**Author:** Mehmet Boran Göksel ([ORCID 0009-0008-4472-4875](https://orcid.org/0009-0008-4472-4875))

**Source:** Disaster and Emergency Management Authority of Türkiye (AFAD)

**Published:** 23 April 2025

**Also on Kaggle:** <https://www.kaggle.com/datasets/borangoksel/istanbul-emergency-assembly-zones>

## How to cite

If you use this dataset, please credit the author by name:

> Göksel, M. B. (2025). *Istanbul Emergency Assembly Zones* [Dataset]. GitHub. https://github.com/devoidoflight/Istanbul-Emergency-Assembly-Zones

## Contents

One CSV file: `istanbul_assembly_zones - istanbul_assembly_zones.csv`

- About 21,460 rows
- 5,577 unique assembly area IDs
- 5,532 unique polygons; 45 IDs have no usable polygon

| Column | Description |
|---|---|
| *(first column)* | Row index |
| `tesis_adi` | Name of the assembly area |
| `il_adi` | Province |
| `sokak_adi` | Street |
| `ilce_adi` | District |
| `mahalle_adi` | Neighbourhood |
| `lng` | Longitude (see the notes below) |
| `lat` | Latitude (see the notes below) |
| `id` | Assembly area ID |
| `polygon_bounds` | Boundary as a WKT polygon, in longitude/latitude order |

## Before you use it

- **Remove duplicates by `id`.** The same assembly area can appear in more than one row.
- **Use `polygon_bounds` for location.** Different areas can share the same `lng`/`lat`, and that point can fall outside the area's polygon.
- **Handle missing polygons.** Some rows have an empty `polygon_bounds`.
- **Capacity is not included.**
- **This is a snapshot, not an official AFAD product.** Assembly areas can change. In an emergency, check AFAD or e-Devlet for current information.

### Example

```python
import geopandas as gpd
import pandas as pd

df = pd.read_csv("istanbul_assembly_zones - istanbul_assembly_zones.csv")
df = df.dropna(subset=["polygon_bounds"]).drop_duplicates(subset="id")

zones = gpd.GeoDataFrame(
    df,
    geometry=gpd.GeoSeries.from_wkt(df["polygon_bounds"]),
    crs="EPSG:4326",
)
```

## Used in

- Aşkın, G. D., & Aşkın, O. (2026). Walkable Access to Earthquake Assembly Points Considering Building Mass–Street Geometry (H/W) Risks: A Comparative Neighbourhood-Scale Analysis in Istanbul. *Buildings, 16*(19), 3767. <https://www.mdpi.com/2075-5309/16/19/3767>
- Massink, W., & Göksel, M. B. Out of space: Lack of safe zones deepens İstanbul's earthquake risks. *Turkey recap*. <https://www.turkeyrecap.com/p/out-of-space-lack-of-safe-zones-deepens>

## License and credit

© Mehmet Boran Göksel. This dataset is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You can use, share and adapt it, including commercially, as long as you give credit. **Please credit "Mehmet Boran Göksel" by name, not by username**, link to the source and the license, and say if you made changes.

Suggested citation:

> Göksel, M. B. (2025). *Istanbul Emergency Assembly Zones* [Dataset]. GitHub. https://github.com/devoidoflight/Istanbul-Emergency-Assembly-Zones
