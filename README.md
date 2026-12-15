# MYA Automotores Bendy — Catálogo Web

Catálogo web para **MYA Automotores Bendy** (Lomas de Zamora, Buenos Aires), con vista cliente, panel administrador protegido por PIN, vista de detalle en 2 columnas con fondo ambiental desenfocado para fotos verticales y sincronización automática de imágenes desde Google Drive mediante Google Apps Script.

## Estructura del repositorio
* `index.html` — Aplicación web principal lista para servir en raíz (Cloudflare Pages).
* `src/app.html` — Copia sincronizada de la aplicación web.
* `.github/workflows/deploy-cloudflare.yml` — Workflow de GitHub Actions para despliegue automático en Cloudflare Pages al hacer `push` a `main`.

## Despliegue en Cloudflare Pages conectado a GitHub
1. Subí estos archivos a tu repositorio en GitHub (`agustinn251`).
2. En **Cloudflare Pages** (`agustinvallejost4`), creá o vinculá el proyecto `mya-automotores-bendy` con tu repositorio de GitHub (rama `main`, directorio de salida `.`).
3. Opcionalmente, configurá `CLOUDFLARE_API_TOKEN` y `CLOUDFLARE_ACCOUNT_ID` en los *Secrets* de GitHub si querés disparar despliegues desde GitHub Actions.
