# SEO de GG Forge y de sus productos

Qué hacer para que Google encuentre a GG Forge y a cada producto que lance la empresa. Hay dos casos:

| Caso | Qué es | Qué hacer |
|---|---|---|
| **A. La empresa** | gg-forge.com y la marca «GG Forge» | La base ya está hecha (diciembre de 2026). Seguir la [sección 3](#3-seo-de-la-empresa-gg-forgecom): mantener y actualizar. |
| **B. Un producto** | Una app o servicio propio con su propia web (p. ej. Skalpos) | Seguir la [sección 4](#4-seo-de-un-producto-nuevo) completa, paso a paso, y llenar su [hoja de producto](#5-hoja-de-producto). |

Las secciones 1 y 2 valen para los dos casos.

## 1. Reglas

- **Lo gratis primero.** Nada de pago (verificaciones, anuncios, planes «premium» de directorios) sin preguntar antes. Ejemplo: la verificación de Clutch cuesta 499 USD al año y no se pagó.
- **No se inventa nada.** Ni clientes, ni reseñas, ni casos, ni cifras, ni capturas falsas. Lo que está en desarrollo se dice así: «en desarrollo» o «beta». Las reseñas y los casos se llenan cuando haya clientes reales y con su permiso.
- **Datos de contacto públicos:** `hello@gg-forge.com` (o `hello@<dominio del producto>`). Ningún correo ni teléfono personal se publica sin el OK de su dueño. Una dirección física se publica solo si su dueño lo aprueba.
- **Cuentas:** Claude llena los datos de los formularios. El dueño de la cuenta pone las contraseñas, los códigos de verificación, los CAPTCHA y los pagos.
- **Siempre igual en todas partes:** mismo nombre exacto, misma descripción corta, mismo logo y misma web en cada perfil y directorio. Google usa esa coincidencia para saber que todos son la misma marca.
- **Todo enlaza a la web, y la web enlaza a todo:** cada perfil lleva la web, y la web lista cada perfil en el `sameAs` de sus datos estructurados.
- **Cambios con motivo y autor**, por PR, con el CI en verde.

## 2. Base técnica (todo sitio, sea de la empresa o de un producto)

Referencia que ya funciona: el repo [`web`](https://github.com/GG-Forge-Dev/web) (gg-forge.com). Copiar de ahí:

- [ ] Dominio propio en Cloudflare, con HTTPS.
- [ ] Cada página con su `<title>` y su `meta description` propios, de 50 a 60 y de 120 a 160 caracteres.
- [ ] `canonical` en cada página.
- [ ] Si hay varios idiomas: `hreflang` por idioma y `x-default`.
- [ ] Vista previa al compartir: `og:*` y `twitter:card`, con una imagen `og.png` de 1200 × 630.
- [ ] Favicons y `site.webmanifest`.
- [ ] `robots.txt` con la línea `Sitemap:`.
- [ ] `sitemap.xml` con todas las páginas en todos los idiomas (en `web`: `src/pages/sitemap.xml.ts`).
- [ ] `llms.txt`, el resumen del sitio para asistentes de IA (en `web`: `src/pages/llms.txt.ts`).
- [ ] Datos estructurados JSON-LD, según el caso: `Organization` para la empresa (sección 3) o `SoftwareApplication` para un producto (sección 4).
- [ ] `WebSite` con `name` y `alternateName` (las variantes con las que la gente escribe la marca), solo en la portada. Es lo que da el nombre del sitio en los resultados de Google.
- [ ] Página 404 real, y `noindex` en las páginas que no deben salir en Google.
- [ ] Rápido: HTML estático, fuentes servidas desde el propio sitio, CSS dentro del HTML e imágenes optimizadas. Revisar con PageSpeed Insights.
- [ ] Analítica sin cookies: Cloudflare Web Analytics.
- [ ] **Google Search Console:** propiedad de dominio verificada por DNS en Cloudflare, y enviar el sitemap.
- [ ] **Bing Webmaster Tools:** importar desde Search Console y poner una clave de IndexNow (en `web`: el `.txt` de `public/`).
- [ ] Comprobar los datos estructurados con la prueba de resultados enriquecidos de Google (Rich Results Test), sin errores.

## 3. SEO de la empresa (gg-forge.com)

**Objetivo:** que gg-forge.com salga primero al buscar «gg forge». Compite con Forge.gg, Minecraft Forge y CurseForge.

### Lo que ya está hecho (diciembre de 2026)

- Base técnica completa (sección 2).
- `Organization` y `WebSite` con `alternateName`: `GGForge`, `GG-Forge`.
- «GG Forge · Fábrica de software» visible en la portada.
- `sameAs` con las redes y los directorios. La lista está en `web/src/lib/social.ts`:
  - `SOCIAL`: las redes, que salen en el pie de página y en el `sameAs`;
  - `DIRECTORIOS`: los directorios, que van solo en el `sameAs`.
- Perfiles con el nombre «GG Forge» y enlace a la web: Instagram, Facebook, LinkedIn, YouTube y GitHub (organización y repos públicos).
- Directorios de agencias: Clutch, GoodFirms y Crunchbase.
- Perfil de Empresa de Google: creado como empresa con zona de servicio, sin local. Queda sin verificar porque Google solo ofrece verificar con video y la empresa no tiene sede física.

### Mantenimiento

| Cuándo | Qué |
|---|---|
| Cada 2 semanas | Search Console → Rendimiento → consultas que contienen «gg forge»: posición y clics. |
| Cada 1 o 2 meses | Perfil de Empresa de Google → «Verificar»: ver si ya ofrece otra opción (SMS o correo). |
| Al abrir una red nueva | Nombre «GG Forge», logo, descripción corta igual a las demás y enlace a gg-forge.com. Añadirla a `SOCIAL`. |
| Al publicarse un directorio nuevo | Añadir su URL a `DIRECTORIOS`. |
| Con cada cliente real | Pedirle una reseña en Clutch, GoodFirms o Google. Con su permiso: el caso en el portafolio de los directorios y en la web. |
| Con cada producto nuevo | Su ficha en gg-forge.com (paso 2 de la sección 4). |

**No hacer:** crear perfiles duplicados (si ya existe uno, se edita) ni pagar verificaciones sin preguntar.

## 4. SEO de un producto nuevo

Empezar cuando el producto vaya a tener web pública. Llenar su [hoja de producto](#5-hoja-de-producto) en el repo del producto (`docs/seo.md`) e ir marcando los pasos.

### Paso 0. Decisiones antes de empezar

- [ ] **Nombre:** buscarlo en Google. Si choca con algo grande, como pasó con «GG Forge» y CurseForge, lo mejor es saberlo antes.
- [ ] **Dónde vive la web:**
  - dominio propio (recomendado si es una marca que se vende sola, como Skalpos);
  - o una página dentro de gg-forge.com (`/productos/<nombre>`), si todavía es un experimento.
- [ ] **Para quién y en qué país,** y en qué idiomas.
- [ ] **Búsquedas sin marca:** de 5 a 10 frases que escribiría un cliente que todavía no conoce el producto (p. ej. «software para bares», «inventario de un bar»). Sacarlas de:
  - el autocompletado de Google;
  - «Otras preguntas de los usuarios»;
  - Google Trends;
  - las consultas de Search Console, si ya hay datos.

  Estas búsquedas son las que traen clientes. Salir primero con el nombre propio es fácil cuando el nombre es único.

### Paso 1. Base técnica

- [ ] Toda la sección 2.
- [ ] JSON-LD `SoftwareApplication` con:
  - `name`, `description`, `url`;
  - `applicationCategory` (p. ej. `BusinessApplication`) y `operatingSystem` (`Web`, `Android`…);
  - `publisher`: `{ "@type": "Organization", "name": "GG Forge", "url": "https://gg-forge.com" }`;
  - `sameAs`: los perfiles del propio producto;
  - `offers`, solo si hay un precio público real.
- [ ] Nada de `aggregateRating` sin reseñas reales. `FAQPage` solo si las preguntas se ven en la página.
- [ ] Un `Organization` aparte para el producto, solo si se vuelve una empresa propia.

### Paso 2. Enlaces entre la empresa y el producto

- [ ] En gg-forge.com, la ficha del producto en «Productos», en los tres idiomas: qué es, para quién, su estado (en desarrollo, beta o disponible) y el enlace a su web.
- [ ] En la web del producto, el pie «Hecho por GG Forge» con enlace a gg-forge.com.
- [ ] Mencionarlo en LinkedIn y GitHub de GG Forge, y en el portafolio.

### Paso 3. Páginas que atraen búsquedas sin marca

- [ ] Una página por problema o uso del cliente, no por función interna. Cada una:
  - responde a una búsqueda principal del paso 0;
  - lleva esa búsqueda en el título;
  - tiene contenido útil de verdad;
  - termina en un botón de demo o contacto.
- [ ] Precios, si son públicos.
- [ ] Preguntas frecuentes reales.
- [ ] Comparativas honestas (p. ej. «<producto> frente a una hoja de cálculo»).
- [ ] Guías prácticas para el cliente, de 1 a 2 al mes, aunque el producto aún esté en desarrollo.

### Paso 4. Perfiles del producto

- [ ] Correo `hello@<dominio>`, o `hello@gg-forge.com` si no hay dominio propio.
- [ ] Instagram propio, solo si los clientes están ahí.
- [ ] LinkedIn: una **página de escaparate** colgada de la página de GG Forge, no una empresa nueva.
- [ ] YouTube: una lista del producto en el canal de GG Forge (demos y tutoriales), no un canal nuevo.
- [ ] En cada perfil, el mismo nombre, el mismo logo y el enlace a la web del producto. Añadirlos al `sameAs` del producto.

### Paso 5. Directorios de software (gratis)

Cuando el producto lo puedan usar clientes reales; antes no, porque piden capturas, precios y reseñas.

- [ ] **Capterra, GetApp y Software Advice:** son de la misma empresa (Gartner Digital Markets) y una sola ficha gratis sale en los tres. El pago por clic es opcional: no se activa sin preguntar.
- [ ] **G2:** ficha gratis.
- [ ] **AlternativeTo** y **SaaSworthy.**
- [ ] **Product Hunt:** un lanzamiento, una sola vez. Prepararlo con imágenes, video corto y descripción, y lanzar un martes, miércoles o jueves.
- [ ] **Play Store,** si hay app: título con la búsqueda principal, descripción corta, capturas, video y enlace a la web.
- [ ] Añadir cada directorio publicado al `sameAs` del producto.

**No aplica a un producto:**
- el Perfil de Empresa de Google, porque es para negocios con local o zona de servicio, y los que salen en Maps son los clientes;
- Clutch y GoodFirms, porque son para empresas de servicios; el producto entra ahí como caso del portafolio de GG Forge cuando tenga clientes;
- Crunchbase, salvo que el producto se vuelva una empresa aparte; mientras tanto, se menciona en la descripción de GG Forge.

### Paso 6. Medir

- [ ] Search Console del dominio del producto: búsquedas con marca y sin marca, cada 2 semanas durante los primeros 3 meses y después cada mes.
- [ ] Cloudflare Web Analytics: de qué páginas llegan las visitas.
- [ ] Si una página no sale en Google después de 2 meses, revisar si responde de verdad a la búsqueda. No se arregla rellenando con palabras.

### Paso 7. Con los primeros clientes

- [ ] Pedir reseñas reales en G2, Capterra o Play Store.
- [ ] Con permiso del cliente: su caso en la web del producto y en el portafolio de GG Forge en Clutch y GoodFirms.

## 5. Hoja de producto

Copiar en `docs/seo.md` del repo del producto y mantenerla al día.

```markdown
# SEO de <producto>

| Campo | Valor |
|---|---|
| Nombre exacto | |
| Web | |
| Idiomas y país | |
| Estado | en desarrollo / beta / disponible |
| Descripción corta (≤ 160 caracteres, igual en todas partes) | |
| Descripción larga | |
| Logo (ruta en el repo) | |
| Correo público | |
| Precio público | (vacío si no hay) |
| Búsquedas sin marca | 1. … 2. … |

## Perfiles y directorios

| Dónde | URL | Estado | Fecha |
|---|---|---|---|
| Search Console | | | |
| Ficha en gg-forge.com | | | |
| … | | | |

## Pasos (sección 4 de gg-forge-kit/docs/seo.md)

- [ ] Paso 0 · [ ] 1 · [ ] 2 · [ ] 3 · [ ] 4 · [ ] 5 · [ ] 6 · [ ] 7
```

## 6. Quién hace qué

| Claude | El dueño de la cuenta |
|---|---|
| Código, PRs y despliegue de la web | Crear cuentas: contraseñas, códigos y CAPTCHA |
| Llenar formularios y perfiles | Pagos (siempre se pregunta antes) |
| Revisar Search Console y proponer cambios | Aprobar datos públicos (dirección, teléfono) |
| Textos y páginas | Grabar verificaciones (video) y subir archivos desde su equipo |
