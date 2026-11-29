# Objetivo 1: El Arte de la Inyección Ciega (Blind SQLi)

* ¿Cómo logra un atacante extraer el nombre de una base de datos letra por letra cuando la aplicación solo responde con una pantalla genérica de "Cargando..."?

La diferencia entre un Boolean-Based y Time-Based Blind SQLi está en la señal que manifiesta si una condición es verdadera o falsa. En el Boolean-Based se observan diferencias en la respuesta de la aplicación como cambios en el contenido o en el tamaño o comportamiento de la página, mientras que en el Time-Based se fuerza al motos de la base de datos a pausar la respuesta solo cuando la condición se cumple, midiendo el retraso. Cuando la aplicación solo muestra una pantalla genérica de carga, el atacante se apoya en el tiempo de respuesta para hacer preguntas de verdadero o falso sobre cada posición del nombre de la base de datos, si la consulta tarda el tiempo programado, sabe que acertó esa letra y pasa a la siguiente hasta reconstruir el nombre completo.
