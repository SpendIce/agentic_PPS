# Codex Setup — Proyecto Final / Corpus General FIE

## Idioma y tono
- Trabajar siempre en espanol rioplatense.
- Usar registro academico cuando se redacten entregables, guias o sintesis de estudio.
- Usar terminos tecnicos en ingles solo cuando sean convencion del area: agent, RAG, LLM, trigger, backend, DoD, TRL.
- No inventar datos institucionales, fechas, requisitos, prioridades ni evidencia. Si falta informacion, marcarlo como pendiente o pedir confirmacion.

## Alcance del workspace
Este repositorio es un fork orientado a preservar y explotar el contenido general disponible para Proyecto Final FIE/UNDEF, con foco principal en el corpus de campus.

No es el repositorio de un anteproyecto PPS especifico. Los documentos generados para proyectos particulares fueron retirados para mantener una base reutilizable de estudio, analisis documental y preparacion academica.

## Fuentes de verdad
Leer en este orden segun la tarea:
1. `Contenido/Campus/INDEX.md` para ubicar el material del campus.
2. `Contenido/Campus/_md/`, `Contenido/Campus/DSI1/_md/` y `Contenido/Campus/DSI2/_md/` antes de abrir PDFs.
3. `Contenido/DocumentacionAnteproyecto/` para estructura, talleres y plantillas de anteproyecto.
4. `Contenido/bible/README.md` para ubicar fuentes institucionales del Proyecto Centenario y sus Markdown operativos.
5. `Contenido/Definicion/arquitectura-multiagente.md` y `Contenido/Definicion/criterios-evaluacion-cicerchia.md` cuando la tarea trate sobre el P100.
6. `Agentes/documentacion_sistemas_experto.md` para requisitos, UML, riesgos, calidad, comunicaciones, metricas, pruebas y liberacion apoyadas en DSI1/DSI2.
7. `Agentes/evaluador_cicerchia.md` para validar rigor academico e institucional.
8. `Agentes/anteproyecto_experto.md` cuando haya que transformar corpus en estructura de anteproyecto.

## Reglas de trabajo
- Priorizar fuentes Markdown operativas antes que PDFs binarios.
- Antes de buscar en `Contenido/Campus/`, usar `Contenido/Campus/INDEX.md`.
- Evitar busquedas amplias sobre PDFs salvo que se necesite evidencia visual exacta.
- Distinguir contenido general reutilizable de entregables especificos de un PPS.
- No recrear carpetas de documentos generados salvo pedido explicito.
- Si se prepara un anteproyecto nuevo, hacerlo en una rama o repositorio de proyecto especifico, no en este corpus base.

## Comandos utiles
- Listar fuentes Markdown: `rg --files -g '*.md'`
- Buscar sin PDFs: `rg -n --glob '!*.pdf' --glob '!*.docx' '<termino>'`
- Ver cambios actuales: `git status --short`
- Ver cambios de un archivo: `git diff -- <archivo>`

## Estructura esperada
- `Contenido/Campus/` — corpus principal de teoria, plantillas, DSI1, DSI2, PMBOK, defensa, metodologias y lecturas.
- `Contenido/Campus/_md/` — conversiones Markdown operativas para busqueda y estudio.
- `Contenido/Campus/DSI1/_md/` — corpus DSI1 en Markdown.
- `Contenido/Campus/DSI2/_md/` — corpus DSI2 en Markdown.
- `Contenido/DocumentacionAnteproyecto/` — lineamientos y estructura de anteproyecto.
- `Contenido/bible/` — fuentes institucionales del Proyecto Centenario.
- `Contenido/Definicion/` — definiciones generales del P100.
- `Agentes/` — perfiles expertos reutilizables para analisis documental y preparacion academica.
