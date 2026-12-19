
# External APIs, Data Sources and Acknowledgements

## Overview

OpenWayMap is an open-source mobility API designed to integrate, normalize, and aggregate multiple external transport APIs into a unified interface.

The project aims to simplify journey planning, public transport navigation, ticket discovery, travel, and leisure activities across Finland. The architecture is intended to support AI-assisted planning alongside deterministic route optimization and real-time transport analysis.

This page documents potential external integrations, their capabilities, data providers, licensing conditions, and intended applications within OpenWayMap.

All integrations listed below are currently considered candidates unless explicitly marked as implemented.

## 1. Public Transport and Journey Planning

### 1.1 Digitransit

**Providers:** HSL, Fintraffic and Waltti Solutions Oy  
**Interface:** GraphQL and REST APIs  
**Data license:** CC BY 4.0, with separate ODbL conditions for OpenStreetMap-derived data.

Digitransit is an open-source journey planning platform for multimodal public transport.

Available capabilities:

- Multimodal journey planning.
- Public transport routes and timetables.
- Stops and stations.
- Transfer planning.
- Real-time departure predictions.
- Transport disruptions and cancellations.
- Geocoding and reverse geocoding.
- Geographic and cartographic data.

**Finland routing endpoint:**

`https://api.digitransit.fi/routing/v2/finland/gtfs/v1`

**Intended use in OpenWayMap:**

Digitransit will serve as a primary candidate for journey planning, route discovery, timetable queries, and multimodal transport integration.

Registration and an API key are required for hosted API access. Applicable usage limits must be respected.

**Resources:**

- [Official website](https://digitransit.fi/)
- [Developer documentation](https://digitransit.fi/en/developers/)
- [API documentation](https://digitransit.fi/en/developers/apis/)
- [Terms of use](https://digitransit.fi/en/developers/apis/7-terms-of-use)
- [Source code and related projects](https://github.com/HSLdevcom)

### 1.2 Fintraffic Mobility Database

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

Static datasets are available without registration. API access requires registration and an API key.

**Resources:**

- [Mobility Database](https://mobility.mobility-database.fintraffic.fi/en)
- [Fintraffic](https://www.fintraffic.fi/en)
- [Timetable API](https://mobility.mobility-database.fintraffic.fi/timetable/swagger-ui/index.html)
- [GBFS API](https://mobility.mobility-database.fintraffic.fi/gbfs/swagger-ui/index.html)

### 1.3 OpenTripPlanner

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

OpenTripPlanner may be deployed as an independent routing service, reducing reliance on externally hosted journey planning APIs.

**Resources:**

- [Official website](https://www.opentripplanner.org/)
- [Documentation](https://docs.opentripplanner.org/)
- [GitHub repository](https://github.com/opentripplanner/OpenTripPlanner)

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

Feed availability and identifiers must be verified before implementation.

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
**Interfaces:** REST and MQTT  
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

**Intended use in OpenWayMap:**

- Real-time train tracking.
- Railway journey monitoring.
- Delay prediction.
- Coordination of bus and train connections.
- Alternative journey recommendations.

**Resources:**

- [Railway API documentation](https://www.digitraffic.fi/en/railway-traffic/)
- [Swagger documentation](https://rata.digitraffic.fi/swagger/)

### 2.3 Digitraffic Road API

**Provider:** Fintraffic  
**Interface:** REST API  
**Data license:** CC BY 4.0.

The road traffic API provides information about Finnish road traffic and related environmental conditions.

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

Access conditions and dataset-specific licensing must be verified through the developer portal.

**Resources:**

- [Waltti Open Data](https://waltti.fi/en/open-data/)
- [Developer portal](https://opendata.waltti.fi/)

## 3. Tickets and Booking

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

**Resources:**

- [Official website](https://www.matkahuolto.fi/)
- [Open interfaces and technical documentation](https://www.matkahuolto.fi/matkahuolto-open-interfaces)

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

**Resources:**

- [HSL OpenMaaS Developer Portal](https://sales-api.hsl.fi/)
- [HSL](https://www.hsl.fi/en)

### 3.3 Waltti Ticketing

**Provider:** Waltti Solutions Oy.

Waltti offers ticketing, payment, and information system interfaces for transport service providers.

**Intended use in OpenWayMap:**

Potential integration of regional ticketing services in participating Finnish cities.

Technical specifications, access requirements, and commercial conditions must be requested from Waltti Solutions Oy.

**Resources:**

- [Waltti Solutions](https://waltti.fi/en/)
- [Information for operators and service providers](https://waltti.fi/en/operators-and-service-providers/)

### 3.4 VR

**Provider:** VR Group.

VR is a potential integration partner for railway ticket discovery and purchasing.

Railway schedules and real-time train information can be obtained separately through Digitraffic. Direct VR ticketing integration remains subject to verification of available interfaces and access conditions.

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

**Resources:**

- [OpenStreetMap](https://www.openstreetmap.org/)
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

Leaflet is a candidate for the frontend cartographic component, displaying transport routes, live vehicles, stops, geographic features, and journey information.

Leaflet is a visualization library rather than a geographic data provider.

**Resources:**

- [Official website](https://leafletjs.com/)
- [GitHub repository](https://github.com/Leaflet/Leaflet)
- [License](https://github.com/Leaflet/Leaflet/blob/main/LICENSE)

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

An optional third-party integration for extending transport coverage and evaluating aggregated mobility datasets.

BusMaps is a commercial API provider. Production access, pricing, and redistribution rights must be evaluated separately.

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
- Digitransit
- Helsinki Region Transport (HSL)
- Waltti Solutions Oy
- Traficom
- Matkahuolto
- VR Group
- OpenStreetMap contributors
- OpenTripPlanner contributors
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
