## Versión Noviembre 2026

Para cargar el robots en tu ecommerce debes:
1. Ir al menú `Tienda en Línea` ➡ `Diseño` ➡ `Archivos`
2. Buscar el archivo **_robots.txt_**
   > Si no existe lo puedes crear haciendo clic en el botón ➕ _(nuevo archivo)_.
   >
   > Es importante que el archivo tenga el nombre **_robots.txt_**, no puede tener otro nombre
3. Reemplazar todo el contenido del archivo por el siguiente código.

```liquid
{% comment %}Versión Noviembre 2026{% endcomment %}{% if canonical_url contains 'bsalemarket' %}{% comment %} Si la url contiene bsalemarket se bloquean todos los robots {% endcomment %}User-agent: *
Disallow: /
{% else %}{% comment %} Si la url NO contiene bsalemarket se cargan los robots {% endcomment %}# @Bsale - Noviembre 2026
{% capture allow %}Allow: /$
Allow: /product/
Allow: /collection/
Allow: /brand/
Allow: /sheet/
Allow: /article/
Allow: /form/
Allow: /policies/
Allow: /blog
Allow: /sitemap.xml
Allow: /llms.txt
Allow: /gateway/plugins/
Disallow: /*/error/
Disallow: /*/save/
Disallow: /
{% endcapture %}
# Buscadores
User-agent: Googlebot
User-agent: Googlebot-Image
User-agent: Googlebot-Video
User-agent: Googlebot-News
User-agent: Storebot-Google
User-agent: Bingbot
User-agent: Applebot
User-agent: DuckDuckBot
{{ allow }}
# Google Ads (deben nombrarse explícitamente, ignoran el grupo *)
User-agent: Mediapartners-Google
User-agent: AdsBot-Google
User-agent: AdsBot-Google-Mobile
User-agent: AdsBot-Google-Mobile-Apps
{{ allow }}
# Redes sociales
User-agent: facebookexternalhit
User-agent: Twitterbot
User-agent: LinkedInBot
User-agent: Pinterestbot
{{ allow }}
# Marketing / auditoría
User-agent: ia_archiver
User-agent: rogerbot
User-agent: DotBot
User-agent: SiteAuditBot
User-agent: SemrushBot-SI
{{ allow }}
# IA - búsqueda y consultas de usuarios (citan con enlace al sitio)
User-agent: OAI-SearchBot
User-agent: ChatGPT-User
User-agent: Claude-SearchBot
User-agent: Claude-User
User-agent: PerplexityBot
User-agent: Perplexity-User
User-agent: MistralAI-User
User-agent: DuckAssistBot
User-agent: meta-externalfetcher
User-agent: YouBot
{{ allow }}
# IA - entrenamiento de modelos (permitido)
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: CCBot
User-agent: Google-Extended
User-agent: Applebot-Extended
User-agent: Amazonbot
User-agent: Meta-ExternalAgent
{{ allow }}
# Resto de agentes (incluye Bytespider y bots no identificados): sólo el home
User-agent: *
Crawl-delay: 120
Allow: /$
Disallow: /

# Sitemap (aplica a todos los bots)
Sitemap: {{ sitemap_url }}
{% endif %}
```

### ¿Qué hace este archivo?
> * Si la URL contiene **bsalemarket**, bloquea todos los robots (entorno interno).
> * A los **buscadores** (Google, Bing, Apple, DuckDuckGo), **Google Ads**, **redes sociales**, **herramientas de marketing** y **bots de IA** les permite: Inicio, Productos, Colecciones, Marcas, Hojas (sheet), Artículos, Blog, Políticas, Formularios, sitemap y `llms.txt`.
> * Bloquea para todos el carrito, el checkout, la cuenta de usuario, las búsquedas y cualquier ruta no listada.
> * Al **resto de robots** (incluidos bots no identificados como Bytespider) solo les permite la página de inicio.
> * Declara el **sitemap** para que todos los buscadores lo encuentren automáticamente.

### Bots de inteligencia artificial
Los bots de IA están separados en dos grupos:

| Grupo | Para qué sirve | Bots |
|---|---|---|
| **Búsqueda y consultas** | Citan la tienda con enlace en ChatGPT, Claude, Perplexity, Meta AI, etc. | `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`, `MistralAI-User`, `DuckAssistBot`, `meta-externalfetcher`, `YouBot` |
| **Entrenamiento** | Usan el contenido público para entrenar modelos | `GPTBot`, `ClaudeBot`, `CCBot`, `Google-Extended`, `Applebot-Extended`, `Amazonbot`, `Meta-ExternalAgent` |

> El entrenamiento está **permitido por defecto**. Si una tienda no quiere que su contenido se use para entrenar modelos, reemplaza el `{{ allow }}` del grupo **"IA - entrenamiento de modelos"** por:
> ```
> Disallow: /
> ```
> Esto **no** afecta su visibilidad en buscadores ni en las respuestas con enlace de los asistentes de IA.

### Notas técnicas
> * **No uses `{%-` ni `-%}`** (control de espacios de Liquid). La versión de Liquid de Bsale no lo soporta: la plantilla falla en silencio y se sirve un robots por defecto (`User-agent: *` con `allow:` vacío) que **no bloquea nada**.
> * Para evitar líneas en blanco, el contenido va en la misma línea que la etiqueta Liquid (`{% if ... %}User-agent: *`).
> * Las líneas `Disallow: /` del bloque `capture` y del grupo `*` son necesarias: sin ellas, los `Allow` no restringen nada y queda todo el sitio abierto.

## Cambios respecto a versiones anteriores
* Se agrega `Disallow: /` al bloque `capture` (faltaba en la versión de noviembre 2025 y dejaba todo el sitio abierto a los bots).
* Se corrigen los user-agents mal escritos: `Googlenot-news` → `Googlebot-News` y `SiteAudiBot` → `SiteAuditBot`.
* Se agregan los bots de búsqueda de IA, `Amazonbot`, `Meta-ExternalAgent` y `DuckDuckBot`.
* Se permite `/llms.txt` y se quita `Allow: /login`.
* Se agrupan los user-agents por bloque, sin repetir `{{allow}}` en cada línea.
* Se eliminan las líneas en blanco al inicio del archivo.

## Test

Puedes revisar si se cargó bien entrando a la URL de tu web:
```
tusitio.com/robots.txt
```

Revisa que:
* La primera línea sea `# @Bsale - Noviembre 2026` (o `User-agent: *` en un dominio bsalemarket).
* La última línea `Sitemap:` muestre la URL completa, con `https://`.
* **No** aparezca solo `User-agent: *` con `allow:` vacío: eso significa que la plantilla tiene un error.

Además puedes revisarlo en estos sitios:
* [Informe de robots.txt en Google Search Console](https://search.google.com/search-console/settings/robots-txt) (requiere tener la tienda verificada en Search Console)
* [Test de otros robots](https://technicalseo.com/tools/robots-txt/)