# Finanzas USA

Sitio estático (128 páginas HTML) generado a partir del export de diseño "stitch_finanzas_usa_hub".
Cada página es HTML independiente con Tailwind CDN (sin build step necesario).

## Estructura
- `index.html` — Inicio
- `articulos/` — Guías y artículos largos
- `diccionario/` — Diccionario financiero (términos)
- `herramientas/` — Calculadoras
- `comparativas/` — Comparadores (tarjetas, préstamos, seguros, hipotecas...)
- `categorias/` — Páginas de categoría
- `blog/`, `contacto.html`, `sobre-nosotros.html`, `faq.html`, `recursos.html`,
  `politica-de-privacidad.html`, `politica-de-cookies.html`, `aviso-legal.html`
- `sitemap.html` — mapa de todas las páginas generadas

## Notas importantes
- De las 348 carpetas del export original, se descartaron las variantes móviles
  (el diseño desktop ya es responsive con Tailwind) y, entre duplicados de una misma
  página, se eligió automáticamente la versión más reciente/auditada.
- Se añadió una barra de navegación y un footer consistentes en todas las páginas
  para que la web sea navegable (el export original no traía una navegación
  100% enlazada entre páginas).
- Los anuncios de AdSense son placeholders visuales ("Publicidad") — falta
  integrar tu código real de AdSense antes de publicar en producción.
- Las imágenes se cargan desde URLs externas de Google (`lh3.googleusercontent.com`);
  conviene sustituirlas por imágenes propias más adelante.

## Publicar
Ver instrucciones de despliegue más abajo (GitHub + Vercel).
