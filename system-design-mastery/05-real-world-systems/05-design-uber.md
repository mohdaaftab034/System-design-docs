# 05 - Design Uber

## 🔍 What is it?
Uber is a real-time ride-hailing system that matches riders with nearby drivers, tracks trips live, and handles payments.
In system design, it combines geospatial indexing, low-latency matching, and event-driven updates.

## 🤔 Why do we need it?
This design helps us learn:
- Real-time location updates at scale
- Fast nearest-driver matching
- Trip state machine handling
- Surge pricing, dispatch reliability, and safety workflows

## 🏠 Real-life analogy
Think of a city taxi control room:
- Customers call for pickup.
- Operator checks available taxis nearby.
- Best taxi gets assigned.
- Operator tracks journey and payment.
Uber is that process automated globally with maps and mobile apps.

## ⚙️ How does it work?
1. Driver app sends location updates every few seconds.
2. Rider requests a ride with pickup/drop.
3. Dispatch service finds closest suitable drivers.
4. System offers trip to one or more drivers.
5. One driver accepts, trip starts.
6. Real-time tracking and ETA updates continue.
7. Trip completes, fare is calculated and payment is processed.

```mermaid
flowchart TD
    D[Driver App] --> L[Location Ingest]
    L --> GEO[(Geo Index)]
    R[Rider App] --> REQ[Ride Request Service]
    REQ --> DISP[Dispatch Service]
    DISP --> GEO
    DISP --> N[Notification Service]
    N --> D
    DISP --> T[(Trip Store)]
    T --> PAY[Payment Service]
```

## 💻 Technical Example
Dispatch pseudo-code:
```pseudo
function request_ride(rider_id, pickup, drop):
    drivers = geo_index.nearest_available(pickup, radius=3km, limit=20)
    ranked = rank_drivers(drivers, pickup, rider_id)

    for d in ranked:
        offer_trip(d, timeout=8s)
        if accepted(d):
            lock_driver(d)
            create_trip(rider_id, d, pickup, drop)
            return success

    return no_driver_found
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Efficient city transportation matching demand and supply.
- Real-time architecture provides good user experience.
- Event-driven design supports scalability.

### ❌ Cons
- High complexity in geospatial and dispatch logic.
- Real-time dependencies are sensitive to network issues.
- Fraud/safety edge cases require many protection systems.

## 🧠 When to use it?
These patterns are useful for delivery and dispatch apps.

## 🔗 Related concepts
- [Consistent Hashing](../04-high-level-components/05-consistent-hashing.md)
- [Rate Limiting](../04-high-level-components/04-rate-limiting.md)
- [Message Queues](../04-high-level-components/01-message-queues.md)
- [Sharding](../03-databases/03-sharding.md)

---

## 1. 📌 Requirements
### Functional Requirements
- Rider requests ride.
- Driver availability and location updates.
- Match rider with nearby driver.
- Real-time trip tracking and ETA.
- Fare estimation before trip.
- Payment processing after trip.
- Ratings and trip history.

### Non-Functional Requirements
- Very low dispatch latency (few seconds).
- High availability and regional fault tolerance.
- Accurate geolocation and ETA updates.
- Idempotent trip lifecycle transitions.
- Strong security, anti-fraud, and safety features.

## 2. 📊 Capacity Estimation
Assumptions:
- 50M daily active riders.
- 5M daily active drivers.
- 20M trips/day.
- Driver location update every 4 seconds while online.

Location updates estimate:
- 5M drivers * (1/4 updates/sec) = 1.25M updates/sec (upper bound if all online).

Trip events power audit, support, and analytics pipelines.

## 3. 🏗️ High-Level Design
Core services:
- Auth & Profile Service
- Location Service
- Dispatch Service
- Trip Service
- Pricing/Surge Service
- Payment Service
- Notification Service
- Maps/ETA Service

Data stores:
- Geo index (Redis Geo or specialized spatial DB)
- Trip transactional DB
- Event log (Kafka/Pulsar)
- Cache for surge and ETA data

```mermaid
flowchart LR
    Rider[Rider App] --> Gateway[API Gateway]
    Driver[Driver App] --> Gateway

    Gateway --> Loc[Location Service]
    Loc --> Geo[(Geo Index)]

    Gateway --> Dispatch[Dispatch Service]
    Dispatch --> Geo
    Dispatch --> Trip[Trip Service]
    Trip --> TripDB[(Trip DB)]

    Dispatch --> Price[Pricing Service]
    Price --> Surge[(Surge Cache)]

    Trip --> Bus[(Event Bus)]
    Bus --> Notify[Notification Service]
    Bus --> Analytics[Analytics Pipeline]

    Trip --> Pay[Payment Service]
```

## 4. 🔬 Deep Dive Into Components
### A) Geospatial Indexing
Driver locations are stored in geohash/grid cells.
Dispatch asks: “who is near this pickup point?”

Common approach:
- Query nearest cells first.
- Expand radius if no driver found.

### B) Dispatch Strategy
Ranking can include:
- Distance to pickup
- ETA considering traffic
- Driver acceptance history


Offer model:
- Sequential offers reduce conflicts but may increase wait.
- Batched offers reduce wait but can increase cancellations.
Many systems use a hybrid.

### C) Trip State Machine
Trip states can be:
- REQUESTED -> DRIVER_ASSIGNED -> DRIVER_ARRIVED -> IN_PROGRESS -> COMPLETED
- Or CANCELLED at specific stages.

State transitions must be idempotent.

### D) Surge Pricing
Surge occurs when demand > supply in a zone.
- Compute supply-demand ratio per region cell.
- Update multiplier with smoothing to avoid sharp swings.

### E) Real-Time Tracking
- Driver sends GPS points regularly.
- Route service computes ETA updates.
- Rider app receives updates via WebSocket or push.

## 5. 🗄️ Database Schema
Simplified transactional schema:
```sql
CREATE TABLE trips (
  id BIGINT PRIMARY KEY,
  rider_id BIGINT NOT NULL,
  driver_id BIGINT NULL,
  pickup_lat DECIMAL(9,6) NOT NULL,
  pickup_lng DECIMAL(9,6) NOT NULL,
  drop_lat DECIMAL(9,6) NOT NULL,
  drop_lng DECIMAL(9,6) NOT NULL,
  status VARCHAR(32) NOT NULL,
  estimated_fare_cents INT,
  final_fare_cents INT,
  requested_at TIMESTAMP NOT NULL,
  completed_at TIMESTAMP NULL
);

CREATE TABLE trip_events (
  trip_id BIGINT NOT NULL,
  event_type VARCHAR(32) NOT NULL,
  event_time TIMESTAMP NOT NULL,
  payload JSONB,
  PRIMARY KEY (trip_id, event_time, event_type)
);
```

Geo store (concept):
```text
driver_id -> {lat, lng, status, vehicle_type, last_update_at}
```

## 6. 🔌 API Design
### Request Ride
```http
POST /api/v1/rides/request
{
  "pickup": {"lat": 12.9716, "lng": 77.5946},
  "drop": {"lat": 12.9352, "lng": 77.6245},
  "vehicle_type": "mini"
}
```

### Driver Location Update
```http
POST /api/v1/drivers/location
{
  "driver_id": "d123",
  "lat": 12.9719,
  "lng": 77.5951,
  "timestamp": 1713445000
}
```

### Trip Status
```http
GET /api/v1/trips/{tripId}
```

### Complete Trip
```http
POST /api/v1/trips/{tripId}/complete
```

## 7. ⚠️ Edge Cases and Bottlenecks
- No nearby drivers.
  Fix: increase search radius and offer alternate vehicle types.
- Driver accepts but does not move.
  Fix: timeout and re-dispatch.
- GPS drift in dense city areas.
  Fix: map-matching and smoothing filters.
- Duplicate trip creation on retries.
  Fix: idempotency token from rider app.
- Payment retries lead to double charge risk.
  Fix: payment idempotency keys and reconciliation.

## 8. 🧱 Final Architecture Diagram
```mermaid
flowchart TD
    RiderApp --> Edge[API Edge + Auth]
    DriverApp --> Edge

    Edge --> LocSvc[Location Service]
    LocSvc --> GeoStore[(Geo Index Cluster)]

    Edge --> DispatchSvc[Dispatch Service]
    DispatchSvc --> GeoStore
    DispatchSvc --> TripSvc[Trip Service]
    TripSvc --> TripDB[(Trip DB)]
    TripSvc --> EventBus[(Event Bus)]

    Edge --> PricingSvc[Pricing/Surge Service]
    PricingSvc --> DemandCache[(Demand-Supply Cache)]

    EventBus --> NotifySvc[Notification Service]
    EventBus --> ETASvc[ETA/Route Service]
    TripSvc --> PaymentSvc[Payment Service]
    EventBus --> Analytics[Data Lake/Analytics]
```

> 🌟 **Pro Tip:** Keep dispatch logic simple first. Low latency matters more than perfect matching.

## 📝 Quick Revision
- Uber design depends on low-latency geo search and dispatch.
- Driver location updates create high event volume.
- Trip lifecycle should be modeled as a strict state machine.
- Idempotency is critical for ride and payment operations.
- Regional architecture and event logs improve resilience.

## 🎯 Interview Questions
1. **How do you find nearest drivers quickly?**  
   Use geospatial indexing with nearby cell/radius queries.
2. **How do you avoid duplicate ride requests?**  
   Use idempotency keys per request.
3. **What is hardest part: location or payment?**  
   Real-time dispatch and consistency across trip states are often hardest.
4. **How do you handle driver/rider app reconnects?**  
   Persist trip state server-side and resume with latest event snapshot.
