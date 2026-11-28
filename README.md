# Serverless Data Lake

A standalone serverless data lake on AWS — the "something cool with S3" build.

Live demo: [Earthquake globe](https://steveawsgray-gif.github.io/serverless-data-lake/) — the lake's quakes plotted on a 3D globe with a time replay that loops the last two hours.

## What it does

Once an hour, a scheduled Lambda pulls a public feed and lands it in S3, partitioned by date. A Glue crawler catalogues the new files, and Athena queries them with plain SQL. No servers, no cluster — the lake only costs anything when data lands or a query runs.

## Architecture

EventBridge (hourly) → Lambda (fetch) → USGS feed → S3 raw zone → Glue crawler → Glue Data Catalog → Athena — see the diagram below.

![Serverless data lake architecture](docs/architecture-light.png)

Full design: `docs/design-brief.md`.

## The feed

USGS Earthquake Hazards Program, all-day feed — GeoJSON, updated every minute, free, no API key:

`https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson`

Each run lands one file with every quake in the last 24 hours (time, place, magnitude, depth, coordinates). Swap the `FEED_URL` variable for any other JSON feed — the pipeline doesn't care what the feed is.

## Cost

Steady state under $0.25/month. S3 storage at this volume is a few cents a month; Lambda and Athena are pay-per-use; the Glue crawler is charged per run and runs on demand only (an hourly crawler would run ~$105/month).

## Status

Applied Nov 28, 2026: 12 resources live — hourly feed landing in S3, Glue catalogue, Athena returning rows (1,312 quakes in the first query, largest mag 6.7). Live 3D globe on GitHub Pages, refreshed hourly.

## Layout

- `terraform/` — the whole stack: S3, EventBridge schedule, Lambda, IAM, Glue database + crawler, Athena workgroup
- `lambda/` — the fetcher (Python, standard library + boto3)
- `docs/` — design brief + architecture diagram
