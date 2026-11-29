#  Objetivo 2: Automatización vs Explotación Manual (sqlmap)

1. Inyección dentro de cláusulas especiales
   -Cuando el parámetro inyectable no va en un WHERE común, sino en una cláusula como ORDER BY, no se puede ingresar un AND 1=1 o un UNION SELECT típico sin romper la sintaxis SQL. sqlmap suele enfocarse en patrones estándar y no siempre deduce cómo está armada la consulta dinámica ni qué condición usar dentro del ordenamiento. Para explotarla se inyectan expresiones condicionales dentro del ORDER BY (como CASE WHEN (condición) THEN columna_a ELSE columna_b END) y se observa si cambia el orden de los registros o el tiempo de respuesta para extraer información.
   
2. Bloqueos por WAF / filtros de palabras clave y necesidad de payloads artesanales o codificados
   -Muchas aplicaciones tienen un Web Application Firewall (WAF) o filtros que bloquean palabras clave obvias como UNION SELECT, SLEEP, INFORMATION_SCHEMA, o limitan la velocidad de las peticiones. sqlmap falla debido a que enviar ráfagas de payloads automáticos dispara alertas/bloqueos rápidos y los tamper scripts genéricos no siempre se adaptan a la regla exacta del filtro. Probando de a poco en Repeater, se identifica qué palabra o carácter dispara el bloqueo y se arman variantes con pausas controladas para evadir el filtro.

3.Inyección en formatos complejos o flujos de varios pasos (JSON anidado, firmas/tokens o dependencias previas)
