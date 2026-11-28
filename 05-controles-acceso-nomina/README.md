# Caso Práctico: Investigación de Acceso No Autorizado a Nómina (Controles de Acceso e IAM)

## Resumen del Incidente
Durante la revisión de los registros de eventos del sistema y el directorio de empleados, se identificó una modificación no autorizada en el módulo de nómina (`Evento de nómina agregado. FAUX_BANK`). La correlación de registros permitió atribuir la actividad a la cuenta de un excontratista con contrato vencido desde 2019 que aún conservaba privilegios de **Administrador**.

---

## Indicadores de Compromiso (IoCs) y Evidencia

| Campo | Valor Identificado |
| :--- | :--- |
| **Fecha y hora del incidente** | `10/03/2023` — `8:29:57 AM` |
| **ID / Origen del evento** | `1227` — `AdsmEmployeeService` |
| **Acción registrada** | `Evento de nómina agregado. FAUX_BANK` |
| **Cuenta utilizada** | `Legal\Administrator` |
| **Hostname (Equipo)** | `Up2-NoGud` |
| **Dirección IP origen** | `152.207.255.255` |
| **Usuario correlacionado** | **Robert Taylor Jr.** (`rt.jr@erems.net`) — Abogado legal (Contratista) |
| **Vigencia laboral** | Inicio: `04/09/2019` · Término: `27/12/2019` |

---

## Hallazgos de Autorización y Autenticación

### 1. Hallazgo Principal
* **Privilegios excesivos:** Robert Taylor Jr. contaba con permisos de **Administrador**, rol completamente innecesario para un abogado legal contratista. De hecho, el directorio completo refleja una ausencia de segmentación, pues el 100% del personal listado figura como administrador.
* **Falta de baja de accesos (*offboarding*):** Su relación laboral terminó el `27/12/2019`, pero su cuenta y credenciales permanecieron activas más de tres años después, permitiendo un inicio de sesión y la alteración de la nómina (ya sea por el excontratista o por un tercero que comprometió la cuenta).
* **Uso de cuenta administrativa genérica:** El evento registró el acceso bajo `Legal\Administrator` desde un equipo no estandarizado (`Up2-NoGud`), lo que dificulta la atribución directa sin correlación de IP.

### 2. Hallazgo Secundario (Riesgo Activo Detectado)
Al auditar el resto del directorio, se detectaron **dos cuentas adicionales con contrato vencido (`31/01/2020`)** que aún conservan rol de Administrador:
* **Joanne Phelps** (`j_phelps123@erems.net`, Temporal) — Sin actividad reciente (último acceso hace 2 años), requiere deshabilitación inmediata.
* **Lei Chu** (`lei.chu@erems.net`, Medio tiempo) — **Registro de acceso reciente (hace 2 días)**, lo que representa un riesgo activo que requiere contención e investigación inmediata.

---

## Recomendaciones de Remediación

### 1. Controles Técnicos
* **Principio de Mínimo Privilegio (PoLP) y RBAC:** Revocar permisos de administrador a todas las cuentas que no los requieran operativamente y reasignar privilegios estrictamente según el puesto.
* **Deshabilitar antes de eliminar:** Ante bajas laborales o incidentes, deshabilitar la cuenta y revocar sesiones/tokens activos de inmediato, conservando el objeto inactivo temporalmente para no destruir la trazabilidad en auditorías forenses.
* **MFA y monitoreo SIEM:** Exigir Autenticación Multifactor (MFA) en cuentas privilegiadas y configurar alertas ante inicios de sesión desde equipos no registrados (`Up2-NoGud`), cuentas vencidas o cambios en nómina.

### 2. Controles Operativos
* **Proceso formal de *offboarding* (RRHH ↔ TI):** Sincronizar las bajas laborales para que la deshabilitación de credenciales ocurra el mismo día de salida del empleado o contratista.
* **Auditorías periódicas de accesos:** Ejecutar revisiones mensuales o trimestrales del directorio para detectar y depurar cuentas huérfanas, inactivas o con privilegios heredados, iniciando con la contención inmediata de **Joanne Phelps** y **Lei Chu**.

### 3. Controles de Gestión
* **Política de Identidades y Accesos (IAM):** Prohibir formalmente el uso de cuentas administrativas genéricas o compartidas (`Legal\Administrator`) y exigir cuentas nominales individuales que aseguren la rendición de cuentas (*accountability*).

---

## Habilidades Aplicadas
* Correlación de registros de eventos (*logs*) con inventarios de usuarios.
* Principios IAM: Autenticación, Autorización, Mínimo Privilegio (PoLP) y RBAC.
* Clasificación de controles de seguridad (técnicos, operativos y de gestión).
* Documentación técnica de hallazgos e IoCs orientada a análisis SOC Nivel 1.
