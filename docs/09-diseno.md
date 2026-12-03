# 9. Diseño de la solución

Diagramas UML actualizados, mockups funcionales de los tres módulos principales y modelo
entidad-relación con su diccionario de datos.

## 9.1 Diagramas actualizados

### Casos de uso (TO-BE)

Interacciones entre Paciente, Recepcionista, Ginecólogo y Dueño de la clínica con las
funcionalidades agrupadas por módulo (HU-01 a HU-10).

![Casos de uso actualizado](../diagramas/img/casos-de-uso-actualizado.png)

### Secuencia — flujo operativo principal

Desde la solicitud y confirmación de la cita (HU-08, HU-02, HU-05), la consulta médica con
firma digital y emisión de recetas u órdenes (HU-03, HU-04, HU-06), hasta el pago y el cierre
diario de caja (HU-07, HU-09).

![Diagrama de secuencia](../diagramas/img/secuencia-flujo-principal.png)

### Actividades por rol

Flujo de trabajo por carril (Paciente, Recepcionista, Ginecólogo), desde la gestión de la
cita hasta el cobro y el bloqueo de transacciones al cerrar caja.

![Diagrama de actividades](../diagramas/img/actividades-por-rol.png)

## 9.2 Mockups funcionales

| Módulo | Historias | Mockup |
|---|---|---|
| 1. Admisión, Pacientes y Agenda Médica | HU-01, HU-02, HU-05, HU-08 | [ver](../diagramas/mockups/mockup-modulo-1-admision-agenda.png) |
| 2. Atención Médica y Expediente Clínico | HU-03, HU-04, HU-06 | [ver](../diagramas/mockups/mockup-modulo-2-atencion-expediente.png) |
| 3. Facturación, Cierre de Caja y Análisis Gerencial | HU-07, HU-09, HU-10 | [ver](../diagramas/mockups/mockup-modulo-3-facturacion-gerencial.png) |

![Mockup módulo 1](../diagramas/mockups/mockup-modulo-1-admision-agenda.png)
![Mockup módulo 2](../diagramas/mockups/mockup-modulo-2-atencion-expediente.png)
![Mockup módulo 3](../diagramas/mockups/mockup-modulo-3-facturacion-gerencial.png)

## 9.3 Modelo entidad-relación

![Modelo entidad-relación](../diagramas/img/modelo-entidad-relacion.png)

Fuente en PlantUML: [`diagramas/modelo-entidad-relacion.puml`](../diagramas/modelo-entidad-relacion.puml).

## 9.4 Diccionario de datos

| Entidad | Campo | Tipo | Llave | Descripción |
|---|---|---|---|---|
| PACIENTE | id_paciente | INT | PK | Identificador único del paciente. |
| | identificacion | VARCHAR(20) | UNIQUE | Número de identificación. |
| | nombre_completo | VARCHAR(150) | | Nombre completo. |
| | telefono | VARCHAR(20) | | Teléfono de contacto. |
| EXPEDIENTE_CLINICO | id_expediente | INT | PK | Identificador único del expediente. |
| | id_paciente | INT | FK | Paciente al que pertenece. |
| | fecha_apertura | DATE | | Fecha de apertura. |
| ESPECIALIDAD | id_especialidad | INT | PK | Identificador de la especialidad. |
| | nombre | VARCHAR(100) | UNIQUE | Nombre de la especialidad. |
| MEDICO | id_medico | INT | PK | Identificador del médico. |
| | id_especialidad | INT | FK | Especialidad del médico. |
| | nombre_completo | VARCHAR(150) | | Nombre completo. |
| USUARIO | id_usuario | INT | PK | Identificador del usuario. |
| | id_medico | INT | FK | Médico asociado, cuando corresponda. |
| | nombre_usuario | VARCHAR(50) | UNIQUE | Nombre para iniciar sesión. |
| | rol | VARCHAR(30) | | Rol (médico, recepción, …). |
| CITA | id_cita | INT | PK | Identificador de la cita. |
| | id_paciente | INT | FK | Paciente que solicita la cita. |
| | id_medico | INT | FK | Médico que atiende. |
| | fecha_hora | DATETIME | | Fecha y hora programadas. |
| | estado | VARCHAR(30) | | Programada, cancelada o atendida. |
| ATENCION_MEDICA | id_atencion | INT | PK | Identificador de la atención. |
| | id_cita | INT | FK | Cita relacionada. |
| | id_expediente | INT | FK | Expediente de la paciente. |
| | diagnostico | VARCHAR(500) | | Diagnóstico registrado. |
| DOCUMENTO_MEDICO | id_documento | INT | PK | Identificador del documento. |
| | id_atencion | INT | FK | Atención que lo generó. |
| | tipo_documento | VARCHAR(30) | | Receta u orden de laboratorio. |
| PAGO | id_pago | INT | PK | Identificador del pago. |
| | id_cita | INT | FK | Cita pagada. |
| | id_usuario | INT | FK | Usuario que registró el pago. |
| | monto | DECIMAL(10,2) | | Importe pagado. |
| | metodo_pago | VARCHAR(30) | | Efectivo, tarjeta o transferencia. |
| CIERRE_CAJA | id_cierre | INT | PK | Identificador del cierre. |
| | id_usuario | INT | FK | Responsable del cierre. |
| | fecha_cierre | DATETIME | | Fecha y hora del cierre. |
| | total | DECIMAL(10,2) | | Total de ingresos. |
| RECORDATORIO | id_recordatorio | INT | PK | Identificador del recordatorio. |
| | id_cita | INT | FK | Cita recordada. |
| | fecha_envio | DATETIME | | Fecha y hora de envío. |
| | canal | VARCHAR(20) | | Correo o SMS. |
| AUDITORIA | id_auditoria | INT | PK | Identificador del registro. |
| | id_usuario | INT | FK | Usuario que realizó la acción. |
| | fecha_hora | DATETIME | | Momento de la acción. |
| | accion | VARCHAR(30) | | Insertar, actualizar o eliminar. |
