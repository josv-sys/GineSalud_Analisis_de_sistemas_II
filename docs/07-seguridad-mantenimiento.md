# 7. Seguridad y mantenimiento del sistema

La clínica trabaja con información personal, expedientes médicos y datos administrativos,
por lo que la solución propuesta debe proteger esa información y mantenerse disponible y
organizada en el tiempo. Aunque el proyecto se limita al análisis y diseño conceptual, desde
esta etapa se define cómo se protegerá la información y qué mantenimiento requerirá el sistema
cuando llegue a implementarse.

## 7.1 Seguridad de la información

- **Protección de datos personales y clínicos:** manejo confidencial según la Ley N.º 8968.
- **Credenciales individuales:** cada colaborador ingresa con su propio usuario y contraseña; no se comparten cuentas.
- **Control de acceso:** cada usuario consulta y opera solo lo que corresponde a sus permisos.
- **Protección contra modificaciones no autorizadas** en expedientes y registros administrativos.
- **Registro de actividades:** historial de operaciones importantes (usuario, fecha y tipo de cambio).

## 7.2 Control de acceso y permisos

| Usuario | Permisos y responsabilidades |
|---|---|
| Propietario de la clínica | Administrar usuarios y supervisar la información administrativa y los reportes gerenciales. El acceso a expedientes está sujeto a sus funciones y a la autorización correspondiente. |
| Ginecólogos | Consultar los expedientes de las pacientes bajo su atención y registrar consultas, diagnósticos, tratamientos, recetas y órdenes médicas. |
| Recepcionista | Registrar pacientes, gestionar citas, consultar la disponibilidad de los médicos, registrar pagos y emitir comprobantes. |

Los permisos se revisan cuando un colaborador cambia de funciones o deja la clínica.

## 7.3 Respaldo y recuperación

- Copias de seguridad periódicas, en ubicaciones seguras y de acceso restringido.
- Frecuencia definida según el volumen e importancia de la información diaria.
- Procedimiento documentado de recuperación y pruebas periódicas de restauración.
- Responsable designado para supervisar que los respaldos se realicen.

## 7.4 Tipos de mantenimiento

| Tipo | Descripción | Ejemplo en GineSalud |
|---|---|---|
| Preventivo | Revisiones periódicas para evitar fallos o problemas de seguridad. | Revisar permisos, verificar respaldos y mecanismos de seguridad. |
| Correctivo | Se realiza cuando un error afecta el funcionamiento. | Corregir un fallo que impida registrar una cita o consultar un expediente. |
| Adaptativo | Ajustes ante cambios tecnológicos, normativos u organizacionales. | Adaptar el sistema a cambios en procesos o en la normativa de protección de datos. |
| Evolutivo | Nuevas funcionalidades o mejoras según surjan necesidades. | Agregar reportes gerenciales o mejorar la gestión de citas. |

## 7.5 Gestión de cambios y actualizaciones

Cada cambio se documenta con: descripción, motivo, persona que lo solicita o aprueba, fecha de
solicitud y resultado. El control de versiones se lleva con Git (este repositorio); ver la
solicitud de cambio [`RFC-GIN-001`](../gestion/rfc/RFC-GIN-001.md).

## 7.6 Responsabilidades

- La clínica designa a una persona que coordina el mantenimiento, gestiona permisos y verifica respaldos.
- Cada colaborador usa sus credenciales de forma individual y reporta cualquier incidente.
- El personal técnico de una futura implementación atiende correcciones, actualizaciones y revisión de los mecanismos de protección.
