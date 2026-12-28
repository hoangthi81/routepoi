# RoutePOI HCM

**Natural-language itinerary planning grounded in geospatial analysis and route optimization.**

Thủ Đức area, Ho Chi Minh City, Vietnam (12 wards in the study area) · GIS capstone · Team project · 2026  
**My contribution:** Agentic AI language interaction · Algorithm development · WebGIS interface · Testing and coordination

A traveler may ask, *"From Binh Trieu Market to Nong Lam University, stop at a gas station, a restaurant and a pharmacy in that order."* The useful answer is not a disconnected list of nearby places: it is an itinerary with suitable stops, a preserved sequence and a transparent estimate of the additional travel cost.

RoutePOI connects these decisions in one WebGIS. A Vietnamese-language assistant interprets a request and coordinates geospatial tools; network routing and spatial optimization compute the result, and the map provides the geographic context for reviewing it.

<p align="center">
  <img src="demo-agentic-route.png" alt="Documented Vietnamese-language Agentic AI assistant producing a multi-stop itinerary with three requested POI categories and a mapped route." width="850" />
</p>
<p align="center"><em>Original final presentation capture, 2 December 2026: the Hybrid Auto assistant selected a gas station, restaurant and pharmacy in the requested order, with a modeled 15.3 km / 32-minute route. Map: © OpenStreetMap contributors.</em></p>

## From a travel request to an executable itinerary

The system addresses three coupled decisions: **which places are suitable**, **which stops and order reduce travel cost**, and **how to turn a conversational request into a validated spatial result**.

- **Route-aware discovery:** candidate points are searched along a corridor around the planned route, rather than solely around the current position. Road-network detour costs provide a more meaningful basis for recommending a stop than geometric distance alone.
- **Constraint-aware itinerary planning:** fixed stops and ordered categories are different optimization problems. RoutePOI combines multi-criteria ranking, exact dynamic programming for bounded problems, and heuristic search for larger itineraries.
- **Grounded language interaction:** the assistant interprets the request, resolves ambiguities and coordinates a sequence of tools; route geometry, distances and travel-time estimates come from routing services rather than being invented by the language model.

## My contribution

My work spanned the Agentic AI language interaction, algorithms, WebGIS interface, testing and project coordination.

**Natural-language understanding and response.** I worked on the Agentic AI's natural-language layer: helping it interpret Vietnamese travel requests, identify the user's intent and constraints, and generate understandable responses based on the computed results. This includes interaction around missing or ambiguous information. This connects the assistant with the system's spatial functions rather than treating it as a standalone chatbot.

**Algorithms and WebGIS.** I contributed to the algorithmic and interface work through which route-aware POI recommendations and itinerary planning are delivered to users. The project combines measurable spatial criteria, route optimization and an interactive map where results can be examined and adjusted.

**Testing and coordination.** I participated in testing and coordinating the project, including checking that the algorithm, conversational flow and interface work together. The reported comparative experiments and regression results below are team outcomes, not exclusively my individual work.

## System architecture

The assistant and map interface share a geospatial backend. The AI layer interprets and plans requests; deterministic tools perform retrieval, spatial ranking, optimization and validation.

```mermaid
flowchart LR
    U["WebGIS / chat"] --> A["Intent + planner"] --> G["GIS tools"] --> V["Validate + respond"]
    U -->|Manual tools| G
    G --> D[("OSM / SQLite")]
    G --> R["Valhalla / OSRM"]
```

The system supports Gemini and Ollama through a Hybrid Auto provider mode. The local SQLite FTS5 index supports place lookup with Photon, Nominatim and Overpass as online fallbacks. **Valhalla** computes route geometry and directed cost matrices from the road network; **OSRM** provides a routing fallback. The network is treated as a directed graph, so the cost from A to B may differ from B to A. Valhalla uses its motor-scooter profile for motorbike requests; the OSRM fallback maps that mode to driving, so the estimates need not be equivalent. Local language-model inference or local place search does not imply that the entire application works offline.

## Spatial and computational methods

### Corridor search and multi-criteria POI ranking

The base route is projected from WGS 84 into UTM zone 48N (EPSG:32648) to construct a metric search corridor. Default corridor radii are mode-dependent: 2,500 m for cars, 1,800 m for motorbikes, 1,400 m for bicycles and 1,000 m for walking. The candidate sampling stage limits the number of network-cost calls; candidates exceeding the user's detour limit are excluded.

For a candidate stop $p$, the estimated additional travel time is:

```math
\Delta T(p) = T(A,p) + T(p,B) - T(A,B)
```

Travel-time and distance detours, together with distance to the route, support two distinct multi-criteria methods:

| Method | Purpose |
| :--- | :--- |
| Weighted Sum Model (WSM) | Combine normalized criteria with strategy-dependent weights; straightforward to interpret. |
| TOPSIS | Rank candidates by relative closeness to an ideal solution; provides an alternative aggregation approach. |

In the final Nong Lam University–Gigamall motorbike scenario, the map displayed **104 POIs** and the ranked list contained five coffee shops within a five-minute detour limit. WSM and TOPSIS produced the same rank order for these five candidates; this is one controlled example, not proof that the two methods always agree.

<p align="center">
  <img src="demo-poi-ranking.png" alt="RoutePOI map with corridor POIs, route alternatives and a five-minute detour limit, showing five ranked recommendations." width="850" />
</p>
<p align="center"><em>Original final presentation capture: route corridor and WSM-ranked POIs. Costs and rankings are model-generated estimates, not observed travel times. Map: © OpenStreetMap contributors.</em></p>

### Itinerary optimization

Different user requests require different computational strategies:

| Planning problem | Algorithm | Application |
| :--- | :--- | :--- |
| Fixed stops, flexible order | Held–Karp dynamic programming | Exact optimum on the supplied cost matrix for up to 10 fixed stops. |
| Larger fixed-stop itinerary | Cheapest Insertion + 2-Opt | Scalable heuristic for more than 10 stops; no global optimality guarantee. |
| Ordered categories with several candidate POIs | Layered-graph optimal sequenced route (OSR) dynamic programming | Select one candidate per group in the required order under the directed matrix costs. |
| Flexible category order | Bitmask DP extension | Compare feasible group sequences when reordering is allowed; the documented scope is up to six groups, with up to five candidates each. |
| Explicit user-specified order | Preserve the requested order | Do not override a genuine sequencing constraint. |

The techniques complement each other: OSR DP chooses candidates from categories, while Held–Karp or Cheapest Insertion + 2-Opt optimizes the ordering of already-selected points. An exact solution is exact for the supplied directed cost matrix and candidate set, not necessarily actual travel time.

## Algorithm selection and fallback rules

The system selects its computational path according to the request and the availability of valid data. This separation prevents a failed external service or unsupported optimization case from automatically becoming a fabricated result.

| Situation | Primary behavior | Fallback or limit |
| :--- | :--- | :--- |
| Missing or ambiguous place names | Resolve places with local OSM search and configured geocoding providers | Ask the user to clarify when several matches remain or parameters are missing. |
| Route or matrix calculation | Valhalla road-network service | Try OSRM on supported failures; its travel profiles and results can differ. |
| Candidate POI search | Metric corridor, detour limits, WSM or TOPSIS ranking | Exclude candidates outside the user's modeled detour constraint; return a clear failure or clarification when no acceptable stop is available. |
| Ordered POI categories | Layered OSR DP | Preserve mandatory category order; flexible order uses the bitmask extension when allowed. |
| Fixed POIs with flexible order | Held–Karp for 2–10 POIs; Cheapest Insertion + 2-Opt above 10 | If no valid matrix is available but routes can still be calculated, enumerate feasible permutations for at most five POIs; preserve the existing order for larger cases. |
| LLM provider failure | Gemini in Hybrid Auto | Fall back to local Ollama for supported error conditions if available. |
| Invalid or ungrounded output | Validate coordinates, geometry and required attributes before responding | Return the actual tool status; avoid claiming a valid route or relaxing mandatory constraints without authorization. |

The thresholds are engineering decisions in this project, not universal theoretical limits. Fallbacks preserve usable behavior where possible, but can reduce optimization guarantees or quality.

## Conversational grounding and validation

The AI workflow separates language interpretation from tool execution. Intent extraction identifies locations, stop categories, mode, sequence and detour constraints. Ambiguous places or missing inputs can lead to clarification. A planner selects and coordinates GIS tools, and a route validator checks the computed result before it is presented.

For example, the final presentation documents an ambiguous **Suối Tiên** request. The assistant displayed alternatives and asked for confirmation before calculating a route; the subsequent coffee stop added a modeled **3.2 minutes**, within the five-minute limit. However, it selected a car when the vehicle type had not been explicitly confirmed. This is a concrete example of both grounded interaction and a remaining intent-resolution issue.

## Experimental evaluation

The supplied v5 archive includes a structured phase-two evaluation, raw test-result tables and regression summaries. The following figures are from those recorded artifacts (not a new independent execution).

| Evaluation | Reported result |
| :--- | :--- |
| Backend regression | **312/312 passing** after fixes |
| POI recommendation and spatial analysis | **33/33 passing** across synchronous, asynchronous and live-routing cases |
| Itinerary optimization and routing | **19/19 passing** across synchronous, asynchronous and live-routing cases |
| Gemini vs. local Ollama, pre-fix | **12/16** scenarios passed for each model |
| Hybrid Auto, representative subset | **5/6** scenarios passed; not directly comparable to the full 16-case model evaluation |
| Mocked failure and safety cases | **4/4 passing** in the defined scenarios |
| REST API / frontend HTML integration | **8/8 passing**; **5 browser UI interaction cases blocked** by the test environment |

Three results are particularly informative:

- **Ranking sensitivity:** the outlier experiment documented a WSM rank reversal after adding an extreme-cost candidate, while TOPSIS retained its order in that specific scenario. This demonstrates why comparing aggregation methods is useful; it does not establish that TOPSIS is universally superior.
- **Computational trade-off:** at 10 fixed stops the recorded Held–Karp solver median was **5.71 ms**; at 12 stops, the heuristic median was **0.19 ms** versus **34.07 ms** for Held–Karp on the benchmark matrix. These are solver-only timings, not end-to-end route latency.
- **AI latency and correctness:** the paired pre-fix 16-case evaluation recorded Gemini and Ollama at the same pass count but median latencies of **2.81 s** and **13.27 s**, respectively, in the stated environment. Targeted fixes addressed additional issues; this is not a claim of perfect post-fix performance.

### Route comparison and field validation

The final presentation documented a three-stop case with the same origin, destination, mode and POIs. Reordering reduced the modeled route from **17.4 km / 42 min** to **12.4 km / 32 min** (5 km and 10 minutes less). These are estimated routing costs for one scenario, not observed travel-time savings or an independently established Held–Karp benchmark.

On 1 December 2026, the team compared three modeled routes with processed OsmAnd GPS tracks and verified nine POIs, of which **6/9 matched**. The route-2 estimate of 2.60 km / 8.8 minutes was compared with a processed track of 2.40 km and a movement-time interval of 8.4–9.9 minutes. Differences in GPS recording, travel behavior, POI references and actual road access limited the comparison. The field sample is preliminary and does not establish city-wide accuracy.

## Scope and further development

RoutePOI is a capstone prototype, not a live commercial navigation service. OpenStreetMap completeness, ambiguous place names, provider availability and differences between predicted and observed travel times affect practical results. Traffic visualization in the supplied build is explicitly **simulated**, not live congestion data.

The methodological value of the project is the integration and comparative testing of established spatial and optimization methods within an interactive, grounded AI workflow. It does not claim to invent WSM, TOPSIS, dynamic programming or language models.

## Technology stack

**Languages:** Python · JavaScript/JSX · SQL · HTML · CSS

| Layer | Technologies |
| :--- | :--- |
| AI and orchestration | Gemini, Ollama, structured intent, tool planning and validation |
| Spatial analysis | Shapely, pyproj, corridor buffers, WSM, TOPSIS |
| Optimization and routing | Held–Karp, Cheapest Insertion + 2-Opt, Layered OSR DP, Valhalla, OSRM |
| Data and retrieval | OpenStreetMap, SQLite FTS5, Photon, Nominatim, Overpass |
| WebGIS and API | React, Leaflet, MapLibre GL, FastAPI, Vite |
| Testing | pytest, scenario-based comparisons, live-service and integration checks |

## Evidence and access

Documentation is based on the team's **RoutePOI v5 HCM** archive, the final presentation (slides 14–22: methodology and fallback rules; slides 27–36: demonstrations and field results), and phase-two test reports/results dated 2 December 2026. The two screenshot captures come from final presentation slides 33 and 27, not generated mockups.

This public repository is a project case study. Application source, API credentials, raw field records, database caches and internal reports are kept private. OpenStreetMap data attribution is retained in the demonstration images.
