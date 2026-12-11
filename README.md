# Severo Present V.07 — Propuestas + Identidad final

Una carpeta local y un repositorio GitHub Pages por cliente. Incluye dos presentaciones independientes, dos paneles locales, logo oficial, Instagram @severo.estudio, iconografía SVG, imagen social institucional y recursos de ejemplo. Los archivos genéricos no representan un proyecto real.

## 1. Crear un cliente

1. Descomprime este ZIP y conserva una copia maestra sin modificar.
2. Duplica la carpeta completa para cada cliente. Usa un nombre de repositorio sencillo, por ejemplo `cafe-origen`.
3. Abre `propuestas/panel.html` en Chrome o Edge. En Datos generales escribe el nombre de la marca y la URL completa del futuro repositorio publicado, por ejemplo `https://severoestudio.github.io/cafe-origen/` (incluye el nombre real del repositorio). No añadas `/propuestas/` ni `/identidad/` a ese campo.
4. Completa concepto de marca, territorio y las dos direcciones visuales. Cada dirección tiene secciones nativas de eslogan y recursos gráficos; puedes ocultarlas si no aplican, añadir imágenes, y ampliar aplicaciones hasta 60. Los módulos opcionales siguen disponibles para otras necesidades.
5. En Archivos y exportación, descarga la lista de imágenes. Exporta WebP sRGB, calidad 80–90 %. Mantén nombres y extensiones. Las imágenes de eslogan y recursos gráficos se numeran según su posición; los módulos opcionales tienen identificadores estables.
6. Guarda `proyecto.js` e `index.html` mediante el panel. Si el navegador permite seleccionar carpeta, selecciona `propuestas/`, no la raíz. Si descarga por separado, usa Guardar y Descargar index.html, y reemplaza los dos archivos dentro de `propuestas/`.
7. Sustituye las imágenes en `propuestas/assets/`. Abre `propuestas/index.html` para revisar.

## 2. Entrega final

1. Abre `identidad/panel.html`.
2. Pulsa Importar y selecciona el `propuestas/proyecto.js` guardado en V.07. Elige 1 o 2 cuando se pregunte qué dirección aprobó el cliente. Se importan concepto y configuración de esa dirección; no se importan automáticamente las imágenes. También puedes configurar la identidad desde cero.
3. Copia las imágenes de `propuestas/assets/concepto/` a `identidad/assets/concepto/`. Copia el contenido de `propuestas/assets/propuesta-01/` o `propuesta-02/` (según la aprobada) a `identidad/assets/identidad/`. Reemplaza o añade los diseños definitivos. Conserva los nombres del listado de recursos del panel.
4. En Datos generales revisa la URL base del repositorio y añade el enlace HTTPS a la carpeta de Google Drive con los entregables. El texto del botón es editable. El botón queda oculto si no hay enlace. Asegúrate de que el cliente tiene permisos en Drive; no es necesario dar acceso público si compartes con su correo.
5. Guarda/exporta `proyecto.js` e `index.html` en `identidad/`. Revisa `identidad/index.html`. Solo hay una identidad visual, sin rótulos de propuestas.

## 3. Publicar en GitHub Pages

Crea un repositorio por cliente en la cuenta `severoestudio`. Sube el contenido del ZIP ya personalizado a la raíz (no una carpeta contenedora extra). Conserva `.nojekyll`. Settings → Pages → Deploy from a branch → main → / (root) → Save. Comparte directamente:
- `https://severoestudio.github.io/cafe-origen/propuestas/` durante desarrollo.
- `https://severoestudio.github.io/cafe-origen/identidad/` durante entrega.

Las URLs son ejemplos; la publicación no está realizada. El archivo raíz `index.html` es un acceso neutro a ambas páginas y tiene metadatos genéricos de ejemplo. Para compartir con el cliente utiliza siempre la URL directa de la etapa correspondiente; los dos paneles generan sus propios metadatos estáticos a partir de la URL base. Si quieres cambiar la vista previa social de la raíz, actualiza sus URLs en el HTML o no compartas la raíz. Puedes mantener `panel.html` y este README solo en local. En etapa de propuesta no es necesario publicar `identidad/` aún (su acceso desde la portada raíz no funcionará hasta que la subas). GitHub Pages público no es privado: cualquier página publicada puede ser abierta por quien conozca la dirección. Si las propuestas son confidenciales, usa alojamiento con control de acceso; no confíes en ocultar enlaces o en noindex.

## 4. Imágenes

- `concepto/concepto-01.webp`: 900 × 1125 px; `concepto-02.webp`: 900 × 900 px.
- `origen-01.webp`: 800 × 1200 px; `origen-02.webp`: 900 × 750 px; `origen-03.webp`: 960 × 600 px.
- `logo-principal-01.webp`, `logo-secundario-01.webp`, `logo-simplificado-01.webp`, `logo-simbolo-01.webp`, `sello-01.webp` y variantes: 1600 × 900 px.
- `tipografias.webp`: 1560 × 600 px.
- `eslogan-01.webp`, `grafico-01.webp`, `aplicacion-01.webp` y los siguientes de cada familia: 1920 × 1080 px.
- Módulos opcionales: `modulos/modulo-NN/imagen-NN.webp`, 1920 × 1080 px.
- `recursos/og-severo.jpg`: 1200 × 630 px, JPG sRGB, una imagen institucional por repositorio (puedes reutilizar la misma en todos). Los metadatos de cada página se escriben al exportar el HTML. Las plataformas pueden guardar las vistas previas en caché.

Los recursos nuevos que añadas a través del panel debes exportarlos y crear el archivo correspondiente. El panel no edita ni copia imágenes. Los módulos de V.06 no se convierten automáticamente en los nuevos campos nativos: en una migración manual de V.06 copia las frases e imágenes a los campos/archivos nativos y elimina los módulos equivalentes para evitar duplicados.

## Validación

Sintaxis JS validada con Node. Presentación y panel verificados en Chromium con scripts y CSS integrados en el documento: 33 secciones de propuestas, 21 de identidad, sin desbordamiento horizontal a 390 px, generación de configuración/metadatos y botón de Drive. La navegación por servidor local está bloqueada por el entorno de prueba; queda pendiente validar la publicación real y el guardado directo de archivos en tu navegador.
