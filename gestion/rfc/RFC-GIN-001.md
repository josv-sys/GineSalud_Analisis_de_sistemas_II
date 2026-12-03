# RFC-GIN-001 — Notificaciones automatizadas y confirmación de citas vía WhatsApp

| Campo | Detalle |
|---|---|
| **ID** | RFC-GIN-001 |
| **Título** | Integración de notificaciones automatizadas y confirmación de citas vía WhatsApp |
| **Solicitante** | Josue Villarreal Saavedra (Líder del proyecto / Dev Team) |
| **Fecha de solicitud** | 26 de noviembre de 2026 |
| **Historias afectadas** | HU-05, HU-08 |
| **Estado** | ✅ Aprobado por David Acuña Cordero (Product Owner) |

## Descripción del cambio

Incorporar el módulo de autogestión y confirmación automática de citas mediante la API de
WhatsApp Business (asistente virtual), para que las pacientes consulten horarios disponibles,
agenden citas y reciban recordatorios con 24/48 horas de anticipación en su dispositivo móvil.

## Justificación

Reducir la tasa de ausentismo en las consultas y la carga operativa de recepción,
centralizando las solicitudes que llegan fuera del horario de atención presencial.

## Análisis de impacto

- **Alcance:** se incluye HU-08 en la propuesta TO-BE y en el mockup del Módulo 1.
- **Costo / esfuerzo:** +5 story points en el backlog (HU-05) y adición del servicio de mensajería API.
- **Cronograma:** sin impacto en la fecha de entrega; se absorbe en la velocidad planificada del Sprint 2.

## Trazabilidad en el repositorio

- Mockup afectado: [`diagramas/mockups/mockup-modulo-1-admision-agenda.png`](../../diagramas/mockups/mockup-modulo-1-admision-agenda.png)
- Historias: issues #5 (HU-05) y #8 (HU-08) del tablero Kanban.
- Versión del documento que lo incorpora: `v2.0` (ver [`CHANGELOG.md`](../../CHANGELOG.md)).

> La integración real con la API de WhatsApp queda fuera del alcance del proyecto
> (análisis y diseño conceptual).
