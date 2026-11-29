# Objetivo 3: Defensa en Profundidad (Encoding y CSP)

Para mitigar el riesgo de XSS mediante defensa en profundidad, un arquitecto de seguridad combina codificación de salida (output encoding) y CSP. Con el output encoding a nivel de código, los datos del usuario se transforman en representaciones seguras según el contexto (HTML, atributos, scripts o URLs) antes de mostrarse, haciendo que el navegador los trate como texto y no como código ejecutable. 

Como segunda capa, la cabecera HTTP Content-Security-Policy restringe en el navegador qué fuentes de scripts son válidas, limita el código inline o dinámico (unsafe-inline / unsafe-eval) y controla a qué destinos pueden enviarse datos, conteniendo el impacto incluso si ocurre un descuido en el código.
