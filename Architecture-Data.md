# Architecture & Data (Entrega 2)

Source files for these diagrams live on the `Sprint-2` branch of the code repo, under `Sprint-2-Resources/Architecture-Data/`.

## 1.1 Deployment Diagram

![Deployment Diagram](images/Deployment-Diagram.png)

## 1.2 Component Diagram

![Component Diagram](images/Component-Diagram.png)

### 3) Module description table

| # | Module (component) | Responsibility | Depends on | Integration point? |
|---|---------------------|-----------------|------------|:----------------------:|
| 1 | **Web Client / UI** | Renders the views (Django templates + Bootstrap), shows the map with the bus's position and the EAFIT–metro route, and captures user interaction. | Auth, Tracking, Notifications, Reservations, Admin Panel, Maps API | Yes (consumes the Maps API in the browser) |
| 2 | **Auth / Users** | Registration, login/logout, sessions, and role-based access control (user / admin). Provides the `IAuth` interface. | Data Layer | No |
| 3 | **Real-Time Tracking** | Core of the MVP: gets the bus's position, computes ETA, and exposes the current location along the route. Provides `ITracking`. | Data Layer, Maps API, GPS Source | **Yes** (GPS source + maps geocoding/ETA) |
| 4 | **Notifications / Incidents** | Generates arrival and route-incident alerts and dispatches them to the user. Subscribes to Tracking events. | Data Layer, Tracking, Notification Service | **Yes** (external push/email) |
| 5 | **Reservations + QR** | (Sprint 3) Manages seat reservations and generates/validates the boarding QR code. | Data Layer, Auth | No |
| 6 | **Admin Panel** | (Sprint 4) Operational management: routes, schedules, buses, and monitoring. Consolidated view of tracking and reservations. | Data Layer, Auth, Tracking, Reservations | No |
| 7 | **Data Layer / ORM** | Abstracts persistence via the Django ORM; maps models to tables and centralizes data access. Provides `IPersistencia`. | PostgreSQL | No |
| 8 | **PostgreSQL** | Relational storage for users, buses, routes, positions, reservations, and notifications. | — | No |
| 9 | **Maps API / Geolocation** | External maps service: tiles, route drawing, geocoding, and time estimation. | — (external) | **Yes — integration** |
| 10 | **Bus location source / GPS** | Onboard GPS device or third-party API emitting the "Pupi móvil"'s position. Feeds Tracking. | — (external) | **Yes — integration** |
| 11 | **Notification Service** | External push/email provider for delivering alerts to the end user. | — (external) | **Yes — integration** |

### Notes

- **Integration aspect:** the three external components are system boundaries. The Django app **does not generate** position or maps data: it consumes it.
- **UML notation applied:** `«component»` stereotype on each module, `«external»` for integrations, dashed arrows as `«use»` dependencies, provided interfaces shown as lollipops (`IAuth`, `IPersistencia`), and a dashed subsystem boundary.
- **Roadmap traceability:** Tracking (Sprint 1), Notifications (Sprint 2), Reservations+QR (Sprint 3), Admin Panel (Sprint 4).

## 1.3 Data Model

![Data Model](images/Data-Model.png)

Relational model (RDS) of the domain: users, buses, routes, stops, trips, and real-time positions.
