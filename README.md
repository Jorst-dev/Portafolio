# Portafolio y Servicios — Jorst

Sitio web personal y de servicios para **Jorst**, desarrollador web freelance en **Lima, Perú**, enfocado en negocios locales y sistemas a medida. Construido con HTML5 semántico, CSS moderno (BEM + design tokens) y JavaScript vanilla sin dependencias ni build step.

## Características principales

- **Contraste alternado**: Secciones oscuras (`#0A0A0A`) con degradados y brillos esmeralda (`#10B981`) alternadas con secciones claras (`#FFFFFF` / `#F8FAFC`).
- **Tarjetas de servicios con WhatsApp**: Landing Page, Web Empresarial y Tienda Online / Sistema a Medida con checklist animado secuencialmente y enlace directo prellenado a WhatsApp.
- **Portafolio con mockups CSS**: 3 casos representativos sin imágenes pesadas.
- **Acordeón FAQ**: Preguntas frecuentes sobre tiempos, pagos, dominio/hosting y soporte.
- **Footer completo y legal**: Estructura en 4 columnas con modales nativos (`<dialog>`) para Privacidad, Términos, Cookies y Libro de Reclamaciones (Perú).

## Estructura del proyecto

```text
├── index.html        # Estructura semántica, secciones, FAQ y modales legales
├── styles/
│   └── main.css      # Design tokens (:root), temas claro/oscuro, BEM y responsive
├── js/
│   └── main.js       # Menú móvil, scroll reveal, acordeón FAQ y modales <dialog>
├── vercel.json       # Cabeceras de caché para assets estáticos
└── README.md         # Documentación y lista de pendientes
```

## Desarrollo local

No requiere `npm` ni compilación. Puedes abrir `index.html` directamente o levantar un servidor local estático:

```bash
python -m http.server 3000
```

Luego visita `http://localhost:3000`.

## Deploy en Vercel

1. Sube este repositorio a GitHub e impórtalo en [vercel.com](https://vercel.com) (**Framework Preset: Other**, sin build command).
2. O ejecuta `npx vercel --prod` desde la terminal.

## TODO List

- [ ] Reemplazar los enlaces `href="#"` de **LinkedIn** y **GitHub** en `index.html` por las URLs reales.
- [ ] Configurar el correo real (o redirección) para `hola@jorst.dev`.
- [ ] Conectar el dominio personalizado en Vercel.
- [ ] Revisar métricas finales con Lighthouse (rendimiento, accesibilidad y SEO).
