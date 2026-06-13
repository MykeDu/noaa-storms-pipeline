# NOAA Storms Pipeline - Automated Data Pipeline

A one-command pipeline that downloads a year of NOAA Storm Events data, converts it to GeoParquet, and lands it ready for analysis in DuckDB, GeoPandas, or QGIS.

## What it does

`pipeline.sh` takes a year (default: 2024), pulls the raw `details` file from NOAA's public archive, decompresses it, and converts it to a single GeoParquet file at `data/processed/storms_{YEAR}.parquet`.

Total runtime: about 90 seconds for a typical year on a home internet connection.

## The data

- **Source:** [NOAA Storm Events Database](https://www.ncei.noaa.gov/data/storm-events/)
- **License:** Public domain (US federal data)
- **What's in it:** every recorded storm event in the United States for the given year, including type, location, and damages

## How to run it

Requires GDAL (for `ogr2ogr`) and standard Unix utilities (`curl`, `gunzip`).

```bash
git clone https://github.com/MykeDu/noaa-storms-pipeline.git
cd noaa-storms-pipeline
chmod +x pipeline.sh
./pipeline.sh
```

To run for a specific year:

```bash
./pipeline.sh 2023
```

## What I learned
- installing osgeo4w on a windows 11 workstation to access GDAL
- how to layout bash script to transform raw geospatial data and converts it into a format 
ready for further analysis.
- Bourne Shell (#!/bin/sh) vs Bash (#!/bin/bash)

Getting GDAL to behave was cumbersome for me.  In the future I would like to explore a docker image that has GDAL pre-installed.

Tip: Always match your shebang to the intended shell:
- #!/bin/sh # POSIX shell
- #!/bin/bash # Bash shell

This ensures the correct interpreter runs your script and avoids unexpected behavior.

## Stack

- bash
- curl
- GDAL / ogr2ogr
- GeoParquet

