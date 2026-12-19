# External APIs, Data Sources and Acknowledgements

## Overview

OpenWayMap is an open-source mobility API designed to integrate, normalize, and aggregate open public transport and environmental datasets into a unified interface.

The project aims to simplify journey planning, public transport navigation, travel, and leisure activities across Finland. The proposed architecture supports AI-assisted planning alongside deterministic route optimization and real-time transport analysis.

This document catalogs open-source tools and keyless public interfaces selected for the OpenWayMap MVP. Authentication-dependent, contractual, and commercial APIs are excluded from the MVP specification.

### Selected MVP Architecture

| Component | Role |
|---|---|
| Fintraffic GTFS | National public transport schedules, routes, and stops |
| OpenWayMap Routing Engine | Deterministic route calculation, transfer analysis, and journey optimization |
| OpenStreetMap / Geofabrik | Geographic data and Finnish OSM extract |
| Leaflet.js | Interactive map and transport visualization |
| Digitransit MQTT, HSL HFP, Digitraffic, and Föli | Real-time transport telemetry, where available |
| Finnish Meteorological Institute and Digitraffic Weather | Meteorological and road weather data |

The public OpenWayMap API will normalize external data and expose it independently of the underlying providers. Internal backend algorithms will compute and optimize routes using synchronized schedules, geographic data, and available real-time feeds.

No external routing engine or hosted third-party routing API is required for the proposed MVP.

### Verified Keyless Data Sources

The following endpoints were tested on 19 December 2026 without API keys, tokens, accounts, or credentials. Observed HTTP status codes reflect endpoint availability during testing, not implementation status or guaranteed future uptime.

| Source | Data | Observed HTTP status |
|---|---|---|
| [Fintraffic GTFS](https://mobility.mobility-database.fintraffic.fi/static/finland_gtfs.zip) | Finnish public transport routes, stops, and timetables | 206 Partial Content (HTTP Range request) |
| [Digitraffic Train GPS](https://rata.digitraffic.fi/api/v1/train-locations/latest) | Train coordinates and speed | 200 OK |
| [Digitraffic Railway GraphQL](https://rata.digitraffic.fi/api/v2/graphql/graphql) | Selective queries for railway data | 200 OK (GraphQL data returned) |
| [Railway Stations](https://rata.digitraffic.fi/api/v1/metadata/stations) | Railway station metadata | 200 OK |
| [Föli SIRI](https://data.foli.fi/siri/vm) | Turku public transport vehicle positions | 200 OK |
| [Digitraffic Weather](https://tie.digitraffic.fi/api/weather/v1/stations) | Road weather station metadata | 200 OK |
| [FMI Open Data](https://opendata.fmi.fi/wfs) | Weather observations and forecasts (WFS stored queries) | 200 OK |
| [Digitraffic Marine AIS](https://meri.digitraffic.fi/api/ais/v1/locations) | Vessel positions | 200 OK |
| [OpenStreetMap API](https://api.openstreetmap.org/api/0.6/map) | Geographic data within a small bounding box | 200 OK |
| [Nominatim](https://nominatim.openstreetmap.org/search) | Address and place search | 200 OK |

Digitraffic requests require `gzip` support. The `Digitraffic-User` header identifies the client and is not an API key. The FMI check queried available WFS stored queries.

### Quick GTFS Availability Check

Fetch only the first 1,024 bytes instead of downloading the national archive:

```bash
curl -sS -L --range 0-1023 -D - -o /dev/null \
  'https://mobility.mobility-database.fintraffic.fi/static/finland_gtfs.zip'
```

Expected response headers (verified on 19 December 2026):

```http
HTTP/2 206
content-length: 1024
content-range: bytes 0-1023/540989266
```

`206 Partial Content` confirms byte-range delivery; it does not indicate missing data. Archive size changes when datasets update. Treat this check as an availability probe, not a full GTFS synchronization.

## 1. Fintraffic Static GTFS

**Provider:** Fintraffic

**Data format:** GTFS (static ZIP archive)

The keyless national static GTFS archive aggregates routes, stops, operators, and schedules across Finland without registration.

**Intended use in OpenWayMap:**

- National timetable synchronization.
- Independent local storage and normalization.
- Deterministic route calculation and transfer validation.
- Historical schedule analysis.

**Download (no API key):**

```bash
curl -fL 'https://mobility.mobility-database.fintraffic.fi/static/finland_gtfs.zip' \
  -o finland_gtfs.zip
```

**Resources:**

- [National GTFS dataset (ZIP)](https://mobility.mobility-database.fintraffic.fi/static/finland_gtfs.zip)
- [Mobility Database](https://mobility.mobility-database.fintraffic.fi/en)
- [Fintraffic](https://www.fintraffic.fi/en)

## 2. Real-Time Transport and Telemetry

### 2.1 Digitransit MQTT

**Providers:** Digitransit and participating transport authorities/operators

**Protocol:** MQTT over TLS

**Data format:** GTFS-Realtime / Protocol Buffers

Distributes live vehicle positions for participating networks without API keys.

**Broker:** `mqtt.digitransit.fi:8883`

**Example subscription topics:**

- `/gtfsrt/vp/Vaasa/#`
- `/gtfsrt/vp/IngvesSvanback/#`

This interface uses MQTT rather than REST or GraphQL. Feed identifiers and topic coverage must be verified before implementation. Live broker connectivity was not verified in the initial test environment.

**Resources:**

- [Vehicle position API](https://digitransit.fi/en/developers/apis/5-realtime-api/vehicle-positions/)
- [MQTT documentation](https://digitransit.fi/en/developers/apis/5-realtime-api/vehicle-positions/digitransit-mqtt/)

### 2.2 Digitraffic Railway API

**Provider:** Fintraffic

**Interfaces:** REST, GraphQL, and MQTT

**Data license:** CC BY 4.0

Provides open railway schedules, positions, arrivals, departures, delays, disruptions, and station metadata across Finland.

**Base URL:** `https://rata.digitraffic.fi`

**REST and GraphQL request examples:**

```bash
# Latest train GPS positions
curl -fsS --compressed -H 'Digitraffic-User: OpenWayMap/0.1' \
  'https://rata.digitraffic.fi/api/v1/train-locations/latest'

# Railway station metadata
curl -fsS --compressed -H 'Digitraffic-User: OpenWayMap/0.1' \
  'https://rata.digitraffic.fi/api/v1/metadata/stations'

# GraphQL query for active trains
curl -fsS --compressed -H 'Digitraffic-User: OpenWayMap/0.1' \
  -H 'Content-Type: application/json' \
  --data '{"query":"{ currentlyRunningTrains { trainNumber departureDate } }"}' \
  'https://rata.digitraffic.fi/api/v2/graphql/graphql'
```

Verified on 19 December 2026: HTTP 200. Always inspect `errors` in GraphQL responses, as HTTP 200 does not guarantee query success.

**Resources:**

- [Railway API documentation](https://www.digitraffic.fi/en/railway-traffic/)
- [Swagger documentation](https://rata.digitraffic.fi/swagger/)

### 2.3 Digitraffic Road API

**Provider:** Fintraffic

**Interface:** REST API

**Data license:** CC BY 4.0

Supplies road traffic conditions, disruptions, road weather observations, measurements, and station metadata.

**REST request example:**

```bash
curl -fsS --compressed -H 'Digitraffic-User: OpenWayMap/0.1' \
  'https://tie.digitraffic.fi/api/weather/v1/stations'
```

Verified: HTTP 200.

**Resources:**

- [Digitraffic](https://www.digitraffic.fi/en/)
- [Road API Swagger](https://tie.digitraffic.fi/swagger/)
- [Terms of service](https://www.digitraffic.fi/en/terms-of-service/)

### 2.4 Digitraffic Marine API

**Provider:** Fintraffic

**Interface:** REST API

**Data license:** CC BY 4.0

Publishes AIS vessel positions for maritime traffic monitoring, including coastal and archipelago areas.

**REST request example:**

```bash
curl -fsS --compressed -H 'Digitraffic-User: OpenWayMap/0.1' \
  'https://meri.digitraffic.fi/api/ais/v1/locations'
```

Verified: HTTP 200.

**Resources:**

- [Digitraffic marine traffic documentation](https://www.digitraffic.fi/en/marine-traffic/)

### 2.5 Föli SIRI

**Provider:** Turku region public transport (Föli)

**Interface:** SIRI Vehicle Monitoring (JSON)

**Data license:** CC BY 4.0

Provides a keyless live vehicle monitoring feed for the Turku region. Positions may combine GPS information with operational estimates. Polling should not exceed the provider's recommended frequency of once every three seconds.

**HTTP request example:**

```bash
curl -fsS 'https://data.foli.fi/siri/vm'
```

Verified: HTTP 200.

**Resources:**

- [Föli Open Data API](https://data.foli.fi/doc/index-en)
- [SIRI Vehicle Monitoring documentation](https://data.foli.fi/doc/siri/v0/vm-en)

### 2.6 Finnish Meteorological Institute (FMI) Open Data

**Provider:** Finnish Meteorological Institute

**Interface:** WFS 2.0

**Data license:** CC BY 4.0

Provides meteorological observations and forecasts without API keys or registration.

**HTTP request examples:**

```bash
# Discover available weather queries
curl -fsS 'https://opendata.fmi.fi/wfs?service=WFS&version=2.0.0&request=listStoredQueries'

# Retrieve a weather forecast for Vaasa
curl -fsS 'https://opendata.fmi.fi/wfs?service=WFS&version=2.0.0&request=getFeature&storedquery_id=fmi::forecast::harmonie::surface::point::multipointcoverage&place=Vaasa'
```

Both requests returned HTTP 200 and XML. Check for WFS exception reports before parsing payloads.

**Resources:**

- [FMI WFS documentation](https://en.ilmatieteenlaitos.fi/open-data-manual-fmi-wfs-services)
- [Open data access without registration](https://en.ilmatieteenlaitos.fi/news/963113482)

### 2.7 HSL High-Frequency Positioning (HFP)

**Provider:** Helsinki Region Transport (HSL)

**Protocol:** MQTT over TLS

Provides high-frequency vehicle movement telemetry for the Helsinki metropolitan transport network without API keys.

**Broker:** `mqtt.hsl.fi:8883`

**Example topic:** `/hfp/v2/journey/#`

Production subscriptions should use appropriate topic filters to minimize unnecessary traffic. Live connectivity was not verified in the initial test environment.

**Resources:**

- [HSL High-Frequency Positioning documentation](https://www.digitransit.fi/en/developers/apis/5-realtime-api/vehicle-positions/high-frequency-positioning/)

## 3. Tickets and Links

No suitable keyless public API for direct ticket purchasing has been verified for the OpenWayMap MVP.

OpenWayMap therefore excludes paid or credentialed ticketing APIs from its initial implementation. Users may instead be redirected to official transport operator websites or applications.

## 4. Maps and Geographic Information

### 4.1 OpenStreetMap

**Provider:** OpenStreetMap community

**License:** ODbL

Supplies roads, paths, stops, railway infrastructure, cycling networks, buildings, and points of interest for internal routing and visualization.

The following attribution must remain visible:

`© OpenStreetMap contributors`

Public tile usage policies must be respected. Large-scale deployments may require self-hosted tiles or alternative tile infrastructure.

**REST and HTTP request examples:**

```bash
# Geographic data within a small bounding box
curl -fsS 'https://api.openstreetmap.org/api/0.6/map?bbox=21.6235,63.0967,21.6239,63.0970'

# Download the Finland OSM dataset
curl -fL 'https://download.geofabrik.de/europe/finland-latest.osm.pbf' \
  -o finland-latest.osm.pbf
```

The first request retrieves XML geographic data. The second downloads the complete Finnish OpenStreetMap extract in PBF format.

**Resources:**

- [OpenStreetMap](https://www.openstreetmap.org/)
- [Geofabrik Finland extract](https://download.geofabrik.de/europe/finland/)
- [Copyright and licensing](https://www.openstreetmap.org/copyright)
- [Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles/)
- [Attribution Guidelines](https://osmfoundation.org/wiki/Attribution_Guidelines)

### 4.2 Leaflet.js

**Original author:** Volodymyr Agafonkin

**Maintainers:** Leaflet development community

**License:** BSD-2-Clause

Open-source client-side mapping library supporting:

- Interactive maps.
- GeoJSON layers.
- Route visualization.
- Public transport stops.
- Live vehicle markers.
- Geographic overlays.

Leaflet is a visualization library, not an external geographic data API.

**Example initialization:**

```javascript
const map = L.map('map').setView([63.095, 21.616], 13);

L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '© OpenStreetMap contributors'
}).addTo(map);
```

**Resources:**

- [Official website](https://leafletjs.com/)
- [GitHub repository](https://github.com/Leaflet/Leaflet)
- [License](https://github.com/Leaflet/Leaflet/blob/main/LICENSE)

### 4.3 Nominatim

**Maintainers:** Nominatim community / OpenStreetMap Foundation

Open-source geocoding service for address and place lookup.

The public endpoint requires no API key but imposes strict usage restrictions, including a maximum request rate of one request per second. Applications must cache responses and avoid heavy traffic. Self-hosting should be considered for larger deployments.

**REST request example:**

```bash
curl -fsS -A 'OpenWayMap/0.1 (+https://github.com/AriTeilWork/OpenWayMap)' \
  'https://nominatim.openstreetmap.org/search?q=Vaasa%2C%20Finland&format=jsonv2&limit=1'
```

Verified: HTTP 200.

**Resources:**

- [Nominatim](https://nominatim.org/)
- [Public service usage policy](https://operations.osmfoundation.org/policies/nominatim/)

## 5. FINAP — National Access Point

**Maintainer:** Fintraffic

FINAP is a catalogue for discovering Finnish transport datasets, operators, and machine-readable data interfaces rather than a unified transport query endpoint.

**Intended use in OpenWayMap:**

- Discovery of additional keyless transport interfaces.
- Identification of regional transport data providers.
- Discovery of maritime and mobility data.
- Expansion of geographic coverage.

**Resources:**

- [FINAP](https://www.finap.fi/)
- [Traficom](https://www.traficom.fi/en)

## 6. Open Data Standards

| Standard | Purpose | Documentation |
|---|---|---|
| GTFS | Public transport routes, stops, and schedules | [GTFS](https://gtfs.org/) |
| GTFS-Realtime | Vehicle positions, delays, and alerts | [GTFS-Realtime](https://gtfs.org/documentation/realtime/) |
| GeoJSON | Geographic features and spatial payloads | [RFC 7946](https://www.rfc-editor.org/rfc/rfc7946) |
| MQTT | Real-time publish/subscribe telemetry | [MQTT](https://mqtt.org/) |
| OpenAPI | Standardized REST API contracts | [OpenAPI](https://www.openapis.org/) |

## 7. AI Integration and Journey Optimization

### 7.1 Deterministic Routing

OpenWayMap will compute routes internally using normalized schedules, OpenStreetMap geographic information, and available real-time updates.

Candidate methods include timetable-based routing algorithms, graph search, and multi-criteria optimization.

Route evaluation may consider:

- Journey duration.
- Number of transfers.
- Waiting times.
- Walking distance.
- Transport delays.
- Service cancellations.
- Transfer reliability.
- User-defined preferences.

Identical input data and configurations should produce reproducible results.

### 7.2 AI-Assisted Integration

Optional local or open-weight language models, retrieval-augmented generation (RAG), and predictive models may operate on traceable upstream data.

Potential applications include:

- Natural-language journey planning.
- Leisure activity recommendations.
- Transport delay forecasts.
- Transfer-risk estimation.
- Personalized route recommendations.
- Alternative journey suggestions.

AI integration will not replace deterministic routing and is not required for the core MVP functionality.

## 8. Data Attribution and Licensing

OpenWayMap source code is licensed under Apache License 2.0. This license does not supersede external dataset licenses or provider-specific usage conditions.

Where applicable, API responses should include provenance metadata:

- Upstream data provider.
- Dataset license.
- Retrieval timestamp.
- Transformation notes.
- Original source URLs.
- Provider-specific disclaimers.

## 9. Acknowledgements

The OpenWayMap project expresses its gratitude to the organizations, developers, transport operators, and open-source communities that make transport and geographic information accessible.

Special thanks to:

- Fintraffic
- Finnish Meteorological Institute
- Föli and Turku region public transport
- Geofabrik
- Digitransit
- Helsinki Region Transport (HSL)
- Traficom
- OpenStreetMap contributors
- Nominatim contributors
- Volodymyr Agafonkin
- Leaflet development community
- MobilityData
- Participating Finnish transport operators

Their contributions provide the foundation for independent and accessible mobility solutions.

OpenWayMap is an independent project. References to external organizations and technologies do not imply partnership, sponsorship, or endorsement.

## 10. Project Author and License

**Project:** OpenWayMap

**Author:** Yevhenii Nazarov

**Repository:** [AriTeilWork/OpenWayMap](https://github.com/AriTeilWork/OpenWayMap)

**License:** [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)

Copyright © 2026 Yevhenii Nazarov.