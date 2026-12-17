# Arte

Colección de artes prácticas organizada en pintura y escultura, con fichas para registrar autoría, técnica, contexto e impresiones personales.

## Obras

Las fichas reúnen datos documentados, descripción y análisis visual. La segunda obra está identificada con fuentes de galería; la primera conserva su título por confirmar porque las denominaciones de internet no pudieron corroborarse en una fuente primaria. En la primera, una reproducción coincidente circulaba ya en junio de 2013; «The Nature of Fear» también es parte del título de un artículo de 2017 sobre varias obras y no basta para identificarla. Cada ficha detalla los límites de la investigación del 17 de diciembre de 2026. Ambas siguen el formato básico de las plantillas, con metadatos, imagen, historia y contexto, y una sección de opinión reservada al usuario.

| Obra | Archivo |
| --- | --- |
| [Título por confirmar · 01](obras/01-nature-of-fear.md) | [Imagen](files/01-nature-of-fear.jpg) |
| [june 27 (crowned) — Nicola Samorì, 2014](obras/june-27-crowned.md) | [Imagen](files/june-27-crowned.jpg) |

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

Comenzaremos por etiquetas de género. Los temas y las sensaciones se añadirán al comentar cada obra con el usuario. El vocabulario inicial de géneros es `retrato`, `religioso`, `paisaje`, `naturaleza-muerta` y `arquitectonico`. También se acordó la etiqueta `arte-corporal`, aplicada a *june 27 (crowned)* por indicación del usuario. Aplicar solo los que correspondan a cada obra; las plantillas mantienen `tags: []` sin etiquetas predefinidas.

## Agregar una obra

1. Guardar el archivo en `files/`, o usar un enlace externo si corresponde.
2. Copiar la plantilla adecuada a `obras/` y darle un nombre en minúsculas con guiones. Si hay un archivo asociado, usar su mismo nombre base.
3. Completar los metadatos del frontmatter YAML. Usar el título real en `titulo` y en el encabezado; si se desconoce, indicar «Título por confirmar». No deducirlo del nombre del archivo. Marcar los demás datos desconocidos como «Por confirmar» y omitir los campos que no correspondan. El campo `tags` es una lista de etiquetas; queda vacío (`[]`) hasta acordar cuáles usar.
4. Insertar la imagen con un enlace relativo y una descripción alternativa útil, por ejemplo `![Descripción de la obra](../files/01-nature-of-fear.jpg)`. También se admite una imagen externa.
5. Completar «Historia y contexto» con información documentada y enlaces de respaldo. Reservar «Opinión» para las palabras o ideas del usuario. Eliminar las indicaciones entre corchetes al completar la ficha.
6. Agregar la ficha al índice de obras de este README.

Las pautas para trabajar en el repositorio están en [AGENTS.md](AGENTS.md). Los pendientes y las tareas realizadas se mantienen en el [registro de trabajo](registro.md).
