# MyA-Automotores-Bendy — Catálogo Web

Catálogo web para **MYA Automotores Bendy** (Lomas de Zamora, Buenos Aires), con vista cliente, panel administrador protegido por usuario, contraseña y CAPTCHA gráfico, vista de detalle en 2 columnas con fondo ambiental desenfocado para fotos verticales y sincronización automática de vehículos y fotos desde/hacia Google Drive mediante Google Apps Script.

## Estructura del repositorio
* `index.html` — Aplicación web principal lista para servir en raíz (Cloudflare Pages).
* `src/app.html` — Copia sincronizada de la aplicación web.
* `.github/workflows/deploy-cloudflare.yml` — Workflow de GitHub Actions para despliegue automático en Cloudflare Pages al hacer `push` a `main`.
