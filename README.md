# GineSalud — Análisis y Diseño Conceptual de un Sistema de Gestión Clínica

Proyecto del curso **Análisis de Sistemas II** — Escuela de Ingeniería Informática,
Universidad Politécnica Internacional (San José, Costa Rica).

**Profesor:** Randolph Vega Ramírez

| Integrante |
|---|
| Melanny Fiorella Víquez Saborío |
| Josue Villarreal Saavedra |
| Ariana Céspedes Alfaro |
| David Acuña Cordero |

---

## Descripción

Nuestro equipo consultor fue contratado por **GineSalud**, una clínica privada pequeña
especializada en ginecología y obstetricia (3 ginecólogos y 1 recepcionista), que hoy
gestiona su información con herramientas independientes: Microsoft Excel (información
administrativa), Google Calendar (citas) y Google Cloud (expedientes clínicos).

El proyecto realiza el **análisis y diseño conceptual** de una solución tecnológica que
centralice la gestión de pacientes, citas, expedientes clínicos, pagos y cierre de caja,
con una estructura de datos preparada para generar indicadores en **Tableau**.

> **Alcance:** el proyecto se limita al análisis, la documentación y el diseño.
> No incluye programación, implementación de bases de datos, despliegue en servidores,
> pruebas de software ni integración con API externas reales.

## Estructura del repositorio

```
.
├── README.md
├── CHANGELOG.md                       ← historial de versiones entregadas
├── docs/                              ← documento del proyecto por secciones (01 a 09)
├── diagramas/
│   ├── casos-de-uso.puml              ← casos de uso (PlantUML)
│   ├── modelo-entidad-relacion.puml   ← modelo entidad-relación (PlantUML)
│   ├── img/                           ← casos de uso TO-BE, secuencia, actividades y ER
│   └── mockups/                       ← mockups de los 3 módulos principales
├── entregables/                       ← versión oficial vigente en PDF (v2.0)
└── gestion/
    ├── Bitacora_Equipo_GineSalud.docx ← bitácora del equipo
    ├── jira/                          ← capturas del backlog por sprint
    └── rfc/RFC-GIN-001.md             ← solicitud de cambio
```

## Historias de usuario

| ID | Historia | Actor | Requerimiento |
|---|---|---|---|
| HU-01 | Registro de nuevas pacientes | Recepcionista | RF-01 |
| HU-02 | Gestión de agenda de citas | Recepcionista | RF-02 |
| HU-03 | Consulta de expediente clínico | Ginecólogo | RF-03 |
| HU-04 | Registro de atenciones médicas | Ginecólogo | RF-04 |
| HU-05 | Recordatorios automáticos de citas | Paciente | RF-05 |
| HU-06 | Emisión de recetas y órdenes médicas | Ginecólogo | RF-06 |
| HU-07 | Registro de pagos y facturación | Recepcionista | RF-07 |
| HU-08 | Autogestión de citas por WhatsApp | Paciente | RF-08 |
| HU-09 | Cierre de caja diario | Recepcionista | RF-09 |
| HU-10 | Análisis gerencial en Tableau | Dueño de la clínica | RF-10 |

Detalle completo en [`docs/05-historias-usuario.md`](docs/05-historias-usuario.md).

## Contenido del documento

| Sección | Archivo |
|---|---|
| Introducción, objetivo, justificación y alcance | [`docs/01-introduccion.md`](docs/01-introduccion.md) |
| Contexto de la organización | [`docs/02-contexto-organizacion.md`](docs/02-contexto-organizacion.md) |
| Análisis de situación (AS-IS / TO-BE) | [`docs/03-analisis-situacion.md`](docs/03-analisis-situacion.md) |
| Requerimientos funcionales y no funcionales | [`docs/04-requerimientos.md`](docs/04-requerimientos.md) |
| Historias de usuario | [`docs/05-historias-usuario.md`](docs/05-historias-usuario.md) |
| Referencias | [`docs/06-referencias.md`](docs/06-referencias.md) |
| Seguridad y mantenimiento | [`docs/07-seguridad-mantenimiento.md`](docs/07-seguridad-mantenimiento.md) |
| Planificación y estimación | [`docs/08-planificacion-estimacion.md`](docs/08-planificacion-estimacion.md) |
| Diseño: diagramas, mockups y modelo ER | [`docs/09-diseno.md`](docs/09-diseno.md) |
| Solicitud de cambio | [`gestion/rfc/RFC-GIN-001.md`](gestion/rfc/RFC-GIN-001.md) |

## Gestión del proyecto

- **Metodología:** SCRUM, con estimación por Planning Poker (42 pts) y PERT (39 días).
- **Sprints:** Sprint 1 → HU-01, HU-02, HU-03, HU-07 (21 pts) · Sprint 2 → HU-04, HU-05, HU-06 (21 pts).
- **Tablero Kanban:** <https://github.com/users/josv-sys/projects/1>
- **Backlog en Jira:** <https://fiorellalikesthedoors.atlassian.net/jira/software/projects/GIN/boards/34>
- **Bitácora:** [`gestion/Bitacora_Equipo_GineSalud.docx`](gestion/Bitacora_Equipo_GineSalud.docx)
- **Versiones:** [`CHANGELOG.md`](CHANGELOG.md) y tags de Git (`v1.0`, `v1.1`, `v2.0`) publicados en *Releases*.
- **Entregable vigente:** [`entregables/Proyecto_Analisis_Sistemas_II_v2.0.pdf`](entregables/Proyecto_Analisis_Sistemas_II_v2.0.pdf)

## Normativa considerada

- Ley N.º 8968, *Ley de Protección de la Persona frente al Tratamiento de sus Datos Personales* (Costa Rica).
