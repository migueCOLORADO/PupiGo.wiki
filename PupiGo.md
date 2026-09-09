

## Project overview

PupiGo is a web application developed as part of the **EAFIT Systems Engineering – Proyecto Integrador 1** course. The project aims to improve the transportation experience of students who use the shuttle service between **EAFIT University and the Metro station** by providing real-time information about the shuttle’s location.

The current transportation service is coordinated informally through WhatsApp, which often creates uncertainty about the shuttle’s location and arrival time. PupiGo replaces this process with a web platform that allows students to track the shuttle during an active trip.

## MVP scope

The Minimum Viable Product (MVP) focuses on a single fixed route (Metro–EAFIT) and includes:

* Real-time shuttle location tracking.
* Shuttle location visualization on a map.
* Estimated arrival time information.
* Student authentication.
* Driver operational access.

The system is implemented as a web application and uses a PostgreSQL relational database.

## Repository structure

The project documentation is organized through this GitHub Wiki and includes:

* Software Requirements Specification (SRS)
* Functional requirements
* Usability requirements
* Logical database requirements
* System constraints
* Project management documentation

## Team

Proyecto Integrador 1 – EAFIT University

This wiki contains the documentation associated with the design and development of the PupiGo project.

## Weekly Meeting Log

> TODO: fill in with the team's real weekly meetings (Sprint 2). Placeholder structure below — replace each entry with what was actually discussed.

### Week N — YYYY-MM-DD

* **Did last week:** _TODO_
* **Doing next:** _TODO_
* **Blockers:** _TODO_

## Requirements Status

Reflects the Sprint 2 board (`Status` field on the [Project board](https://github.com/users/migueCOLORADO/projects/4)) as of 2026-09-08.

| UH | Requirement | Status | Sprint | Owner |
|---|---|---|---|---|
| UH1: Gestionar recorrido y compartir ubicación | RF-04, RF-05, RF-19 | Done | Sprint 2 | Unassigned |
| UH2: Visualizar estado y ubicación del colectivo | RF-06, RF-07 | Done | Sprint 2 | Unassigned |
| UH3: Actualización periódica de ubicación GPS | RF-06b, NFR-Latencia | Done | Sprint 2 | Unassigned |
| UH5: Gestionar permisos de ubicación GPS | NFR-Manejo de rechazo de permiso | Done | Sprint 2 | Unassigned |
| UH8: Cancelar un recorrido | RF-19b | Done | Sprint 2 | Unassigned |
| UH4: Conservar última posición GPS conocida | NFR-Disponibilidad ante interrupción GPS | Deferred | Sprint 3 | Unassigned |
| UH6: Visualizar ruta fija EAFIT-Metro | RF-14, RF-18 | Deferred | Sprint 3 | Unassigned |
| UH7: Conocer dirección del colectivo | RF-11 | Deferred | Sprint 3 | Unassigned |

> TODO: assign an owner per UH (no assignees set on the corresponding GitHub issues yet).
