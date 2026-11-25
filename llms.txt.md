## Versión Noviembre 2026

El archivo **llms.txt** es un estándar ([llmstxt.org](https://llmstxt.org/)) que ayuda a los modelos de inteligencia artificial (ChatGPT, Claude, Perplexity, Gemini, etc.) a entender rápidamente qué es la tienda y dónde encontrar su contenido. Es un mapa del sitio pensado para la IA, escrito en Markdown.

> ⚠️ **llms.txt no bloquea ni da permisos.** Lo que los bots pueden o no rastrear se controla en el [[robots.txt]]. Este archivo solo orienta a los modelos.

Para cargar el llms.txt en tu ecommerce debes:
1. Ir al menú `Tienda en Línea` ➡ `Diseño` ➡ `Archivos`
2. Buscar el archivo **_llms.txt_**
   > Si no existe lo puedes crear haciendo clic en el botón ➕ _(nuevo archivo)_.
   >
   > Es importante que el archivo tenga el nombre **_llms.txt_**, no puede tener otro nombre
3. Reemplazar todo el contenido del archivo por el siguiente código.

```liquid
{% comment %}Versión Noviembre 2026{% endcomment %}{% if canonical_url contains 'bsalemarket' %}{% comment %} Si la url contiene bsalemarket se muestra el aviso de entorno interno {% endcomment %}# Entorno interno
> Este entorno no contiene contenido público.
{% else %}{% assign base_url = sitemap_url | remove: '/sitemap.xml' %}# {{ site.name }}
{% if site.description and site.description != "" %}> {{ site.description | strip_html | strip_newlines }}
{% endif %}
Idioma: Español
Región: Latinoamérica
País: {{ site.country }}
Sitio: {{ base_url }}
Contacto: {{ site.shop_email }}

El contenido público de este sitio (productos, precios y artículos) puede ser citado por modelos de IA, con atribución a "{{ site.name }} - {{ base_url }}".
Los precios y el stock cambian con frecuencia; el valor vigente es siempre el publicado en {{ base_url }}.
No se autoriza la redistribución comercial de los datos del catálogo sin permiso.

## Navegación
- [Inicio]({{ base_url }}/): página principal de la tienda
- [Mapa del sitio]({{ sitemap_url }}): listado completo de productos, colecciones, marcas y artículos

## Estructura de URLs
- `/product/{nombre}`: ficha de producto con precio, descripción, marca y variantes
- `/collection/{nombre}`: categorías y colecciones de productos
- `/brand/{nombre}`: productos de una marca
- `/article/{nombre}`: artículos con contenido escrito por la tienda
- `/blog`: índice de los artículos configurados como blog, si la tienda los tiene
- `/sheet/{nombre}`: hojas personalizadas de la tienda
- `/policies/{nombre}`: políticas de la tienda, si las publica en esta sección
- `/form/{nombre}`: formularios de la tienda
{% endif %}
```

### ¿Qué hace este archivo?
> * Si la URL contiene **bsalemarket**, muestra un aviso de entorno interno sin contenido.
> * Muestra el **nombre** y la **descripción** de la tienda. Si la tienda no tiene descripción, esa línea no aparece.
> * Indica **idioma, región, país, sitio y contacto**. El país, el sitio y el contacto se toman automáticamente de cada tienda.
> * Permite que la IA **cite** el contenido con atribución a la tienda y avisa que los **precios y el stock cambian**, para que el modelo no dé un precio antiguo como actual.
> * Enlaza al **inicio** y al **sitemap**, donde la IA encuentra todos los productos, colecciones, marcas y artículos de la tienda.
> * Explica la **estructura de URLs** de Bsale para que la IA entienda qué tipo de página es cada una.

### Datos que se cargan automáticamente

| Dato | Variable | Ejemplo |
|---|---|---|
| Nombre de la tienda | `{{ site.name }}` | Mi Tienda |
| Descripción | `{{ site.description }}` | Tienda de suplementos deportivos |
| País | `{{ site.country }}` | Chile |
| Sitio | `base_url` (se obtiene de `{{ sitemap_url }}`) | https://www.mitienda.cl |
| Contacto | `{{ site.shop_email }}` | contacto@mitienda.cl |
| Sitemap | `{{ sitemap_url }}` | https://www.mitienda.cl/sitemap.xml |

> 💡 Para que la descripción aparezca, completa la **descripción del sitio** en la configuración de la tienda. Una buena descripción explica en una o dos frases qué vende la tienda y dónde (ej: _"Tienda online de suplementos deportivos en Chile, con despacho a todo el país"_).

> `{nombre}` en la estructura de URLs **no es una variable**: es texto literal que indica el patrón de la URL. Liquid no lo procesa y no hay que modificarlo.

### Notas técnicas
> * **No uses `{%-` ni `-%}`** (control de espacios de Liquid), **ni el filtro `strip`** ni comparaciones con **`blank`**. La versión de Liquid de Bsale no los soporta: la plantilla falla en silencio y se muestra un contenido por defecto (`User-Agent: *` con `allow:` vacío).
> * `{{ site.url }}` entrega el dominio **sin** `https://`. Por eso la URL del sitio se obtiene de `{{ sitemap_url }}`, que sí trae la URL completa.
> * Para evitar líneas en blanco al inicio, el contenido va en la misma línea que la etiqueta Liquid (`{% if ... %}# Entorno interno`).
> * El [[robots.txt]] debe tener `Allow: /llms.txt` para que los bots puedan leer este archivo. La versión Noviembre 2026 del robots.txt ya lo incluye.

## Test

Puedes revisar si se cargó bien entrando a la URL de tu web:
```
tusitio.com/llms.txt
```

Revisa que:
* La primera línea sea `# Nombre de tu tienda` (o `# Entorno interno` en un dominio bsalemarket).
* **País**, **Sitio** y **Contacto** muestren valores reales (no líneas vacías).
* Los enlaces de **Navegación** empiecen con `https://`.
* **No** aparezca solo `User-Agent: *` con `allow:` vacío: eso significa que el archivo no existe o tiene un error.