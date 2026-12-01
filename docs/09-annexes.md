# Anexos

## Anexo A. Repositorios y aplicaciones

| Artefacto | Enlace | Estado documentado |
|---|---|---|
| Informe | [Project Report](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report) | Correcciones de capítulos I–V y validación de Sprint 3 integradas en `develop`. |
| Frontend | [Repositorio frontend](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-frontend) | Seis bounded contexts integrados en `develop`. |
| Fake API | [Repositorio Fake API](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-fake-api) | Configuración en Render aportada por el equipo. |
| Backend | [Repositorio backend](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend) | Spring Boot con seis contextos, MySQL, Docker, OpenAPI y despliegue en Railway. |
| Landing Page AV1 | [Landing Page](https://fleetproof-landingpage.netlify.app/) | Publicación documentada en Sprint 1. |
| Frontend TB1 | [Web Application](https://blip-fleetproof.netlify.app/) | Evidencia Published en Netlify. |
| Fake API TB1 | [Servicio Render](https://fleetproof-fake-api.onrender.com/) | URL configurada; captura Building. Conexión pública pendiente de verificar. |
| Backend Sprint 3 | [Servicio Railway](https://blip-fleetproof-backend-production.up.railway.app/) | Backend activo; Swagger, OpenAPI y CORS verificados el 13/11/2026. |
| Swagger UI | [Swagger público](https://blip-fleetproof-backend-production.up.railway.app/swagger-ui/index.html) | Contratos REST de los seis bounded contexts disponibles. |

Los enlaces de despliegue se registran según las evidencias aportadas; no implican comprobación continua de disponibilidad.

## Anexo B. Evidencias de Sprint 2

| Evidencia | Ubicación | Alcance |
|---|---|---|
| Planning, LACX y backlog T12–T25 | [Sprint 2](06-chapter-5-implementation-validation-deployment.md#522-sprint-2) | Estimaciones y responsables registrados. La aceptación debe contrastarse con resultados de prueba por historia. |
| Commits por contexto | Capítulo V, 5.2.2.4 | Historial de implementación. |
| 13 capturas locales | Capítulo V, 5.2.2.5 | Acceso, vistas, idiomas y móvil. |
| Cuatro capturas Render/Netlify | Capítulo V, 5.2.2.7 | Distinguir construcción de publicación. |
| Network y Contributors | Capítulo V, 5.2.2.8 | Cinco identidades visibles; no acredita horas ni aceptación individual. |

Las 19 imágenes se conservan en `assets/chapter-5/sprint-2/` (ruta relativa a este archivo), con descripciones en el capítulo V.

## Anexo C. Investigación y diseño

- [Capítulo II](03-chapter-2-requirements-elicitation-analysis.md): entrevistas, Needfinding, personas, journeys, Event Storming y Ubiquitous Language. Conservar enlaces individuales; no duplicar videos en el repositorio.
- [Capítulo III](04-chapter-3-requirements-specification.md): historias y criterios de aceptación.
- [Capítulo IV](05-chapter-4-product-design.md): identidad visual y artefactos de diseño.

## Anexo D. Evidencias de Sprint 3

| Evidencia | Ubicación | Alcance |
|---|---|---|
| Correcciones del informe | Pull Requests #34–#38 del Project Report | Capítulos I–V integrados en `develop` |
| Contextos del frontend | Pull Requests #9–#14 del frontend | Fleet, Subscription, Vehicle Information, Report, IAM y Monitoring |
| Validación con Cristhian Amaya | [Capítulo V, 5.3.2](06-chapter-5-implementation-validation-deployment.md#532-registro-de-entrevistas) | Sesión moderada con perfil particular |
| Validación con Roxana Limo | [Capítulo V, 5.3.2](06-chapter-5-implementation-validation-deployment.md#532-registro-de-entrevistas) | Sesión moderada con perfil empresarial |
| Backend desplegado | Capítulo V, 5.2.3.5–5.2.3.7 | Railway activo, MySQL online, Swagger y 15 rutas OpenAPI |
| Conexión Angular–Spring Boot | Capítulo V, 5.2.3.5–5.2.3.6 | Frontend publicado con la URL de Railway. Consulta de vehículos desde Netlify verificada con HTTP 200. |

## Anexo E. Archivos finales de entrega

| Archivo o evidencia | Estado |
|---|---|
| Presentación TB1 | Elaboración declarada en el registro histórico; incorporar enlace al archivo final antes de cerrar el inventario. |
| Participant Performance Report TB1 | Responsabilidades documentadas; adjuntar archivo final y evaluación del Team Leader. |
| Video About the Team | [Grabación en Drive](https://drive.google.com/file/d/1_nJ6RfL8EJEy9pMxYwACRxUXkV4gmNjI/view?usp=sharing) · 7 min 32 s. |
| Video About the Product | [Grabación en Drive](https://drive.google.com/file/d/1k0bitM5iUU-4UJTjsc9pVj1xav-0AAPJ/view?usp=sharing) · 2 min 23 s. |
| Video de exposición | Archivo MP4 entregado con AV2. |
| Prototipo web | Diseño en capítulo IV; enlace público final por confirmar. |
| Postman y Swagger | Swagger y OpenAPI incorporados. |
| Fake API | URL y captura de construcción disponibles; completar evidencia de publicación y prueba de conexión. |
| Archivos complementarios AV2 | Disponibles en la carpeta compartida de Google Drive de la entrega. |

## Anexo F. Criterios de incorporación de nuevas evidencias

Cada evidencia nueva debe indicar fecha, autor o responsable, historia o tarea relacionada, entorno (local o público), resultado observado y limitaciones. Conservar las evidencias de Sprint 1 y Sprint 2; las nuevas ramas de Sprint 3 no sustituyen los antecedentes de las entregas.

Los videos de entrevistas permanecen enlazados individualmente en el capítulo II. No duplicar grabaciones ni publicar credenciales. Las nuevas pruebas no deben atribuirse a fechas o participantes distintos de los reales.

## Anexo G. Subsanación documental y evidencia GitHub de AV2

### Alcance y fecha de la revisión

La revisión documental del 29 de noviembre de 2026 parte de `develop`, commit [cebf0ec](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/commit/cebf0ec026bc3f4fbe92701c77f444d8f705fe70), y del informe docente de AV2 emitido el 23 de noviembre. Se consultaron metadatos públicos de PR, commits, merges y revisiones. Las pruebas actuales conservan su fecha de ejecución. Los cambios de Sprint 4, posteriores a AV2, quedan fuera de la acreditación de Sprint 3.

Las [figuras 5.33–5.38 de la sección 5.2.3.8](06-chapter-5-implementation-validation-deployment.md#evidencia-visual-de-pull-requests-y-aportes-individuales) presentan las capturas originales de GitHub con PR y commits de los cinco integrantes.

### Aportes individuales verificables

| Integrante | Aporte identificado | Commit con autoría | PR o registro de integración |
|---|---|---|---|
| Sebastian Reyes Limo (`llegastian11`) | Rediseño del dashboard, separación de flotas y límite de reportes recientes | [41df210](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-frontend/commit/41df2109d5dcbd120c6e9c9f01acd82d82f0ef77) | [PR #8](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-frontend/pull/8) |
| Gonzalo Samuel Quintanilla (`GoldQP`) | Agregado, persistencia, servicio y controlador de vehículos | [3b3b3a5](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend/commit/3b3b3a51fa414d7aabed36bd67894d6a1dd8760e) | [PR #9](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend/pull/9) |
| Jefferson Morales (`Fenfito`) | Implementación del contexto de monitoreo y alertas | [eef31de](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend/commit/eef31de309cb6f8180b1162f4275a1a37cdddfe8) | [PR #4](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend/pull/4) |
| Rodrigo Gómez De La Torre (`rod670`) | Convenciones del capítulo V y normalización de URLs | [a751d0e](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/commit/a751d0e3b3ef845592143168f57a5c8f07fb4468) | [PR #38](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/pull/38) |
| Eduardo Gorbeña Vargas (`EduardooGV`) | Criterios de aceptación y trazabilidad del capítulo III | [80c6bf5](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/commit/80c6bf5cdf4d14bea4d8121bca52b32ecbc8d790) | [PR #36](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/pull/36) |

Sebastian documentó las validaciones mediante el [commit f0afebd](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/commit/f0afebde9946a73f31dc77f13e25ec55b4397e5b), recuperado del historial del informe. Rodrigo también aporta los diagramas del capítulo IV mediante PR #37 y Eduardo los capítulos I y II mediante PR #34 y #35.

### Autoría, merge y revisiones

| Repositorio | PR y alcance | Autores de commits | Ejecutó el merge | Fecha de merge UTC | Revisiones recuperadas |
|---|---|---|---|---|---|
| blip-fleetproof-backend | [#9](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend/pull/9) · Feature/vehicle information | GoldQP | Fenfito | 2026-11-13T03:55:15Z | copilot-pull-request-reviewer[bot] (COMMENTED) |
| blip-fleetproof-backend | [#8](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend/pull/8) · Feature/report management | Fenfito, GoldQP | Fenfito | 2026-11-13T03:57:39Z | copilot-pull-request-reviewer[bot] (COMMENTED) |
| blip-fleetproof-backend | [#7](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend/pull/7) · Feature/fleet management | GoldQP | Fenfito | 2026-11-13T03:57:55Z | copilot-pull-request-reviewer[bot] (COMMENTED) |
| blip-fleetproof-backend | [#4](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend/pull/4) · Feature/vehicle monitoring | Fenfito | Fenfito | 2026-11-13T04:03:11Z | copilot-pull-request-reviewer[bot] (COMMENTED) |
| blip-fleetproof-project-report | [#34](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/pull/34) · Enhance Chapter 1 with additional business and user outcome assumptions | EduardooGV | GoldQP | 2026-11-12T15:51:47Z | Sin revisiones formales registradas |
| blip-fleetproof-project-report | [#35](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/pull/35) · Enhance chapter 2 with clearer evidence and segmented insights | EduardooGV | GoldQP | 2026-11-12T15:54:11Z | Sin revisiones formales registradas |
| blip-fleetproof-project-report | [#36](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/pull/36) · Enhance chapter 3 requirements with acceptance criteria and traceability | EduardooGV | GoldQP | 2026-11-12T15:55:07Z | Sin revisiones formales registradas |
| blip-fleetproof-project-report | [#37](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/pull/37) · Update diagrams and documentation for Spring Boot and PostgreSQL | rod670 | GoldQP | 2026-11-12T15:56:15Z | Sin revisiones formales registradas |
| blip-fleetproof-project-report | [#38](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/pull/38) · Standardize documentation for Angular and Spring Boot integration | GoldQP, llegastian11, rod670 | GoldQP | 2026-11-12T16:11:17Z | Sin revisiones formales registradas |
| blip-fleetproof-frontend | [#8](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-frontend/pull/8) · feat(fleet-management): rediseño del dashboard | llegastian11 | llegastian11 | 2026-11-11T03:15:31Z | Sin revisiones formales registradas |
| blip-fleetproof-frontend | [#10](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-frontend/pull/10) · Simula la activación de planes de monitoreo por QR | llegastian11 | llegastian11 | 2026-11-11T04:27:23Z | Sin revisiones formales registradas |

Las revisiones `COMMENTED` del bot son comentarios automatizados. En la muestra consultada no constan aprobaciones humanas formales. Un merge acredita integración del cambio. La evaluación funcional se acredita mediante resultados de pruebas. El repositorio de la landing no devolvió PR en la consulta pública, por lo que su colaboración debe sustentarse en commits u otras evidencias existentes.

### Matriz de criterios y evidencias

| Criterio AV2 | Ubicación del informe | Evidencia disponible | Estado de subsanación |
|---|---|---|---|
| Sprint Backlog | 5.2.3.1–5.2.3.4 | T26–T35, 62 horas planificadas y tabla de trazabilidad | Enlaces recuperados. Trazabilidad actualizada en 5.2.3.3 y 5.2.4; estimaciones y planificación estimada diferenciadas de ejecución. |
| Landing responsive | 5.2.1.5 y 5.2.1.7 | Capturas históricas y URL Netlify | Capturas locales y públicas a 390/768 px disponibles; en el frontend publicado se comprobó la pantalla de acceso, no todo el espacio autenticado. |
| Frontend desplegado | 5.2.3.5 y 5.2.3.7 | Netlify, lectura histórica y configuración de integración documentada | Escritura local, recarga y persistencia MySQL verificadas en Anexo I; publicación actualizada por comprobar. |
| API REST | 5.2.3.6 | Contratos, Swagger, capturas y PR backend #4, #7–#9 | 17 comprobaciones HTTP iniciales y 14 sobre MySQL; falta completar aceptación de todos los flujos y contrastar Swagger actual. |
| Colaboración | 5.2.3.8 y Anexo G | Autoría individual, commits y PR de los cinco integrantes | Trazabilidad documental ampliada. Revisiones humanas pendientes de acreditar. |
| Validaciones | 5.3.1–5.3.3 | Dos sesiones moderadas con minutos y hallazgos | Falta ejecución autónoma y revalidación de mejoras. |
| About-the-Product | 5.4 | Enlace, duración y figura 5.32 | Descarga pública y decodificación completa verificadas; minutaje en 5.4. El video AV2 no muestra IoT. |
| About-the-Team | Conclusiones | Enlace y duración | Cinco intervenciones identificadas y minutajes en Conclusiones; retrospectiva técnica de continuidad en 5.2.4.9. |
| Mejora continua | Anexo G | Matriz de seguimiento y correcciones editoriales | Subsanación parcial. Pendientes explícitos en Anexo H. |
| Comunicación | README, capítulos y anexos | Índice y referencias cruzadas | Corregidas contradicciones de despliegue, stack y aceptación. |

### Figuras, resultado y limitación

| Figura | Evidencia representada | Resultado que acredita | Limitación |
|---|---|---|---|
| 5.24 | Backend activo en Railway | Estado de publicación visible | No acredita operaciones de negocio ni persistencia. |
| 5.25–5.27 | Swagger y contratos publicados | Endpoints disponibles en la captura | No contienen una batería de peticiones y respuestas ejecutadas. |
| 5.28–5.31 | Configuración y despliegue Railway | Vinculación y configuración del servicio | No permiten reconstruir una prueba de escritura en MySQL. |
| 5.32 | Reproductor About-the-Product | Ubicación del video en la landing | La imagen no prueba reproducción completa ni aceptación del flujo. |
| 5.22–5.23 | Network y Contributors de Sprint 2 | Actividad histórica registrada | Corresponden a TB1. La evidencia individual de AV2 se detalla por commits y PR. |
| 5.33–5.38 | PR del informe y commits individuales de los cinco integrantes | Estado Merged, ramas y autoría visibles en GitHub | Capturas del 29/11/2026 de registros históricos de AV2. Las revisiones humanas y la aceptación funcional requieren evidencia propia. |

### Seguimiento de observaciones AV1, TB1 y AV2

| Observación | Corrección o evidencia localizada | Estado |
|---|---|---|
| NRC inconsistente | Texto Markdown actual normalizado a 7800. Commit histórico [b179656](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/commit/b1796567f656b6a0a657f00be69845e5b30091e4). | Subsanado en el texto revisado. Verificar archivos exportados y texto incrustado en imágenes. |
| Backlog sin vínculo a resultados | Tabla T26–T35 con PR y límites de aceptación en 5.2.3.3. | Trazabilidad ampliada en Sprint 4; las verificaciones nuevas conservan fecha propia y límites de aceptación. |
| Tareas de 4–8 horas | T28 conserva estimación histórica de 3 horas. | Revisión T28 estimada en 4 h; la estimación original de 3 h se conserva como histórica. No se declaran horas ejecutadas. |
| Colaboración solo declarada | Tabla de los cinco integrantes y revisión de PR en este anexo. | Parcial. Autoría y merges comprobados. Faltan aprobaciones humanas y resultados de aceptación. |
| Descubrimiento y validación confundidos | Capítulo II conserva entrevistas de descubrimiento. Sección 5.3 identifica validaciones moderadas del 11/11/2026. | Distinción documental incorporada. Falta validación autónoma. |
| Videos identificados como ausentes | 5.4 y Conclusiones contienen enlaces y duración. | Enlaces públicos, decodificación y minutajes comprobados; el alcance IoT requiere una demostración actualizada. |
| Stack y despliegue contradictorios | Java 21 confirmado por [f68bf14](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend/commit/f68bf1454a7816af21f96af61f516f67ac818170). MySQL diferenciado del diseño PostgreSQL. Eliminada afirmación desactualizada de publicación pendiente. | Actualizados diagramas de implementación y base de datos en capítulo IV: MySQL, once tablas y Vehicle Telemetry. |
| Responsive insuficientemente probado | Capturas históricas conservadas y landing accesible hoy. | Capturas locales verificadas; falta comprobación responsive del despliegue actualizado. |

### Comprobaciones públicas del 29/11/2026

Estas comprobaciones fueron de lectura y corresponden al estado actual de los servicios.

| Recurso | Resultado observado | Alcance |
|---|---|---|
| [Landing Netlify](https://fleetproof-landingpage.netlify.app/) | HTTP 200 | Acceso al documento HTML. |
| [Frontend Netlify](https://blip-fleetproof.netlify.app/) | HTTP 200 | Acceso al documento HTML. Falta observar las peticiones de la sesión desde el navegador. |
| [Swagger Railway](https://blip-fleetproof-backend-production.up.railway.app/swagger-ui/index.html) | HTTP 200 | Acceso a la interfaz de documentación. |
| [OpenAPI Railway](https://blip-fleetproof-backend-production.up.railway.app/v3/api-docs) | HTTP 200, 21 rutas y 36 operaciones | El contrato actual incluye telemetría de Sprint 4. No sustituye las 15 rutas históricas documentadas para AV2. |
| `GET /api/v1/vehicles/9223372036854775807` | HTTP 404 | Respuesta a identificador sin recurso. No se certifica el formato del error ni se completa US05 con esta única petición. |

La revisión de HTML y scripts de entrada no permitió confirmar la URL de Railway utilizada por la sesión Angular actual. La lectura histórica desde Netlify permanece fechada en el capítulo V. La comprobación actual de integración y persistencia queda abierta.

## Anexo H. Checklist de evidencias por completar

- [x] Registrado el guardado visible de una incidencia desde el frontend y su recarga en el entorno local inicial; comprobada por separado la persistencia de incidencias mediante API y reinicio sobre MySQL. Capturas y resultados en Anexo I y 5.2.4.5. La comprobación equivalente en producción permanece abierta.
- [x] Ejecutadas pruebas representativas de API: éxito, validación, acceso y recurso inexistente. Resultados esperados/obtenidos en local-http-qa-20261129.json y mysql-http-qa-20261129.json (Anexo I y 5.2.4.5); no certifican todos los flujos públicos.
- [x] Acreditar persistencia MySQL local mediante acceso autorizado: esquema blip, escritura por API y conservación de incidencias después de reiniciar Spring Boot (29/11/2026, Anexo I). La captura de Workbench se incorpora en el Anexo I; la comprobación de Railway se mantiene por separado.
- [x] Registrar pruebas responsive locales de landing y frontend: Brave/Chromium, 390 px sin desbordamiento horizontal y panel IoT a 768 px. Capturas y límites en Anexo I. No acredita ejecución física en teléfono.
- [ ] Completar ejecución autónoma con participantes y revalidación de mejoras, incluyendo tareas, ayudas, resultado y nueva grabación. Añadir en 5.3.
- [ ] Vincular cada hallazgo de Cristhian y Roxana con corrección, commit, prueba y resultado de revalidación. Conservar abiertos los cambios sin evidencia.
- [x] Corregida la secuencia de Planning 3 con fecha y horario estimados y separados de las fechas reales de commits. Se omite evidencia de reuniones en esta auditoría.
- [x] Documentado el refinamiento de US08/US09/US11, responsabilidades T33–T35 y revisión T28, junto al backlog y trazabilidad de Sprint 4. Las horas corresponden a estimaciones de planificación.
- [ ] Acreditar revisiones humanas con comentarios o aprobaciones reales. La revisión actual no encontró aprobaciones humanas formales en los PR muestreados.
- [x] Verificados acceso público, decodificación completa y minutajes de ambos videos AV2. Añadida retrospectiva individual de continuidad; falta video del alcance IoT.
- [x] Actualizados diagramas de implementación y esquema físico con MySQL e IoT. La revisión del PDF final queda registrada en la auditoría de exportación.
- [x] Complementarios audiovisuales disponibles en Drive mediante los enlaces individuales de About-the-Product, About-the-Team y validaciones incorporados al informe.
- [ ] Incorporar el enlace del prototipo navegable si se requiere como evidencia distinta de la aplicación publicada.

Las pruebas que requieran escritura en la aplicación pública, cuentas, MySQL o intervención de participantes deben realizarse con acceso autorizado y registrarse con su fecha real. Su ausencia de evidencia no determina por sí sola que la funcionalidad falle.


## Anexo I. Verificación local de subsanaciones — 29/11/2026

Estas evidencias corresponden al trabajo posterior a AV2. No acreditan retrospectivamente la ejecución del Sprint 3 ni un despliegue de producción.

| Verificación | Resultado observado | Límite |
|---|---|---|
| Incidencia manual | Creada desde el formulario de Angular y visible después de recargar. No se registraron errores de consola durante la comprobación. | Base H2 temporal de QA; no acredita persistencia MySQL. |
| API e aislamiento | 17 comprobaciones HTTP satisfactorias: creación de usuarios, vehículos, casos, dispositivos y lecturas; acceso a vehículo y dispositivo de otra cuenta rechazado con 403, falta de token con 401, vehículo inexistente con 404 y fecha obligatoria ausente con 400. [Registro saneado](assets/chapter-5/subsanacion-20261129/local-http-qa-20261129.json). | Entorno local. |
| Telemetría | Se retiraron subtítulo técnico y etiquetas visibles `SIMULATED`; no se añadió texto de sustitución. | Los metadatos del contrato se conservan. |
| IoT Mobile | Aplicación independiente en el repositorio Iot-Blip; inicio de sesión, vehículo del usuario, límites, sensores y transmisión periódica. | Falta prueba de sensores en teléfono físico y despliegue autorizado. |
| Responsive | Capturas de landing, panel IoT e incidencias a anchura móvil de 390 px. | Evidencia local del navegador; no sustituye prueba en hardware físico. |
| Pruebas automatizadas | Backend: 11 tests sin fallos. IoT Mobile: 10 tests sin fallos, incluyendo aislamiento, interrupción, no solapamiento, 401 y no divulgación del token a otro origen. Frontend e IoT Mobile pasan lint y compilación. | Base de tests H2 y navegador headless. |
| MySQL | Conexión JDBC a `blip` verificada. Las 11 tablas fueron creadas desde los mappings actuales. Las incidencias con IDs 1 y 2 permanecen después de reiniciar Spring Boot; 14 comprobaciones de API sobre MySQL satisfactorias. | Entorno local, con captura de Workbench. No acredita persistencia de Railway. |

![Incidencia guardada después de recargar](assets/chapter-5/subsanacion-20261129/incidencia-guardada.jpg)

**Incidencia manual.** La incidencia «Inspección de batería» permanece visible tras recargar la aplicación local.

![Panel IoT sin etiquetas de prueba](assets/chapter-5/subsanacion-20261129/iot-desktop.jpg)

**Panel IoT.** Métricas y unidades sin subtítulo técnico ni etiquetas de simulación.

![IoT en pantalla móvil](assets/chapter-5/subsanacion-20261129/iot-mobile.jpg)

**Responsive del panel IoT.** Vista móvil de 390 px.

![Incidencias en pantalla móvil](assets/chapter-5/subsanacion-20261129/incidencias-mobile.jpg)

**Responsive de incidencias.** Vista móvil de 390 px.

![Landing en escritorio](assets/chapter-5/subsanacion-20261129/landing-desktop.jpg)

![Landing en pantalla móvil](assets/chapter-5/subsanacion-20261129/landing-mobile.jpg)

**Responsive de la landing.** Vista de escritorio y vista móvil de 390 px.

![Aplicación IoT independiente](assets/chapter-5/subsanacion-20261129/iot-device-mobile.jpg)

**IoT Mobile.** Aplicación independiente con el vehículo de la cuenta autenticada. Esta captura no acredita transmisión de sensores físicos.

![Panel IoT en tablet](assets/chapter-5/subsanacion-20261129/iot-tablet.jpg)

**Responsive de tablet.** Panel a 768 px, sin desbordamiento horizontal después de ajustar el flujo visual.

### Comprobación adicional con MySQL local

El 29/11/2026 se verificó el acceso autorizado y se sustituyó la base H2 temporal del proceso local por MySQL. Se registraron usuarios, vehículos, dispositivos, lecturas e incidencias mediante la API y se comprobó el aislamiento entre cuentas. Tras reiniciar Spring Boot, los IDs de incidencias [1, 2] permanecieron sin cambios. Las credenciales no forman parte de las evidencias.

- [Resultados de 14 comprobaciones HTTP sobre MySQL](assets/chapter-5/subsanacion-20261129/mysql-http-qa-20261129.json).
- [Resultado de persistencia después del reinicio](assets/chapter-5/subsanacion-20261129/mysql-persistence-20261129.json).
- [Tablas reales agrupadas por bounded context](assets/chapter-5/subsanacion-20261129/mysql-context-tables-20261129.tsv).

La captura nativa de Workbench complementa los registros técnicos anteriores y muestra la conexión local activa, el esquema `blip`, sus tablas y el resultado de la consulta por bounded context.

![Esquema blip y tablas por bounded context en MySQL Workbench](assets/chapter-5/subsanacion-20261129/mysql-workbench-blip-contexts.png)

**Evidencia MySQL local — 29/11/2026.** Captura directa de Workbench conectado a `127.0.0.1:3306`: esquema `blip`, 11 tablas y consulta que agrupa las tablas de los seis contextos originales y Vehicle Telemetry. La agrupación expresa la correspondencia con los módulos del backend; no representa bases de datos independientes por contexto.

## Anexo J. Auditoría de entrega final y alcance excluido

La auditoría del 29/11/2026 excluye actas/capturas de reuniones y sesiones administrativas ajenas, como Railway. Excluirlas no acredita una inspección de esos servicios. La aceptación se limita a pruebas, capturas y archivos efectivamente disponibles.

| Evidencia | Estado | Ubicación / siguiente acción |
|---|---|---|
| Cinco integrantes por Sprint 1–3 | Incorporada | Capturas GitHub y tablas de Development Evidence. |
| Código de Sprint 4 | Incorporado | 5.2.4, commits y PR #12/#19/#39. |
| MySQL y persistencia local | Comprobada | Workbench, once tablas e IDs conservados tras reinicio. |
| Responsive local | Comprobado | Landing y panel, 390/768 px, Anexo I. |
| Videos AV2 públicos | Comprobados | Descarga anónima, duración y decodificación completa; minutajes en 5.4 y Conclusiones. |
| IoT físico extremo a extremo | Falta | Captura o video desde teléfono HTTPS que muestre lectura, alerta/incidencia y panel. Requiere acceso al teléfono y permisos. |
| Validación autónoma y revalidación | Falta | Nuevas tareas ejecutadas por participantes; registrar ayudas, resultado y nueva evidencia. |
| Video de producto con IoT | Falta | Complementar la grabación AV2 con el alcance actual. |
| Despliegue actualizado | Por verificar | URL pública de IoT Mobile y prueba de CORS contra Railway; no exige acceso administrativo para capturar el resultado público. |
| Aprobaciones humanas de PR | Falta | Revisión real de compañeros; no se sustituye por capturas de commits. |


### Hallazgos de coherencia y recursos gráficos

Se comprobaron 66 recursos gráficos externos y todos respondieron con una imagen válida. Dos capturas históricas de Sprint 1 conservan el nombre anterior de organización 1ASI0729-8088-BLIP en la barra del navegador. Se preservan como evidencia histórica sin editar; no corresponden al NRC de la carátula actual, que es 7800.

La landing pública mantiene afirmaciones sobre consulta oficial, notificaciones por correo/WhatsApp y garantías de resultados que no se acreditan con el servicio actual de evaluación de fuentes. Se requiere alinear ese copy o aportar la implementación verificable; esta auditoría del informe no modificó la landing.

La reproducción en la landing y los archivos Drive fueron comprobados. Las capturas responsive públicas cubren landing y login, mientras las vistas operativas cuentan con capturas locales. Los accesos administrativos a Railway y las evidencias de reuniones quedan fuera del alcance solicitado.
