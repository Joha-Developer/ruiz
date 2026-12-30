# Guía de Traducción al Inglés (EN) en Shopify Admin — Translate & Adapt

Este documento detalla los pasos exactos para completar la traducción al inglés (`/en`) de los contenidos administrables desde el panel de Shopify (catálogo, menús, páginas, SEO y textos guardados en los 24 `templates/*.json` y grupos de cabecera/pie).

> Toda la capa de código del tema (`locales/en.json`, `sections/`, `snippets/`, `snippets/meta-tags.liquid` y `assets/ruiz.js`) ya queda traducida automáticamente al desplegar el PR #9.

---

## 1. Flujo paso a paso en Shopify Admin → Apps → Translate & Adapt

1. Inicia sesión en **Shopify Admin**.
2. Asegúrate de tener **English (`en`)** publicado y asignado al mercado correspondiente en **Settings → Languages** (si aún está como borrador, publícalo tras revisar las traducciones).
3. Ve a **Apps → Translate & Adapt**.
4. En el selector superior de idioma elige **English**.
5. Haz clic en **Auto-translate** → **Translate** (o **Translate now → Translate** según la versión del panel) para generar la traducción automática base de todos los recursos pendientes (productos, páginas, metadatos SEO, menús y `templates/*.json`).
6. Espera a que termine el proceso y realiza una **revisión manual obligatoria** con las tablas de abajo en las secciones de mayor impacto comercial:
   - **Store metadata** (`shop.description`)
   - **Online Store → Navigation** (`main-menu`)
   - **Online Store → Pages** (títulos, contenido y **Search engine listing / SEO**)
   - **Products** (títulos, descripciones, opciones y **Search engine listing / SEO**)
   - **Online Store → Theme → Templates** (`index.json`, `page.agencias.json` y grupos `header-group` / `footer-group`)
7. Verifica en el storefront bajo `/en` (cambiando el selector de idioma del header o footer) que no quede ningún texto en español ni enlaces rotos hacia la ruta raíz sin `/en`.

---

## 2. Tienda (`shop.description`) y Grupos Globales (Header / Footer)

| Recurso en Translate & Adapt | Campo | Texto actual (ES) | Traducción recomendada (EN B2B) |
| --- | --- | --- | --- |
| **Store metadata** | `shop.description` | Agencia de desarrollo web, tiendas y temas Shopify, optimización CRO y mantenimiento web para marcas y agencias. | Web development agency specializing in Shopify stores, custom themes, CRO optimization, and ongoing website maintenance for brands and agencies. |
| **Theme → Header (`header-group`)** | `cta_label` | `Pedir mi cotización` | `Request a quote` |
| **Theme → Footer (`footer-group`)** | `heading` | `Construyamos algo que valga la pena.` | `Let's build something worth scaling.` |
| **Theme → Footer (`footer-group`)** | `tagline` | `Webs, temas Shopify, CRO, mantenimiento y redes sociales en un solo equipo.` | `Websites, Shopify themes, CRO, maintenance, and social media under one dedicated team.` |
| **Theme → Footer (`footer-group`)** | `cta_label` | `Pedir mi cotización` | `Request a quote` |

---

## 3. Menú de Navegación (`main-menu`)

En **Translate & Adapt → Navigation → Main menu (`main-menu`)**, traduce los ítems principales, categorías del mega-menú y sub-ítems reales que utiliza `sections/header.liquid`:

| Nivel | Ítem actual (ES) | Ruta / Destino | Traducción recomendada (EN) |
| --- | --- | --- | --- |
| Nivel 1 | `Servicios` | `#servicios` | `Services` |
| Nivel 2 (Grupo) | `Webs y Tiendas` | — | `Websites & Stores` |
| Nivel 3 (Sub-ítem) | `Creación de páginas web` | `/pages/creacion-de-paginas-web` | `Website Design & Development` |
| Nivel 3 (Sub-ítem) | `Desarrollo Shopify` | `/pages/desarrollo-shopify` | `Shopify Development` |
| Nivel 3 (Sub-ítem) | `Temas Shopify a medida` | `/pages/temas-shopify` | `Custom Shopify Themes` |
| Nivel 2 (Grupo) | `Ecommerce y Conversión` | — | `Ecommerce & Conversion` |
| Nivel 3 (Sub-ítem) | `Ecommerce` | `/pages/ecommerce` | `Ecommerce` |
| Nivel 3 (Sub-ítem) | `CRO (Conversión)` | `/pages/cro-optimizacion-de-conversion` | `CRO (Conversion)` |
| Nivel 2 (Grupo) | `Soporte y Crecimiento` | — | `Support & Growth` |
| Nivel 3 (Sub-ítem) | `Mantenimiento web` | `/pages/mantenimiento-web` | `Website Maintenance` |
| Nivel 3 (Sub-ítem) | `Gestión de redes sociales` *(si está publicada)* | `/pages/gestion-de-redes-sociales` | `Social Media Management` |
| Nivel 3 (Sub-ítem) | `Hosting y Dominio` *(si está en menú)* | `/pages/gestion-de-hosting` | `Hosting & Domain` |
| Nivel 1 | `Proyectos` | `/pages/proyectos` o `#proyectos` | `Projects` |
| Nivel 1 | `Planes` | `#planes` | `Plans` |
| Nivel 1 | `Proceso` | `#proceso` | `Process` |
| Nivel 1 | `Preguntas` | `/pages/faq` o `#faq` | `FAQs` |
| Nivel 1 | `Agencias` | `/pages/agencias` | `Agencies` |
| Nivel 1 | `Contacto` | `/pages/contact` | `Contact` |

> **Nota sobre URLs:** `snippets/rd-localized-url.liquid` mantiene automáticamente el prefijo `/en` en todos los enlaces internos del menú y CTAs, por lo que **no cambies los handles de las URLs** en Translate & Adapt salvo que quieras personalizar slugs explícitamente.

---

## 4. Títulos y Meta Descriptions SEO de Páginas (`/pages/*`)

En **Translate & Adapt → Pages**, revisa el campo **Title** y **Search engine listing (Meta title / Meta description)** de cada página:

| Página (URL) | Título en página (EN) | SEO Title (EN, ≤60 chars) | SEO Meta Description (EN, ≤155 chars) |
| --- | --- | --- | --- |
| `/pages/proyectos` | `Projects` | `Selected Projects & Case Studies` | `Portfolio of custom Shopify stores, WordPress websites, CRO optimization, and ongoing maintenance projects built by Ruiz Digital.` |
| `/pages/temas-shopify` | `Custom Shopify Themes` | `Custom Shopify OS 2.0 Themes Built from Scratch` | `Bespoke Shopify Online Store 2.0 themes engineered for speed, clean Liquid architecture, and higher conversion without bloated templates.` |
| `/pages/gestion-de-hosting` | `Managed Hosting & Domain` | `Managed WordPress Hosting & Domain for $8/mo` | `Keep your WordPress site and domain secure after Kit Digital for $8/month with free DNS migration, SSL, backups, and support.` |
| `/pages/agencias` | `Agencies` | `White-Label Shopify & Web Development for Agencies` | `Dedicated white-label Shopify and WordPress engineering for marketing and design agencies. Clean code, on-time delivery, zero overhead.` |
| `/pages/cro-optimizacion-de-conversion` | `CRO (Conversion Optimization)` | `Shopify & Ecommerce CRO Audits & Optimization` | `Turn more store traffic into revenue. Data-driven UX/CRO audits, checkout friction removal, and high-impact storefront improvements.` |
| `/pages/faq` | `Frequently Asked Questions` | `FAQs: Web Development, Shopify, Maintenance & Pricing` | `Clear answers on timelines, USD pricing, monthly maintenance retainers, custom Shopify themes, managed hosting, and agency partnerships.` |
| `/pages/contact` | `Contact` | `Contact & Request a Project Quote` | `Tell us about your website, Shopify store, CRO, or maintenance project. Receive a clear diagnostic and quote within 24 hours.` |
| `/pages/creacion-de-paginas-web` *(adicional)* | `Website Design & Development` | `Custom WordPress Websites Built to Convert` | `Fast, editable WordPress & Elementor websites designed around clarity, Core Web Vitals, and lead generation.` |
| `/pages/desarrollo-shopify` *(adicional)* | `Shopify Development` | `End-to-End Shopify Store Development & Migrations` | `Full Shopify store setup, platform migrations, app integrations, and scalable storefront engineering for growing brands.` |
| `/pages/ecommerce` *(adicional)* | `Ecommerce Development` | `High-Converting Ecommerce Stores (Shopify & WooCommerce)` | `Catalog architecture, payments, shipping, and streamlined checkout flows built to maximize online sales.` |
| `/pages/mantenimiento-web` *(adicional)* | `Website Maintenance` | `Monthly Shopify & WordPress Website Maintenance` | `Proactive security, verified backups, speed optimization, and monthly development hours on a predictable USD retainer.` |

---

## 5. Productos y Planes (Catálogo)

En **Translate & Adapt → Products**, traduce los títulos, descripciones, variantes/opciones y metadatos SEO de los productos activos:

| Producto (ES) | Título (EN) | Descripción / Resumen corto (EN B2B) | SEO Meta Description (EN, ≤155 chars) |
| --- | --- | --- | --- |
| `Mantenimiento web - Esencial` | `Web Maintenance – Essential` | Active security monitoring, verified backups, and 3 monthly hours of minor updates to keep your Shopify or WordPress site running smoothly. | `Essential monthly maintenance for Shopify and WordPress: security monitoring, verified backups, and 3 hours of minor updates in USD.` |
| `Mantenimiento web - Crecimiento` | `Web Maintenance – Growth` | Everything in Essential plus 15 monthly development hours, speed optimization, and ongoing technical SEO for growing stores and brands. | `Growth monthly plan: 15 hours of Shopify or WordPress improvements, speed optimization, technical SEO, and backups for a fixed USD rate.` |
| `Mantenimiento web - Pro` | `Web Maintenance – Pro` | Everything in Growth plus 40 priority engineering hours per month, a monthly performance report, and a strategy call for high-volume brands. | `Pro retainer: 40 priority hours per month, technical SEO, speed tuning, monthly reporting, and strategy call for scaling brands.` |
| `Gestión de Hosting + Dominio` | `Managed Hosting + Domain` | Reliable managed WordPress hosting and domain renewal for $8/month, including zero-downtime migration, SSL, and ongoing infrastructure care. | `Managed WordPress hosting and domain care for $8/month with free DNS migration, SSL, backups, and direct technical support.` |
| `Desarrollo Shopify` | `Shopify Store Development` | Complete Shopify store build or migration with clean architecture, payment/shipping setup, and conversion-ready UX. | `Full Shopify store build or migration engineered for conversion, clean Liquid architecture, and scalable growth.` |
| `Desarrollo WordPress` | `WordPress Website Development` | Custom WordPress & Elementor website built for speed, easy internal editing, and measurable lead generation. | `Custom WordPress and Elementor website built for speed, clean structure, easy editing, and B2B lead conversion.` |

> **Nota sobre planes de suscripción (Selling Plans):** El tema ya reescribe en tiempo real los textos del widget de suscripción en `/en` mediante `snippets/rd-sp-label.liquid` y `assets/ruiz.js` (`Billing cycle`, `Monthly plan`, `Quarterly plan (3 months)`, `Semiannual plan (6 months)`, `Annual plan (12 months)`).

---

## 6. Inventario de los 24 `templates/*.json` y Copy Prioritario (Home y Agencias)

### 6.1 Inventario completo de los 24 `templates/*.json`

1. `templates/index.json` (13 secciones) — **Prioridad 1**
2. `templates/page.agencias.json` (6 secciones) — **Prioridad 1**
3. `templates/page.contact.json` (1 sección) — *(ya cubierto casi 100% por `locales/en.json`, revisar `form_title`/`form_subtitle`/`success_title`)*
4. `templates/page.proyectos.json` (3 secciones)
5. `templates/page.faq.json` (5 secciones)
6. `templates/page.servicio-webs.json` (7 secciones)
7. `templates/page.servicio-shopify.json` (7 secciones)
8. `templates/page.servicio-temas.json` (7 secciones)
9. `templates/page.servicio-ecommerce.json` (7 secciones)
10. `templates/page.servicio-cro.json` (6 secciones)
11. `templates/page.servicio-mantenimiento.json` (7 secciones)
12. `templates/page.servicio-hosting.json` (1 sección)
13. `templates/page.servicio-redes.json` (7 secciones)
14. `templates/page.json` (1 sección — usa `page.title`/`page.content`)
15. `templates/product.json` (1 sección)
16. `templates/product.desarrollo-shopify.json` (1 sección)
17. `templates/product.desarrollo-wordpress.json` (1 sección)
18. `templates/product.hosting-dominio-promo.json` (1 sección)
19. `templates/collection.json` (1 sección — `locales/en.json`)
20. `templates/list-collections.json` (1 sección — `locales/en.json`)
21. `templates/cart.json` (1 sección — `locales/en.json`)
22. `templates/search.json` (1 sección — `locales/en.json`)
23. `templates/404.json` (1 sección — `locales/en.json`)
24. `templates/password.json` (1 sección — `locales/en.json`)

---

### 6.2 Prioridad 1 — Home (`templates/index.json`)

| Sección | Campo | Texto actual (ES) | Traducción recomendada (EN B2B) |
| --- | --- | --- | --- |
| `rd_hero` | `headline` | `Creamos, optimizamos y cuidamos tu tienda online para que venda más.` | `We build, optimize, and maintain your online store to drive more sales.` |
| `rd_hero` | `lead` | `Webs y temas Shopify, CRO, mantenimiento y redes sociales: <strong>un solo equipo</strong> para que tu marca venda online.` | `Websites, custom Shopify themes, CRO, maintenance, and social media: <strong>one dedicated team</strong> built to grow your online sales.` |
| `rd_hero` | `primary_label` | `Pedir mi presupuesto` | `Request a quote` |
| `rd_hero` | `secondary_label` | `Ver planes de mantenimiento` | `View maintenance plans` |
| `rd_built` | `heading` | `Así se ve un proyecto` | `What a real build looks like` |
| `rd_built` | `subtitle` | `Trabajo real para marcas y agencias en Shopify, WordPress y CRO.` | `Production work for brands and agencies across Shopify, WordPress, and CRO.` |
| `rd_intro` | `statement` | `Diseño y código en Shopify y WordPress, más el mantenimiento que tu sitio necesita cada mes.` | `Design and engineering in Shopify and WordPress, backed by the monthly care your site needs.` |
| `rd_intro` | `body` | `Un solo equipo para construir tu tienda, ajustar lo que frena ventas y mantener todo funcionando.` | `One team to build your store, fix what slows down conversions, and keep everything running smoothly.` |
| `rd_intro` | `link_1_label` / `link_2_label` | `Ver servicios` / `Ver planes` | `View services` / `View plans` |
| `rd_pain` | `headline` | `Un solo equipo para tu web, <strong>tu tienda y tu soporte</strong> mensual.` | `One team for your website, <strong>your store, and your monthly</strong> support.` |
| `rd_pain` | `cta_label` | `Pedir mi presupuesto` | `Request a quote` |
| `rd_projects` | `heading` | `¿Qué proyectos manejamos?` | `Selected client work` |
| `rd_projects` | `subtitle` | `Algunos sitios que construimos y cuidamos.` | `Websites and stores we build and maintain.` |
| `rd_plans` | `heading` | `¿Cuánto cuesta el mantenimiento de una web Shopify o WordPress?` | `How much does Shopify or WordPress maintenance cost?` |
| `rd_plans` | `subtitle` | `Precios en USD. Pagas cada mes con PayPal.` | `Transparent USD pricing. Billed monthly via PayPal.` |
| `rd_services` | `heading` | `¿Qué servicios ofrece Ruiz Digital?` | `What services does Ruiz Digital offer?` |
| `rd_steps` | `heading` | `¿Cómo trabajamos?` | `How we work` |
| `rd_proof` | `lead` | `Top Rated en Upwork · 96% Job Success.` | `Top Rated on Upwork · 96% Job Success.` |
| `rd_proof` | `body` | `Trabajamos con marcas y agencias en EE. UU. y España desde Mérida, Venezuela.` | `Partnering with brands and agencies across the US, Spain, and Latin America from Mérida, Venezuela.` |
| `rd_why` | `heading` | `Cómo trabajamos contigo` | `Why work with us` |
| `rd_faq` | `heading` | `Preguntas frecuentes` | `Frequently asked questions` |
| `rd_quote_band` | `heading` | `¿Necesitas una web, tienda o app nueva?` | `Need a new website, store, or custom app?` |
| `rd_quote_band` | `subtitle` | `Se cotiza aparte. Cuéntanos qué necesitas y te enviamos la propuesta con link de pago.` | `Quoted by scope. Tell us what you need and we'll send a clear proposal with a payment link.` |
| `rd_quote_band` | `cta_label` | `Pedir mi presupuesto` | `Request a quote` |
| `rd_quote_band` | `form_title` | `Cuéntanos qué necesitas` | `Tell us what you need` |
| `rd_quote_band` | `form_subtitle` | `Te respondemos con una propuesta clara y link de pago.` | `We'll reply with a clear scope proposal and payment link.` |
| `rd_quote_band` | `success_title` | `Solicitud enviada.` | `Request sent.` |

---

### 6.3 Prioridad 1 — Agencias (`templates/page.agencias.json`)

| Sección | Campo | Texto actual (ES) | Traducción recomendada (EN B2B) |
| --- | --- | --- | --- |
| `hero` | `heading` | `Tu agencia.` | `Your agency.` |
| `hero` | `accent` | `Nuestro código.` | `Our code.` |
| `hero` | `body` | `Desarrollamos y mantenemos sitios Shopify y WordPress bajo tu marca. Tú llevas la relación con el cliente. Nosotros nos encargamos de la parte técnica.` | `We build and maintain Shopify and WordPress websites under your brand. You own the client relationship; we handle the technical execution.` |
| `hero` | `cta` | `Cotizar una alianza` | `Discuss a partnership` |
| `hero` | `more` | `Ver modalidades` | `View engagement models` |
| `operation` | `heading` | `Qué puedes delegar` | `What you can delegate` |
| `operation` | `audience` | `¿Para quién?` | `Who is this for?` |
| `operation` | `body` | `Para agencias de marketing, publicidad y branding, y consultoras de EE. UU., España y Latinoamérica que necesitan desarrollar webs y tiendas sin ampliar su plantilla.` | `Built for marketing, branding, and consulting agencies across the US, Spain, and LATAM that need reliable web and Shopify delivery without expanding full-time headcount.` |
| `plans` | `heading` | `Tres formas de colaborar` | `Three ways to work together` |
| `plans` | `body` | `Sin tarifas rígidas ni permanencia forzosa. Facturación clara en USD por PayPal o link de pago.` | `No rigid retainers or long-term lock-ins. Straightforward USD billing via PayPal or payment link.` |
| `plans` | `note` | `Ajustamos el volumen de horas o alcance cerrado según la cartera activa de tu agencia antes de empezar.` | `We tailor monthly hours or fixed-scope sprints to match your agency's active pipeline before kicking off.` |
| `plans` | `custom` | `Equipo in-house / Freelancers` | `In-house team / Freelancers` |
| `plans` | `agency` | `Ruiz Digital White-Label` | `Ruiz Digital White-Label` |
| `process` | `heading` | `Del encargo a la entrega` | `From brief to launch` |
| `process` | `quality` | `El trabajo detrás de tu marca` | `The engineering behind your brand` |
| `process` | `lead` | `Top Rated en Upwork · 96% Job Success.` | `Top Rated on Upwork · 96% Job Success.` |
| `process` | `body` | `Trabajamos como socio técnico de agencias y marcas en EE. UU., España y LATAM con código limpio, entregas puntuales y total discreción comercial.` | `We operate as a white-label technical partner for agencies and brands across the US, Spain, and LATAM—delivering clean code, on-time builds, and strict NDA-ready discretion.` |
| `process` | `tag` | `Mérida, Venezuela · Remoto EE. UU., España y LATAM` | `Mérida, Venezuela · Remote for US, Spain & LATAM` |
| `faq` | `heading` | `Preguntas frecuentes de agencias` | `Agency FAQs` |
| `quote` | `heading` | `¿Qué proyecto quieres delegar?` | `Which project do you want to delegate?` |
| `quote` | `subtitle` | `Cuéntanos cuántos sitios gestionas y qué necesitas. Te enviaremos una estimación en 24–48 horas hábiles.` | `Tell us how many client sites you manage and what you need built. We'll send an estimate within 24–48 business hours.` |
| `quote` | `cta_label` | `Hablar sobre alianza` | `Talk about a partnership` |
| `quote` | `form_title` | `Cuéntanos sobre tu agencia` | `Tell us about your agency` |
| `quote` | `form_subtitle` | `Comparte volumen de sitios, horas estimadas o el primer proyecto en Shopify o WordPress que quieres delegar.` | `Share your monthly site volume, estimated hours, or the first Shopify or WordPress build you want to hand off.` |
| `quote` | `success_title` | `Solicitud recibida.` | `Request received.` |
