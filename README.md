# We Code Studio

Sitio web corporativo bilingüe (ES/EN) de **We Code Studio**.  
HTML/CSS/JS estático — deploy directo en Cloudflare Pages.

🌐 **Producción:** [wecodestudio.com](https://wecodestudio.com)

## Tecnologías

| Capa | Detalle |
|------|---------|
| Markup | HTML5 semántico |
| Estilos | CSS custom properties, sistema visual violeta |
| JS | Vanilla ES6 — language toggle, scroll-reveal, Formspree |
| Hosting | Cloudflare Pages (auto-deploy desde `main`) |
| Fuentes | Space Grotesk + Manrope (Google Fonts) |
| Formulario | [Formspree](https://formspree.io) |

## Estructura del proyecto

```
weCode-studio/
├── assets/
│   ├── css/
│   │   └── styles.css             # Estilos globales
│   ├── favicons/
│   │   ├── apple-touch-icon.png   # iOS icon
│   │   ├── favicon-96x96.png      # PNG favicon
│   │   └── favicon.svg            # SVG favicon
│   ├── images/
│   │   ├── logo.png               # Logo principal
│   │   ├── logo-dark.png          # Logo para OG/Twitter cards
│   │   ├── logo-light.png         # Logo variante clara
│   │   ├── web-app-manifest-192x192.png
│   │   └── web-app-manifest-512x512.png
│   └── js/
│       └── main.js                # Language toggle, scroll-reveal, form handler
│
├── servicios/index.html           # ES — Servicios
├── portafolio/index.html          # ES — Portafolio
├── contacto/index.html            # ES — Contacto
│
├── en/                            # English (i18n prefix)
│   ├── index.html                 # EN — Home
│   ├── services/index.html        # EN — Services
│   ├── portfolio/index.html       # EN — Portfolio
│   └── contact/index.html         # EN — Contact
│
├── privacidad/index.html          # Legal — Privacidad
├── terminos/index.html            # Legal — Términos
├── gracias/index.html             # Post-form — Gracias
│
├── index.html                     # ES — Home (página principal)
├── 404.html                       # Error page
├── favicon.ico                    # Browser auto-discovery favicon
├── site.webmanifest               # PWA manifest
├── robots.txt                     # SEO: crawlers
├── sitemap.xml                    # SEO: sitemap
├── _headers                       # Cloudflare: security headers + cache
├── _redirects                     # Cloudflare: domain + legacy redirects
└── README.md
```

## Skills de desarrollo

Las capacidades especializadas se guardan en `.agents/skills` y se instalan con
la CLI de Skills:

```bash
npx skills find "frontend design"
npx skills add anthropics/skills --skill frontend-design
```

Skill activa en este repositorio:

- `frontend-design` de Anthropic: dirección visual, tipografía, jerarquía y
  revisión del diseño antes de implementar cambios.
- `scroll-storytelling`: movimiento ligado al scroll, jerarquía de revelados y
  transiciones progresivas sin bloqueos largos de navegación.

Para cada nueva petición de diseño, buscar primero una skill especializada,
revisar su fuente y resultados de auditoría, y después aplicarla al cambio.
La auditoría se mantiene obligatoria: no se omiten bloqueos críticos sin una
revisión explícita.

## Deploy en Cloudflare Pages

1. Conectá el repo en [Cloudflare Pages](https://pages.cloudflare.com)
2. Build settings:
   - **Framework preset:** None
   - **Build command:** *(vacío)*
   - **Build output directory:** `/`
3. Custom domains: `wecodestudio.com`
4. Redirects de `www` y `wecode.studio` configurados en `_redirects`

## Rutas

| Ruta | Descripción |
|------|------------|
| `/` | Home ES |
| `/servicios` | Servicios ES |
| `/portafolio` | Portafolio ES |
| `/contacto` | Contacto ES |
| `/en` | Home EN |
| `/en/services` | Services EN |
| `/en/portfolio` | Portfolio EN |
| `/en/contact` | Contact EN |
| `/privacidad` | Política de privacidad |
| `/terminos` | Términos de uso |
