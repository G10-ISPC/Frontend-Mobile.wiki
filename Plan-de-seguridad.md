

El objetivo es desarrollar un conjunto de políticas y medidas para proteger la aplicación móvil de vulnerabilidades y ataques, asegurando la seguridad de los datos y las transacciones, y garantizando una autenticación segura mediante JWT. 

Actualmente no se ha creado un Equipo de Seguridad que se encargue especificamente de las tareas relacionadas con la ciberseguridad, pero con el fin de presentar un modelo de ciberseguridad completo se incluye este concepto. En caso de avanzar con el proyecto se tiene que crea un Equipo de Seguridad para garantizar que dichas politicas puedan ser llevadas a cabo en su totalidad. 

## 1. Política: Validación de Inputs

Vulnerabilidad Prevenida: Inyección SQL Medidas: Validar tipos de datos, longitudes y formatos.

Frecuencia de Revisión/Ejecución:

Diariamente durante el desarrollo.

Semanalmente durante el mantenimiento.

**Requerimiento de Usuario:** Los usuarios no solicitarán explícitamente, pero es esencial para prevenir inyecciones SQL.

_Responsables:_

Equipo de Desarrollo Frontend.

Equipo de Desarrollo Backend.

## 2. Política: Autenticación basada en JWT

Vulnerabilidad Prevenida: Ataques de sesión (secuestro de sesión), Ataques de fuerza bruta (DDOS) Medidas: Implementar JWT en el backend, usar un secreto fuerte para firmar los tokens, utilizar refresh tokens.

Frecuencia de Revisión/Ejecución:

Mensualmente para revisar la seguridad de los tokens.

Cada 6 meses para evaluar y actualizar el mecanismo de autenticación.

**Requerimiento de Usuario:** Solicitada por la mayoría de los usuarios para una sesión segura.

_Responsables:_

Equipo de Desarrollo Backend.

Equipo de Seguridad.

## 3. Política: Protección de Datos en Tránsito con HTTPS

Vulnerabilidad Prevenida: Interceptación de datos (man-in-the-middle attacks), Robo de datos en tránsito Medidas: Configurar un certificado SSL, cifrar los datos sensibles.

Frecuencia de Revisión/Ejecución:

Anualmente para renovar certificados SSL.

Cada 3 meses para verificar la configuración de HTTPS.

**Requerimiento de Usuario:** No necesariamente solicitada, pero crucial para la seguridad de la comunicación.

_Responsables:_

Equipo de Desarrollo Backend.

Equipo de Seguridad.

## 4. Política: Gestión de Accesos y Privilegios Mínimos

Vulnerabilidad Prevenida: Elevación de privilegios, Acceso no autorizado a datos sensibles Medidas: Implementar un sistema de gestión de roles y permisos, auditorías regulares de accesos.

Frecuencia de Revisión/Ejecución:

Mensualmente para revisar los accesos.

Cada 6 meses para realizar auditorías.

**Requerimiento de Usuario:** Los usuarios no suelen solicitar controles de acceso específicos, pero deben implementarse para proteger datos sensibles.

_Responsables:_

Equipo de Desarrollo Backend.

Equipo de Seguridad.

## 5. Política: Protección contra Cross-Site Request Forgery (CSRF)

Vulnerabilidad Prevenida: CSRF (Cross-Site Request Forgery) Medidas: Habilitar el middleware de protección CSRF en Django, enviar tokens CSRF con solicitudes POST.

Frecuencia de Revisión/Ejecución:

Diariamente durante el desarrollo.

Semanalmente durante el mantenimiento.

**Requerimiento de Usuario:** Los usuarios no suelen ser conscientes de esta vulnerabilidad, pero su implementación es fundamental.

_Responsables:_

Equipo de Desarrollo Backend.

Equipo de Seguridad.

## 6. Política: Auditoría y Monitoreo de Seguridad

Vulnerabilidad Prevenida: Acceso no autorizado, Ataques persistentes (Persistent Threats) Medidas: Implementar sistemas de monitoreo y auditoría, configurar alertas para actividades inusuales.

Frecuencia de Revisión/Ejecución:

Continuamente para monitoreo en tiempo real.

Mensualmente para revisar los logs.

**Requerimiento de Usuario:** No solicitada por los usuarios, pero necesaria para detectar y responder a amenazas.

_Responsables:_

Equipo de Seguridad.

7. Política: Pruebas de Seguridad y Pentesting
Vulnerabilidad Prevenida: Vulnerabilidades desconocidas Medidas: Realizar pruebas de penetración periódicas, análisis de seguridad automatizados, mantener actualizadas las dependencias.

Frecuencia de Revisión/Ejecución:

Anualmente para pruebas de penetración.

Continuamente para análisis automatizados.

Requerimiento de Usuario: Los usuarios no suelen solicitarlas, pero son esenciales para identificar y mitigar nuevas vulnerabilidades.

_Responsables:_

Equipo de Seguridad.

Equipo de Desarrollo.


Este plan de seguridad garantiza la protección contra las principales vulnerabilidades de la aplicación Android con backend en Django, asegurando una autenticación segura mediante JWT y siguiendo buenas prácticas de seguridad en el tratamiento de datos, accesos y comunicación en la red.
