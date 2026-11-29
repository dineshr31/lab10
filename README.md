PART 1: INTRO & LIVE DEMO (0:00 – 12:00)
0:00 – 1:30 | Welcome & Architecture Intro
Show: https://geofence-alert-system-eight.vercel.app/ (Overview screen)
Say:

"Hi everyone, I'm Dinesh, and this is my Geofencing & Real-Time Alert System. It lets you draw virtual boundaries on a map, track vehicles in real time, and get instant alerts when a vehicle enters or leaves a zone. The frontend is React, Tailwind, and Leaflet hosted on Vercel; the backend is Go with WebSockets on Render; and the database is PostgreSQL with PostGIS on Supabase. Let's click Monitor to open the dashboard."

Action: Open F12 → Network → Fetch/XHR (so REST calls show live) and click Monitor.
1:30 – 3:30 | Geofences (Create, Filter, Edit, Redraw, Delete)
Say:

"As the app loads, it calls GET /geofences, GET /vehicles, and GET /alerts, and opens two WebSockets: /ws/alerts and /ws/locations. Let's search for an area using the search bar. Now I'll turn on Draw Mode, click points on the map, and save a Delivery Zone and a Restricted Zone—each save sends POST /geofences with closed [lat, lng] coordinates. We can filter by category (GET /geofences?category=...), switch between Street, Dark, and Satellite map tiles, and if I click a zone, I can Edit or Redraw it (PUT /geofences/{id}) or Delete it (DELETE /geofences/{id})."

3:30 – 5:00 | Vehicles
Action: Click Vehicles tab.
Say:

"Here in the Vehicles tab, GET /vehicles loads the fleet. I can register a new vehicle (POST /vehicles with vehicle number, driver name, type, and phone), search the list, or click any vehicle to call GET /vehicles/location/{vehicle_id} and see its coordinates and active zones."

5:00 – 6:30 | Alert Rules
Action: Click Alerts tab.
Say:

"In the Alerts tab, I can select one or multiple geofences, pick a specific vehicle or All Vehicles, and choose Entry, Exit, or Both. Clicking Create Rule calls POST /alerts/configure. Below, GET /alerts lists all active rules, and I can remove any rule with DELETE /alerts/{alert_id}."

6:30 – 9:30 | Real-Time Alerts (Manual + Auto Sim + DevTools WS)
Action: Go back to Map, keep Manual selected, click a vehicle, and click inside then outside the Restricted Zone.
Say:

"Now let's test Manual mode. When I click inside the Restricted Zone, the frontend calls POST /vehicles/location. The backend checks PostGIS ST_Contains, logs the entry, and pushes an alert over WebSocket /ws/alerts. You can see the red toast popup, the floating Live Alert Stream, and the top-right Stream drawer."

Action: Switch DevTools Network filter to Socket (or WS) → click alerts → Messages.
Say:

"Here in DevTools, you can see the raw WebSocket JSON frame with event_id, event_type, vehicle, geofence, and location arriving instantly."

Action: Click Auto Sim in the Control Dock.
Say:

"Now I'll switch to Auto Sim. Within 5 seconds, the simulator routes every vehicle along real streets using OSRM so they enter and exit all zones that have active alert rules."

9:30 – 11:00 | Violation History
Action: Click History tab.
Say:

"In History, every entry and exit is recorded in the violations table. Clicking filters—like Last 1h, Event Type, Zone Category, or Vehicle—calls GET /violations/history with limit, offset, and total_count. We also have a live Entry/Exit SVG chart and Export CSV."

11:00 – 12:00 | Local Docker Setup
Action: Show PowerShell (docker compose ps and curl http://localhost:8082/health).
Say:

"Everything also runs locally with docker compose up --build across 4 containers: PostGIS, Go backend, React+Nginx frontend, and the Go simulator."

PART 2: CODE WALKTHROUGH (12:00 – 28:00)

Open each file in VS Code and keep it simple:

docker-compose.yml & frontend/nginx.conf (2 min)

"Docker Compose wires up postgis, backend, frontend, and simulator, waiting for PostGIS to pass its healthcheck before starting the backend. In nginx.conf, Nginx serves the React build and reverse-proxies REST and /ws WebSocket connections to backend:8080."

backend/db/database.go (2 min)

"On startup, InitDB enables CREATE EXTENSION IF NOT EXISTS postgis and creates 6 tables: geofences, vehicles, vehicle_locations, vehicle_geofence_state, alert_rules, and violations. Notice the GIST spatial indexes on boundary and point so spatial queries stay fast."

backend/geo/geo.go & geo_test.go (2 min)

"Our JSON API uses [lat, lng], while PostGIS uses (lng, lat). geo.go validates polygons (at least 4 points, closed ring, 3 distinct vertices, valid lat/lng), swaps coordinates in ToWKT, and provides DiffGeofenceStates to compare previous vs. current zones. geo_test.go unit-tests all of these."

backend/handlers/location.go (3 min)

"UpdateVehicleLocation is the core engine. Inside a PostgreSQL transaction (BeginTx / Commit), it inserts the GPS point, runs PostGIS ST_Contains, diffs against vehicle_geofence_state to detect only new entries/exits, logs violations, and checks alert_rules. Only after committing does it launch goroutines to broadcast over /ws/alerts and /ws/locations, so HTTP responses stay fast and include time_ns."

backend/websocket/hub.go, ratelimit.go & main.go (2 min)

"hub.go uses channels (register, unregister, broadcast) and a RWMutex to safely manage multiple WebSocket clients. ratelimit.go adds a per-IP token-bucket rate limiter on POST /vehicles/location. main.go sets up slog JSON logging, /health, CORS, and graceful shutdown."

backend/handlers/simulation.go & simulator/main.go (2 min)

"When Auto Sim is enabled, it reads active /alerts, builds a patrol loop starting right outside each alerted zone (0.68 × span) so entry happens within 5 seconds, and snaps the route onto real streets using OSRM."

frontend/src/App.jsx, MapView.jsx, AlertPanel.jsx, ViolationHistory.jsx (3 min)

"App.jsx manages the Landing Page, tabs, and two auto-reconnecting WebSockets (/ws/alerts and /ws/locations). MapView.jsx renders the Leaflet map, polygon drawing, custom directional vehicle icons, trails, Nominatim search, and Zone Inspector. AlertPanel.jsx supports multi-geofence rule creation, and ViolationHistory.jsx renders the SVG chart, analytical filters, pagination, and CSV export."

PART 3: GAPS, IMPROVEMENTS & ROADMAP (28:00 – 40:00)
Say:

"Finally, let's talk about what I'd improve next to make this production-grade at large scale:

Current Gaps:
No JWT or API-key authentication on the endpoints yet.
limit/offset pagination is on /violations/history, and I'd extend it to /geofences, /vehicles, and /alerts as well.
Adding time_ns to 4xx/5xx error responses in helpers.go and automated Playwright E2E tests for the frontend.
Code Refactoring:
Split SQL queries out of handlers/ into a clean repository package using pgx/v5 and versioned migrations (golang-migrate).
Scaling to 10,000+ Vehicles & Geofences:
Put Kafka or NATS in front of GPS ingestion with worker pools so bursts don't overwhelm the database.
Use an in-memory R-tree or H3 spatial index to pre-filter candidate geofences before hitting PostGIS.
Partition vehicle_locations with TimescaleDB for time-series performance.
Use Redis Pub/Sub behind the WebSocket hubs so multiple backend replicas can broadcast alerts to all connected users. Thank you for watching!"
