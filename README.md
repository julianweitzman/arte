# Arte

Colección de artes prácticas organizada en pintura y escultura, con fichas para registrar autoría, técnica, contexto e impresiones personales.

## Obras

Las fichas reúnen datos documentados y contexto, con una sección de opinión reservada al usuario. Cada ficha está dedicada a una obra e indica sus fuentes y los datos pendientes.

| Obra | Archivo |
| --- | --- |
| [Vue intérieure de la nouvelle salle projetée pour l’agrandissement de la bibliothèque du Roi](<obras/vue-interieure-de-la-nouvelle-salle-projetee-pour-lagrandissement-de-la-bibliotheque-du-roi.md>) | [Imagen](files/vue-interieure-de-la-nouvelle-salle-projetee-pour-lagrandissement-de-la-bibliotheque-du-roi.jpeg) |
| [Cénotaphe de Newton — élévation géométrale](<obras/cenotaphe-de-newton-elevation-geometrale.md>) | [Imagen](files/cenotaphe-de-newton-elevation-geometrale.jpeg) |
| [Coupe du Cénotaphe](<obras/coupe-du-cenotaphe.md>) | [Imagen](files/coupe-du-cenotaphe.jpeg) |
| [Projet de Cénotaphe à Newton : coupe transversale](<obras/projet-de-cenotaphe-a-newton-coupe-transversale.md>) | [Imagen](files/projet-de-cenotaphe-a-newton-coupe-transversale.jpeg) |
| [Cénotaphe — élévation géométrale](<obras/cenotaphe-elevation-geometrale.md>) | [Imagen](files/cenotaphe-elevation-geometrale.jpeg) |
| [Vue intérieure d’un Museum prise au niveau du Temple de la Renomée](obras/vue-interieure-dun-museum-prise-au-niveau-du-temple-de-la-renomee.md) | [Imagen](files/vue-interieure-dun-museum-prise-au-niveau-du-temple-de-la-renomee.jpeg) |
| [Entrée d’un cimetière — élévation perspective](obras/entree-dun-cimetiere-elevation-perspective.md) | [Imagen](files/entree-dun-cimetiere-elevation-perspective.jpeg) |
| [Perspective View of the Interior of a Metropolitan Church](obras/perspective-view-of-the-interior-of-a-metropolitan-church.md) | [Imagen](files/perspective-view-of-the-interior-of-a-metropolitan-church.jpeg) |
| [Cénotaphe dans le genre égyptien : élévation perspective](obras/cenotaphe-dans-le-genre-egyptien-elevation-perspective.md) | [Imagen](files/cenotaphe-dans-le-genre-egyptien-elevation-perspective.jpeg) |
| [Coupe du Cénotaphe de Newton : de jour](obras/coupe-du-cenotaphe-de-newton-de-jour.md) | [Imagen](files/coupe-du-cenotaphe-de-newton-de-jour.jpeg) |
| [The Science Center](obras/the-science-center.md) | [Imagen](files/the-science-center.jpeg) |
| [The Business Center](obras/the-business-center.md) | [Imagen](files/the-business-center.jpeg) |
| [L’Occhio Occidental — Nicola Samorì](obras/l-occhio-occidental.md) | [Imagen](files/l-occhio-occidental.jpg) |
| [june 27 (crowned) — Nicola Samorì, 2014](obras/june-27-crowned.md) | [Imagen](files/june-27-crowned.jpg) |

## Planes de trabajo

[Plan de Arquitectura visionaria](registro.md#plan-de-notas-de-arquitectura-visionaria): 12 imágenes en `files/`: doce fichas redactadas, con títulos y autorías documentados. Las diferencias de datación entre fuentes constan en el estado de investigación.

- [Plan de Pintura académica](registro.md#plan-de-notas-de-pintura-académica): 83 imágenes.
- [Plan de Pintura romántica](registro.md#plan-de-notas-de-pintura-romántica): 25 imágenes.
- [Plan de Pintura simbólica](registro.md#plan-de-notas-de-pintura-simbólica): 10 imágenes.

## Plantillas

Las fichas se organizan en dos categorías principales. Cada una admite subgéneros o modalidades; en esta colección, pintura engloba también dibujo, grabado y otras variantes.

| Categoría | Ejemplos de subgéneros o modalidades |
| --- | --- |
| [Pintura](plantillas/pintura.md) | Pintura, dibujo, grabado |
| [Escultura](plantillas/escultura.md) | Bulto redondo, relieve, instalación escultórica |

Los cuadros arquitectónicos se documentan con la plantilla de pintura, usando la etiqueta `arquitectonico`.

Los ejemplos son orientativos: usar etiquetas de género según la obra y ampliar las variantes a medida que crezca la colección.

## Etiquetas

El campo `tags` del frontmatter reúne etiquetas de tres grupos:

- **Temáticas:** asuntos presentes en la obra.
- **Géneros:** géneros artísticos o temáticos de la obra.
- **Sensaciones:** lo que la obra hace sentir al usuario, según sus propias palabras.

Comenzaremos por etiquetas de género. Los temas y las sensaciones se añadirán al comentar cada obra con el usuario. El vocabulario inicial de géneros es `retrato`, `religioso`, `paisaje`, `naturaleza-muerta` y `arquitectonico`. También se acordó la etiqueta `arte-corporal`, aplicada a *june 27 (crowned)* por indicación del usuario. Se acordó también `arquitectura-visionaria`, aplicada a las doce fichas del conjunto de Arquitectura visionaria junto con `arquitectonico`. Aplicar solo los que correspondan a cada obra; las plantillas mantienen `tags: []` sin etiquetas predefinidas.

## Agregar una obra

1. Guardar el archivo en `files/`, o usar un enlace externo si corresponde.
2. Copiar la plantilla adecuada a `obras/` y darle un nombre en minúsculas con guiones. Si hay un archivo asociado, usar su mismo nombre base.
3. Completar los metadatos del frontmatter YAML. Usar el título real en `titulo` y en el encabezado; si se desconoce, indicar «Título por confirmar». No deducirlo del nombre del archivo. Marcar los demás datos desconocidos como «Por confirmar» y omitir los campos que no correspondan. El campo `tags` es una lista de etiquetas; queda vacío (`[]`) hasta acordar cuáles usar.
4. Insertar la imagen con un enlace relativo y una descripción alternativa útil, por ejemplo `![Descripción de la obra](../files/l-occhio-occidental.jpg)`. También se admite una imagen externa.
5. Completar «Historia y contexto» con un texto formal sobre la obra, su autor y su trasfondo histórico y artístico. Citar artículos que enriquezcan ese contexto; omitir la conversación, el origen del archivo de imagen y el proceso de identificación. Reservar «Opinión» para las palabras o ideas del usuario. Eliminar las indicaciones entre corchetes al completar la ficha.
6. Agregar la ficha al índice de obras de este README.

Las pautas para trabajar en el repositorio están en [AGENTS.md](AGENTS.md). Los pendientes y las tareas realizadas se mantienen en el [registro de trabajo](registro.md).
