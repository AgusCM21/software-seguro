# Objetivo 1: Anatomía de un ataque CSRF (Cross-Site Request Forgery)

### 1. Flujo exacto de un ataque CSRF exitoso
* El usuario inicia sesión legítimamente en una aplicación web vulnerable y el navegador guarda la cookie de sesión como por ejemplo "sessionid".

* Sin cerrar esa sesión, el usuario abre una pestaña, enlace o iframe en otro sitio malicioso.

* El sitio malicioso contiene un formulario oculto que se envía automáticamente vía JavaScript o una etiqueta que dispara una petición hacia la aplicación web vulnerable con parámetros ya definidos.

* Al dirigirse a la web vulnerable, el navegador adjunta automáticamente las cookies válidas de ese dominio en la petición saliente.

* El servidor de la web vulnerable recibe la petición, valida la cookie de sesión como auténtica y ejecuta la acción sin verificar que la solicitud provenga legítimamente de su propia interfaz (por falta de tokens CSRF u otras defensas).

### ¿Por qué ocurre?
En un ataque CSRF, la víctima tiene sesión iniciada en un sitio objetivo y visita una página maliciosa que dispara una petición hacia ese sitio. Como el navegador adjunta automáticamente las cookies del dominio de destino en las peticiones salientes, el servidor valida la sesión y ejecuta la acción si no comprueba el origen o un token anti-CSRF.

### ¿Cómo el atributo de cookie SameSite (y sus valores Lax y Strict) ayuda a mitigar radicalmente este vector.

El atributo SameSite ayuda a mitigar este vector controlando cuándo se envían cookies en contextos cross-site: Strict impide enviarlas en cualquier solicitud cross-site, mientras que Lax bloquea su envío en peticiones cross-site de subrecursos o formularios POST automáticos y solo las permite en navegaciones top-level seguras (como clics en enlaces GET), reduciendo drásticamente el ataque aunque sigue siendo buena práctica combinarlo con tokens CSRF y validaciones en el servidor.
