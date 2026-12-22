# Reportes de Respuesta a Incidentes (SOC)

Actividades prácticas del **Certificado Profesional de Ciberseguridad de Google** enfocadas en documentar incidentes como lo haría un analista SOC: qué pasó, qué evidencia lo respalda, cómo se contuvo y qué se recomienda para que no se repita.

## Casos documentados

| Caso | Tipo de incidente | Hallazgo clave | Respuesta / recomendación |
| :--- | :--- | :--- | :--- |
| Saturación del sitio web | **SYN flood (DoS)** | Una sola IP enviaba gran cantidad de paquetes `SYN` sin completar el *three-way handshake*, saturando el servidor y causando *timeouts*. | Identificar el origen en los registros y mitigar la inundación de solicitudes de conexión. |
| Caída de red interna (2 horas) | **ICMP flood (DoS)** por firewall mal configurado | Un actor externo aprovechó la mala configuración para enviar un flujo masivo de *pings* ICMP que dejó inoperativa la red interna. | Bloqueo de ICMP entrante, apagado de servicios no esenciales, límites de tráfico ICMP, verificación de IP, IDS/IPS y monitoreo con SIEM. |
| `yummyrecipesforme.com` | **Fuerza bruta + descarga maliciosa** | Un exempleado entró al panel de administración con la contraseña predeterminada, sin controles antifuerza bruta, e inyectó JavaScript que obligaba a descargar un ejecutable disfrazado de actualización del navegador; los visitantes eran redirigidos a `greatrecipesforme.com`. | Política de contraseñas seguras, MFA, bloqueo de IP y detección temprana de intentos de fuerza bruta. |

## Marco de trabajo: NIST CSF

El análisis del incidente ICMP se estructuró con las cinco funciones del **NIST Cybersecurity Framework**:

* **Identificar:** firewall mal configurado como debilidad explotada.
* **Proteger:** nuevas reglas de filtrado ICMP e IP, IDS/IPS.
* **Detectar:** el ataque se notó hasta que los servidores cayeron; se implementó un **SIEM** para alertar antes.
* **Responder:** bloqueo temporal de ICMP, suspensión de servicios no críticos y restablecimiento de los críticos.
* **Recuperar:** vuelta a la normalidad tras dos horas y monitoreo continuo.

## Habilidades aplicadas

* Documentación cronológica de incidentes (*Incident Handler's Journal*) y delimitación de impacto.
* Correlación de evidencia: registros de red (`tcpdump`), protocolos involucrados (DNS, HTTP, TCP, ICMP) e indicadores de compromiso.
* Fases de respuesta: contención, erradicación y recuperación, con recomendaciones preventivas accionables.

## Evidencia

* [Informe de incidente: SYN flood](./Cybersecurity%20incident%20report.pdf)
* [Análisis del informe de incidentes (NIST CSF)](./Incident%20report%20analysis.pdf)
* [Informe de incidente de seguridad: fuerza bruta y descarga maliciosa](./Security%20incident%20report%20template.pdf)
