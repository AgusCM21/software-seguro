# Objetivo 2: SSRF y el Peligro en la Nube (AWS/GCP)

### ¿qué sucede si un atacante encuentra un SSRF en una aplicación alojada en Amazon Web Services (AWS) y fuerza al servidor a hacer una petición GET a la dirección mágica 169.254.169.254?

En AWS, si un atacante explota una SSRF y logra que el servidor haga un GET a 169.254.169.254, está accediendo al servicio de metadatos de la instancia (IMDS) desde el propio servidor, eludiendo que esa IP sea accesible directamente desde internet. Allí el atacante busca extraer información crítica como credenciales temporales de IAM para usar los permisos de AWS en nombre del servidor, además de datos de user-data y metadatos de la instancia y la red para entender y escalar dentro de la infraestructura cloud.
