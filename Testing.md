<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Documentación de Testing y Calidad de Software — AlmaVota</span></h1><h2><span>1. Introducción</span></h2><p><span>Esta sección contiene la documentación correspondiente al proceso de testing, verificación y validación de </span><strong><span>AlmaVota</span></strong><span>, plataforma digital de participación ciudadana destinada a la Municipalidad de Almafuerte.</span></p><p><span>El objetivo del proceso de QA (Quality Assurance) es comprobar el correcto funcionamiento del sistema, identificar defectos, verificar reglas de negocio y garantizar la trazabilidad entre los requisitos, los casos de prueba y las evidencias obtenidas.</span></p><p><span>Durante el desarrollo se realizaron modificaciones funcionales, técnicas y de seguridad. Por este motivo, los casos de prueba fueron revisados y adaptados a la implementación vigente del proyecto.</span></p><p><span>La documentación conserva los resultados históricos para permitir comparar las ejecuciones iniciales con las posteriores correcciones.</span></p><h2><span>2. Documentación y trazabilidad</span></h2><p><span>Los principales documentos de calidad se encuentran disponibles en los siguientes enlaces:</span></p>
Documento | Acceso
-- | --
Plan de Pruebas | Google Docs
Planilla de Casos de Prueba | Google Sheets
Matriz de Trazabilidad | Google Sheets
Reporte y seguimiento de Bugs | GitHub Projects

<p><span>CP-COM-05 cuenta con evidencia de adaptación responsive, aunque se recomienda completar la captura a 375 px con los botones de votación visibles.</span></p><p><span>CP-ACC-03 presenta resultados satisfactorios de navegación por teclado y controles automáticos de axe-core, pero la verificación completa mediante NVDA todavía requiere documentación adicional.</span></p><p><span>Las evidencias se administran mediante Google Drive y se relacionan con los casos de prueba correspondientes. Las capturas históricas y las evidencias obsoletas se mantienen diferenciadas de las ejecuciones vigentes.</span></p><h2><span>7. Gestión de defectos y seguimiento</span></h2><p><span>Las incidencias se registran y relacionan con los casos de prueba mediante GitHub Issues y el tablero de seguimiento del proyecto.</span></p><p><span>Durante el desarrollo se identificaron fallos vinculados con autenticación, permisos, votos duplicados, eliminación de entidades, comportamiento visual y serialización de respuestas.</span></p><p><span>Entre las correcciones realizadas se destacan:</span></p><ul><li><p><strong><span>BUG-NEW-01:</span></strong><span> se corrigió la eliminación de ciudadanos con participaciones, reemplazando el error HTTP 500 por HTTP 409 Conflict y preservando el historial.</span></p></li><li><p><strong><span>BUG-NEW-02:</span></strong><span> se corrigió la respuesta del endpoint de consulta individual de ciudadanos mediante DTO para evitar problemas de serialización JPA.</span></p></li><li><p><strong><span>BUG-E2E-03:</span></strong><span> se actualizó una prueba de Playwright que conservaba expectativas visuales anteriores al rediseño.</span></p></li><li><p><span>Se revisaron los fallos históricos de Newman, asociados a diferencias de autenticación, permisos y reglas de negocio.</span></p></li></ul><p><span>Los defectos históricos se conservan como parte del proceso de mejora. Su cierre administrativo debe corresponder con evidencias de reejecución y el estado real de cada Issue.</span></p><h2><span>8. Seguridad y privacidad</span></h2><p><span>La estrategia de QA incorporó verificaciones relacionadas con:</span></p><ul><li><p><span>Control de acceso según los roles Ciudadano, Administrador y Auditor.</span></p></li><li><p><span>Validación administrativa de ciudadanos antes de votar.</span></p></li><li><p><span>Prevención del voto duplicado.</span></p></li><li><p><span>Rechazo de operaciones no autorizadas mediante respuestas HTTP 401 y 403.</span></p></li><li><p><span>Protección de votaciones con registros existentes.</span></p></li><li><p><span>Privacidad de la opción elegida y de la identidad del votante en las respuestas públicas.</span></p></li><li><p><span>Integridad referencial y restricciones de base de datos.</span></p></li></ul><p><span>El modelo vigente de votación es privado y no genera el comprobante PDF de las primeras versiones del proyecto. Esta modificación se registra como cambio de alcance respecto de las historias de usuario iniciales.</span></p><p><span>Se identificaron riesgos residuales asociados a estructuras heredadas de la base de datos y a posibles correlaciones internas, que deben seguir documentados sin afirmar que existe una exposición de identidad no demostrada.</span></p><h2><span>9. Cómo ejecutar las pruebas</span></h2><h3><span>Backend — JUnit</span></h3><p><span>Desde la carpeta </span><code><span>Backend</span></code><span>, ejecutar:</span></p><pre><code><span>.\mvnw.cmd test</span></code></pre><p><span>Los reportes se generan en </span><code><span>Backend/target/surefire-reports/</span></code><span>.</span></p><h3><span>Frontend — Playwright</span></h3><p><span>Desde la carpeta </span><code><span>e2e</span></code><span>, instalar dependencias y ejecutar:</span></p><pre><code><span>npm ci
npx playwright test
npx playwright show-report</span></code></pre><p><span>La suite utiliza mocks y no requiere ejecutar escrituras sobre la base original.</span></p><h3><span>API — Newman</span></h3><p><span>La colección utilizada es:</span></p><p><code><span>qa/postman/AlmaVota-Sprint4.postman_collection.json</span></code></p><p><span>Debe ejecutarse con el backend configurado para </span><code><span>almavota_qa</span></code><span>, variables de entorno locales y tokens válidos.</span></p><p><span>Antes de ejecutar las pruebas se debe comprobar la base de datos de destino.</span></p><p><span>Los reportes deben exportarse y almacenarse fuera de los archivos versionados del proyecto, sin incluir secretos.</span></p><p><span>No deben ejecutarse pruebas de escritura ni procedimientos de limpieza sobre </span><code><span>almavota_v2</span></code><span>.</span></p><h2><span>10. Accesibilidad y limitaciones</span></h2><p><span>Las verificaciones automáticas de accesibilidad se realizaron con axe-core y Playwright. También se comprobó manualmente el comportamiento del foco y la navegación mediante teclado.</span></p><p><span>Estas pruebas no permiten afirmar un cumplimiento integral de WCAG 2.2 AA.</span></p><p><span>Se mantienen como limitaciones:</span></p><ul><li><p><span>La suite Playwright utiliza API simulada.</span></p></li><li><p><span>No se dispone de una suite E2E completa conectada al backend y PostgreSQL.</span></p></li><li><p><span>Algunas evidencias visuales corresponden a versiones anteriores y requieren actualización.</span></p></li><li><p><span>La prueba completa con NVDA continúa pendiente de evidencia suficiente.</span></p></li><li><p><span>Las verificaciones sobre dispositivos móviles reales no forman parte de los resultados acreditados.</span></p></li><li><p><span>No se informa un porcentaje global de cobertura del código.</span></p></li></ul><h2><span>11. Estado de cierre de QA</span></h2><p><strong><span>Estado general: listo con observaciones.</span></strong></p><p><span>La plataforma cuenta con pruebas automatizadas de backend, API y frontend, validaciones de integridad en PostgreSQL y pruebas manuales documentadas.</span></p><p><span>Las principales reglas de negocio fueron verificadas, incluyendo autorización por roles, voto único, privacidad de respuestas, moderación y restricciones de eliminación.</span></p><p><span>Antes del cierre documental definitivo corresponde completar los reportes faltantes, actualizar las evidencias desactualizadas, reconciliar los Issues con la trazabilidad y finalizar la verificación del tablero Kanban.</span></p><p><span>El proceso de testing permitió detectar defectos, aplicar correcciones y demostrar mejoras progresivas en la calidad de AlmaVota.</span></p><div><hr></div><p><strong><span>Última actualización documental:</span></strong><span> 01/11/2026</span><br><strong><span>Proyecto:</span></strong><span> AlmaVota</span><br><strong><span>Asignatura:</span></strong><span> Verificación y Validación de Programas</span><br><strong><span>Metodología:</span></strong><span> Testing manual, automatizado y de integración con trazabilidad de casos y defectos.</span></p></body></html><!--EndFragment-->
</body>
</html># Documentación de Testing y Calidad de Software — AlmaVota

## 1. Introducción

Esta sección contiene la documentación correspondiente al proceso de testing, verificación y validación de **AlmaVota**, plataforma digital de participación ciudadana destinada a la Municipalidad de Almafuerte.

El objetivo del proceso de QA (Quality Assurance) es comprobar el correcto funcionamiento del sistema, identificar defectos, verificar reglas de negocio y garantizar la trazabilidad entre los requisitos, los casos de prueba y las evidencias obtenidas.

Durante el desarrollo se realizaron modificaciones funcionales, técnicas y de seguridad. Por este motivo, los casos de prueba fueron revisados y adaptados a la implementación vigente del proyecto.

La documentación conserva los resultados históricos para permitir comparar las ejecuciones iniciales con las posteriores correcciones.

## 2. Documentación y trazabilidad

Los principales documentos de calidad se encuentran disponibles en los siguientes enlaces:

| Documento | Acceso |
|---|---|
| Plan de Pruebas | [[Google Docs](https://docs.google.com/document/d/1YQta2p6GCTnS7T5DNLJ4rUhpcalUT5-BklxvD8YlcUg/edit)](https://docs.google.com/document/d/1YQta2p6GCTnS7T5DNLJ4rUhpcalUT5-BklxvD8YlcUg/edit) |
| Planilla de Casos de Prueba | [[Google Sheets](https://docs.google.com/spreadsheets/d/1Sko6FZncTdZni6r4g2NGG24pQjxWDglG/edit?gid=1952750266#gid=1952750266)](https://docs.google.com/spreadsheets/d/1Sko6FZncTdZni6r4g2NGG24pQjxWDglG/edit?gid=1952750266#gid=1952750266) |
| Matriz de Trazabilidad | [[Google Sheets](https://docs.google.com/spreadsheets/d/1Sko6FZncTdZni6r4g2NGG24pQjxWDglG/edit?gid=208875240#gid=208875240)](https://docs.google.com/spreadsheets/d/1Sko6FZncTdZni6r4g2NGG24pQjxWDglG/edit?gid=208875240#gid=208875240) |
| Reporte y seguimiento de Bugs | [[GitHub Projects](https://github.com/users/CandelariaCinelli/projects/1)](https://github.com/users/CandelariaCinelli/projects/1) |

La planilla contiene 44 casos de prueba únicos, distribuidos entre autenticación, propuestas, votación, resultados, comunicación, accesibilidad, seguridad y persistencia.

Los resultados se clasifican como PASS, FAIL, NOT RUN o parciales, según la ejecución realizada y la suficiencia de la evidencia disponible.

La documentación de testing se mantiene separada del repositorio de código gestionado mediante Mercurial y Kallithea.

## 3. Estrategia de pruebas

Se utilizó una estrategia basada en distintos niveles de la pirámide de testing, combinando pruebas automatizadas y manuales.

**Pruebas de backend — JUnit y Mockito**

Se verificaron servicios, reglas de negocio, validaciones, permisos, respuestas HTTP y comportamientos ante situaciones incorrectas.

Las pruebas automatizadas utilizan H2 para mantener un entorno reproducible y aislado.

**Pruebas de API — Postman y Newman**

Se verificaron endpoints REST, autenticación, autorización, operaciones CRUD, emisión de votos, prevención de duplicados, integridad de respuestas y manejo de errores HTTP.

Las ejecuciones de integración se realizaron sobre PostgreSQL utilizando la base de QA `almavota_qa`.

**Pruebas de interfaz — Playwright y TypeScript**

Se verificaron flujos de navegación, autenticación por roles, participación ciudadana, comportamiento visual y restricciones de acceso.

La suite emplea respuestas de API simuladas mediante mocks. Por lo tanto, valida el comportamiento del frontend, pero no constituye una prueba E2E completa contra PostgreSQL.

**Pruebas de accesibilidad — axe-core y verificación manual**

Se incorporaron controles automáticos de accesibilidad y pruebas manuales de navegación por teclado, foco visible y adaptación de la interfaz.

Las pruebas con lector de pantalla requieren evidencia adicional para declarar completamente validado el caso correspondiente.

**Pruebas manuales y exploratorias**

Se realizaron verificaciones de eliminación de comentarios, visualización responsive, resultados públicos y accesibilidad. Estas pruebas permiten observar aspectos visuales y de usabilidad que no quedan completamente cubiertos por la automatización.

## 4. Resultados de las pruebas automatizadas

Últimos resultados informados durante el cierre técnico de QA, entre el 31/10/2026 y el 01/11/2026:

| Herramienta | Resultado | Entorno |
|---|---|---|
| JUnit / Mockito | 57/57 pruebas aprobadas | Backend con H2 |
| Newman | 60 solicitudes, 76 aserciones aprobadas, según la última ejecución informada | PostgreSQL `almavota_qa` |
| Playwright | 30/30 pruebas aprobadas | Frontend con API simulada |
| Flyway | V1 y V2 aplicadas y validadas | PostgreSQL |
| Prueba de concurrencia CP-PER-05 | PASS | PostgreSQL QA |

**Estado de las evidencias automáticas:** los reportes XML de JUnit y los reportes de Playwright se encuentran archivados localmente. La última ejecución informada de Newman requiere generar y conservar un reporte exportado para completar su respaldo documental.

Las cantidades representan ejecuciones de herramientas diferentes y no deben sumarse como si fueran casos de prueba únicos.

## 5. Validación de PostgreSQL

Se realizaron verificaciones sobre dos entornos separados.

**Base original: `almavota_v2`**

Se utilizó exclusivamente para consultas de lectura, comprobación de tablas, índices, restricciones, migraciones Flyway y ausencia de participaciones duplicadas.

Se verificaron 20 tablas y las migraciones V1 y V2, sin modificar los datos originales.

**Base de QA: `almavota_qa`**

Se utilizó para ejecutar pruebas que requieren operaciones de escritura, incluyendo registro, creación de propuestas, emisión de votos, comentarios, verificaciones administrativas y eliminaciones.

Se comprobaron restricciones de integridad mediante transacciones con rollback y se validó la prevención de votos duplicados.

En CP-PER-05 se ejecutaron solicitudes concurrentes para una misma votación, obteniendo una respuesta exitosa y una respuesta de conflicto HTTP 409, con una única participación persistida.

Esta separación permitió validar el comportamiento sobre PostgreSQL sin alterar la base principal del proyecto.

## 6. Pruebas manuales y evidencias

Durante la etapa de cierre se realizaron las siguientes verificaciones:

| Caso | Funcionalidad | Resultado |
|---|---|---|
| CP-COM-04 | Eliminación de comentarios por administrador | PASS |
| CP-COM-05 | Visualización responsive | PASS con observaciones |
| CP-RES-01 | Visualización pública de resultados | PASS |
| CP-ACC-03 | Accesibilidad con teclado y lector de pantalla | Parcial |

CP-COM-05 cuenta con evidencia de adaptación responsive, aunque se recomienda completar la captura a 375 px con los botones de votación visibles.

CP-ACC-03 presenta resultados satisfactorios de navegación por teclado y controles automáticos de axe-core, pero la verificación completa mediante NVDA todavía requiere documentación adicional.

Las evidencias se administran mediante Google Drive y se relacionan con los casos de prueba correspondientes. Las capturas históricas y las evidencias obsoletas se mantienen diferenciadas de las ejecuciones vigentes.

## 7. Gestión de defectos y seguimiento

Las incidencias se registran y relacionan con los casos de prueba mediante GitHub Issues y el tablero de seguimiento del proyecto.

Durante el desarrollo se identificaron fallos vinculados con autenticación, permisos, votos duplicados, eliminación de entidades, comportamiento visual y serialización de respuestas.

Entre las correcciones realizadas se destacan:

- **BUG-NEW-01:** se corrigió la eliminación de ciudadanos con participaciones, reemplazando el error HTTP 500 por HTTP 409 Conflict y preservando el historial.
- **BUG-NEW-02:** se corrigió la respuesta del endpoint de consulta individual de ciudadanos mediante DTO para evitar problemas de serialización JPA.
- **BUG-E2E-03:** se actualizó una prueba de Playwright que conservaba expectativas visuales anteriores al rediseño.
- Se revisaron los fallos históricos de Newman, asociados a diferencias de autenticación, permisos y reglas de negocio.

Los defectos históricos se conservan como parte del proceso de mejora. Su cierre administrativo debe corresponder con evidencias de reejecución y el estado real de cada Issue.

## 8. Seguridad y privacidad

La estrategia de QA incorporó verificaciones relacionadas con:

- Control de acceso según los roles Ciudadano, Administrador y Auditor.
- Validación administrativa de ciudadanos antes de votar.
- Prevención del voto duplicado.
- Rechazo de operaciones no autorizadas mediante respuestas HTTP 401 y 403.
- Protección de votaciones con registros existentes.
- Privacidad de la opción elegida y de la identidad del votante en las respuestas públicas.
- Integridad referencial y restricciones de base de datos.

El modelo vigente de votación es privado y no genera el comprobante PDF de las primeras versiones del proyecto. Esta modificación se registra como cambio de alcance respecto de las historias de usuario iniciales.

Se identificaron riesgos residuales asociados a estructuras heredadas de la base de datos y a posibles correlaciones internas, que deben seguir documentados sin afirmar que existe una exposición de identidad no demostrada.

## 9. Cómo ejecutar las pruebas

### Backend — JUnit

Desde la carpeta `Backend`, ejecutar:

```powershell
.\mvnw.cmd test
```

Los reportes se generan en `Backend/target/surefire-reports/`.

### Frontend — Playwright

Desde la carpeta `e2e`, instalar dependencias y ejecutar:

```powershell
npm ci
npx playwright test
npx playwright show-report
```

La suite utiliza mocks y no requiere ejecutar escrituras sobre la base original.

### API — Newman

La colección utilizada es:

`qa/postman/AlmaVota-Sprint4.postman_collection.json`

Debe ejecutarse con el backend configurado para `almavota_qa`, variables de entorno locales y tokens válidos.

Antes de ejecutar las pruebas se debe comprobar la base de datos de destino.

Los reportes deben exportarse y almacenarse fuera de los archivos versionados del proyecto, sin incluir secretos.

No deben ejecutarse pruebas de escritura ni procedimientos de limpieza sobre `almavota_v2`.

## 10. Accesibilidad y limitaciones

Las verificaciones automáticas de accesibilidad se realizaron con axe-core y Playwright. También se comprobó manualmente el comportamiento del foco y la navegación mediante teclado.

Estas pruebas no permiten afirmar un cumplimiento integral de WCAG 2.2 AA.

Se mantienen como limitaciones:

- La suite Playwright utiliza API simulada.
- No se dispone de una suite E2E completa conectada al backend y PostgreSQL.
- Algunas evidencias visuales corresponden a versiones anteriores y requieren actualización.
- La prueba completa con NVDA continúa pendiente de evidencia suficiente.
- Las verificaciones sobre dispositivos móviles reales no forman parte de los resultados acreditados.
- No se informa un porcentaje global de cobertura del código.

## 11. Estado de cierre de QA

**Estado general: listo con observaciones.**

La plataforma cuenta con pruebas automatizadas de backend, API y frontend, validaciones de integridad en PostgreSQL y pruebas manuales documentadas.

Las principales reglas de negocio fueron verificadas, incluyendo autorización por roles, voto único, privacidad de respuestas, moderación y restricciones de eliminación.

Antes del cierre documental definitivo corresponde completar los reportes faltantes, actualizar las evidencias desactualizadas, reconciliar los Issues con la trazabilidad y finalizar la verificación del tablero Kanban.

El proceso de testing permitió detectar defectos, aplicar correcciones y demostrar mejoras progresivas en la calidad de AlmaVota.

---

**Última actualización documental:** 01/11/2026  
**Proyecto:** AlmaVota  
**Asignatura:** Verificación y Validación de Programas  
**Metodología:** Testing manual, automatizado y de integración con trazabilidad de casos y defectos.