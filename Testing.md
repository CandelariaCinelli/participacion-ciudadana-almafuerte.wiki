# Documentación de Testing y Calidad de Software - AlmaVota

En esta sección se encuentra la documentación oficial correspondiente al ciclo de pruebas y validación de la plataforma **AlmaVota**.

[Plan de Pruebas](https://docs.google.com/document/d/1YQta2p6GCTnS7T5DNLJ4rUhpcalUT5-BklxvD8YlcUg/edit?tab=t.0#heading=h.r6wqda7h3n9c)
[Planilla de Casos de Prueba](https://docs.google.com/spreadsheets/d/1Sko6FZncTdZni6r4g2NGG24pQjxWDglG/edit?gid=1952750266#gid=1952750266)
[Reporte de Bugs](https://github.com/users/CandelariaCinelli/projects/1)
[Matriz de Trazabilidad](https://docs.google.com/spreadsheets/d/1Sko6FZncTdZni6r4g2NGG24pQjxWDglG/edit?gid=208875240#gid=208875240)

## Tablero de Seguimiento
Las incidencias y tareas de QA se gestionan mediante el tablero Kanban del proyecto en la columna **Testing / QA**.

### Estrategia de automatización
AlmaVota aplica la pirámide de pruebas: lógica y permisos en JUnit/Mockito (32 pruebas PASS, H2/mocks); contratos HTTP en Postman/Newman (19 aserciones, 5 FAIL); interfaz crítica en Playwright/TypeScript con API simulada (19 PASS informados en suite final); accesibilidad automática con axe-core/Playwright (3 PASS). Las cantidades de ejecuciones parciales no se suman como casos nuevos. Se automatizan escenarios repetitivos y deterministas; no se automatizan exploración, usabilidad y revisiones manuales. No se incorporarán nuevas pruebas en esta entrega.

### Cómo ejecutar
**Backend** (PowerShell, carpeta `Backend`): `./mvnw.cmd test`.
**Playwright** (carpeta `e2e`): `npm ci`, `npx playwright test`, `npx playwright show-report`.
**Newman:** ejecutar únicamente en entorno de prueba descartable con variables y tokens válidos; conservar el reporte histórico con 5 FAIL. No ejecutar limpiezas sobre PostgreSQL compartido. El comando exacto requiere confirmar los nombres reales de la colección y el entorno del repositorio.
**Variables de entorno:** `ALMAVOTA_JWT_SECRET` y credenciales bootstrap privilegiadas, configuradas localmente; no publicar secretos.

### Resultados
- Backend 27/10/2026: 32 PASS; subconjunto 12 PASS (no sumar).
- Playwright 23/10/2026: 7 PASS, 2 FAIL.
- Playwright 27/10/2026: participación 3 PASS; roles 10 PASS; accesibilidad 3 PASS; suite global 19 PASS según reporte del agente.
- Newman: 19 aserciones, 5 FAIL; BUG-QA-01 a BUG-QA-05 abiertos.
- Adjuntar aquí enlaces reales a capturas y reportes HTML/Drive.

### Accesibilidad
Se ejecutaron 3 pruebas automáticas axe/Playwright con resultado PASS. No se cuenta con evidencia de Lighthouse, revisión manual integral o Android. Por tanto no se afirma cumplimiento completo de WCAG 2.2 AA. No se identificaron tres defectos de accesibilidad confirmados en las evidencias disponibles; no se crearán bugs ficticios. Adjuntar enlace al informe de accesibilidad y a Issues reales etiquetados `accesibilidad`, si existen.

### Limitaciones y cierre académico
Los cinco fallos de Newman permanecen abiertos y sin reejecución. La suite Playwright usa API simulada y la de backend H2/mocks. No se acredita cobertura porcentual ni todos los flujos CRUD mínimos. Se documenta el alcance realmente ejecutado sin incorporar pruebas nuevas.