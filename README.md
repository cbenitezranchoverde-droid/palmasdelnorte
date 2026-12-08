# Palmas del Norte | Cotizador de Terrenos

Aplicación web de captación y cotización de terrenos para la Urbanización Palmas del Norte, Santa Cruz de la Sierra, Bolivia.

Es un sitio estático: un solo `index.html` con Tailwind CSS (CDN) y JavaScript vanilla. No necesita instalación ni compilación.

## Archivos

- `index.html`: la aplicación completa.
- `logo.jpg`: logo de Palmas del Norte.
- `fondo.jpg`: imagen de fondo.

## Flujo

1. Perfil: nombre completo y motivo de búsqueda (si elige "Otro", debe describirlo).
2. Modalidad (Al Contado o Crédito Directo) y presupuesto en dólares.
3. Terrenos recomendados con desglose, envío automático a Google Apps Script y botón de WhatsApp.

## Publicar con GitHub Pages

1. Sube estos archivos a la raíz de un repositorio.
2. En el repositorio entra a Settings, luego Pages.
3. En "Build and deployment" elige "Deploy from a branch", rama `main` y carpeta `/ (root)`.
4. Guarda. Tras un minuto, el sitio queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Configuración

Dentro de `index.html`, en la sección de script:

- `SCRIPT_URL`: URL del Google Apps Script que recibe los datos.
- `WA_NUMBER`: número de WhatsApp en formato internacional, sin el signo +.
- `PLANES`: tarifario oficial (superficies, precios al contado y planes de crédito).
