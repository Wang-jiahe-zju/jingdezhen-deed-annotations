# Jingdezhen historical deed annotations

This repository contains the location-annotation tool and the fixed CSV export used as input to the historical property analysis of Jingdezhen.

| File | Contents |
| --- | --- |
| `jingdezhen_annotations.csv` | 173 geocoded records: 110 positive-price observations and 63 records used for location and counts only. |
| `jingdezhen_annotation_tool.zip` | Source code and launch scripts for the local browser-based annotation tool, with an OpenStreetMap-only reference map. |

## CSV fields

| Column | Meaning |
| --- | --- |
| `序号` | Annotation record ID. It is not a deed reference number. |
| `经度`, `纬度` | Longitude and latitude in decimal degrees (WGS84). Points are historical-place annotations, not surveyed parcel boundaries. |
| `年份` | Gregorian year used for the record. Some years were reported retrospectively in replacement deeds. |
| `交易价格（担/平方米）` | Legacy header, retained for compatibility. The study unit is **shi (石) of rice per square metre**, not dan (担). `0` marks a location/count record without a usable price and is excluded from price analysis. Positive values already include the wharf-right adjustment where applicable. |

This archive publishes the annotation-stage inputs and tool, not the full statistical reproduction package. The analytical inputs and summary reproduction code accompany the manuscript separately as S1 Data and S2 File.

## Run the annotation tool

Unzip the software archive. Use `start.bat` on Windows or `start.command` / `./start.sh` on macOS. It needs Python 3.9 or newer and runs on `127.0.0.1:8765` by default. Start with an empty working file, or place a **copy** of the CSV at `data/annotations.csv` inside the unzipped tool to view and edit the annotations without changing the published CSV.

The bundled reference map uses [OpenStreetMap contributor data](https://www.openstreetmap.org/copyright) under the Open Database License (ODbL). Related map-source files are provided inside the tool archive. The archive excludes building layers from other providers, published source images, and manuscript files.
