# Meka AI — Marketing Website

Sitio multipágina estático de **Meka AI** (agencia de automatización con IA · Colombia).

## Estructura
- `index.html` — redirige a la Home
- `Meka AI - Home.dc.html` — landing principal (EN/ES)
- `Meka AI - Service - *.dc.html` — 4 páginas de servicio
- `Meka AI - Contact / About / Work / Insights / Article / FAQ / Legal` — resto del sitio
- `assets/` — logos SVG oficiales + og-image
- `support.js` — runtime requerido por las páginas (no editar)

## Ver en local
Cualquier servidor estático:
```bash
npx serve .
```

## Publicar con GitHub Pages
Settings → Pages → Deploy from branch → `main` / root.

## Pendiente antes de producción
- Reemplazar los `⟨placeholders⟩`: Google Calendar URL (tweak en Contact), form endpoint, email/redes, casos reales, equipo, texto legal final.
- Añadir `sitemap.xml`, `robots.txt` y `<link rel="canonical">` con el dominio real.
- Analítica privacy-friendly + banner de cookies.
