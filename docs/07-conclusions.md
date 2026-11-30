# Conclusiones

## Investigación y propuesta de valor

FleetProof aborda un problema reconocible: la dispersión de información documentaria y la coordinación manual de observaciones vehiculares. La investigación orienta el producto principalmente a empresas con flotas pequeñas y medianas, mientras que propietarios y compradores particulares constituyen un segmento complementario.

Las entrevistas y validaciones aportan evidencia cualitativa sobre el problema y la comprensión de la propuesta. No demuestran todavía representatividad del mercado, demanda comercial, reducción de tiempos ni disminución de sanciones. Esos beneficios permanecen como hipótesis que deben medirse mediante tareas, tiempos, errores y trazabilidad observada.

## Diseño e implementación

El frontend utiliza Angular, TypeScript y Angular Material, y está organizado en seis bounded contexts: Identity and Access Management, Subscription Management, Vehicle Information, Fleet Management, Report Management y Vehicle Monitoring, además de `shared`. Durante Sprint 3 se retiró el consumo de JSON Server y se configuró la URL pública del backend; el informe registra su publicación en Netlify y una consulta de lectura al backend. La aceptación por historia sigue requiriendo pruebas específicas de entradas, respuestas y persistencia.

El backend se consolidó como un monolito modular en Java 21 y Spring Boot, organizado mediante Domain-Driven Design y persistencia con Spring Data JPA. La versión desplegada en Railway utiliza MySQL, publica Swagger y 15 rutas OpenAPI para los seis contextos. Las comprobaciones públicas obtuvieron HTTP 200 y CORS autorizó el dominio de Netlify. Este avance no equivale todavía a integración con fuentes vehiculares oficiales ni a autenticación y pagos de producción.

## Validación y evidencia

Las evidencias de Sprint 2 muestran pantallas, navegación, internacionalización y despliegues documentados. Sprint 3 incorpora dos sesiones moderadas con perfiles particular y empresarial. Estas sesiones ayudan a comprender expectativas sobre reportes, monitoreo, riesgo, planes y flotas, pero el moderador operó el navegador; por ello, no acreditan usabilidad autónoma ni tiempos de ejecución.

El [video About the Product](06-chapter-5-implementation-validation-deployment.md#54-video-about-the-product) muestra la consulta por placa, la revisión de reportes, el monitoreo y la gestión de flotas. Los contratos HTTP, el prefijo `/api/v1`, CORS y OpenAPI ya fueron alineados.

## Colaboración

El equipo utilizó ramas, commits y Pull Requests para integrar las correcciones de los capítulos I–V y los seis módulos del frontend. El historial de GitHub acredita cambios registrados, pero la cantidad de commits no sustituye la evaluación de calidad, esfuerzo, aceptación o dominio individual. Cada integrante debe poder explicar y demostrar su aporte en la exposición final.

## Recomendaciones

1. Completar la trazabilidad entre necesidad, User Story, tarea, rama, commit, Pull Request, prueba y evidencia.
2. Ejecutar pruebas autónomas con administradores de flota y medir tiempo, errores y comprensión.
3. Alinear la consulta de vehículos por identificador o placa en requisitos, backend, frontend y Swagger.
4. Monitorear las URLs públicas de Netlify y Railway y conservar evidencia diferenciada de construcción, publicación y funcionamiento.
5. Mantener accesibles los archivos de la entrega AV2 y los complementarios compartidos en Drive.

FleetProof presenta avances técnicos y documentales verificables, pero debe continuar diferenciando claramente lo diseñado, implementado, simulado, validado y desplegado.

## Video About the Team

Los cinco integrantes presentan sus aportes al proyecto. El video dura **7 min 32 s**.

[Ver Video About the Team en Google Drive](https://drive.google.com/file/d/1_nJ6RfL8EJEy9pMxYwACRxUXkV4gmNjI/view?usp=sharing)

## Cierre técnico de Sprint 4

La entrega final incorpora una aplicación IoT Mobile independiente, autenticación JWT, pertenencia de recursos por cuenta, telemetría y atención de incidencias. El esquema MySQL blip contiene once tablas; las incidencias creadas mediante API permanecieron después de reiniciar Spring Boot. Las correcciones técnicas y sus límites se detallan en 5.2.4 y Anexo I.

El trabajo permite demostrar persistencia local y reglas ante anomalías. La ejecución física de sensores, las pruebas autónomas con participantes y la comprobación del despliegue actualizado permanecen como evidencias por completar. Las capturas de reuniones y accesos administrativos de Railway no forman parte de esta auditoría.

### Minutaje de About the Team

El enlace se pudo descargar sin iniciar sesión. La decodificación completa de audio y video no reportó errores. Duración medida: 452.233 s (7 min 32.23 s). Los intervalos siguientes son aproximados y se contrastaron con fotogramas y la transcripción.

| Integrante | Intervalo | Aporte y reflexión observados |
|---|---|---|
| Sebastian Reyes Limo | 00:00–01:48 | Frontend, reportes recientes, paginación, flotas/vehículos y validaciones con Cristhian y Roxana; aprendizaje sobre claridad de información. |
| Gonzalo Samuel Quintanilla Pozo | 01:48–03:57 | Organización técnica, backend Java/Spring Boot, contextos y trabajo mediante ramas/PR. |
| Rodrigo Gómez De La Torre | 03:57–05:17 | Capítulo IV, features y correcciones del capítulo V; dificultad para identificar responsables de correcciones. |
| Eduardo Alexander Gorbeña Vargas | 05:17–06:50 | Identidad visual, wireframes, mockups, landing y Vehicle Information; aprendizaje de Angular y comunicación de diseño. |
| Jefferson Bayron Morales Yapuchura | 06:50–07:32 | UX Research, Vehicle Monitoring y apoyo backend; énfasis en trazabilidad y necesidades del sector. |

Esta grabación corresponde a AV2. No se presenta como un testimonio nuevo sobre funcionalidades IoT desarrolladas después.

![Fotogramas de las intervenciones de los cinco integrantes](assets/chapter-5/sprint-4/team-contact-sheet.jpg)

**Auditoría audiovisual del equipo.** Fotogramas extraídos cada 30 segundos del video AV2. El minutaje individual permite localizar cada intervención.
