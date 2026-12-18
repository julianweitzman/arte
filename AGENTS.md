# Pautas del repositorio

## Propósito e idioma

- Este repositorio guarda obras de artes prácticas y fichas para documentarlas. Escribir en español y conservar los títulos originales cuando se conozcan.

## Flujo de trabajo

- Trabajar exclusivamente en `main`. Al terminar cada tarea, revisar, hacer commit y subir los cambios a `origin/main`, según lo solicitado por el usuario.
- Mantener este `AGENTS.md` actualizado con las decisiones y convenciones que acordemos durante el trabajo.
- Antes de publicar, revisar el diff, los enlaces relativos y que solo se incluyan archivos del alcance de la tarea.

## Archivos y organización

- Guardar archivos de las obras en `files/`, fichas en `obras/` y modelos reutilizables en `plantillas/`. Mantener el índice del README actualizado.
- Conservar los archivos originales. No editar, reemplazar ni renombrar imágenes existentes salvo petición del usuario.
- Usar el título verificado de la obra como nombre base de sus archivos, en minúsculas, con guiones en lugar de espacios y sin paréntesis ni numeración inicial. La imagen y su ficha deben compartir el mismo nombre base. Si el título sigue sin confirmar, conservar el identificador existente hasta verificarlo.

## Categorías y modalidades

- Limitar la colección a dos categorías principales: pintura y escultura. Pintura engloba dibujo, grabado y otras variantes, según la clasificación acordada con el usuario.
- Incluir los cuadros arquitectónicos como género temático dentro de pintura. No catalogar edificios ni proyectos arquitectónicos como categoría independiente.
- Registrar los subgéneros o modalidades mediante etiquetas, sin convertirlos automáticamente en categorías principales. Las plantillas base son `pintura.md` y `escultura.md`; ampliar sus variantes según las obras incorporadas.

## Ingreso de obras

1. Revisar si la obra o su imagen ya están en la colección para evitar duplicados.
2. Conservar el original en `files/` o utilizar un enlace externo cuando corresponda. Respetar los nombres de las imágenes existentes.
3. Elegir la plantilla de pintura o escultura y crear la ficha en `obras/`. Si existe una imagen local, usar su mismo nombre base.
4. Investigar la obra siguiendo las pautas de «Investigación y títulos» y cotejar visualmente la imagen con las fuentes consultadas.
5. Completar el frontmatter, el título y «Historia y contexto» con los datos verificados. Marcar los datos desconocidos como «Por confirmar» y el título desconocido como «Título por confirmar».
6. Insertar la imagen con un enlace relativo si es local y una descripción alternativa útil. Incorporar en «Historia y contexto» las citas que aporten información sobre el autor y el trasfondo de la obra.
7. Añadir únicamente etiquetas acordadas y reservar «Opinión» para los aportes del usuario. Dejar esos campos vacíos cuando no haya contenido que incorporar.
8. Actualizar el índice del README y el [registro de trabajo](registro.md), indicando lo incorporado y las cuestiones que sigan pendientes.
9. Revisar la coherencia de la ficha, los enlaces y el diff antes de hacer commit y publicar en `origin/main`.

## Investigación y títulos

- No inferir autoría, fecha, técnica, licencia ni procedencia a partir de la apariencia de una imagen. Indicar «Por confirmar» cuando falten datos y verificar los datos que se incorporen.
- Distinguir descripción observable, contexto documentado y análisis personal. Usar el título real de la obra en el encabezado y en el índice; nunca deducirlo del nombre de la imagen. Si se desconoce, indicar «Título por confirmar» (no «Sin título», salvo que ese sea el título documentado). Los nombres de archivo son identificadores y no acreditan el título.
- Al investigar una obra, cotejar visualmente la reproducción con la fuente y priorizar fichas del artista, galerías, museos y catálogos. No confundir títulos o fechas de artículos con los de las obras ilustradas.
- Verificar los datos con fuentes adecuadas. Citar artículos en «Historia y contexto» cuando enriquezcan la comprensión del autor y del trasfondo de la obra, sin convertir las citas en pruebas narradas de su identificación. Las plantillas omiten origen del archivo, derechos/licencia y una sección independiente de fuentes.

## Formato de fichas y plantillas

- Desde el 2026-12-18, por indicación del usuario, las fichas de `obras/` contienen únicamente metadatos, título e imagen. No incluyen «Historia y contexto» ni secciones vacías de «Opinión». Esta decisión sustituye las pautas anteriores de redacción de contexto para las fichas; las plantillas se conservan sin cambios.

- «Historia y contexto» debe ser un texto formal sobre la obra, su autor y su trasfondo histórico y artístico. Excluir referencias a la conversación, al usuario o al asistente, a encargos o decisiones de redacción, al origen del archivo de imagen y al procedimiento de cotejo o confirmación de identidad. Las citas deben aportar contexto artístico e histórico, no narrar cómo se identificó la obra.
- Las plantillas son fichas Markdown para documentar obras, no modelos visuales para generar imágenes. Adaptar sus campos al medio y omitir lo que no corresponda.
- Las plantillas de pintura y escultura usan un formato básico: metadatos en frontmatter YAML, título, imagen, «Historia y contexto» y «Opinión». No añadir secciones independientes de descripción, análisis técnico o pendientes. Las fichas existentes también siguen este formato.
- Los modelos de `plantillas/` conservan campos vacíos para futuras obras; no son pendientes de investigación. En las fichas, indicar «Por confirmar» para los metadatos desconocidos; registrar las limitaciones de investigación en «Estado de la investigación», sin trasladar el proceso de verificación al contexto. Reservar «Opinión» para las palabras o ideas aportadas por el usuario; no completar esa sección con opiniones del asistente.

## Metadatos y etiquetas

- El frontmatter de ambas plantillas contiene solo `titulo`, `autoria`, `fecha`, `categoria` y `tags`; omite los campos separados de modalidad, género temático, técnica, soporte/materiales y dimensiones. Incluye `tags: []`; las etiquetas se limitan a temáticas, géneros y sensaciones. Escribirlas sueltas, sin prefijos ni jerarquías (por ejemplo, `muerte`, `retrato`, `inquietud`; no `tema/muerte`). Se acordó comenzar por géneros y añadir temas y sensaciones al comentar cada obra con el usuario; el vocabulario inicial acordado es `retrato`, `religioso`, `paisaje`, `naturaleza-muerta` y `arquitectonico`. También se acordó la etiqueta `arte-corporal`, aplicada a *june 27 (crowned)* por indicación del usuario. Se acordó también `arquitectura-visionaria`, aplicada a las doce fichas del conjunto de Arquitectura visionaria junto con `arquitectonico`. Las sensaciones deben partir de lo que exprese el usuario, sin atribuirle emociones automáticamente.

## Estado de la investigación

- 2026-12-17: Por indicación del usuario, creadas las 118 notas restantes aplicando únicamente la plantilla de pintura y el enlace a la imagen. Todas se registran en pintura, conservan su identificador y dejan título, autoría y fecha por confirmar, sin contexto ni opinión. La investigación de los tres conjuntos permanece pendiente.

- 2026-12-17, Arquitectura visionaria: completadas las doce fichas y los nombres de archivo por títulos documentados. Los dibujos 01–10 corresponden a Étienne-Louis Boullée; 11–12 son *The Science Center* y *The Business Center*, Hugh Ferriss, publicados en *The Metropolis of Tomorrow* (1929), pp. 117 y 113. En Ferriss se registra la fecha de publicación, sin atribuir una fecha de ejecución.
- El archivo 03 es *Coupe du Cénotaphe*, proyecto 15, lámina 14, cotejado con la reproducción del Musée des Beaux-Arts de Nancy (*Architectures impossibles*, p. 33). Se descartó el candidato previo del proyecto 16, lámina 21. El 05 es *Cénotaphe — élévation géométrale*, proyecto 15, lámina 13, cotejado con The Projective Archive y documentado en BnF cb45192761t; el proyecto se conoce también como cenotafio de Turenne. El catálogo BnF ofrece el intervalo 1781–1793, adoptado en ambas fichas; Nancy aproxima 03 a 1780 y otros estudios datan el proyecto de Turenne en 1782. La BnF señala que la firma de la lámina 13 es dudosa según Rosenau, aunque la cataloga bajo Boullée.
- Para 06 se verificaron título y fecha (1783) en BnF cb45186605t y su reproducción en Passerelles. El 07, *Entrée d’un cimetière*, se cotejó con la reproducción BnF publicada en *Archimaera*, p. 43: la imagen local recorta los obeliscos laterales; se adopta 1781–1793 del catálogo BnF cb402991244, frente a 1781–1799 en la publicación. El 08 conserva el título documentado en inglés y la fecha 1780–1781 de la National Gallery of Art, obra 73870.
- El 09, *Cénotaphe dans le genre égyptien*, corresponde al proyecto 17, lámina 26 (BnF cb451666987), cotejado con su reproducción en un artículo académico. Se adopta 1781–1793 del catálogo frente a 1781 o 1786 en fuentes secundarias. El 10, *Coupe du Cénotaphe de Newton : de jour*, es de 1784 y representa un efecto interior nocturno (BnF cb45191199m), cotejado con Clark Art Institute. Se distingue de la sección nocturna 04, que presenta iluminación interior diurna.
- La biblioteca 01 conserva el intervalo 1785–1788 publicado por la BnF. Algunos accesos directos a Gallica devolvieron HTTP 403; los cotejos se completaron mediante reproducciones institucionales y académicas. Las diferencias de datación anteriores se conservan como limitaciones documentales, sin títulos ni autorías pendientes en este conjunto. Las fichas documentan dibujos dentro de pintura, no edificios como categoría independiente.

- Estado de la investigación (2026-12-17): `june-27-crowned` corresponde a *june 27 (crowned)*, Nicola Samorì, 2014, documentada por gallery rosenfeld. La imagen aportada por el usuario se registra como *L’Occhio Occidental* y su imagen y ficha comparten el nombre base `l-occhio-occidental`; Scene360 utiliza la grafía *L’Occhio Occidentale*. Quedan pendientes fecha, técnica y dimensiones.
- Por indicación del usuario, la ficha de *L’Occhio Occidental* trata únicamente esa obra. Se retiró la recopilación de Scene360 y sus ampliaciones.

## Registro de trabajo

- Actualizar el [registro de trabajo](registro.md) al terminar cada tarea. Mantener los pendientes concretos y anotar el trabajo realizado con fecha y una descripción breve.
- Marcar un pendiente como completado solo cuando se haya resuelto y registrar el resultado en «Realizado». Conservar las entradas anteriores para mantener el historial.
- Guardar los planes de trabajo completos en `registro.md`, dentro de «Pendiente», con una sección por archivo cuando corresponda; no crear documentos separados para esos planes.
- Registrar las tareas en ese archivo y las limitaciones documentales en «Estado de la investigación». Los metadatos desconocidos permanecen como «Por confirmar» en la ficha.
