# Análisis de Tráfico de Red con `tcpdump`

Actividad práctica del **Certificado Profesional de Ciberseguridad de Google** enfocada en inspeccionar capturas de paquetes desde la línea de comandos para diagnosticar fallas de red y correlacionar protocolos.

## Objetivo

Interpretar registros de tráfico para identificar qué protocolo falló, en qué puerto y cuál es la causa más probable, distinguiendo un problema de resolución DNS de un problema de conexión TCP/HTTP.

## Caso 1: Falla de DNS (UDP/53 e ICMP)

* Los clientes reportaron que no podían acceder a una página web.
* El análisis con `tcpdump` mostró que el servidor DNS no respondía a la petición UDP y que la respuesta de eco ICMP devolvía el error de **puerto 53 no encontrado / inalcanzable**.
* **Conclusión:** el servidor DNS al que se envió la consulta estaba apagado o no funcionaba. Causas probables: servicio DNS caído, mala configuración del puerto 53 o una regla de firewall bloqueando el tráfico.

## Caso 2: Lectura de una captura DNS + TCP + HTTP

En el registro de tráfico se correlacionó la secuencia completa de una visita web:

1. **DNS:** consulta `A` para `yummyrecipesforme.com` y respuesta con su dirección IP.
2. **TCP:** establecimiento de sesión con el *three-way handshake* — `SYN` → `SYN/ACK` → `ACK` — leyendo banderas, números de secuencia y de acuse (*seq*/*ack*).
3. **HTTP:** petición `GET / HTTP/1.1` por el puerto 80, es decir, tráfico web **sin cifrar**, visible en texto claro en la captura.
4. La misma secuencia se repite después hacia un segundo dominio, `greatrecipesforme.com`, patrón que luego se analiza como redirección sospechosa en la carpeta [03-reportes-incidentes-soc](../03-reportes-incidentes-soc/).

## Habilidades aplicadas

* Lectura de capturas `tcpdump`: puertos, banderas TCP (`[S]`, `[S.]`, `[.]`, `[P.]`), *seq*/*ack* y longitud de paquetes.
* Diferenciación de protocolos y puertos: DNS (UDP/53), HTTP (TCP/80), ICMP como mensajero de errores de red.
* Diagnóstico por descarte: si DNS no responde, el problema está en resolución de nombres, no en el servidor web.

## Evidencia

* [Informe de incidente: análisis del tráfico de red](./Cybersecurity%20incident%20report%20network%20traffic%20analysis.pdf)
* [Registro de tráfico tcpdump](./tcpdump%20traffic%20log.pdf)
