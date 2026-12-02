# Ricuras del Maíz — Sitio web

Sitio web de la **Panadería Ricuras del Maíz** (Piedecuesta, Santander, desde 2002). Los clientes ven los productos, arman un pedido en un carrito y lo envían por WhatsApp, sin servidor ni base de datos.

🔗 **En vivo:** [ricurasdelmaiz.com](https://ricurasdelmaiz.com)

![Página de inicio de Ricuras del Maíz](docs/screenshot.png)

## Funcionalidades

- **Catálogo de productos** con carrito: el pedido se arma en la página y se envía como mensaje de WhatsApp.
- **Cotización de tortas personalizadas** con un formulario que también termina en WhatsApp.
- **Recorridos con scroll** por el local y el salón, galería de fotos y testimonios.
- **Mapa y datos de contacto**, con horarios y dos líneas de WhatsApp.
- **Privacidad:** política propia, consentimiento obligatorio antes de enviar el pedido y fuentes servidas desde el propio sitio (sin Google Fonts).
- **Seguridad y SEO:** encabezados con CSP estricta, HSTS y datos estructurados de negocio local.
- **Accesibilidad:** enlace para saltar al contenido y reglas de `eslint-plugin-jsx-a11y`.

## Stack

- React 18 + TypeScript + Vite
- Tailwind CSS
- GSAP y Lenis para las animaciones y el scroll suave
- Publicado en Cloudflare Pages

## Puesta en marcha

```bash
npm install
cp .env.example .env   # opcional: clave de Google Maps Embed
npm run dev
```

Otros comandos: `npm run build`, `npm run lint`, `npm run typecheck`.

Los datos del negocio (dirección, horarios, WhatsApp) están en `src/data/site.ts`.
