# 8. Planificación y estimación

El trabajo se organiza con **SCRUM**. Las historias del backlog se estiman con **Planning Poker**
y **PERT**, y se distribuyen en sprints según la velocidad del equipo.

## 8.1 Roles Scrum

| Integrante | Rol | Responsabilidades en el sprint |
|---|---|---|
| David Acuña Cordero | Product Owner | Prioriza el backlog, valida HU y criterios de aceptación, acepta o rechaza incrementos. |
| Ariana Céspedes Alfaro | Scrum Master | Facilita Planning Poker, daily, review y retrospectiva; elimina impedimentos. |
| Josue Villarreal Saavedra | Dev Team | Modelo de datos, APIs (autenticación, citas, historial, notificaciones) y lógica de negocio. |
| Melanny Fiorella Víquez Saborío | Dev Team | Interfaces web, validación de formularios y pruebas contra criterios de aceptación. |

## 8.2 Planning Poker

Votación individual y simultánea con escala Fibonacci (1, 2, 3, 5, 8, 13). Cuando hubo
diferencias, quienes votaron el valor más alto y el más bajo explicaron sus razones y se
votó una segunda ronda hasta el consenso.

| HU | Historia | Prioridad | Story points |
|---|---|---|---|
| HU-01 | Registro de nuevas pacientes | Baja | 3 |
| HU-02 | Gestión de agenda de citas | Alta | 8 |
| HU-03 | Consulta de expediente clínico | Media | 5 |
| HU-04 | Registro de atenciones médicas | Alta | 8 |
| HU-05 | Recordatorios automáticos de citas | Media | 5 |
| HU-06 | Emisión de recetas y órdenes médicas | Media | 8 |
| HU-07 | Registro de pagos y facturación | Media | 5 |
| | **Total** | | **42** |

## 8.3 PERT

`E = (O + 4M + P) / 6` · `DS = (P − O) / 6` · Riesgo: Bajo si DS < 0,75; Medio si 0,75 ≤ DS < 1; Alto si DS ≥ 1.

| HU | O | M | P | E (días) | DS | Riesgo | Crítica |
|---|---|---|---|---|---|---|---|
| HU-01 | 2 | 3 | 6 | 3,33 | 0,67 | Bajo | No |
| HU-02 | 5 | 8 | 12 | 8,17 | 1,17 | Alto | Sí |
| HU-03 | 3 | 5 | 8 | 5,17 | 0,83 | Medio | No |
| HU-04 | 5 | 7 | 11 | 7,33 | 1,00 | Alto | Sí |
| HU-05 | 3 | 4 | 8 | 4,50 | 0,83 | Medio | No |
| HU-06 | 4 | 6 | 10 | 6,33 | 1,00 | Alto | Sí |
| HU-07 | 2 | 4 | 7 | 4,17 | 0,83 | Medio | No |
| **Total** | | | | **39,00** | | | |

42 puntos y 39 días equivalen a ≈ 0,93 días por punto: ambas estimaciones son coherentes.

## 8.4 Velocidad del equipo

Tomada de un proyecto anterior de 4 sprints con los mismos integrantes:
18 + 20 + 25 + 26 = 89 puntos → **velocity promedio = 22,25 puntos/sprint**.

## 8.5 Planificación de sprints

Sprints necesarios = ⌈42 / 22,25⌉ = **2 sprints de 2 semanas** → 4 semanas, dentro del plazo del cliente.

| Sprint | Historias | Puntos | Duración PERT |
|---|---|---|---|
| Sprint 1 | HU-01, HU-02, HU-03, HU-07 | 21 | 20,83 días |
| Sprint 2 | HU-04, HU-05, HU-06 | 21 | 18,17 días |

HU-08, HU-09 y HU-10 permanecen en el backlog del producto.

## 8.6 Backlog priorizado en Jira

Tablero Scrum: <https://fiorellalikesthedoors.atlassian.net/jira/software/projects/GIN/boards/34>

| Sprint 1 | Sprint 2 |
|---|---|
| ![Backlog Sprint 1](../gestion/jira/jira-backlog-sprint-1.png) | ![Backlog Sprint 2](../gestion/jira/jira-backlog-sprint-2.png) |
