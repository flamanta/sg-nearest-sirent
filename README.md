# sg-nearest-sirent
 
Find the nearest [SiReNT](https://app.sla.gov.sg/sirent/Page/ReferenceStations) CORS reference station to any WGS-84 coordinate in Singapore.
 
**Live page:** https://flamanta.github.io/sg-nearest-sirent/
 
SiReNT (Singapore Satellite Positioning Reference Network) is the GNSS reference network run by the Singapore Land Authority (SLA). This tool finds the closest of its nine stations to a point, with distance and bearing.
 
## Features
 
- Enter latitude and longitude in decimal degrees (up to 8 decimal places, about 1 mm), paste a `lat, lon` pair, or click the map
- Nearest station shown with its distance and initial bearing, plus the next-nearest station
 
## How it works
 
- **Distance:** geodesic distance on the WGS84 ellipsoid using Vincenty's inverse formula.
- **Bearing:** the initial geodesic azimuth from your point to the station, clockwise from true north.
- **Display:** distances and heights are shown to 3 significant figures; distances under 1 km are shown in metres.
 
## Limitations
 
- The coastline is simplified to about 40 m for display only. It is not used in any calculation.
 
## Data sources
 
- Station coordinates: Singapore Land Authority, [SiReNT Reference Stations](https://app.sla.gov.sg/sirent/Page/ReferenceStations).
- Coastline: Singapore Land Authority. (2017). *National Map Polygon (2026)* [Dataset]. data.gov.sg. Retrieved December 5, 2026 from https://data.gov.sg/datasets/d_29f066d67df3eae91df8a42f443863c8/view
 
## Licence
 
Code: MIT. See [LICENSE](LICENSE).
 
Data: Contains information from National Map Polygon accessed on 5 December 2026 from data.gov.sg which is made available under the terms of the [Singapore Open Data Licence version 1.0](https://data.gov.sg/open-data-licence). Station coordinates are published by SLA.
 
This is an unofficial tool and is not affiliated with or endorsed by the Singapore Land Authority.