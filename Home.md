# External APIs, Data Sources and Acknowledgements

## Overview

OpenWayMap is an open-source mobility API designed to integrate, normalize, and aggregate multiple external transport APIs into a unified interface.

The project aims to simplify journey planning, public transport navigation, ticket discovery, travel, and leisure activities across Finland. The architecture is intended to support AI-assisted planning alongside deterministic route optimization and real-time transport analysis.

This page documents potential external integrations, their capabilities, data providers, licensing conditions, and intended applications within OpenWayMap.

The initial implementation uses open datasets, self-hosted routing, and keyless public data interfaces wherever possible. The technologies below describe the agreed MVP architecture, not completed features. Authentication-dependent and commercial integrations are deferred until their access conditions have been verified.

### Selected MVP architecture

| Component | Role |
|---|---|
| Fintraffic GTFS | National public transport schedules, routes and stops |
| OpenTripPlanner | Self-hosted multimodal routing |
| OpenStreetMap / Geofabrik | Geographic data and Finnish OSM extract |
| Leaflet.js | Interactive map and transport visualization |
| Digitransit MQTT, HSL HFP, Digitraffic and Föli | Real-time transport data, where available |
| Finnish Meteorological Institute and Digitraffic Weather | Meteorological and road weather data |

The public OpenWayMap API will normalize external data and expose it independently of the underlying providers. No hosted third-party routing API is required for the proposed MVP.

### Verified keyless data sources

The following endpoints were tested on 19 December 2026 without API keys or authentication credentials. HTTP status codes describe endpoint availability during testing, not implementation status or guaranteed future availability.

| Source | Data | Observed HTTP status |
|---|---|---|
| [Fintraffic GTFS](https://mobility.mobility-database.fintraffic.fi/static/finland_gtfs.zip) | Finnish public transport routes, stops and timetables | 206 Partial Content (HTTP Range request) |
| [Digitraffic Train GPS](https://rata.digitraffic.fi/api/v1/train-locations/latest) | Train coordinates and speed | 200 OK |
| [Digitraffic Railway GraphQL](https://rata.digitraffic.fi/api/v2/graphql/graphql) | Selective queries for railway data | 200 OK (GraphQL data returned) |
| [Railway Stations](https://rata.digitraffic.fi/api/v1/metadata/stations) | Railway station metadata | 200 OK |
| [Föli SIRI](https://data.foli.fi/siri/vm) | Turku public transport vehicle positions | 200 OK |
| [Digitraffic Weather](https://tie.digitraffic.fi/api/weather/v1/stations) | Road weather station metadata | 200 OK |
| [FMI Open Data](https://opendata.fmi.fi/wfs) | Weather observations and forecasts (WFS stored queries) | 200 OK |
| [Digitraffic Marine AIS](https://meri.digitraffic.fi/api/ais/v1/locations) | Vessel positions | 200 OK |
| [OpenStreetMap API](https://api.openstreetmap.org/api/0.6/map) | Geographic data within a small bounding box | 200 OK |
| [Nominatim](https://nominatim.openstreetmap.org/search) | Address and place search | 200 OK |

Digitraffic requests require gzip support. The `Digitraffic-User` header identifies the application; it is not an API key. The FMI test queried the available WFS stored queries. The REST and GraphQL examples below use curl. Authentication-dependent examples are illustrative and have not been tested with provider credentials.

### Quick GTFS availability check

Request only the first 1,024 bytes instead of downloading the entire national archive:

```bash
curl -sS -L --range 0-1023 -D - -o /dev/null \
  https://mobility.mobility-database.fintraffic.fi/static/finland_gtfs.zip
```

Expected response headers (verified on 19 December 2026):

```http
HTTP/2 206
content-length: 1024
content-range: bytes 0-1023/540989266
```

`206 Partial Content` confirms successful delivery of the requested byte range. It does not indicate missing transport data. The total archive size may change when the dataset is updated. This request is an availability check, not a complete GTFS download.

## 1. Public Transport and Journey Planning

### 1.1 Fintraffic Mobility Database

**Provider:** Fintraffic  
**Data formats:** GTFS, GTFS-Realtime, NeTEx, GBFS and JSON.

The Mobility Database aggregates transport and mobility information from multiple Finnish transport providers.

Available data includes:

- Public transport operators.
- Stops and stations.
- Routes and schedules.
- National GTFS datasets.
- Real-time transport information.
- City bikes and shared mobility services.
- Historical transport disruptions and delays.

**Intended use in OpenWayMap:**

- National transport data synchronization.
- Independent transport data storage.
- Data normalization.
- Local timetable processing.
- Historical transport analysis.
- Enrichment of routing data.

The national static GTFS dataset is available without registration and will serve as the primary timetable input for OpenTripPlanner. Other Mobility Database APIs requiring registration or API keys are deferred.

**Quick HTTP request (GTFS download, no API key):**

```bash
curl -fL 'https://mobility.mobility-database.fintraffic.fi/static/finland_gtfs.zip' \
  -o finland_gtfs.zip
```

This downloads the complete ZIP archive. Use the Range request in the overview for a lightweight availability check.

**Quick REST requests (deferred, API key required):**

```bash
# Timetable API: search stops by name
curl -fsS -H "x-api-key: $FINTRAFFIC_API_KEY" \
  'https://mobility-api.mobility-database.fintraffic.fi/timetable/api/v1/stops?name=Vaasa'

# GBFS API: shared mobility feed manifest
curl -fsS -H "x-api-key: $FINTRAFFIC_API_KEY" \
  'https://mobility-api.mobility-database.fintraffic.fi/gbfs/v3/manifest.json'
```

These requests follow the provider's published API specifications. Authenticated access has not been tested.

**Resources:**

- [National GTFS dataset (ZIP)](https://mobility.mobility-database.fintraffic.fi/static/finland_gtfs.zip)
- [Mobility Database](https://mobility.mobility-database.fintraffic.fi/en)
- [Fintraffic](https://www.fintraffic.fi/en)
- [Timetable API](https://mobility.mobility-database.fintraffic.fi/timetable/swagger-ui/index.html)
- [GBFS API](https://mobility.mobility-database.fintraffic.fi/gbfs/swagger-ui/index.html)

### 1.2 OpenTripPlanner

**Maintainers:** OpenTripPlanner development community  
**Type:** Open-source routing engine  
**License:** LGPL.

OpenTripPlanner is a multimodal journey planning engine that combines transportation schedules with geographic data.

Available capabilities:

- Public transport routing.
- Walking and cycling routes.
- Multimodal journey planning.
- GTFS and OpenStreetMap integration.
- Real-time transport updates.
- Self-hosted routing infrastructure.

**Intended use in OpenWayMap:**

OpenTripPlanner is the selected engine for self-hosted multimodal routing. The service will build its routing graph from the national Fintraffic GTFS dataset and OpenStreetMap PBF data for Finland. OpenWayMap will access the locally hosted GTFS GraphQL API without depending on an external routing API key.

**Local GraphQL endpoint (default port):**

`http://localhost:8080/otp/gtfs/v1`

The nationwide graph build, resource requirements, timetable refresh process, and real-time updater configuration must be validated during implementation.

**Quick GraphQL request (POST, self-hosted):**

```bash
curl -fsS -H 'Content-Type: application/json' \
  --data '{"query":"{ stops { gtfsId name } }"}' \
  'http://localhost:8080/otp/gtfs/v1'
```

The query retrieves stop identifiers and names from the local routing graph. A running OpenTripPlanner instance with imported GTFS and OSM data is required. This example has not been executed against a local deployment. On a national graph, the response may be large.

**Resources:**

- [Official website](https://www.opentripplanner.org/)
- [Documentation](https://docs.opentripplanner.org/)
- [GitHub repository](https://github.com/opentripplanner/OpenTripPlanner)
- [Docker container documentation](https://docs.opentripplanner.org/en/latest/Container-Image/)
- [GTFS GraphQL documentation](https://docs.opentripplanner.org/en/latest/apis/GTFS-GraphQL-API/)
- [Finland OpenStreetMap PBF extract](https://download.geofabrik.de/europe/finland-latest.osm.pbf)

## 2. Real-Time Transport and Telemetry

### 2.1 Digitransit MQTT

**Providers:** Digitransit, participating transport authorities and operators  
**Protocol:** MQTT  
**Data format:** GTFS-Realtime / Protocol Buffers.

The Digitransit MQTT broker distributes real-time vehicle positions for participating transport networks.

**Broker:**

`mqtt.digitransit.fi:8883`

**Example subscription topics:**

- `/gtfsrt/vp/Vaasa/#`
- `/gtfsrt/vp/IngvesSvanback/#`

This is an MQTT subscription interface, not a REST or GraphQL endpoint. Feed availability and identifiers must be verified before implementation. The broker is documented as open, but a live MQTT connection could not be verified in the initial test environment.

**Intended use in OpenWayMap:**

- Live vehicle tracking.
- Vehicle position visualization.
- Delay monitoring.
- Estimated arrival calculations.
- Transfer risk assessment.
- Historical telemetry collection.
- Transport prediction models.

Real-time coverage depends on the availability of data from individual transport operators.

**Resources:**

- [Vehicle position API](https://digitransit.fi/en/developers/apis/5-realtime-api/vehicle-positions/)
- [MQTT documentation](https://digitransit.fi/en/developers/apis/5-realtime-api/vehicle-positions/digitransit-mqtt/)

### 2.2 Digitraffic Railway API

**Provider:** Fintraffic  
**Interfaces:** REST, GraphQL and MQTT  
**Data license:** CC BY 4.0.

Digitraffic provides open railway traffic information covering the Finnish railway network.

Available data includes:

- Train schedules.
- Train locations.
- Arrival and departure information.
- Delays and disruptions.
- Railway station metadata.

**API base URL:**

`https://rata.digitraffic.fi`

**Verified keyless endpoints:**

- [Latest train locations](https://rata.digitraffic.fi/api/v1/train-locations/latest)
- [Railway station metadata](https://rata.digitraffic.fi/api/v1/metadata/stations)

**Intended use in OpenWayMap:**

- Real-time train tracking.
- Railway journey monitoring.
- Delay prediction.
- Coordination of bus and train connections.
- Alternative journey recommendations.

**Quick REST requests (GET, no API key):**

```bash
# Latest train GPS positions
curl -fsS --compressed -H 'Digitraffic-User: OpenWayMap/0.1' \
  'https://rata.digitraffic.fi/api/v1/train-locations/latest'

# Railway station metadata
curl -fsS --compressed -H 'Digitraffic-User: OpenWayMap/0.1' \
  'https://rata.digitraffic.fi/api/v1/metadata/stations'
```

**Quick GraphQL request (POST, no API key):**

```bash
curl -fsS --compressed -H 'Digitraffic-User: OpenWayMap/0.1' \
  -H 'Content-Type: application/json' \
  --data '{"query":"{ currentlyRunningTrains { trainNumber departureDate } }"}' \
  'https://rata.digitraffic.fi/api/v2/graphql/graphql'
```

Verified on 19 December 2026: HTTP 200 with train records under `data.currentlyRunningTrains`. GraphQL clients should also inspect the response's `errors` field, since HTTP 200 alone does not establish query success.

**Resources:**

- [Railway API documentation](https://www.digitraffic.fi/en/railway-traffic/)
- [Swagger documentation](https://rata.digitraffic.fi/swagger/)

### 2.3 Digitraffic Road API

**Provider:** Fintraffic  
**Interface:** REST API  
**Data license:** CC BY 4.0.

The road traffic API provides information about Finnish road traffic and related environmental conditions.

**Verified keyless endpoint:** [Road weather station metadata](https://tie.digitraffic.fi/api/weather/v1/stations).

Available data includes:

- Road traffic conditions.
- Traffic disruptions.
- Road weather observations.
- Traffic measurements.
- Road maintenance information.

**Intended use in OpenWayMap:**

- Road travel planning.
- Journey duration estimation.
- Road condition assessment.
- Traffic-related delay analysis.
- Travel recommendations based on environmental conditions.

**Quick REST request (GET, no API key):**

```bash
curl -fsS --compressed -H 'Digitraffic-User: OpenWayMap/0.1' \
  'https://tie.digitraffic.fi/api/weather/v1/stations'
```

Returns road weather station metadata as JSON. Verified: HTTP 200.

**Resources:**

- [Digitraffic](https://www.digitraffic.fi/en/)
- [Road API Swagger](https://tie.digitraffic.fi/swagger/)
- [Terms of service](https://www.digitraffic.fi/en/terms-of-service/)

### 2.4 Digitraffic Marine API

**Provider:** Fintraffic  
**Data license:** CC BY 4.0.

Digitraffic also provides marine traffic information.

**Intended use in OpenWayMap:**

Potential integration of maritime traffic information into journey planning, particularly for coastal and archipelago travel.

**Quick REST request (GET, no API key):**

```bash
curl -fsS --compressed -H 'Digitraffic-User: OpenWayMap/0.1' \
  'https://meri.digitraffic.fi/api/ais/v1/locations'
```

Returns AIS (Automatic Identification System) vessel positions. Verified: HTTP 200.

**Resources:**

- [Digitraffic marine traffic documentation](https://www.digitraffic.fi/en/marine-traffic/)

### 2.5 Waltti GTFS-Realtime

**Provider:** Waltti Solutions Oy  
**Data format:** GTFS-Realtime.

Waltti provides public transport data for participating Finnish municipalities and regional transport networks.

**Intended use in OpenWayMap:**

- Regional public transport integration.
- Real-time vehicle locations.
- Transport delay monitoring.
- Local bus journey planning.

Access requires registration and API credentials. Direct Waltti API integration is deferred; the Digitransit MQTT broker remains a candidate for publicly available vehicle positions. Dataset-specific licensing must be verified through the developer portal.

**Quick REST request (GET, deferred, Basic authentication required):**

```bash
curl -fsS -u "$WALTTI_CLIENT_ID:$WALTTI_CLIENT_SECRET" \
  'https://data.waltti.fi/tampere/api/gtfsrealtime/v1.0/feed/vehicleposition' \
  -o tampere-vehiclepositions.pb
```

The Tampere example downloads a GTFS-Realtime Protocol Buffers feed, not JSON. Authenticated access has not been tested.

**Resources:**

- [Waltti Open Data](https://waltti.fi/en/open-data/)
- [Developer portal](https://opendata.waltti.fi/)

### 2.6 Föli SIRI

**Provider:** Turku region public transport (Föli)  
**Interface:** SIRI vehicle monitoring (JSON)  
**Data license:** CC BY 4.0.

Föli provides static transport information and real-time vehicle monitoring for the Turku region. The interface is accessible without registration. Reported vehicle positions may combine GPS with other operational data and should not be treated as exact raw GPS observations.

**Verified endpoint:** [Vehicle Monitoring](https://data.foli.fi/siri/vm).

**Intended use in OpenWayMap:** Regional live vehicle tracking, delay monitoring, arrival estimates and historical telemetry collection. The provider recommends polling no faster than once every three seconds.

**Quick HTTP request (GET, SIRI JSON, no API key):**

```bash
curl -fsS 'https://data.foli.fi/siri/vm'
```

Returns vehicle monitoring data for the Turku region. Verified: HTTP 200.

**Resources:**

- [Föli Open Data API](https://data.foli.fi/doc/index-en)
- [SIRI Vehicle Monitoring documentation](https://data.foli.fi/doc/siri/v0/vm-en)

### 2.7 Finnish Meteorological Institute (FMI) Open Data

**Provider:** Finnish Meteorological Institute  
**Interface:** Web Feature Service (WFS) 2.0  
**Data license:** CC BY 4.0.

FMI provides machine-readable meteorological observations and forecasts without API keys or registration.

**Endpoint:** `https://opendata.fmi.fi/wfs`

**Verified request:** [List available stored queries](https://opendata.fmi.fi/wfs?service=WFS&version=2.0.0&request=listStoredQueries).

**Intended use in OpenWayMap:** Weather-aware journey planning, delay analysis and predictive transport models. Relevant observation and forecast queries will be selected during implementation.

**Quick HTTP requests (GET, WFS, no API key):**

```bash
# Discover available weather queries
curl -fsS 'https://opendata.fmi.fi/wfs?service=WFS&version=2.0.0&request=listStoredQueries'

# Retrieve a point forecast for Vaasa
curl -fsS 'https://opendata.fmi.fi/wfs?service=WFS&version=2.0.0&request=getFeature&storedquery_id=fmi::forecast::harmonie::surface::point::multipointcoverage&place=Vaasa'
```

Both requests returned HTTP 200 and XML. WFS clients should check for service exception reports before parsing weather records.

**Resources:**

- [FMI WFS documentation](https://en.ilmatieteenlaitos.fi/open-data-manual-fmi-wfs-services)
- [Open data access without registration](https://en.ilmatieteenlaitos.fi/news/963113482)

### 2.8 HSL High-Frequency Positioning (HFP)

**Provider:** Helsinki Region Transport (HSL)  
**Protocol:** MQTT over TLS.

The public HFP interface distributes real-time vehicle movement data in the Helsinki region. It complements the GTFS-Realtime sources used elsewhere in Finland.

**Broker:** `mqtt.hsl.fi:8883`

**Example topic:** `/hfp/v2/journey/#`

This is an MQTT subscription interface, not a REST or GraphQL endpoint. Production subscriptions should be narrowed to the required routes or area to minimize traffic. Connectivity could not be verified in the initial test environment.

**Resources:**

- [HSL High-Frequency Positioning documentation](https://www.digitransit.fi/en/developers/apis/5-realtime-api/vehicle-positions/high-frequency-positioning/)

## 3. Tickets and Booking

These integrations are deferred until provider-specific access, authorization, and production conditions have been verified.

### 3.1 Matkahuolto MINFO API

**Provider:** Oy Matkahuolto Ab  
**Interface:** REST API  
**Open data license:** CC BY 4.0.

Matkahuolto provides interfaces for timetable information, booking, and ticket sales.

Potential capabilities:

- Bus connection discovery.
- Journey details.
- Ticket prices.
- Seat availability.
- Booking and ticket purchasing.

**API base URL:**

`https://minfoapi.matkahuolto.fi`

**Intended use in OpenWayMap:**

The initial implementation should focus on ticket discovery, price comparison, and redirecting users to the provider's purchasing service where supported.

This approach avoids implementing an independent payment processing system.

Production access, supported booking operations, and commercial integration conditions must be confirmed with Matkahuolto.

**Quick REST request (GET, deferred, Basic authentication required):**

```bash
curl -fsS -u "$MATKAHUOLTO_USERNAME:$MATKAHUOLTO_PASSWORD" \
  -H 'Accept: application/vnd.matkahuolto.minfo.api-v1+json; charset=utf-8' \
  'https://minfoapi.matkahuolto.fi/mlippu_rest/api'
```

The documented entry point exposes permitted operations and available service links. No booking or purchase is initiated. Authenticated access has not been tested.

**Resources:**

- [Official website](https://www.matkahuolto.fi/)
- [Open interfaces and technical documentation](https://www.matkahuolto.fi/matkahuolto-open-interfaces)
- [MINFO REST interface specification (PDF)](https://www.matkahuolto.fi/MH_MINFO_API_Avoin_rajapintakuvaus.pdf)

### 3.2 HSL OpenMaaS

**Provider:** Helsinki Region Transport (HSL)  
**Interface:** Ticket sales API.

HSL OpenMaaS enables third-party applications to integrate HSL mobile tickets.

Potential capabilities:

- Single tickets.
- Day tickets.
- Season tickets.
- Ticket ordering.
- Ticket visualization.

**Intended use in OpenWayMap:**

Integration of regional public transport ticketing within the Helsinki metropolitan area.

HSL states that API usage is free of charge. However, a contractual agreement with HSL is required, and tickets themselves remain subject to applicable prices.

A runnable REST request will be added after the provider confirms the endpoint and authorization requirements. No ticket purchase request is included.

**Resources:**

- [HSL OpenMaaS Developer Portal](https://sales-api.hsl.fi/)
- [HSL](https://www.hsl.fi/en)

### 3.3 Waltti Ticketing

**Provider:** Waltti Solutions Oy.

Waltti offers ticketing, payment, and information system interfaces for transport service providers.

**Intended use in OpenWayMap:**

Potential integration of regional ticketing services in participating Finnish cities.

Technical specifications, access requirements, and commercial conditions must be requested from Waltti Solutions Oy.

A runnable ticketing request has not been included because the appropriate endpoint and access conditions remain unverified.

**Resources:**

- [Waltti Solutions](https://waltti.fi/en/)
- [Information for operators and service providers](https://waltti.fi/en/operators-and-service-providers/)

### 3.4 VR

**Provider:** VR Group.

VR is a potential integration partner for railway ticket discovery and purchasing.

Railway schedules and real-time train information can be obtained separately through Digitraffic. Direct VR ticketing integration remains subject to verification of available interfaces and access conditions.

No verified direct ticketing endpoint is available in this documentation. Use the Digitraffic railway examples for train information instead.

**Resources:**

- [VR official website](https://www.vr.fi/en)

## 4. Maps and Geographic Information

### 4.1 OpenStreetMap

**Provider:** OpenStreetMap community  
**License:** Open Database License (ODbL).

OpenStreetMap is a collaborative geographic database maintained by contributors worldwide.

Available geographic information includes:

- Roads and pedestrian paths.
- Buildings and addresses.
- Public transport infrastructure.
- Stops and railway stations.
- Cycling infrastructure.
- Points of interest.
- Parks and recreational areas.

**Intended use in OpenWayMap:**

OpenStreetMap will provide geographic information for transport visualization, pedestrian navigation, route planning, and leisure activity discovery.

Map attribution must remain visible:

`© OpenStreetMap contributors`

OpenStreetMap data licensing and public tile-server usage policies must be respected. Large-scale deployments may require an alternative tile provider or self-hosted infrastructure.

**Quick REST request (GET, no API key):**

```bash
curl -fsS 'https://api.openstreetmap.org/api/0.6/map?bbox=21.6235,63.0967,21.6239,63.0970'
```

Returns OpenStreetMap XML for a small bounding box in Vaasa. Verified: HTTP 200. This is a lightweight example, not a bulk data extraction mechanism.

**Quick HTTP request (Geofabrik PBF download):**

```bash
curl -fL 'https://download.geofabrik.de/europe/finland-latest.osm.pbf' \
  -o finland-latest.osm.pbf
```

The PBF is a bulk geographic dataset for the local routing graph. This is a full file download, not a REST data query.

**Resources:**

- [OpenStreetMap](https://www.openstreetmap.org/)
- [Geofabrik Finland extract](https://download.geofabrik.de/europe/finland/)
- [Copyright and licensing](https://www.openstreetmap.org/copyright)
- [Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles/)
- [Attribution Guidelines](https://osmfoundation.org/wiki/Attribution_Guidelines)

### 4.2 Leaflet.js

**Original author:** Volodymyr Agafonkin  
**Maintainers:** Leaflet development community  
**License:** BSD-2-Clause.

Leaflet is an open-source JavaScript library for interactive web maps.

Available capabilities:

- Interactive map rendering.
- Geographic markers.
- Route visualization.
- Dynamic vehicle positions.
- Geographic layers.
- GeoJSON visualization.

**Intended use in OpenWayMap:**

Leaflet is the selected frontend mapping library. It will display transport routes, live vehicle positions, stops, geographic features, and journey information.

Leaflet is a visualization library rather than a geographic data provider. It does not expose a REST or GraphQL API.

**Resources:**

- [Official website](https://leafletjs.com/)
- [GitHub repository](https://github.com/Leaflet/Leaflet)
- [License](https://github.com/Leaflet/Leaflet/blob/main/LICENSE)

### 4.3 Nominatim

**Maintainers:** Nominatim development community and OpenStreetMap Foundation (public service).

Nominatim is an open-source geocoding service based on OpenStreetMap data. It is an optional component for address and place search. The public service does not require an API key, but it limits applications to one request per second and prohibits heavy use. A self-hosted or suitable alternative service should be considered for larger deployments.

**Quick REST request (GET, no API key):**

```bash
curl -fsS -A 'OpenWayMap/0.1 (+https://github.com/AriTeilWork/OpenWayMap)' \
  'https://nominatim.openstreetmap.org/search?q=Vaasa%2C%20Finland&format=jsonv2&limit=1'
```

Returns the first matching place in JSON format. Verified: HTTP 200. Identify the application, cache responses, and observe the public service usage policy.

**Resources:**

- [Nominatim](https://nominatim.org/)
- [Public service usage policy](https://operations.osmfoundation.org/policies/nominatim/)

## 5. Additional Data Sources

### 5.1 FINAP — National Access Point

**Maintainer:** Fintraffic.

FINAP is a national catalogue of transport-related information and machine-readable interfaces.

**Intended use in OpenWayMap:**

- Discovery of additional transport providers.
- Identification of regional transport APIs.
- Discovery of ferry and mobility services.
- Expansion of national transport coverage.

FINAP is a discovery catalogue, not a single unified transport API.

**Resources:**

- [FINAP](https://www.finap.fi/)
- [Traficom](https://www.traficom.fi/en)

### 5.2 BusMaps API

**Provider:** BusMaps.

BusMaps provides aggregated public transport information across multiple countries.

Potential capabilities:

- Transport routes.
- Stops and timetables.
- Vehicle positions.
- Transit data discovery.
- AI and MCP-based integration.

**Intended use in OpenWayMap:**

A deferred, optional integration for extending transport coverage and evaluating aggregated mobility datasets. It is not part of the keyless MVP.

BusMaps is a commercial API provider. Production access, pricing, and redistribution rights must be evaluated separately.

**Quick REST request (GET, deferred, API key required):**

```bash
curl -fsS -H "capi-key: Bearer $BUSMAPS_API_KEY" \
  -H 'capi-host: busmaps.com' \
  'https://capi.busmaps.com:8443/v1/routes?origin=51.537511,-0.152208&destination=51.531921,-0.082569'
```

This is a provider-documented demonstration request for London, not evidence of Finnish route coverage. Authenticated access has not been tested.

**Resources:**

- [BusMaps](https://busmaps.com/)
- [Developer portal](https://busmaps.com/en/developers)
- [API documentation](https://busmaps.com/en/developers/api-docs/v1)

## 6. Open Data Standards

| Standard | Purpose | Documentation |
|---|---|---|
| GTFS | Public transport routes, stops and schedules | [GTFS](https://gtfs.org/) |
| GTFS-Realtime | Vehicle positions, delays and service alerts | [GTFS-Realtime](https://gtfs.org/documentation/realtime/) |
| GBFS | Shared bicycles, scooters and mobility services | [GBFS](https://gbfs.org/) |
| NeTEx | Structured public transport network and timetable data | [NeTEx](https://netex-cen.eu/) |
| GeoJSON | Geographic features and spatial data | [RFC 7946](https://www.rfc-editor.org/rfc/rfc7946) |
| MQTT | Real-time message subscription and telemetry | [MQTT](https://mqtt.org/) |
| OpenAPI | Standardized REST API documentation | [OpenAPI](https://www.openapis.org/) |

## 7. AI Integration and Journey Optimization

OpenWayMap is intended to support AI-assisted interaction with normalized transport and geographic data.

Potential applications include:

- Natural-language journey planning.
- Personalized travel recommendations.
- Leisure activity discovery.
- Multi-destination itinerary planning.
- Transport delay prediction.
- Transfer risk estimation.
- Price and travel duration optimization.
- Alternative route recommendations.

AI components should operate on reliable, traceable data obtained from external providers.

Predictive models may generate reusable transport forecasts, while deterministic backend algorithms evaluate route alternatives according to user preferences and available metrics.

## 8. Data Attribution and Licensing

OpenWayMap is licensed under the Apache License 2.0.

This license applies to the project's original source code. It does not replace or override the licenses, copyright notices, contracts, or usage conditions of external data providers and software dependencies.

Where applicable, OpenWayMap should preserve:

- Original data sources.
- Copyright and attribution notices.
- Dataset licenses.
- Data retrieval timestamps.
- Modification and transformation notices.
- Links to original datasets.
- Provider-specific disclaimers.

A unified API response should retain sufficient metadata to identify the origin, freshness, and licensing conditions of the underlying data.

## 9. Acknowledgements

The OpenWayMap project expresses its sincere gratitude to the organizations, developers, transport operators, and open-source communities that make transport and geographic information accessible.

Special thanks to:

- Fintraffic
- Finnish Meteorological Institute
- Föli and Turku region public transport
- Geofabrik
- Digitransit
- Helsinki Region Transport (HSL)
- Waltti Solutions Oy
- Traficom
- Matkahuolto
- VR Group
- OpenStreetMap contributors
- OpenTripPlanner contributors
- Nominatim contributors
- Volodymyr Agafonkin and the Leaflet development community
- MobilityData
- Participating Finnish transport operators
- BusMaps

Their work, documentation, open standards, and accessible interfaces provide a valuable foundation for independent mobility solutions.

OpenWayMap aims to build upon these contributions responsibly, respect the original authorship, and contribute to the development of an accessible and interconnected mobility ecosystem.

OpenWayMap is an independent project. References to external organizations and technologies do not imply an official partnership, sponsorship, or endorsement.

## 10. Project Author and License

**Project:** OpenWayMap

**Author:** Yevhenii Nazarov

**Repository:** [AriTeilWork/OpenWayMap](https://github.com/AriTeilWork/OpenWayMap)

**License:** [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)

Copyright © 2026 Yevhenii Nazarov.
