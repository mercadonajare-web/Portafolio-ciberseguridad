# Consultas SQL para Investigación de Inicios de Sesión (SIEM)

Actividad práctica del **Certificado Profesional de Ciberseguridad de Google** enfocada en filtrar registros con SQL, la misma lógica de búsqueda que se usa al consultar eventos en un SIEM: acotar por hora, fecha, ubicación y departamento hasta aislar lo sospechoso.

## Objetivo

Investigar posibles accesos no autorizados en la tabla `log_in_attempts` y segmentar en `employees` los equipos que requerían actualizaciones críticas de seguridad.

## Consultas realizadas

| Consulta | Qué busca | Operadores |
| :--- | :--- | :--- |
| Intentos fallidos tras horario laboral | Inicios de sesión fallidos después de las `18:00:00` | `AND`, `>` |
| Intentos en fechas específicas | Actividad del 8 y 9 de mayo de 2022, día del incidente y su víspera | `OR` |
| Intentos fuera de México | Orígenes que no coinciden con `MEX%`, para detectar conexiones anómalas | `NOT`, `LIKE` |
| Empleados de Marketing | Personal de Marketing en oficinas `East-%` pendiente de actualización | `AND`, `LIKE` |
| Empleados de Finanzas o Ventas | Equipos de ambos departamentos por actualizar | `OR` |
| Empleados que no son de TI | Todos menos Information Technology, que ya recibió el parche | `NOT` |

Ejemplo de la consulta principal:

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00:00' AND success = 0;
```

## Habilidades aplicadas

* Filtros SQL con operadores de comparación y lógicos: `AND`, `OR`, `NOT`, `LIKE` con comodín `%`.
* Acotamiento de incidentes por **fecha, hora y ubicación geográfica**, como en una búsqueda de SIEM.
* Segmentación de activos por departamento y oficina para priorizar parches críticos.

## Evidencia

* [Filtros y consultas SQL (consultas completas con explicación)](./filtros-consultas-sql.md)
