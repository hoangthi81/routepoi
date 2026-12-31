# RoutePOI HCM

**Agentic GeoAI for route-aware recommendations and multi-stop itinerary planning.**

Thủ Đức, Ho Chi Minh City, Vietnam · GIS capstone · Team project · 2026

## Project overview

Planning a journey with several stops is not simply a search for nearby places. A suitable stop must also fit the route, the travel mode, the user's preferences and any constraints on travel time or visit order.

RoutePOI is a WebGIS that combines **Agentic AI, spatial analysis and route optimization** to bring these decisions into a single workflow. Users can describe their travel needs in Vietnamese or interact directly with the map. The system identifies suitable points of interest (POIs), plans an itinerary and explains the result using road-network data.

For example, a request to visit a gas station, restaurant and pharmacy on the way to a destination can be translated into a structured spatial problem. The assistant interprets the requested sequence, the GIS tools select stops and calculate the route, and the WebGIS presents the outcome for review.

## My contribution

- **Agentic AI:** Contributed to Vietnamese natural-language understanding and response generation, connecting user intent and travel constraints to the computed spatial results.
- **Algorithms & WebGIS:** Participated in the algorithmic and interface development for POI recommendation and itinerary planning.
- **Testing & orchestration:** Tested the coordination between the natural-language assistant, GIS tools, optimization methods and interface, checking whether the returned itinerary reflected the user's request.

## System architecture

RoutePOI follows a **client–server architecture**. Users interact with the map or submit a natural-language request through the frontend. The backend receives requests through a REST API (JSON), coordinates GIS tools and Agentic AI, validates the results, and returns them to the WebGIS for display.

<p align="center">
  <img src="architecture.svg" alt="RoutePOI client–server architecture: user and basemaps connect to the frontend; REST API links it to the backend; Agentic AI, database, GIS libraries, routing and supplementary data services are connected to the backend." width="850" />
</p>

The frontend manages interaction and map visualization. The backend integrates the local database, spatial analysis libraries, road-network routing and supplementary geodata services. Agentic AI supports the backend's natural-language workflow through Gemini, Ollama or Hybrid Auto mode.

## Spatial analysis & optimization

The project combines complementary methods rather than applying a single algorithm to every request. **Buffer analysis** identifies candidates along the travel corridor, then **network-based detour analysis** filters out stops that would exceed the user's constraints. Multi-criteria ranking evaluates the remaining places using travel-time and distance costs and proximity to the route.

| Planning task | Method | Role in the workflow |
| :--- | :--- | :--- |
| Rank suitable POIs | Weighted Sum Model (WSM) / TOPSIS | Use WSM as the default weighted ranking and TOPSIS as the alternative ideal-solution approach. |
| Select one stop per requested category | Layered Optimal Sequenced Route (OSR) DP | Select a POI from each ordered group; use the bitmask extension for flexible category order. |
| Reorder a small set of fixed stops | Held–Karp DP | Find an exact optimum on the available directed matrix for 2–10 fixed stops. |
| Reorder more than 10 fixed stops | Cheapest Insertion + 2-Opt | Obtain a practical heuristic solution without exhaustive search. |
| Respect a required stop sequence | Constraint preservation | Retain the user's specified visit order. |

This design separates **which places to visit** from **how to order them**, allowing the system to adapt to different travel needs without treating every request as the same optimization problem.

## Agentic AI & resilient execution

Intent extraction converts the natural-language request into structured JSON containing locations, travel mode, stop categories, sequence and detour constraints. The planner determines the processing sequence; the orchestrator calls the GIS tools registered for place search, routing, POI recommendation and optimization. The validator checks spatial results and user constraints before the response generator presents the outcome. Ambiguous places can trigger clarification.

| Component | Primary approach | Fallback or decision rule |
| :--- | :--- | :--- |
| Language processing | Gemini in Hybrid Auto | Switch to local Ollama on supported failures when available. |
| Place search | Local OSM / SQLite FTS5 | Photon, Nominatim or Overpass as configured; clarify ambiguous matches. |
| Road-network routing | Valhalla | Try OSRM when supported; travel profiles may differ. |
| Itinerary optimization | Directed cost matrix | If the matrix is unavailable but route calls still work, evaluate feasible permutations for up to five fixed stops; preserve the existing order for larger itineraries. |
| Unavailable or invalid results | Spatial validation | Report the actual tool status instead of claiming an unverified route. |

The fallback strategy is intended to retain the user's constraints where possible, while making the actual processing status visible. Alternative routing profiles, reduced optimization and unavailable service data can produce different estimates; an estimated or incomplete route is not treated as a verified result.

## Validation & practical application

The team evaluated POI ranking methods, exact and heuristic optimization, cloud and local language models, service failures, and the integration between AI and GIS. Preliminary field checks used GPS tracks and POI observations to compare network estimates with actual travel conditions. The work examined both the quality of spatial decisions and the reliability of the conversational workflow. In the final presentation, a three-stop demonstration reduced the modeled journey from 42 to 32 minutes while retaining every chosen stop. Three field itineraries matched six of nine observed POIs; incomplete GPS coverage, route deviations and inconsistent POI information limit generalization.

The prototype connects conversational interaction with network-based travel planning, allowing users to explore practical itineraries and understand the costs of their choices. Travel times are modeled estimates and traffic visualization is simulated; visit duration, opening hours, service quality and actual congestion are not modeled. The current source snapshot was independently checked with 316 offline regression tests passing, an explicitly skipped live matrix-provider test, and a successful frontend build. Actual live-provider behavior has not been reverified in this audit.

## Demonstration

### Route-aware POI recommendation

The map shows the planned route, candidate places and a ranked list of suitable stops based on the selected detour constraints.

<p align="center">
  <img src="demo-poi-ranking.png" alt="RoutePOI map with corridor search and ranked POI recommendations." width="850" />
</p>
<p align="center"><em>Corridor-based POI recommendation. Map: © OpenStreetMap contributors.</em></p>

### Natural-language itinerary planning

The assistant interprets a Vietnamese travel request, coordinates POI selection and routing, and presents the itinerary with the requested stop sequence on the map.

<p align="center">
  <img src="demo-agentic-route.png" alt="Agentic AI assistant and WebGIS displaying a multi-stop itinerary." width="850" />
</p>
<p align="center"><em>Agentic AI-assisted multi-stop planning. Map: © OpenStreetMap contributors.</em></p>

## Technology stack

| Layer | Technologies |
| :--- | :--- |
| AI & orchestration | Gemini API, Qwen3 4B via Ollama, structured intent and tool planning |
| Spatial & optimization | Shapely, pyproj, WSM, TOPSIS, OSR DP, Held–Karp, 2-Opt |
| Routing & retrieval | Valhalla, OSRM, OpenStreetMap, SQLite FTS5, Photon, Nominatim, Overpass |
| WebGIS & API | React, Leaflet, MapLibre GL, Vite, FastAPI, Uvicorn, REST API |
| Testing | pytest, scenario-based tests, field validation |
| Languages | Python, JavaScript/JSX, SQL, HTML, CSS |
