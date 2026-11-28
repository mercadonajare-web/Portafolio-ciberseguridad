# Auditoría y Gestión de Permisos de Archivos en Linux

* **Rol:** Analista de Ciberseguridad (SOC Nivel 1)
* **Entorno:** Linux CLI (Ubuntu / Debian)
* **Marco de referencia:** Principio de Menor Privilegio (*Least Privilege*) y Control de Acceso Discrecional (DAC)

---

## 1. Descripción del Proyecto y Objetivos
El propósito fundamental de esta auditoría es implementar de forma estricta el **principio de menor privilegio**, garantizando que cada usuario, grupo o servicio del sistema cuente únicamente con las autorizaciones indispensables para desempeñar sus tareas operativas.

Restringir adecuadamente los permisos de lectura (`r`), escritura (`w`) y ejecución (`x`) permite:
* **Proteger la confidencialidad:** Prevenir el acceso visual a datos internos por parte de usuarios no autorizados.
* **Garantizar la integridad:** Evitar modificaciones no autorizadas, alteraciones maliciosas o borrado accidental de archivos sensibles.
* **Minimizar la superficie de ataque:** Limitar el movimiento lateral en caso de que una cuenta resulte vulnerada.

---

## 2. Inspección del Sistema de Archivos (`ls -la`)
Para examinar el estado inicial de seguridad en el directorio `/home/analyst/projects`, se ejecutó:

```bash
ls -la
