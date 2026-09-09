# Architecture & Data (Entrega 2)

Source files for these diagrams live on the `Sprint-2` branch of the code repo, under `Sprint-2-Resources/Architecture-Data/`.

## 1.1 Deployment Diagram

![Deployment Diagram](images/Deployment-Diagram.png)

## 1.2 Component Diagram

![Component Diagram](images/Component-Diagram.png)

### 3) Tabla de descripción por módulo

| # | Módulo (componente) | Responsabilidad | Depende de | ¿Punto de integración? |
|---|---------------------|-----------------|------------|:----------------------:|
| 1 | **Cliente Web / UI** | Renderiza las vistas (templates Django + Bootstrap), muestra el mapa con la posición del bus y la ruta EAFIT–metro, y captura la interacción del usuario. | Autenticación, Tracking, Notificaciones, Reservas, Panel Admin, API de Mapas | Sí (consume API de mapas en el navegador) |
| 2 | **Autenticación / Usuarios** | Registro, login/logout, sesiones y control de acceso por rol (usuario / admin). Provee la interfaz `IAuth`. | Capa de Datos | No |
| 3 | **Tracking en Tiempo Real** | Núcleo del MVP: obtiene la posición del bus, calcula ETA y expone la ubicación actual sobre la ruta. Provee `ITracking`. | Capa de Datos, API de Mapas, Fuente GPS | **Sí** (fuente GPS + geocoding/ETA de mapas) |
| 4 | **Notificaciones / Incidentes** | Genera alertas de llegada e incidentes en la ruta y las despacha al usuario. Se suscribe a eventos de Tracking. | Capa de Datos, Tracking, Servicio de Notificaciones | **Sí** (push/email externo) |
| 5 | **Reservas + QR** | (Sprint 3) Gestiona reservas de cupo y genera/valida el código QR de abordaje. | Capa de Datos, Autenticación | No |
| 6 | **Panel de Administración** | (Sprint 4) Gestión operativa: rutas, horarios, buses y monitoreo. Vista consolidada de tracking y reservas. | Capa de Datos, Autenticación, Tracking, Reservas | No |
| 7 | **Capa de Datos / ORM** | Abstrae la persistencia vía Django ORM; mapea modelos a tablas y centraliza el acceso a datos. Provee `IPersistencia`. | PostgreSQL | No |
| 8 | **PostgreSQL** | Almacenamiento relacional de usuarios, buses, rutas, posiciones, reservas y notificaciones. | — | No |
| 9 | **API de Mapas / Geolocalización** | Servicio externo de mapas: tiles, trazado de ruta, geocoding y estimación de tiempos. | — (externo) | **Sí — integración** |
| 10 | **Fuente de ubicación del bus / GPS** | Dispositivo GPS a bordo o API de terceros que emite la posición del "Pupi móvil". Alimenta a Tracking. | — (externo) | **Sí — integración** |
| 11 | **Servicio de Notificaciones** | Proveedor externo de push/email para entregar alertas al usuario final. | — (externo) | **Sí — integración** |

### Notas para la sustentación

- **Aspecto de integración:** los tres componentes externos son fronteras del sistema. La app Django **no genera** posición ni mapas: los consume.
- **Notación UML aplicada:** estereotipo `«component»` en cada módulo, `«external»` para integraciones, dependencias como flechas punteadas `«use»`, interfaces provistas con lollipop (`IAuth`, `IPersistencia`), y frontera de subsistema punteada.
- **Trazabilidad con el roadmap:** Tracking (Sprint 1), Notificaciones (Sprint 2), Reservas+QR (Sprint 3), Panel Admin (Sprint 4).

## 1.3 Data Model

![Data Model](images/Data-Model.png)

Modelo relacional (RDS) del dominio: usuarios, buses, rutas, paradas, viajes y posiciones en tiempo real.
