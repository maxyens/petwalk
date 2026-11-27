# PETWALK — Sitio web Astro

Sitio corporativo estático para PETWALK, servicios integrales para mascotas en Lima, Perú.

## Requisitos
- Node.js 20.3.0 o superior (recomendado: versión LTS compatible con Astro 5)
- npm

## Instalación y ejecución local

```bash
npm install
npm run dev
```

Abre la dirección local que indique Astro (normalmente http://localhost:4321).

## Compilar y previsualizar

```bash
npm run build
npm run preview
```

La web compilada se genera en `dist/`.

## Despliegue en Cloudflare Pages
1. Sube esta carpeta a un repositorio GitHub.
2. En Cloudflare Dashboard abre **Workers & Pages** y crea una aplicación Pages conectada a Git.
3. Configura:
   - Framework preset: Astro
   - Build command: `npm run build`
   - Build output directory: `dist`
4. Despliega y, si corresponde, configura tu dominio personalizado.

Cloudflare asignará una URL `*.pages.dev`. El dominio `petwalk.pe` está configurado como ejemplo en `astro.config.mjs`; cámbialo por el dominio definitivo antes del lanzamiento si no será ese.

## Personalización obligatoria antes de publicar
- Reemplazar `CONTACTO_POR_CONFIGURAR` en `src/pages/index.astro` por un email real o configurar un enlace de WhatsApp con número comercial.
- Confirmar los servicios que realmente ofrecerá PETWALK.
- Definir distritos, horarios, precios y cobertura.
- Revisar y reemplazar fotografías externas por imágenes propias o con licencia adecuada.
- Añadir páginas legales y una política de privacidad.
- Revisar el dominio en `astro.config.mjs` y `public/robots.txt`.

## Imágenes
La versión inicial usa imágenes remotas de Unsplash. Para producción se recomienda descargarlas solo si su licencia/condiciones lo permiten, optimizarlas a AVIF/WebP y alojarlas en `public/images/`.
