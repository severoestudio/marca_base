# Severo Present V.05 — plantilla maestra y panel local

## Inicio rápido
1. Descomprime el ZIP. Conserva `plantilla` como original sin editar. Duplica esa carpeta completa en la raíz y renómbrala, por ejemplo `nueva-marca` o `cafe-origen` (minúsculas, sin tildes ni espacios).
2. Abre `nueva-marca/panel.html` en Chrome o Edge. El panel carga `proyecto.js` de esa misma carpeta. No necesita servidor ni cuenta.
3. Completa Datos generales (nombre, descriptor, código, tipo, mensaje de cierre); Concepto (definición, principios, carácter, ocho atributos y valores 0–6, eslogan); Propuesta 01 y Propuesta 02 (origen, colores, tipos y versiones de logo, tipografías, sello y aplicaciones). Las dos propuestas se presentan completas en secuencia. Los campos de cada una son independientes. Puedes añadir o quitar filas, con los límites indicados por el panel.
4. En Archivos y exportación descarga la lista de imágenes. Esta lista se genera según tus ajustes. Cambia únicamente las imágenes del proyecto, manteniendo nombres y extensiones. No modifiques los SVG oficiales de Severo. Cada placeholder tiene nombre y tamaño.
5. Pulsa Guardar archivos y selecciona la carpeta del cliente para escribir `proyecto.js` e `index.html`. Si el navegador no admite el selector de carpeta, descarga `proyecto.js` y pulsa Descargar index.html. Reemplaza ambos archivos originales. No hay guardado automático.
6. Abre o recarga `index.html` de la carpeta del cliente. El botón Ver presentación abre la versión guardada, no los cambios sin guardar. Revisa ambos recorridos, variantes, colores, textos y móvil. Si una imagen nueva falta, se muestra un placeholder de imagen pendiente.
7. Para volver a editar, abre de nuevo `panel.html` de ese cliente. La configuración se carga desde disco; también puedes importar un `proyecto.js` generado por esta versión o JSON compatible. No importa archivos JS antiguos de sintaxis libre.

## Carpetas y estándares
```
marca_base/
  .nojekyll
  index.html
  README.md
  recursos/og-severo.jpg   # imagen social compartida
  plantilla/               # plantilla maestra
    panel.html             # editor local
    index.html             # presentación para cliente
    proyecto.js            # configuración generada por el panel
    estilos.css
    presentacion.js
    assets/
      estudio/             # SVG blanco y negro oficiales
      concepto/            # dos imágenes compartidas
      propuesta-01/        # recursos de propuesta 1
      propuesta-02/        # recursos de propuesta 2
  cafe-origen/             # ejemplo de futura copia, no incluido
```

| Archivo en carpeta correspondiente | Tamaño sugerido |
|---|---|
| concepto-01.webp | 900 × 1125 px |
| concepto-02.webp | 900 × 900 px |
| origen-01.webp | 800 × 1200 px |
| origen-02.webp | 900 × 750 px |
| origen-03.webp | 960 × 600 px |
| logo-principal-01.webp, etc. | 1600 × 900 px |
| logo-secundario-01.webp, etc. | 1600 × 900 px |
| logo-simplificado-01.webp, etc. | 1600 × 900 px |
| logo-simbolo-01.webp, etc. | 1600 × 900 px |
| sello-01.webp, etc. | 1600 × 900 px |
| tipografias.webp | 1560 × 600 px |
| aplicacion-01.webp, etc. | 1920 × 1080 px |

WebP, sRGB, calidad 80–90 %. Las imágenes de logos y sellos son composiciones completas con fondo y zona de protección: los colores del panel no recolorean las imágenes. Si añades variantes, añade los archivos correlativos a cada tipo activo. Si quitas elementos de una lista, renumera los archivos para que correspondan a los nuevos índices. El sello puede usar sus propias variantes o las de logotipo. El panel permite hasta 12 variantes, 16 colores, 24 aplicaciones por propuesta; mantiene dos propuestas y ocho ejes del territorio. Los fondos y acentos de cada propuesta se configuran por separado; la interfaz permanece monocromática.

## GitHub Pages (solo una vez)
1. Usa el repositorio existente `severoestudio/marca_base`.
2. Sube el contenido descomprimido de la raíz (no el ZIP ni una carpeta contenedora adicional). Incluye `.nojekyll` para que GitHub Pages sirva la carpeta `plantilla`. Si no deseas publicar el editor, omite `panel.html` de todas las carpetas al subir; conserva las copias locales. Opcionalmente omite `plantilla` entero y sustituye el enlace del índice de raíz por un enlace a tu proyecto publicado o deja un índice sin enlaces. Para el editor local no necesitas GitHub.
3. Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
4. Una vez desplegado, tu presentación estará en `https://severoestudio.github.io/marca_base/nombre-cliente/`. Agrega otra carpeta para cada cliente, sin modificar las existentes. No necesitas agregar enlaces al índice para que las rutas directas funcionen.
5. Para actualizar un cliente, reemplaza sus archivos en GitHub (commit); Pages desplegará los cambios. No sobrescribas otras carpetas.

GitHub Pages público no protege material confidencial; cualquier persona con el enlace puede acceder a los recursos y el repositorio público. No publiques una propuesta privada sin autorización. El editor no tiene acceso a GitHub, autenticación, sincronización automática ni capacidad de modificar archivos remotos. Esta plantilla no incluye recursos ni textos de Maldonado.

## V.05 — publicación y vista previa social

Sube el contenido del ZIP a la raíz de `severoestudio/marca_base` en main. Reemplaza index.html y README.md de raíz, añade plantilla/ y recursos/, y elimina la antigua carpeta _base/ después de verificar la nueva. Mantén .nojekyll. Configura Pages desde main / (root).

Duplica plantilla/ con el nombre del cliente (ej. cafe-origen), abre panel.html, edita nombre y, si difiere, el nombre exacto de carpeta en el campo de publicación. Pulsa Guardar archivos y selecciona la carpeta del cliente; si el navegador no permite elegir carpeta, descarga proyecto.js y pulsa Descargar index.html. Reemplaza ambos. Los metadatos OG se escriben directamente en el HTML. No publiques panel.html si no lo necesitas.

La imagen institucional se encuentra en recursos/og-severo.jpg (1200 × 630 JPG). Reemplázala una sola vez manteniendo el nombre. La descripción estática es “Marcas con propósito. Presentaciones de identidad visual desarrolladas por Severo Estudio.” La imagen y los metadatos se leen desde GitHub Pages público; las apps pueden cachear la vista previa.
