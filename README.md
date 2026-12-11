# Severo Present V.04 — plantilla maestra y panel local

## Inicio rápido
1. Descomprime el ZIP. Conserva `_base` como original sin editar. Duplica esa carpeta completa en la raíz y renómbrala, por ejemplo `nueva-marca` o `cafe-origen` (minúsculas, sin tildes ni espacios).
2. Abre `nueva-marca/panel.html` en Chrome o Edge. El panel carga `proyecto.js` de esa misma carpeta. No necesita servidor ni cuenta.
3. Completa Datos generales (nombre, descriptor, código, tipo, mensaje de cierre); Concepto (definición, principios, carácter, ocho atributos y valores 0–6, eslogan); Propuesta 01 y Propuesta 02 (origen, colores, tipos y versiones de logo, tipografías, sello y aplicaciones). Las dos propuestas se presentan completas en secuencia. Los campos de cada una son independientes. Puedes añadir o quitar filas, con los límites indicados por el panel.
4. En Archivos y exportación descarga la lista de imágenes. Esta lista se genera según tus ajustes. Cambia únicamente las imágenes del proyecto, manteniendo nombres y extensiones. No modifiques los SVG oficiales de Severo. Cada placeholder tiene nombre y tamaño.
5. Pulsa Guardar proyecto.js. Si el navegador abre el selector de guardado, elige la carpeta del cliente y reemplaza el `proyecto.js` existente. Si descarga el archivo, muévelo manualmente a esa carpeta, reemplazando el original (verifica que no se llame proyecto (1).js). No hay guardado automático; guarda antes de cerrar el panel.
6. Abre o recarga `index.html` de la carpeta del cliente. El botón Ver presentación abre la versión guardada, no los cambios sin guardar. Revisa ambos recorridos, variantes, colores, textos y móvil. Si una imagen nueva falta, se muestra un placeholder de imagen pendiente.
7. Para volver a editar, abre de nuevo `panel.html` de ese cliente. La configuración se carga desde disco; también puedes importar un `proyecto.js` generado por esta versión o JSON compatible. No importa archivos JS antiguos de sintaxis libre.

## Carpetas y estándares
```
severo-present/
  .nojekyll
  index.html
  README.md
  _base/                   # plantilla maestra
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
1. Crea un repositorio público independiente llamado `severo-present` en GitHub (no inicializar con README si vas a subir el contenido del ZIP).
2. Sube el contenido descomprimido de la raíz (no el ZIP ni una carpeta contenedora adicional). Incluye `.nojekyll` para que GitHub Pages sirva la carpeta `_base`. Si no deseas publicar el editor, omite `panel.html` de todas las carpetas al subir; conserva las copias locales. Opcionalmente omite `_base` entero y sustituye el enlace del índice de raíz por un enlace a tu proyecto publicado o deja un índice sin enlaces. Para el editor local no necesitas GitHub.
3. Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
4. Una vez desplegado, tu presentación estará en `https://TU-USUARIO.github.io/severo-present/nombre-cliente/`. Agrega otra carpeta para cada cliente, sin modificar las existentes. No necesitas agregar enlaces al índice para que las rutas directas funcionen.
5. Para actualizar un cliente, reemplaza sus archivos en GitHub (commit); Pages desplegará los cambios. No sobrescribas otras carpetas.

GitHub Pages público no protege material confidencial; cualquier persona con el enlace puede acceder a los recursos y el repositorio público. No publiques una propuesta privada sin autorización. El editor no tiene acceso a GitHub, autenticación, sincronización automática ni capacidad de modificar archivos remotos. Esta plantilla no incluye recursos ni textos de Maldonado.
