# IELegacy — sitio web

Página de presentación de **IELegacy** (GitHub Pages), con descarga y donaciones.

## Publicar en GitHub Pages

1. Crea un repositorio **público** (p. ej. `ielegacy-web`) y sube estos archivos.
2. En GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   rama `main`, carpeta `/ (root)`. Guarda.
3. La página queda en `https://<tu-usuario>.github.io/ielegacy-web/`.

## Antes de publicar, edita

- **PayPal**: en `index.html`, reemplaza `TU_USUARIO_PAYPAL` por tu enlace real de `paypal.me`.
- **Descarga**: coloca el ZIP del instalador en `download/IELegacy-latest.zip`
  (lo genera `tools\build-release.ps1` del repo del código; cópialo aquí y renómbralo).
- **Capturas**: añade `assets/shot1.png`, `shot2.png`, `shot3.png` y referéncialas en la sección «Capturas».

## Archivos

- `index.html` — página principal.
- `privacy.html` — política de privacidad (sirve para la Chrome Web Store).
- `styles.css` — estilos.
- `assets/` — logo, favicon y capturas.
- `download/` — paquete de instalación descargable.
