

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

Weekly meetings are logged on the [Home](Home) page.

## Requirements Status

Reflects the Sprint 2 board (`Status` field on the [Project board](https://github.com/users/migueCOLORADO/projects/4)) as of 2026-09-08.

| UH | Requirement | Status | Sprint | Owner |
|---|---|---|---|---|
| UH1: Manage a trip and share location | RF-04, RF-05, RF-19 | Done | Sprint 2 | Juan Diego Muñoz Buitrago |
| UH2: View the shuttle's status and location | RF-06, RF-07 | Done | Sprint 2 | Julian Peña Ochoa |
| UH3: Periodic GPS location updates | RF-06b, NFR-Latency | Done | Sprint 2 | Miguel Ángel Colorado Castaño |
| UH5: Manage GPS location permissions | NFR-Permission-denial handling | Done | Sprint 2 | Samuel Montoya Espinosa |
| UH8: Cancel a trip | RF-19b | Done | Sprint 2 | Daniel Mauricio Giraldo Moreno |
| UH4: Retain the last known GPS position | NFR-Availability on GPS interruption | Deferred | Sprint 3 | Unassigned |
| UH6: View the fixed EAFIT-Metro route | RF-14, RF-18 | Deferred | Sprint 3 | Unassigned |
| UH7: Know the shuttle's direction | RF-11 | Deferred | Sprint 3 | Unassigned |

Owner = assignee on the corresponding Feature issue (Feature 1/2/3/5/8) on the GitHub Project board.
