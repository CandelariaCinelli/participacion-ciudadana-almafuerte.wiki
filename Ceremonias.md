# Sprint 1 – Planning

Proyecto: AlmaVota
Período estimado: 08/03/2026 al 19/03/2026

Objetivo del Sprint

Definir la idea general del proyecto, organizar el equipo de trabajo y construir la documentación inicial necesaria para establecer las bases funcionales y organizativas del sistema.


**Sprint 1** 

Dayly 25/03/2026
* Organización de los grupos
* Se define el líder del grupo.
* Pensar en el tema para el proyecto

 Dayly 08/04/2026
El grupo redacto: 
* Lista de funcionalidades para el proyecto propuesto.
* Historias de usuario
* Información sobre proyectos similares(https://docs.google.com/document/d/1gUN080q-hn9u2-kySv4cBZ5USD3vveWVCeokhUvOJfs/edit?usp=drive_link)

Dayly 15/04/2026
En clases el grupo realizo lo siguiente: 
* Se definió un nombre para el proyecto (AlmaVota), una descripción corta, y una descripción larga
(https://docs.google.com/document/d/13JEB2b3qnRc9oWn55gEXcBVfNk7hbCmzFpUs0AWUQTc/edit?usp=drive_link)
* Se establecieron los diferentes perfiles de usuarios (o roles) del proyecto.
(https://docs.google.com/document/d/1j-RitmfBsYNFkhWGHuv7td6u4CDHypDJYAo432fFZh0/edit?usp=drive_link)
* Se completo la redacción de las funcionalidades y de las historias de usuario principales.(https://docs.google.com/document/d/1pHJjuKGUykJ0hLdTQs3xosKya1o8hkte-X10dkIojZE/edit?usp=drive_link)
* Se realizo una primera versión de lo que podría ser el modelo de negocios del proyecto.(https://docs.google.com/document/d/1SrBex996nQnKlGM6jia7TmzYmY4bfFAVL_oEaNUkpbI/edit?usp=drive_link)

 Dayly 19/04/2026
Se realiza la primera entrega de toda la documentación

**Sprint 2** 
# Sprint 2 – Planning

Proyecto: AlmaVota
Período estimado: 20/03/2026 al 10/05/2026

Objetivo del Sprint

Diseñar la estructura funcional y técnica del sistema mediante prototipos visuales, diagramas UML y definición inicial de la API backend para dejar preparada la etapa de desarrollo.


Dayly 20/04/2026
Se crean bocetos (simples tipo [wireframe] de cada pantalla/página utilizando la plataforma Penpot.
Se comienza con la construcción de diagramas de casos de uso en base a los documentos de funcionalidades, perfiles e historias de usuario.

 Dayly 27/04/2026
Se comienza la construcción de diagramas dinámicos: de actividad y de secuencia.

 Dayly 04/05/2026
 Se empieza el diseño API backend

 Dayly 10/05/2026
Se entregan los prototipos de las pantallas, los diagramas y el diseño de Api backend

**Sprint 3** 
# Sprint 3 – Planning
Período estimado: 13/05/2026 al 30/05/2026

Objetivo:

Desarrollar la estructura inicial del backend de AlmaVota mediante Spring Boot y PostgreSQL, implementando las operaciones CRUD de las entidades principales del sistema y asegurando el trabajo colaborativo del equipo a través del repositorio compartido en Kallithea.

 Dayly 13/05/2026
Usando la plataforma Kallithea del servidor en [ClaseVirtual], cada integrante creó su cuenta con el email correcto (el mismo a usar en Mercurial en local).
- La lider de equipo en su computadora local creó un directorio con el nombre del proyecto "AlmaVota".
- La lider creó el repositorio del proyecto en Kallithea bajo el grupo correspondiente (como privado y con estadísticas), y se hizo un primer "push" siguiendo las indicaciones que aparecen en "Quick Start". Luego, dio permisos de escritura al grupo como un todo.

 Dayly 18/05/2026
Comienzo del repo del proyecto
- La líder del equipo creo un proyecto vacío para comenzar, ubicado en el grupo de repos correspondiente.
- Se hizo un primer commit INICIAL que contuvo un solo archivo de nombre README.md con el nombre y la descripción corta del proyecto.
- Luego todos los integrantes (incluido el líder) hicieron un "hg clone" desde el server para tener todos ese mismo archivo, en la misma ubicación en local.
- Luego, otro integrante incorporo los archivos del SPRINT1 en un subdirectorio "Especificaciones" (solo los archivos .md) e hizo un primer "tag" en la rama principal con el nombre de versión "0.1", luego subió todo con "push".
- Luego, otro integrante colocó los archivos del SPRINT 2 en un subdirectorio "Diseño" (solo los archivos .puml) e hizo un segundo "tag" en la rama principal, de nombre "0.2", e hizo un "push". Todos los integrantes hicieron "pull" y controlaron que todos tengan lo mismo.
- Luego, otro integrante dio inicio el SPRINT 3 creando un proyecto vacío de Spring Boot con SpringInitializer, y lo colocó en el repositorio en un subdirectorio "Backend". También se creo un archivo ".hgignore" en la raíz del proyecto. Se verificó que todos los integrantes tengan una copia exacta en local de ese repositorio antes de arrancar IntelliJ.

Dayly 25/05/26
Comienzo de programación backend
- El equipo comenzó programando las Entity y los Repository. 
- Luego se crearon los Service y los Controllers.
- Finalmente se implementaron las llamadas API del CRUD de todas las entitiy principales del proyecto.

# Review

Funcionalidades completadas: 
* Diagrama de casos de uso finalizado y aprobado
* Wireframes interactivos y finalizados
* Diagrama de Clases aprobado
* Diagrama de Actividad hecho
* Configuración y puesta en funcionamiento del repositorio colaborativo en Kallithea.
* Creación e inicialización del proyecto Backend utilizando Spring Boot.
* Configuración de la estructura base del proyecto y archivo .hgignore.
* Implementación de las entidades principales del sistema.
* Desarrollo de los Repository para acceso a datos.
* Implementación de la capa Service con la lógica de negocio.
* Desarrollo de los Controllers para exponer las APIs REST.
* Implementación completa de operaciones CRUD para las entidades principales del sistema.
* Integración del backend con PostgreSQL

Demostración / Evidencia: [Sitio Web-Ciudadano](https://design.penpot.app/#/workspace?team-id=29a60c49-971d-80dc-8007-e6a4186573b5&file-id=ceed1600-61c0-8087-8007-e6a45fa06e00&page-id=ceed1600-61c0-8087-8007-e6a45fa06e01)

!(<img width="560" height="695" alt="PaginaPrincipal(1)" src="https://github.com/user-attachments/assets/7c0ab4bc-ceea-4c50-bf18-5078da666394" />)


Feedback (Retroalimentación): El product backlog aprobó lo que el equipo hizo.

# Retrospective

¿Qué salió bien?: 
* Buena comunicación al diseñar el diagrama de clases.
* Cumplimos los tiempos estimados.
* PlantUML nos permitió colaborar en tiempo real y agilizar la creación de los diagramas.
* La división de las tareas fue equitativa.


¿Qué salió mal?: 
* Fallo en la interacción del wireframe del Administrador web.
* Inexactitud en el Diagrama de Gantt , fue todo estimativo.
* Hubo errores en la descarga de los programas y versiones necesarias para el trabajo.
* Hubo algunas demoras porque algunos archivos tenían caracteres especiales y al subirlos luego marcaba error para visualizarlos.


# ❓Preguntas de Reflexión sobre el Proceso

**¿Por qué documentaron las ceremonias?**
Documentamos las ceremonias de Scrum por tres razones principales:
1. **Control:** Al registrar el *Sprint Planning*, las *Reviews* y las *Retrospectives*, mantuvimos un historial claro de los compromisos asumidos, el alcance de cada Sprint y el cumplimiento de los tiempos estimados.

2. **Mejorar la Coordinación del Equipo:** Nos sirvió como una guía de trabajo diaria para asegurar que la división de tareas se mantuviera equitativa y para centralizar las decisiones de diseño arquitectónico y de negocio.

3. **Visibilidad y Transparencia:** Permite que cualquier stackholder, docente o miembro del equipo entienda la evolución del proyecto AlmaVota, cómo se gestionaron los imprevistos y bajo qué criterios se priorizaron las funcionalidades de participación ciudadana.


**¿Qué información registraron en cada retrospectiva?**
En cada retrospectiva nos enfocamos en capturar datos cualitativos sobre el desempeño del equipo y las herramientas técnicas: 

* **Aspectos Positivos (Qué salió bien):** Registramos los éxitos en la dinámica grupal, como la buena comunicación al diseñar el diagrama de clases, la efectividad del trabajo colaborativo en tiempo real usando PlantUML y la equidad en el reparto de tareas.

* **Oportunidades de Mejora (Qué salió mal):** Identificamos fallos técnicos y de planificación, tales como errores de interacción en los wireframes del Administrador web, la inexactitud inicial del Diagrama de Gantt (por ser meramente estimativo) y problemas técnicos con las versiones de software o errores de codificación en caracteres especiales al subir archivos.

* **Acciones de Cambio:** A partir de estos registros, el foco se puso en ajustar la precisión de las estimaciones futuras y en estandarizar el entorno de desarrollo para evitar demoras en las descargas y problemas de compatibilidad.
