# Project Overview

## Project overview

PupiGo is a web application developed as part of the **EAFIT Systems Engineering, Proyecto Integrador 1** course. The project aims to improve the transportation experience of students who use the shuttle service between **EAFIT University and the Metro station** by providing real-time information about the shuttle's location.

The transportation service is coordinated informally through WhatsApp, which often creates uncertainty about the shuttle's location and arrival time. PupiGo replaces this process with a web platform where students follow the shuttle during an active trip and the driver shares the shuttle's location from the browser.

## MVP scope

The Minimum Viable Product (MVP) covers a single fixed route (EAFIT - Metro).

### Implemented in the MVP (Sprint 3)

* Driver view (`/conductor`): choose the direction, put the trip on hold, start, finish or cancel it, and share the GPS location from the browser, with a warning if the permission is denied (UH1, UH5, UH8).
* Student view (`/`): trip status and the shuttle's location on an illustrated map, updated every 5 seconds without reloading (UH2, UH3).
* Last known position and "no signal" state when the location is outdated (UH4).
* Fixed EAFIT - Metro route drawn on the map, with its stops stored in the database (UH6).
* Driver, plate and route of the active trip in the student view (UH7).
* Estimated arrival time in the student view (straight-line estimate, available since v1.0). Feature 11 (#124, Sprint 4) plans the estimated time of arrival to a stop.
* Brand identity: logo, slogan, color palette, error messages with recovery and help on trip states (UH9).
* AI assistant for questions about the shuttle, `POST /api/assistant/`, with an automatic answer when the AI is not available (UH10).

### Implemented after the MVP

* User authentication (Feature 12, #129): token-based login with roles defined by groups. Only the driver signs in; students follow the shuttle without an account.
* Version 2 (Features 16 to 20: #218, #225, #233, #240, #247): Somos Pupi landing page, role selection and driver access, mobile view with an always visible map, location permission and PupiGo Assistant, and a bounded map with a geolocation API. See [[PupiGo Version 2|Version-2]].

### Planned (not yet implemented)

* Trip history (UH15, #147).
* Notifications and incident reports, seat reservations with QR validation and an administration panel (roadmap in the repository README).
* Cloud deployment: for now the MVP runs locally; the hosting provider has not been chosen yet.

### Technologies

| Layer | Technology |
|---|---|
| Frontend | React 19 + Vite + Tailwind CSS |
| Backend | Django + Django REST Framework + django-cors-headers |
| Database | SQLite (`db.sqlite3`) |
| External service | Anthropic Messages API for the AI assistant (key and model in `backend/.env`) |

## Repository structure

Project documentation lives in this wiki: [[Deliverable 2]] and [[Deliverable 3]].

Code repository (branch `Sprint-3`):

```
backend/                     Django project (pupigo/) and app (tracking/): models, API, AI assistant, tests
frontend/                    React + Vite app (src/: pages, components, map, hooks)
README.md                    Project description and how to run
UH4_ultima_posicion_conocida.md, UH9_identidad_marca_interfaz.md, UH10_asistente_ia.md   Feature documentation
CONTEXT_v1_Sprint2.md        Context of the v1 (Sprint 2)
pupigo-mockup.html           Interactive mockup
```

## Team

Team "Los Integradores", Proyecto Integrador 1, EAFIT University.

| Member | GitHub | Role (Sprint 2 retrospective) |
|---|---|---|
| Miguel Ángel Colorado Castaño | migueCOLORADO | Scrum Master-Analyst, Programmer |
| Julian Peña Ochoa | Kiler56 | Scrum Master-Analyst, Architect, Tester |
| Daniel Mauricio Giraldo Moreno | dani-g11 | Architect, Programmer |
| Juan Diego Muñoz Buitrago | mrdidih | Architect |
| Samuel Montoya Espinosa | Smonto-06 | Architect |

See [Deliverable 2](Deliverable-2) for Entrega 2 documentation, including [Weekly Meetings](5.1.-Weekly-Meetings) and [Requirements Status](5.4.-Requirements-Status), and [Deliverable 3](Deliverable-3) for Entrega 3 documentation (Architecture & Data, Corporate Image and Usability & UX Acceptance Test).
