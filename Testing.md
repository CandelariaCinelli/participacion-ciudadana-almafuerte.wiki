Documentación de Testing y Calidad de Software — AlmaVota
Proyecto: AlmaVota · Asignatura: Verificación y Validación de Programas
Actualización: 01/11/2026 · Estado: cierre técnico con observaciones documentales
Documentos y seguimiento
- [Plan de Pruebas — Google Docs](https://docs.google.com/document/d/1YQta2p6GCTnS7T5DNLJ4rUhpcalUT5-BklxvD8YlcUg/edit)
- [Planilla de Casos de Prueba — Google Sheets](https://docs.google.com/spreadsheets/d/1eUIscV6nuDIKmIEZZzGw3fSIyLSvs8wI/edit?usp=sharing&ouid=114383076235281710569&rtpof=true&sd=true)
- [Matriz de Trazabilidad — Google Sheets](https://docs.google.com/spreadsheets/d/1eUIscV6nuDIKmIEZZzGw3fSIyLSvs8wI/edit?gid=1414412777#gid=1414412777)
- [Tablero de bugs y seguimiento — GitHub Projects](https://github.com/users/CandelariaCinelli/projects/1)
- [Issues del proyecto — GitHub](https://github.com/CandelariaCinelli/participacion-ciudadana-almafuerte/issues)
- [Video de Testing](https://canva.link/d9mkcvcyjofbq8w)

La documentación reúne 44 casos únicos. La planilla y sus evidencias pertenecen a la entrega de QA y no se incluyen en el repositorio Mercurial/Kallithea del código. Las diferencias entre requisitos iniciales e implementación vigente se registran como cambios de alcance.
Alcance actual
Se verifican autenticación y roles, registro y verificación de ciudadanos, propuestas, debates, comentarios, votación única y privada, resultados públicos, funciones del auditor, seguridad de API, restricciones de PostgreSQL, accesibilidad y presentación responsive.

Cambio de alcance: el voto privado confirma la operación mediante un mensaje y la consulta de participación; no genera comprobante PDF con la opción votada. Las capturas del modelo anterior no acreditan el modelo vigente.

<html>
<body>
<!--StartFragment--><html><head></head><body>
Nivel | Herramientas | Qué valida | Límite
-- | -- | -- | --
Backend | JUnit, Mockito, MockMvc, H2 | Servicios, permisos, reglas de negocio y respuestas HTTP | H2 no sustituye PostgreSQL
API / integración | Postman, Newman, PostgreSQL | Contratos REST, autenticación, votación, errores, persistencia | Las solicitudes de escritura se ejecutan solo en QA
Interfaz | Playwright / TypeScript | Roles, navegación, participación, visualización | Usa page.route y API simulada; no es E2E real de punta a punta
Accesibilidad | axe-core, teclado y prueba manual | Incidencias automáticas, foco y operabilidad | NVDA aún requiere respaldo completo
Persistencia | PostgreSQL / Flyway | V1-V2, índices, checks, unicidad y concurrencia | Base original únicamente lectura

</body></html><!--EndFragment-->
</body>
</html>

Resultados documentados
<html>
<body>
<!--StartFragment--><html><head></head><body>
Suite | Último resultado informado | Estado de evidencia
-- | -- | --
JUnit | 57/57 PASS | XML Surefire archivados
Playwright (mocks) | 30/30 PASS | Reportes JSON/TXT/HTML archivados
Newman PostgreSQL QA | 60 solicitudes / 76 aserciones PASS | Se informó ejecución; falta exportar el reporte de esa última corrida
Concurrencia CP-PER-05 | PASS: 200 + 409, una sola participación | Verificación sobre QA informada
Flyway | V1 y V2 validadas | Comprobación de esquema PostgreSQL informada

</body></html><!--EndFragment-->
</body>
</html>

Los resultados históricos de Newman con cinco fallos y de las suites reducidas se conservan como antecedentes, no como resultados vigentes. No se suman aserciones, solicitudes y casos de prueba.
Entornos de base de datos
- almavota_v2: base original, verificada solo lectura; revisión de 20 tablas, migraciones, índices y restricciones, sin cambios de datos.
- almavota_qa: base PostgreSQL utilizada para solicitudes con escritura, restricciones y concurrencia, con comprobación previa de current_database().
- H2: entorno aislado utilizado por los tests de backend.
No ejecutar Newman ni limpiezas sobre almavota_v2. Las credenciales deben permanecer en variables de entorno locales, fuera de GitHub y Mercurial.

Pruebas manuales
<html>
<body>
<!--StartFragment--><html><head></head><body>
Caso | Estado de revisión
-- | --
CP-COM-04: moderación/eliminación de comentario | PASS, con secuencia visual respaldada
CP-COM-05: responsive | PASS con observaciones; falta captura fija de 375 px con botones visibles
CP-RES-01: resultados públicos | PASS, barras con totales y porcentajes
CP-ACC-03: accesibilidad | COMPLETO; teclado y axe satisfactorios, NVDA completo.

</body></html><!--EndFragment-->
</body>
</html>
La clasificación y suficiencia por archivo constan en las hojas Inventario evidencias, Evidencia por caso y Evidencia automática de la planilla.
Ejecución reproducible
Backend — desde Backend:
.\mvnw.cmd test
Playwright — desde e2e:
npm ci
npx playwright test
npx playwright show-report
Newman: colección qa/postman/AlmaVota-Sprint4.postman_collection.json. Ejecutar únicamente con un entorno local válido y backend conectado a almavota_qa, verificando el destino antes de enviar operaciones de escritura. Exportar reportes CLI y JSON fuera del repositorio; no guardar secretos. Las opciones concretas dependen del entorno Postman.