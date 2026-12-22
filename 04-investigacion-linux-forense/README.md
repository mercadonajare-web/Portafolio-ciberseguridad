# Investigación y Triage en Linux (CLI)

Laboratorios prácticos del **Certificado Profesional de Ciberseguridad de Google** y práctica propia en terminal: investigar un sistema Linux solo con línea de comandos, como se hace en triage de un SOC cuando no hay interfaz gráfica.

## Objetivo

Localizar artefactos y registros relevantes para una investigación, filtrar evidencia en logs y auditar permisos de archivos aplicando el principio de **mínimo privilegio**.

## Qué se practicó

### Búsqueda y navegación de archivos

* Comandos base de orientación e inspección: `whoami`, `pwd`, `uname -a`, `cd`, `ls -la`, comodines como `ls *.log`.
* **Hallazgo:** un atacante puede ocultar scripts prefijando el nombre con un punto (`.`), por lo que `ls -a` es obligatorio en auditorías de endpoints.
* Manejo de evidencia: crear un reporte de alerta de inicio de sesión sospechoso y moverlo a una carpeta de `cuarentena/` con `mv`, conservando trazabilidad.

### Filtrado de logs con `grep` y pipes

Sobre un `auth.log` simulado se filtraron intentos de acceso SSH:

```bash
grep "Failed password" auth_simulado.log
grep "Failed password" auth_simulado.log | wc -l
grep "Failed password" auth_simulado.log | grep "root"
ls -la | grep "backdoor"
```

La evidencia muestra intentos fallidos contra `root` y `test` desde IP externas, un inicio de sesión aceptado legítimo y la búsqueda de un archivo `backdoor_payload.sh` entre los artefactos del sistema.

### Auditoría de permisos

* Inspección con `ls -la` en `/home/analyst/projects` para revisar lectura (`r`), escritura (`w`) y ejecución (`x`) por usuario, grupo y otros.
* Marco: **mínimo privilegio** y control de acceso discrecional (DAC), para proteger confidencialidad e integridad y reducir la superficie de ataque.

### Gestión de paquetes y procesos

* Instalación y desinstalación controlada de herramientas de seguridad con `apt` (`tcpdump`, `suricata`), limpieza con `autoremove`.
* Procesos en segundo plano y monitoreo básico: `sleep 100 &`, `jobs`, `top`.

## Habilidades aplicadas

* Bash para investigación: `grep`, pipes (`|`), redirección (`>`, `2>/dev/null`), `find`, `history` como fuente de evidencia.
* Lectura de logs de autenticación SSH y conteo/correlación de intentos fallidos.
* Auditoría de permisos y principio de mínimo privilegio en Linux.

## Evidencia

* [Auditoría de permisos en Linux](./auditoria-permisos-linux.md)
* [Reporte de búsqueda de archivos](./reporte_busqueda_archivos.md)
* [Evidencia de grep y pipes](./evidencia_grep_pipes.txt)
* [Historial del laboratorio 1](./historial_laboratorio1.txt)
* [Historial de gestión de paquetes](./historial_paquetes.txt)
* [Historial de comandos](./histry_comandos.txt)
