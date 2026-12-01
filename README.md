<div class="report-cover" align="center">
<img src="docs/assets/cover/upc-logo.png" alt="Universidad Peruana de Ciencias Aplicadas" width="90">
<p>Universidad Peruana de Ciencias Aplicadas<br>Facultad de Ingeniería<br>Carrera de Ingeniería de Software<br>Ciclo 2026-2</p>
<p><strong>1ASI0729<br>Desarrollo de Aplicaciones Open Source</strong><br>NRC<br><strong>7800</strong></p>
<p><strong>Informe del Trabajo Final</strong><br>Docente<br><strong>Robles Fernández, Iván</strong><br>Equipo<br><strong>BLIP</strong><br>Proyecto<br><strong>FleetProof</strong><br><strong>Integrantes</strong></p>
<table class="cover-members" align="center">
<thead><tr><th>Código</th><th>Apellidos y Nombres</th></tr></thead>
<tbody>
<tr><td>U202311656</td><td>Reyes Limo, Sebastian</td></tr>
<tr><td>U202315007</td><td>Quintanilla Pozo, Gonzalo Samuel</td></tr>
<tr><td>U202311464</td><td>Gómez De La Torre, Rodrigo</td></tr>
<tr><td>U202316049</td><td>Morales Yapuchura, Jefferson Bayron</td></tr>
<tr><td>U202314216</td><td>Gorbeña Vargas, Eduardo Alexander</td></tr>
</tbody></table>
<p><strong>Período 202620<br>Noviembre 2026</strong></p>
</div>

---

## Integrantes

| Código | Apellidos y nombres | GitHub | Responsabilidad principal documentada |
|---|---|---|---|
| U202311656 | Reyes Limo, Sebastian | `llegastian11` | Team Leader, SCM, investigación, Fleet Management, `shared` y documentación |
| U202315007 | Quintanilla Pozo, Gonzalo Samuel | `GoldQP` | Lean UX, Identity and Access Management y apoyo en integración |
| U202311464 | Gómez De La Torre, Rodrigo | `rod670` | Requirements Specification y Report Management |
| U202316049 | Morales, Jefferson | `Fenfito` | UX Research y Vehicle Monitoring |
| U202314216 | Gorbeña Vargas, Eduardo Alexander | `EduardooGV` | Product Design, Landing Page y Vehicle Information |

Las responsabilidades anteriores resumen los aportes documentados durante AV1, TB1 y Sprint 3. La autoría definitiva de cada entrega se acredita mediante commits, ramas, Pull Requests, merges y evidencias enlazadas en el Capítulo V.

## Descripción del proyecto

FleetProof es una propuesta orientada principalmente a empresas peruanas que administran flotas pequeñas y medianas. Busca centralizar información documentaria de vehículos, conservar el historial de revisiones, explicar riesgos, detectar cambios y facilitar el seguimiento de observaciones mediante responsables y evidencias.

Como segmento complementario, considera propietarios y compradores de vehículos usados que necesitan interpretar antecedentes y realizar seguimiento posterior a una consulta.

La propuesta no debe confundirse con una fuente oficial ni con una certificación vehicular. Durante la etapa académica se utilizan datos ficticios y servicios simulados. La integración con fuentes externas oficiales requiere convenios, autorización y evidencia técnica independiente.

## Alcance funcional

El diseño original contempla seis bounded contexts; Sprint 4 incorpora Vehicle Telemetry:

| Bounded Context | Responsabilidad |
|---|---|
| Identity and Access Management | Acceso, registro, perfil y autorización de usuarios |
| Subscription Management | Planes, activación y estado de suscripciones simuladas |
| Vehicle Information | Registro y consulta de información básica de vehículos |
| Fleet Management | Organización de flotas, importación CSV y casos de resolución |
| Report Management | Reportes vehiculares, fuentes, hallazgos, riesgo y comparación histórica |
| Vehicle Monitoring | Ciclos de monitoreo, detección de cambios y alertas |
| Vehicle Telemetry | Dispositivos, lecturas, umbrales y anomalías IoT |

El frontend administrativo contiene los seis módulos originales, Vehicle Telemetry y el módulo transversal `shared`. IoT Mobile es una aplicación Angular independiente que consume el mismo backend. La existencia de una pantalla o módulo no acredita por sí sola que todos sus criterios de aceptación hayan sido validados.

## Arquitectura y tecnologías

| Producto | Tecnologías |
|---|---|
| Landing Page | HTML5, CSS3 y JavaScript |
| Frontend Web Application | Angular, TypeScript y Angular Material |
| API simulada | JSON Server con datos de demostración |
| Backend de AV2 | Java 21 LTS, Spring Boot, Spring Web MVC y Spring Data JPA. El cambio desde Java 25 consta en el [commit f68bf14](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend/commit/f68bf1454a7816af21f96af61f516f67ac818170). |
| Documentación de API | OpenAPI mediante Swagger UI |
| Persistencia de AV2 | MySQL para desarrollo local y configuración de producción; H2 únicamente para pruebas automatizadas. La persistencia local se comprobó con escritura y reinicio de Spring Boot. |
| Arquitectura | Monolito modular organizado con Domain-Driven Design y bounded contexts |

Los diagramas de arquitectura del Capítulo IV representan el diseño objetivo. La API simulada, los conectores oficiales, pagos, notificaciones, tareas programadas y persistencia de producción deben distinguirse de las funcionalidades efectivamente implementadas y verificadas.

## Repositorios y despliegues

| Producto | Repositorio o URL | Estado documentado |
|---|---|---|
| Project Report | [blip-fleetproof-project-report](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report) | Correcciones de capítulos 1–5 integradas en `develop` |
| Landing Page | [Repositorio](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-LandingPage) | Versión AV1 documentada |
| Landing Page publicada | [fleetproof-landingpage.netlify.app](https://fleetproof-landingpage.netlify.app/) | Publicación histórica documentada; verificar antes de la entrega final |
| Frontend Web Application | [blip-fleetproof-frontend](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-frontend) | Seis bounded contexts integrados en `develop` |
| Frontend publicado | [blip-fleetproof.netlify.app](https://blip-fleetproof.netlify.app/) | Publicación documentada en Netlify |
| Fake API | [blip-fleetproof-fake-api](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-fake-api) | JSON Server para demostración; no equivale al backend definitivo |
| Fake API desplegada | [fleetproof-fake-api.onrender.com](https://fleetproof-fake-api.onrender.com/) | URL documentada; disponibilidad y contratos deben verificarse antes de la entrega |
| Backend Spring Boot | [blip-fleetproof-backend](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend) | Seis contextos integrados en AV2. PR y autoría contrastados en el Anexo G. |

## Estado por entrega

### AV1 — Sprint 1

- Perfil de la startup y solución.
- Lean UX Process y Lean UX Canvas.
- Competitive Analysis, entrevistas y Needfinding.
- Big Picture Event Storming y Ubiquitous Language.
- User Stories, Acceptance Criteria y Product Backlog inicial.
- Product Design y Landing Page v1.0.0.
- Corrección del NRC a 7800.

### TB1 — Sprint 2

- Frontend Angular organizado inicialmente por bounded contexts.
- Uso de Angular Material, internacionalización y diseño adaptable.
- API simulada mediante JSON Server.
- Evidencias locales de acceso, vehículos, reportes, monitoreo, alertas, flotas y perfil.
- Despliegues documentados en Netlify y Render.
- Historial de ramas, commits, Pull Requests y contribuciones.

Las capturas acreditan las pantallas visibles en el momento de la demostración, pero no sustituyen pruebas completas de aceptación.

### Sprint 3 — Correcciones y validación

- Capítulo I: beneficios esperados diferenciados de resultados medidos y priorización del segmento empresarial.
- Capítulo II: evidencia reorganizada por entrevista y análisis diferenciado por segmento.
- Capítulo III: criterios de aceptación ampliados y matriz inicial de trazabilidad.
- Capítulo IV: diagramas alineados con Angular, Spring Boot, Spring Data JPA y persistencia relacional. El despliegue del Sprint 3 usa MySQL.
- Capítulo V: configuración, convenciones, planificación, despliegue y colaboración revisados.
- Frontend: seis bounded contexts integrados en `develop`, incluido Subscription Management.
- Validación: dos sesiones moderadas documentadas con Cristhian Amaya y Roxana Limo.
- Backend: Spring Boot y MySQL desplegados en Railway con Swagger y OpenAPI públicos.

Las sesiones de Sprint 3 fueron demostraciones moderadas: el moderador controló la aplicación. Por ello, recogen comprensión, comentarios e intención de uso, pero no miden todavía la ejecución autónoma ni el tiempo por tarea.

## Estado actual de validación

| Aspecto | Estado | Observación |
|---|---|---|
| Segmento empresarial prioritario | Documentado | Empresas con flotas pequeñas y medianas; particulares como segmento complementario |
| Problema y propuesta de valor | Documentado | Sustentados mediante entrevistas y análisis del dominio |
| Frontend integrado | Configuración Angular dirigida a Spring Boot | Los datos vehiculares de demostración y la activación QR conservan carácter simulado. La aceptación por historia requiere resultados de prueba. |
| Pruebas autónomas de usabilidad | Pendiente | Las sesiones actuales fueron operadas por el moderador |
| Hipótesis de innovación | Formuladas | Falta medir tiempo, errores o mejora de trazabilidad frente al proceso actual |
| Fuentes oficiales | No integradas | La demostración utiliza datos ficticios y Source Fixtures |
| Backend definitivo | Desplegado en Railway | La app pública apunta a Railway. Se verificó una consulta de lectura desde Netlify. |
| Swagger | Público en Railway | [Swagger UI](https://blip-fleetproof-backend-production.up.railway.app/swagger-ui/index.html) |

## Checklist de cierre de la entrega

- [x] Completar el Sprint Backlog y el refinamiento de US08, US09 y US11; responsables T33–T35 y revisión T28 documentados.
- [x] Incorporar la matriz de historia, tarea, responsable, commit/PR y prueba en 5.2.4. La aceptación autónoma permanece abierta.
- [x] Incorporar los aportes de los cinco integrantes en Student Outcome, conclusiones y retrospectiva, conservando AV1, TB1 y AV2.
- [x] Documentar arquitectura MySQL e IoT y separar fuentes oficiales no integradas de datos declarados o configurados.
- [x] Adjuntar resultados HTTP, tests y persistencia local en MySQL, con capturas de Workbench e incidencias.
- [x] Verificar acceso público a landing, frontend, Swagger y videos; incorporar capturas responsive de las vistas comprobadas.
- [x] Registrar minutajes y decodificación completa de About-the-Product y About-the-Team; complementarios audiovisuales disponibles en Drive.
- [x] Preparar y publicar releases v4.0.0 de informe, frontend y backend, con el PDF del informe.
- [ ] Completar pruebas autónomas y revalidación con participantes.
- [ ] Comprobar sensores en teléfono físico y transmisión desde el despliegue público de IoT Mobile.
- [ ] Completar aceptación de CSV, comparación histórica y cierre de casos con evidencia.
- [ ] Acreditar revisiones humanas de PR y alinear afirmaciones de la landing con integraciones demostradas.

## Tabla de contenidos

- [Registro de versiones y colaboración](docs/00-report-control.md)
- [Student Outcome](docs/01-student-outcome.md)
- [Capítulo I: Introducción](docs/02-chapter-1-introduction.md)
- [Capítulo II: Requirements Elicitation & Analysis](docs/03-chapter-2-requirements-elicitation-analysis.md)
- [Capítulo III: Requirements Specification](docs/04-chapter-3-requirements-specification.md)
- [Capítulo IV: Product Design](docs/05-chapter-4-product-design.md)
- [Capítulo V: Product Implementation, Validation & Deployment](docs/06-chapter-5-implementation-validation-deployment.md)
- [Video About the Product](https://drive.google.com/file/d/1k0bitM5iUU-4UJTjsc9pVj1xav-0AAPJ/view?usp=sharing)
- [Video About the Team](https://drive.google.com/file/d/1_nJ6RfL8EJEy9pMxYwACRxUXkV4gmNjI/view?usp=sharing)
- [Conclusiones](docs/07-conclusions.md)
- [Bibliografía](docs/08-bibliography.md)
- [Anexos](docs/09-annexes.md)

## Criterio de evidencia

Una funcionalidad se considera:

- **Diseñada:** cuando aparece en diagramas, wireframes o historias.
- **Implementada:** cuando existe código ejecutable integrado en el repositorio correspondiente.
- **Simulada:** cuando funciona con datos ficticios, JSON Server o adaptadores de demostración.
- **Validada:** cuando posee criterios de aceptación ejecutados y evidencia reproducible.
- **Desplegada:** cuando existe una URL pública verificada y una evidencia fechada de funcionamiento.

Esta clasificación evita presentar funcionalidades diseñadas o simuladas como resultados terminados o integraciones oficiales.

## Subsanación documental AV2

La revisión local del 29/11/2026 incorpora [evidencia individual de GitHub y matriz de seguimiento](docs/09-annexes.md#anexo-g-subsanación-documental-y-evidencia-github-de-av2). Las [pruebas y accesos pendientes](docs/09-annexes.md#anexo-h-checklist-de-evidencias-por-completar) conservan su estado hasta contar con resultados verificables.

## Entrega final — Sprint 4

La sección [5.2.4](docs/06-chapter-5-implementation-validation-deployment.md#524-sprint-4) reúne planificación, backlog, cambios, pruebas y retrospectiva del alcance IoT, autenticación e incidencias. Las evidencias distinguen la ejecución local de los despliegues históricos.

Releases de entrega: [informe v4.0.0](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-project-report/releases/tag/v4.0.0), [frontend v4.0.0](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-frontend/releases/tag/v4.0.0) y [backend v4.0.0](https://github.com/1ASI0729-7800-BLIP/blip-fleetproof-backend/releases/tag/v4.0.0).
