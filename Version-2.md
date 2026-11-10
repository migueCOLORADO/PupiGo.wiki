# PupiGo Version 2

Part of [[Deliverable 4]] (Sprint 4). Project issues: #218, #225, #233, #240, #247.

Code base: branch `Version-2` of the [code repository](https://github.com/migueCOLORADO/PupiGo/tree/Version-2). Issue states read from GitHub on 2026-11-09.

## Motivation

Version 1 proved the core idea (a live view of the EAFIT-Metro shuttle), but using it on real phones and in the deployed app exposed problems that broke the main promise of "less waiting, more certainty": the driver could not share the location, the map was hidden on mobile, the desktop view showed a blank area and the assistant displayed a technical notice. Version 2 fixes those problems (see [Version 1 Issues and Fixes](#version-1-issues-and-fixes)) and covers needs that version 1 left open:

- **A clear entry point.** A visitor who opens the PupiGo link lands on a page that explains the app and lets them enter with one tap.
- **Access by role.** Students enter without credentials; only the verified driver can open the driver view and broadcast the trip. The visible "Iniciar sesión" buttons are gone.
- **The map always in sight.** On mobile the details card no longer covers the map, and no view of the app has page scroll.
- **A real map limited to the area.** The shuttle is shown on a real map that cannot leave the area of the routes, with both routes drawn along the real streets.
- **Location and assistant without friction.** The browser asks for the location permission when the driver starts a trip, and the assistant answers as "Asistente PupiGo" without technical notices.

## Features

The driver verification builds on the token authentication of Feature 12 (#129, closed).

| Feature | User story | Goal | Feature state |
|---|---|---|---|
| F16: Landing page Somos Pupi (#218) | UH16 (#219) | A clear home page that explains PupiGo and opens the app with one click | Open |
| F17: Role selection and driver access (#225) | UH17 (#226) | Each user chooses "student" or "driver"; only the verified driver broadcasts the trip | Open |
| F18: Mobile view with the map always visible (#233) | UH18 (#234) | Keep the map visible on mobile with the trip details one gesture away | Open |
| F19: Location permission and Asistente PupiGo (#240) | UH19 (#241) | Ask for the location when it is needed and show an assistant without technical notices | Open |
| F20: Map limited to the area with a geolocation API (#247) | UH20 (#248) | Show the shuttle on a real map limited to the area of the routes | Open |

Requirements per Feature:

| UH | Functional requirements (RF) | Non-functional requirements (NFR) | Issue state |
|---|---|---|---|
| UH16 (#219) | #220 "Somos Pupi" header with background photo; #221 animated GO button that leads to the role selection; #222 information carousel; #223 card detail in a modal | #224 no overflow on mobile and desktop | All open |
| UH17 (#226) | #227 role selection view (`/auth0`); #228 driver verification with predefined credentials (`/auth0-cond`); #229 driver view restricted to the verified driver; #230 login buttons removed from the app views | #231 hashed passwords, never in the repository; #232 generic error message | All open |
| UH18 (#234) | #235 draggable bottom card; #236 button to expand and collapse the card; #237 no blank space at the end of the page on desktop | #239 app views without page scroll; #238 phones from 360 to 430 px (verified in emulation; real devices pending) | All open |
| UH19 (#241) | #242 keep the integration with the AI provider; #243 ask for the location permission when a trip starts; #244 "Asistente PupiGo" without technical notices | #245 no secrets in the repository; #246 renewable certificate | #246 closed as out of scope; the rest open |
| UH20 (#248) | #249 map integrated with the geolocation API (Google Maps); #250 map limited to the area of the routes; #251 outbound and return routes drawn; #252 SVG map as fallback when there is no key | #253 API key in environment variables (domain restriction pending) | All open |

The implementation of the five Features is merged into the `Version-2` branch; on 2026-11-09 their issues were still open on GitHub.

## Version 1 Issues and Fixes

| Issue in version 1 | Cause | Fix in version 2 |
|---|---|---|
| In the deployed app the browser did not ask for the location permission, so the driver could not share the GPS position | Browsers only expose geolocation in a secure context (HTTPS or `localhost`), and the driver view did not request the permission at a clear moment | **Iniciar recorrido** requests the permission and calls the API only if it is granted. If the context is not secure, there is no GPS or the permission is denied, the driver sees a message that explains how to enable the location. Serving the app over HTTPS remains a deployment step |
| On mobile the details card covered the map and could not be moved down | The card was laid over the map with no way to drag or collapse it | Draggable bottom card that starts collapsed (the map keeps at least 60 % of the screen; 84 % measured at 390x844), with a **Ver detalles** / **Ocultar detalles** button as an alternative to dragging |
| On desktop a white box appeared when scrolling | The `.sr-only` label of the assistant was absolutely positioned without a positioned container, escaped the overflow and made the page 69 px taller | The label is contained and the app views have no page scroll (at 1440x900, `scrollHeight` went from 969 to 900) |
| The assistant showed a technical notice about its automatic mode | The panel displayed the backend `notice` field | The panel is titled "Asistente PupiGo" and hides the notice; without an AI provider it still answers with the trip status, and with a key it uses the provider without code changes |

After the first build the design went through two rounds of adjustments:

- **Round 1 (landing page).** Fixed EAFIT photos as background, header without a box (white text over a soft dark veil, WCAG AA contrast measured on the worst background pixel), top bar with the logo and a **Conoce PupiGo** link, Apple-style carousel and card detail with a blurred backdrop, larger GO button with a hover ring (red → orange → green) and a console-style transition to `/auth0`.
- **Round 2 (landing page and map).** Carousel 20 % taller, image scaling with a focal point per image, ring and transition also working with "reduce motion" (200 ms fade), shared frosted glass background for `/auth0` and `/auth0-cond`; on the map, routes along the real streets (OpenStreetMap, ODbL), markers consistent with the legend (Estación Aguacatala, Paradero La Aguacatala, Entrada Las Hermosas) and a legend that only lists what is drawn.

## Architecture and Deployment Changes

**Routes (frontend).**

| Route | View |
|---|---|
| `/` | Landing page Somos Pupi (F16) |
| `/auth0` | Role selection: "Soy Eafitense" or "Soy Pupichofer" (F17) |
| `/auth0-cond` | Driver verification (F17) |
| `/estudiante` | Student view, no credentials |
| `/conductor` | Driver view, only for the verified driver |

The old `/login` route was removed; any unknown route redirects to `/`.

**New frontend components and modules.**

| Location | Purpose |
|---|---|
| `components/landing/` | Landing page: `HeroBackdrop.jsx` (fixed photo background with veil), `GoButton.jsx`, `InfoCarousel.jsx`, `InfoModal.jsx`, `FitImage.jsx` (focal point scaling), `landingContent.js` |
| `components/map/` | `RouteMap.jsx` chooses `GoogleRouteMap.jsx` (real map limited to the zone) or `SvgRouteMap.jsx` (fallback), plus `Markers.jsx`, `Legend.jsx`, `routeZone.js` and `loadGoogleMaps.js` |
| `auth/` | `AuthContext.jsx`, `RequireRole.jsx` and `useAuth.js`: driver session and route guard |
| `lib/routePaths.js` | Fixed street geometry of the outbound and return routes |
| `lib/mapMarkers.js` | Markers, lines and legend from one pure function, so the legend never lists something that is not drawn |
| `lib/goProgress.js` | Fill and drain logic of the GO button ring |
| `lib/contrast.js` | WCAG contrast ratio used to check the header text against the background |
| `lib/sheet.js` | Heights and gestures of the draggable bottom card used by `StudentPanel.jsx` and `AppShell.jsx` |
| `lib/geoPermission.js`, `lib/bounds.js`, `lib/carousel.js` | Location permission messages, map bounds and carousel indexes |

**Docker.**

| Piece | Change |
|---|---|
| Backend image | Django + DRF served by Gunicorn, with a healthcheck. At startup it runs the migrations, the base data and the demo users (idempotent) and collects the admin static files |
| Frontend image | Nginx serving the Vite build, with a proxy of `/api/`, `/admin/` and `/static/` to the backend |
| `docker-compose.yml` | Two services; the frontend waits until the backend is healthy and is published on port 80 (`APP_PORT`) |

**Shared configuration.** `docker compose up -d --build` works without a `.env` file:

- `DJANGO_SECRET_KEY` is optional; if it is empty, one is generated at startup.
- `PUPIGO_DEMO_PASSWORD` has a default value, so the demo driver works out of the box.
- A Maps demo key is shared on purpose in `docker-compose.yml` and `.env.example`, with a daily quota. If the quota runs out, the app shows the SVG fallback map. This is a conscious exception to NFR #245 and NFR #253, accepted so that the app can be run without asking for keys.

## Tests

Run on 2026-11-09 on the code of `origin/Version-2`:

| Suite | Command | Result |
|---|---|---|
| Frontend unit tests (`node --test`) | `cd frontend && npm test` | 83 tests: 83 pass, 0 fail |
| Backend (Django) | `cd backend && python manage.py test` | 40 tests, OK |

End-to-end tests (Playwright), reported during the build and the design rounds:

| Run | Result |
|---|---|
| First build, against the Docker stack (15 cases at 390x844 and 15 at 1440x900) | 30/30 |
| Design round 1, landing page | 60/60 |
| Design round 2, landing page (two motion preferences, three screen sizes) | 116/116 |
| Design round 2, map | 11/11 |

## Screenshots

**Landing page on desktop**

![PupiGo landing page on desktop with the logo, the "Conoce PupiGo" link, the "Somos Pupi" title, the slogan and the round GO button over a blurred EAFIT building](images/v2/landing-desktop.jpg)

**Landing page on mobile**

![PupiGo landing page on a 390 px wide phone with the logo, the "Somos Pupi" title, the slogan and the GO button](images/v2/landing-mobile.png)

**GO button: hover ring and transition on tap**

![Close-up of the GO button with the hover ring half filled in orange](images/v2/go-hover-ring.png)

![Landing page right after tapping GO, with concentric rings expanding from the button](images/v2/go-click-rings.jpg)

**Card detail**

![Detail of the "Nuestra visión" card open in a modal over the blurred carousel](images/v2/card-detail.jpg)

**Role selection (`/auth0`)**

![Role selection page with a frosted glass panel, the question "¿Quién eres?" and the buttons "Soy Eafitense" and "Soy Pupichofer"](images/v2/role-select.jpg)

**Driver verification (`/auth0-cond`)**

![Driver verification form "Verifica tu identidad" with the generic error "Usuario o contraseña incorrectos."](images/v2/driver-login.jpg)

**Student view on mobile with the card collapsed**

![Student view on a 390 px wide phone with the map filling most of the screen and the collapsed card with a "Ver detalles" button](images/v2/student-mobile-collapsed.png)

**Map: outbound and return routes**

![Desktop student view with the Metro → EAFIT route solid in blue, the EAFIT → Metro route dotted in green and the legend](images/v2/map-outbound.jpg)

![Desktop student view with the EAFIT → Metro route selected, solid in green with arrows, and the Metro → EAFIT route dotted in blue](images/v2/map-return.jpg)

## How to Run

Full instructions (Docker install, checks and local development): [How to Run in the README](https://github.com/migueCOLORADO/PupiGo#how-to-run).

1. Clone the repository and enter its folder.
2. Run `docker compose up -d --build` (no `.env` file needed).
3. Open `http://localhost`; the driver signs in with user `conductor` and password `PupiGo2026`.
