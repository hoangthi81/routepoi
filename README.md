# RoutePOI HCM

**Agentic GeoAI for route-aware recommendations and multi-stop itinerary planning.**

Thủ Đức, Ho Chi Minh City, Vietnam · GIS capstone · Team project · 2026

## Project overview

Planning a journey with several stops is not simply a search for nearby places. A suitable stop must also fit the route, the travel mode, the user's preferences and any constraints on travel time or visit order.

RoutePOI is a WebGIS that combines **Agentic AI, spatial analysis and route optimization** to solve these decisions in one workflow. Users can describe their travel needs in Vietnamese or interact directly with the map. The system identifies suitable points of interest (POIs), plans an itinerary and explains the result using road-network data.

For example, a request to visit a gas station, restaurant and pharmacy on the way to a destination can be translated into a structured spatial problem. The assistant interprets the requested sequence, the GIS tools select stops and calculate the route, and the WebGIS presents the outcome for review.

## My contribution

- **Agentic AI:** Contributed to Vietnamese natural-language understanding and response generation, connecting user intent and travel constraints to the computed spatial results.
- **Algorithms & WebGIS:** Participated in the algorithmic and interface development for POI recommendation and itinerary planning.
- **Testing & coordination:** Helped test the interaction between AI, routing, optimization and the interface, and coordinated project development.

## System architecture

The language model interprets and plans requests; the geospatial backend performs the actual calculations. This separation allows the assistant to respond using computed routes and costs rather than inventing spatial information.

```mermaid
flowchart LR
    U["WebGIS / chat"] --> A["Intent + planner"] --> G["GIS tools"] --> V["Validate + respond"]
    U -->|Manual tools| G
    G --> D[("OSM / SQLite")]
    G --> R["Valhalla / OSRM"]
```

The React interface and conversational assistant share a FastAPI backend. A local OpenStreetMap index supports place retrieval, while routing services supply road-network geometry and directed travel-cost matrices.

## Spatial analysis & optimization

The project combines complementary methods rather than applying a single algorithm to every request. **Buffer analysis** identifies candidates along the travel corridor, then **network-based detour analysis** filters out stops that would exceed the user's constraints. Multi-criteria ranking evaluates the remaining places using travel-time and distance costs and proximity to the route.

| Planning task | Method | Role in the workflow |
| :--- | :--- | :--- |
| Rank suitable POIs | WSM / TOPSIS | Weighted scoring by default, with an alternative ideal-solution ranking. |
| Select one stop per requested category | Layered OSR DP | Choose compatible POIs across the ordered groups; use the bitmask extension when category order is flexible. |
| Reorder a small set of fixed stops | Held–Karp DP | Find an exact optimum on the available directed matrix for up to 10 stops. |
| Reorder a larger set of stops | Cheapest Insertion + 2-Opt | Obtain a practical heuristic solution without exhaustive search. |
| Respect a required stop sequence | Constraint preservation | Retain the user's specified visit order. |

This design separates **which places to visit** from **how to order them**, allowing the system to adapt to different travel needs without treating every request as the same optimization problem.

## Agentic AI & resilient execution

The assistant extracts locations, travel mode, stop categories, sequence and detour preferences from natural language. A planner coordinates the GIS tools, while a validator checks the spatial results before the response is generated. The assistant can ask for clarification rather than immediately routing to an ambiguous place.

| Component | Primary approach | Fallback or decision rule |
| :--- | :--- | :--- |
| Language processing | Gemini in Hybrid Auto | Switch to local Ollama on supported failures when available. |
| Place search | Local OSM / SQLite FTS5 | Photon, Nominatim or Overpass as configured; clarify ambiguous matches. |
| Road-network routing | Valhalla | Try OSRM when supported; travel profiles may differ. |
| Itinerary optimization | Directed cost matrix | If the matrix is unavailable, evaluate feasible permutations through route calls for up to five fixed stops; otherwise preserve the existing order. |
| Unavailable or invalid results | Spatial validation | Report the actual tool status instead of claiming an unverified route. |

These rules help the system degrade gracefully when a provider or input fails. A fallback does not necessarily preserve the original travel profile or optimization guarantee.

## Validation & practical application

The team evaluated POI ranking methods, exact and heuristic optimization, cloud and local language models, service failures, and the integration between AI and GIS. Preliminary field checks used GPS tracks and POI observations to compare network estimates with actual travel conditions. The work examined both the quality of spatial decisions and the reliability of the conversational workflow.

RoutePOI demonstrates how established spatial and optimization methods can be integrated into a grounded AI system for flexible trip planning. It remains a prototype: travel times are estimates, traffic visualization is simulated, and broader field validation and intent-resolution improvements are future work.

## Demonstration

### Route-aware POI recommendation

The map shows the planned route, candidate places and a ranked list of suitable stops based on the selected detour constraints.

<p align="center">
  <img src="demo-poi-ranking.png" alt="RoutePOI map with corridor search and ranked POI recommendations." width="850" />
</p>
<p align="center"><em>Original project demonstration: corridor-based POI recommendation. Map: © OpenStreetMap contributors.</em></p>

### Natural-language itinerary planning

The assistant interprets a Vietnamese travel request, coordinates POI selection and routing, and presents the itinerary with the requested stop sequence on the map.

<p align="center">
  <img src="demo-agentic-route.png" alt="Agentic AI assistant and WebGIS displaying a multi-stop itinerary." width="850" />
</p>
<p align="center"><em>Original project demonstration: Agentic AI-assisted multi-stop planning. Map: © OpenStreetMap contributors.</em></p>

## Technology stack

| Layer | Technologies |
| :--- | :--- |
| AI & orchestration | Gemini, Ollama, structured intent and tool planning |
| Spatial & optimization | Shapely, pyproj, WSM, TOPSIS, OSR DP, Held–Karp, 2-Opt |
| Routing & retrieval | Valhalla, OSRM, OpenStreetMap, SQLite FTS5, Photon, Nominatim, Overpass |
| WebGIS & API | React, Leaflet, MapLibre GL, FastAPI, Vite |
| Testing | pytest, scenario-based tests, field validation |

**Languages:** Python · JavaScript/JSX · SQL · HTML · CSS

The screenshots are from the team's final presentation. This public repository presents the project overview; application source code and internal project data are kept private.
