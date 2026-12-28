# RoutePOI HCM

**Natural-language itinerary planning grounded in geospatial analysis and route optimization.**

Thủ Đức area, Ho Chi Minh City, Vietnam · 12 wards in the study area · GIS capstone · Team project · 2026

## Project overview

A traveler planning several stops along a journey needs more than a list of nearby places. The stops should fit the intended route, satisfy personal preferences and detour limits, and follow any required order without imposing unnecessary travel costs.

RoutePOI addresses these decisions in a single WebGIS. It combines road-network analysis, multi-criteria POI recommendation and itinerary optimization with a Vietnamese-language Agentic AI assistant. Users can plan their journey directly on the map or describe what they need in natural language.

The central design is to separate **what the user wants** from **how the itinerary is computed**:

- Discover suitable POIs along the route using metric corridors and network-based detour costs.
- Choose stops and optimize their sequence according to the user's constraints, including mandatory visit order.
- Interpret conversational requests, coordinate GIS tools and explain their computed results.

Rather than relying on the language model to estimate distances or generate routes, RoutePOI delegates spatial decisions to the routing and optimization components. The project evaluates how established methods can work together in an interactive, constraint-aware planning system.

## My contribution

I contributed to the **Agentic AI language layer, algorithm and WebGIS development, testing and project coordination**.

| Area | Contribution |
| :--- | :--- |
| Agentic AI | Worked on Vietnamese natural-language understanding and response generation, connecting travel intent and constraints to spatial tool results. |
| Algorithms and interface | Contributed to the algorithmic and interactive WebGIS components used for POI recommendations and itinerary planning. |
| Testing and coordination | Helped coordinate development and test the interaction between language processing, algorithms and the interface, including ambiguous requests and routing behavior. |

The comparative experiments, benchmarks and field validation below are team outcomes.

## System architecture

The React WebGIS and conversational assistant share a FastAPI backend. The AI layer interprets requests and plans tool calls; the spatial layer retrieves places, ranks candidates, optimizes stops and calculates routes. Validation then checks the spatial outputs before the assistant explains them.

```mermaid
flowchart LR
    U["WebGIS / chat"] --> A["Intent + planner"] --> G["GIS tools"] --> V["Validate + respond"]
    U -->|Manual tools| G
    G --> D[("OSM / SQLite")]
    G --> R["Valhalla / OSRM"]
```

Place search uses a local OpenStreetMap index with SQLite FTS5, supported by online geocoding and POI services. **Valhalla** computes routes and directed cost matrices, with **OSRM** as a routing fallback. Gemini and Ollama provide the language-model layer.

A directed cost matrix matters because road restrictions and travel profiles can make the cost from A to B different from B to A. All optimization is performed on the available network costs and candidate set.

## Spatial analysis & route optimization

### Route-aware POI recommendation

The base route is projected from WGS 84 into UTM zone 48N (EPSG:32648) to construct a metric search corridor. Default radii adapt to the travel mode:

| Car | Motorbike | Bicycle | Walking |
| :---: | :---: | :---: | :---: |
| 2,500 m | 1,800 m | 1,400 m | 1,000 m |

The spatial filter identifies nearby candidates; sampling limits network-cost calls before detour calculations and ranking. For a candidate stop $p$, the estimated additional travel time is:

```math
\Delta T(p) = T(A,p) + T(p,B) - T(A,B)
```

Candidates that exceed the user's modeled detour limit are excluded. Travel-time detour, distance detour and proximity to the route then support two ranking methods:

| Method | Application |
| :--- | :--- |
| Weighted Sum Model (WSM) | Default ranking using normalized criteria and strategy-dependent weights; straightforward to interpret. |
| TOPSIS | Alternative ranking based on relative closeness to an ideal solution. |

The two methods allow the project to examine how multi-criteria aggregation affects recommendations rather than assuming a single ranking rule is always preferable.

### Multi-stop itinerary planning

Selecting one POI from each requested category and reordering already-selected stops are different optimization problems. The system chooses the method that fits the request.

| Planning problem | Algorithm or rule |
| :--- | :--- |
| Ordered categories with several candidate POIs | Layered-graph Optimal Sequenced Route (OSR) dynamic programming selects one candidate per category under directed matrix costs. |
| Flexible category order | Bitmask DP extension compares feasible group sequences when reordering is allowed; documented scope: up to six groups with up to five candidates each. |
| 2–10 fixed stops, flexible order | Held–Karp dynamic programming finds an exact optimum on the supplied matrix. |
| More than 10 fixed stops | Cheapest Insertion + 2-Opt provides a scalable heuristic without a global optimality guarantee. |
| Mandatory visit order | Preserve the user's sequence rather than treating it as an optional optimization objective. |

These methods work at different stages: POI ranking narrows suitable choices, OSR DP selects stops from categories, and fixed-stop optimization adjusts the sequence when the request allows it. Exact solutions remain conditional on the candidate set and directed cost matrix, not actual observed travel times.

## Agentic AI & fallback logic

The conversational workflow converts Vietnamese travel requests into structured intent: origin and destination, stop categories, travel mode, visit order and detour limits. The planner coordinates the required GIS tools and the response generator explains the resulting itinerary. Ambiguous locations or missing information can trigger clarification. The validator checks coordinates, geometry and required attributes against the tool outputs.

The system uses **Hybrid Auto** to combine cloud and local language-model providers, while routing, POI retrieval and optimization each have their own recovery rules.

| Decision or failure condition | Primary behavior | Fallback or constraint |
| :--- | :--- | :--- |
| Place retrieval or ambiguity | Local OSM/SQLite FTS5 search | Photon, Nominatim or Overpass as configured; request clarification when ambiguity remains. |
| No suitable POI | Corridor filtering and WSM/TOPSIS ranking | Exclude candidates outside the modeled detour limit; report an empty result or request clarification. |
| Routing or matrix service failure | Valhalla road-network service | Try OSRM on supported failures; travel profiles and estimates may differ. |
| No valid cost matrix, but route calls remain available | Matrix-based itinerary optimization | For at most five fixed POIs, evaluate feasible permutations using route calls. For larger itineraries, preserve the existing order. |
| Cloud LLM failure in Hybrid Auto | Gemini | Fall back to local Ollama when supported and available. |
| Invalid or unavailable spatial output | Validate tool results | Return the actual tool status instead of presenting an unverified route or silently relaxing a mandatory constraint. |

The fallback policies preserve usable behavior without implying that all alternatives have identical quality or optimization guarantees. For example, Valhalla uses a motor-scooter profile for motorbike requests, while the OSRM fallback maps that mode to driving. Local LLM inference and place search do not make the entire application offline.

## Experimental results

The RoutePOI v5 archive records a phase-two evaluation covering spatial analysis, optimization, conversational behavior and system integration. The results below are reported from those artifacts, not a new independent execution.

| Evaluation | Reported result |
| :--- | :--- |
| Backend regression after fixes | **312/312 passing** |
| POI recommendation and spatial analysis | **33/33 passing** across synchronous, asynchronous and live-routing cases |
| Itinerary optimization and routing | **19/19 passing** across synchronous, asynchronous and live-routing cases |
| Gemini and local Ollama, pre-fix | **12/16** scenarios passed for each model |
| Hybrid Auto, representative subset | **5/6** passing; not directly comparable to the 16-case model evaluation |
| Mocked failure and safety scenarios | **4/4 passing** |
| REST API / frontend HTML integration | **8/8 passing**; five browser UI interaction cases blocked by the test environment |

### Comparative findings

- **Ranking sensitivity.** Adding an extreme-cost candidate caused a WSM rank reversal while TOPSIS retained its ranking in the documented outlier experiment. This demonstrates the value of comparing ranking methods, not that TOPSIS is universally superior.
- **Optimization efficiency.** At 10 fixed stops, the recorded Held–Karp solver median was 5.71 ms. At 12 stops, Cheapest Insertion + 2-Opt took a median of 0.19 ms versus 34.07 ms for Held–Karp on the benchmark matrix. These are solver-only timings, not end-to-end routing latency.
- **Language-model trade-offs.** In the paired pre-fix evaluation, Gemini and Ollama had the same pass count but median latencies of 2.81 s and 13.27 s, respectively. Targeted fixes resolved further issues; the evaluation does not establish perfect post-fix performance.

### Route and field validation

For the documented three-stop comparison with the same origin, destination, travel mode and POIs, reordering reduced the route estimate from **17.4 km / 42 min to 12.4 km / 32 min**. This represents 5 km and 10 minutes of modeled savings in one scenario, not measured savings or an independent Held–Karp benchmark.

Field checks on 1 December 2026 compared three modeled routes with processed OsmAnd GPS tracks and verified nine POIs, of which six matched. One route was estimated at 2.60 km / 8.8 minutes, compared with a processed track of 2.40 km and an estimated movement-time interval of 8.4–9.9 minutes. GPS recording, travel behavior, POI references and actual road access limited the comparison; the field sample is preliminary.

## Demonstration

The following captures are from the team's final presentation and show the implemented WebGIS, not generated mockups.

### 01 · Route-aware POI recommendation

In the Nong Lam University–Gigamall motorbike scenario, the map displayed 104 POIs. Five coffee shops were ranked within the requested five-minute detour limit. WSM and TOPSIS returned the same rank order for these five candidates in this example.

<p align="center">
  <img src="demo-poi-ranking.png" alt="RoutePOI map with corridor POIs, route alternatives and five ranked coffee-shop recommendations under a five-minute detour limit." width="850" />
</p>
<p align="center"><em>Final presentation capture: spatial corridor and WSM-ranked POIs. Map: © OpenStreetMap contributors.</em></p>

### 02 · Natural-language multi-stop itinerary

A Vietnamese-language request to travel from Binh Trieu Market to Nong Lam University specified a gas station, restaurant and pharmacy in sequence. The Hybrid Auto assistant selected stops in that order and returned a modeled route of **15.3 km / 32 minutes**, with geographic results available for review on the map.

<p align="center">
  <img src="demo-agentic-route.png" alt="Vietnamese-language Agentic AI assistant producing a multi-stop itinerary with three requested POI categories and a mapped route." width="850" />
</p>
<p align="center"><em>Final presentation capture, 2 December 2026: constrained multi-stop itinerary. Map: © OpenStreetMap contributors.</em></p>

A separate Suối Tiên scenario illustrates conversational grounding: the assistant displayed alternative places and asked for confirmation before routing. The suggested coffee stop added a modeled 3.2 minutes, within the five-minute limit. However, it selected a car without explicitly confirming the vehicle type, revealing a remaining intent-resolution issue.

## Technology stack

**Languages:** Python · JavaScript/JSX · SQL · HTML · CSS

| Layer | Technologies |
| :--- | :--- |
| AI and orchestration | Gemini, Ollama, structured intent, tool planning and validation |
| Spatial analysis | Shapely, pyproj, corridor buffers, WSM, TOPSIS |
| Optimization and routing | Layered OSR DP, Held–Karp, Cheapest Insertion + 2-Opt, Valhalla, OSRM |
| Data and retrieval | OpenStreetMap, SQLite FTS5, Photon, Nominatim, Overpass |
| WebGIS and API | React, Leaflet, MapLibre GL, FastAPI, Vite |
| Testing | pytest, scenario comparisons, live-service and integration checks |

## Scope and further development

RoutePOI is a capstone prototype. OpenStreetMap completeness, ambiguous inputs, service availability and travel-profile differences affect results. Traffic visualization in the supplied build is **simulated**, not live congestion data. Larger field validation, more complete intent clarification and further end-to-end UI testing would help assess performance beyond the documented examples.

The project integrates and comparatively evaluates established spatial and optimization techniques in a grounded AI workflow; it does not claim to invent the underlying algorithms.

## Evidence and access

Documentation is based on the team's RoutePOI v5 HCM archive, final presentation (slides 14–22: methodology; slides 27–36: demonstrations and field results), and phase-two test reports dated 2 December 2026. The images come from final presentation slides 27 and 33.

This public repository is a case study. Application source code, credentials, raw field records, database caches and internal reports remain private. All route costs and rankings shown are modeled estimates unless otherwise noted.
