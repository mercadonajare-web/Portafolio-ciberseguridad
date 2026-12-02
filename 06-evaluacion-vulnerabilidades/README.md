# Informe de Evaluación de Vulnerabilidades — Servidor MySQL

**Marco de referencia:** NIST SP 800-30 Rev. 1  
**Enfoque:** Evaluación de controles de acceso y análisis de riesgos  
**Duración del alcance:** 3 meses  

---

## Descripción del sistema

El servidor cuenta con un procesador CPU de alto rendimiento y 128 GB de memoria RAM. Opera sobre la última versión del sistema operativo Linux y aloja un sistema de gestión de bases de datos MySQL. Mantiene una conexión de red estable mediante direcciones IPv4, interactúa con otros servidores dentro de la red y utiliza conexiones cifradas con **SSL/TLS** como medida de seguridad en tránsito.

## Alcance

Esta evaluación de vulnerabilidades se centra en los controles de acceso actuales del sistema durante un período de tres meses, utilizando la guía **NIST SP 800-30 Rev. 1** para estructurar la identificación, el análisis y la mitigación de riesgos del servidor de base de datos.

## Propósito

El servidor de bases de datos constituye un activo crítico para la organización, ya que centraliza y almacena información sensible del negocio. Proteger estos datos es indispensable porque una filtración provocaría pérdida de información estratégica, daño grave a la reputación, pérdidas económicas directas y posibles multas o sanciones regulatorias. Asimismo, si el servidor quedara inhabilitado, los servicios que dependen de él se detendrían por completo, ocasionando caídas operativas y el riesgo de pérdida de datos.

## Evaluación de riesgos

| Fuente de amenaza | Evento de amenaza | Probabilidad | Gravedad | Riesgo |
| :--- | :--- | :---: | :---: | :---: |
| **Hacker (Externo)** | Cifrar o secuestrar información crítica mediante *ransomware* (o interrumpir disponibilidad vía DDoS) | 3 (Alta) | 3 (Alta) | **9 (Crítico)** |
| **Competidor / Excolaborador** | Obtener información confidencial mediante exfiltración por excolaboradores con accesos vigentes | 3 (Alta) | 3 (Alta) | **9 (Crítico)** |
| **Entorno operativo (Falla de energía)** | Interrumpir operaciones críticas del negocio por caída en el suministro eléctrico | 1 (Baja) | 3 (Alta) | **3 (Bajo-Moderado)** |

> **Escala NIST SP 800-30 Rev. 1:** 1 = Baja, 2 = Moderada, 3 = Alta.  
> **Cálculo:** `Riesgo = Probabilidad × Gravedad`

## Enfoque

Los riesgos evaluados se seleccionaron con base en la arquitectura conocida del servidor y en su dependencia operativa crítica: al concentrar múltiples servicios y no contar con documentación de servidores proxy, firewalls perimetrales ni respaldos *offline*, los escenarios de *ransomware*, disponibilidad y robo de información por accesos residuales representan la mayor exposición para la organización.

Las puntuaciones de probabilidad y gravedad se determinaron aplicando las escalas cualitativas y cuantitativas de **NIST SP 800-30 Rev. 1**, considerando las capacidades de cada fuente de amenaza y el impacto potencial en la continuidad del negocio.

**Limitaciones de la evaluación:** El análisis se realizó con información parcial del entorno, sin acceso a registros de actividad (*logs*), políticas vigentes de usuarios ni escaneos activos de vulnerabilidades. Por esta razón, los resultados ofrecen una base inicial de priorización, pero no garantizan la detección del 100% de las fallas potenciales.

## Estrategia de remediación

### Controles implementados actualmente
* **Técnicos:** Cifrado de comunicaciones en tránsito mediante **SSL/TLS** y controles de acceso básicos en el sistema.
* **Operativos:** Sistema operativo Linux actualizado a su versión más reciente.
* **Administrativos:** Evaluación periódica de riesgos guiada por el marco **NIST SP 800-30 Rev. 1**.

### Controles recomendados (Defensa en profundidad)
* **Contra *ransomware* y ataques de red:** Implementar copias de seguridad automáticas tanto en línea como ***offline*** (estrategia 3-2-1), desplegar **servidores proxy y firewalls** por capas para evitar la exposición directa de MySQL y reducir al mínimo la superficie de ataque.
* **Contra robo de información por excolaboradores (Controles de acceso):** Aplicar el **principio de mínimo privilegio (RBAC)**, habilitar **autenticación multifactor (MFA)** para cuentas administrativas y establecer un proceso formal de baja (*offboarding*) que revoque credenciales el mismo día de salida del personal.
* **Contra fallas de suministro eléctrico:** Incorporar sistemas de alimentación ininterrumpida (**UPS**) y respaldo energético para proteger la integridad de la base de datos y la continuidad del servicio.

### Impacto esperado en la seguridad general
La adopción de estas capas de control fortalece la postura de seguridad del servidor al reducir la superficie de ataque, evitar que una credencial comprometida exponga toda la base de datos y garantizar tiempos rápidos de recuperación ante incidentes técnicos, humanos o ambientales.
