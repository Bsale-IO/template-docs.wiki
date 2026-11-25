<sub><sup>[[Home]] > [[Componente]] > Metadata</sup></sub>

# Metadata

Los metadatos permiten que el sitio sea **encontrado en buscadores** (Google) y se **comparta correctamente en redes sociales** (Facebook, WhatsApp, X/Twitter, LinkedIn, Pinterest), mostrando título, descripción e imagen de previsualización.

**Versión:** NOVIEMBRE 2026

---

## Revisar Metadatos

Antes de publicar, previsualiza cómo se verá el sitio al compartirlo:

| Red | Herramienta |
|---|---|
| Facebook / WhatsApp | [Sharing Debugger](https://developers.facebook.com/tools/debug/) |
| X (Twitter) | [Card Validator](https://cards-dev.twitter.com/validator) |
| LinkedIn | [Post Inspector](https://www.linkedin.com/post-inspector/) |
| Pinterest | [Rich Pins Validator](https://developers.pinterest.com/tools/url-debugger/) |

> Si la previsualización muestra datos antiguos, usa "Scrape Again" / "Volver a analizar" para refrescar la caché de la red.

---

## Componente Metadata

Ubícalo **dentro del Componente HEAD**. Código completo del componente:

```liquid
<!-- meta genérico versión NOVIEMBRE 2026 -->
<meta charset="utf-8"/>
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<meta name="twitter:card" content="summary">
<meta name="autor" content="Bsale" />
<meta name="generator" content="Bsale" />
{% for rrss in site.social_networks %}
    {% if rrss.value contains 'https://twitter.com/' %}
        <meta name="twitter:site" content="{{rrss.value | replace: 'https://twitter.com/', '@' }}">
        {% break %}
    {%elsif rrss.value contains 'http://twitter.com/' %}
        <meta name="twitter:site" content="{{rrss.value | replace: 'http://twitter.com/', '@' }}">
        {% break %}
    {% endif %}
{% endfor %}
<meta http-equiv="Content-Security-Policy" content="upgrade-insecure-requests">
<!-- URL -->
<meta property="og:url" content="{{canonical_url}}">
<meta property="og:site_name" content="{{ site.name }}" />
<link rel="canonical" href="{{canonical_url}}"/>

{% if pagination.prev %}
    <!-- prev page -->
    <link rel="prev" href="{{site.url | prepend:'https://' | append: pagination.prev }}"/>
{% endif -%}
{% if pagination.next %}
    <!-- next page -->
    <link rel="next" href="{{site.url | prepend:'https://' | append: pagination.next }}"/>
{% endif %}
<!-- robots -->
{% if current_url contains 'bsalemarket.com' or current_url contains '/products' or product.collections.size <= 0 %}
    <meta name="robots" content="noindex, nofollow" />
{% elsif current_url contains '/cart' or current_url contains '?'  %}
    <meta name="robots" content="noindex, follow" />
{%else%}
    <meta name="robots" content="index, follow" />
{%endif%}    
<!-- end meta generico -->
<!-- favicon-->
{% if site.favicon.size > 0 %}
    <!-- desktop favicon -->
    <link rel="icon" type="image/png" sizes="16x16"     href="{{site.favicon | image_url: "T"}}">
    <link rel="icon" type="image/png" sizes="32x32"     href="{{site.favicon | image_url: "T"}}">
    <link rel="icon" type="image/png" sizes="48x48"     href="{{site.favicon | image_url: "T"}}">
    <!-- android favicon -->
    <link rel="icon" type="image/png" sizes="192x192"   href="{{site.favicon | image_url: "S"}}">
    <link rel="icon" type="image/png" sizes="512x512"   href="{{site.favicon | image_url: "L"}}">
    <!-- apple ios -->
    <link rel="apple-touch-icon"      sizes="180x180"   href="{{site.favicon | image_url: "S"}}">
{% else %}
    <script>console.warn('%cBsale:','padding:3px;color:#fff;background-color:#ff6815','no tiene Favicon')</script>
{% endif %}
<!-- end favicon -->
{%if current_url contains 'product/' %}
<!-- meta producto-->
    {% if product.description.size > 0 %}
        {% assign product_description = product.description | strip_html %}
    {% else %}
        {% capture product_description %} {{product.title}} {{product.brand.name}} {{product.finalPrice | money_filter}} {% endcapture %}
    {% endif %}

    <meta property="og:type" content="product">
    <title>{{product.title}} | {{ site.name }}</title>
    <meta name="twitter:title" content="{{product.title | escape}}"/>
    <meta property="og:title" content="{{product.title | escape}}"/>
    <!--description-->
    <meta name="description" content="{{product_description | truncate: 250, "..." | escape}}">
    <meta name="twitter:description" content="{{product_description | truncate: 250, "..." | escape}}">
    <meta property="og:description" content="{{product_description | truncate: 250, "..." | escape}}">
    <!--img-->
    <meta name="twitter:image" content="{{product.defaultImage | image_url: "F"}}">
    <meta property="og:image" content="{{product.defaultImage  | image_url: "F"}}">
<!-- end meta producto -->
{% elsif current_url contains '/article/' %}
    {{ article.metadata }}
<!-- meta articulo -->
    <meta property="og:type" content="article">
    <title>{{title}} | {{ site.name }}</title>
    <meta name="twitter:title" content="{{title | escape}}"/>
    <meta property="og:title" content="{{title | escape}}"/>
    <!--description-->
    <meta name="description" content="{{article.content | strip_html | truncate: 250, "..." | escape}}">
    <meta name="twitter:description" content="{{article.content | strip_html | truncate: 250, "..." | escape}}">
    <meta property="og:description" content="{{article.content | strip_html | truncate: 250, "..." | escape}}">
    <!-- img -->
    {% if article.imagen.size > 0%}
        <meta name="twitter:image" content="{{article.imagen | image_url: "F"}}">
        <meta property="og:image" content="{{article.imagen | image_url: "F"}}">
    {% else %}
        <meta name="twitter:image" content="{{site.logo | image_url: "F"}}">
        <meta property="og:image" content="{{site.logo | image_url: "F"}}">
    {% endif %}
    
<!-- end meta articulo -->
{% elsif current_url contains '/brand/' or current_url contains '/collection/' or current_url contains 'search_text=' %}
    {% if collection.description.size > 0 %}
        {% assign collection_description = collection.description | strip_html %}
    {% else %}
        {% capture collection_description %}
            {{title}}: {%for product in collection%}{{product.title}}{% if forloop.last%}.{%else%}, {%endif%}{%endfor%}
        {%endcapture%}
    {%endif%}
<!-- meta brand, collection, search -->
    <meta property="og:type" content="website">
    {% if current_url contains 'search_text=' %}
        <title>Busqueda: {{title}} | {{ site.name }}</title>
        <meta name="twitter:title" content="Busqueda: {{title | escape}}"/>
        <meta property="og:title" content="Busqueda: {{title | escape}}"/>
    {% else %}
        <title>{{title}} | {{ site.name }}</title>
        <meta name="twitter:title" content="{{title | escape}}"/>
        <meta property="og:title" content="{{title | escape}}"/>
    {% endif %}
    <!--description-->
    <meta name="description" content="{{collection_description | truncate: 250, "..." | escape}}">
    <meta property="og:description" content="{{collection_description | truncate: 250, "..." | escape}}">
    <meta name="twitter:description" content="{{collection_description | truncate: 250, "..." | escape}}" >
    <!-- image -->
    {% if collection.image %}
        <meta property="og:image" content="{{collection.image | image_url: "F"}}"/>
        <meta name="twitter:image" content="{{collection.image | image_url: "F"}}"/>
    {%else%}
        {% for product in collection %}
            {% if product.defaultImage.size > 0 %}
                {% comment %} Si no hay imagen usa la imagen por defecto del primer producto {%endcomment %}
               <meta property="og:image" content="{{product.defaultImage | image_url: "F"}}"/>
               <meta name="twitter:image" content="{{product.defaultImage | image_url: "F"}}"/>
               {% break %} 
            {% endif %}
        {%endfor%}
    {%endif%}
<!-- end meta brand, collection, search  -->
{% elsif current_url contains '/form/' %}
<!-- meta formulario -->
    <meta property="og:type" content="website">
    <title>{{title}} | {{ site.name }}</title>
    <meta name="twitter:title" content="{{title | escape}}"/>
    <meta property="og:title" content="{{title | escape}}"/>
    <!--description-->
    <meta name="description" content="{{title | escape}}">
    <meta name="twitter:description" content="{{title | escape}}">
    <meta property="og:description" content="{{title | escape}}">
    <!-- img -->
    <meta name="twitter:image" content="{{site.logo}}">
    <meta property="og:image" content="{{site.logo}}">
<!-- end meta formulario -->
{% elsif current_url contains '/cart/' %}
<!-- carro -->
    <meta property="og:type" content="website">
    <title>Carro ({% if items %}{{items | round }}{%else%}0{%endif%}) | {{ site.name }}</title>
    <meta name="twitter:title" content="Tengo {{items}} mi carro en {{ site.name }}"/>
    <meta property="og:title" content="Tengo {{items}} mi carro en {{ site.name }}"/>
    <!-- description -->
    <meta name="description" content="{{site.description | escape}}">
    <meta name="twitter:description" content="{{site.description | escape}}">
    <meta property="og:description" content="{{site.description | escape}}">
    <!-- img -->
    <meta name="twitter:image" content="{{site.logo}}">
    <meta property="og:image" content="{{site.logo}}">
<!-- carro -->
{% elsif current_url contains '/sheet/' %}
<!-- sheet -->
    <meta property="og:type" content="website">
    <title>{{ title }} | {{ site.name }}</title>
    <meta name="twitter:title" content="{{title | escape}}"/>
    <meta property="og:title" content="{{title | escape}}"/>
    <!--description-->
    <meta name="description" content="{{title | escape}} {{site.description | escape}}">
    <meta name="twitter:description" content="{{title | escape}} {{site.description | escape}}">
    <meta property="og:description" content=" {{title | escape}} {{site.description | escape}}">
    <!-- img -->
    <meta name="twitter:image" content="{{site.logo}}">
    <meta property="og:image" content="{{site.logo}}">
<!-- sheet -->
{% else %}
<!-- meta home -->
    <meta property="og:type" content="website">
    <title>{{ site.name }}</title>
    <meta name="twitter:title" content="{{ site.name | escape}}"/>
    <meta property="og:title" content="{{ site.name | escape}}"/>
    <!--description-->
    <meta name="description" content="{{site.description | escape}}">
    <meta name="twitter:description" content="{{site.description | escape}}">
    <meta property="og:description" content="{{site.description | escape}}">
    <!-- img -->
    <meta name="twitter:image" content="{{site.logo | image_url: "F"}}">
    <meta property="og:image" content="{{site.logo | image_url: "F"}}">
<!-- end meta home -->
{% endif %}
```

---

## Filtro de imagen

Las imágenes en metadata deben usar `image_url: "F"`, que las entrega **sin compresión gzip** para que las redes sociales puedan leerlas y mostrar la previsualización.

```liquid
<meta name="twitter:image" content="{{site.logo | image_url: "F"}}">
<meta property="og:image" content="{{site.logo | image_url: "F"}}">
```

---

## Filtro de escape (obligatorio)

Toda variable de texto dentro de un atributo `content="..."` debe terminar en `| escape`. Liquid no escapa por defecto, y una comilla sin escapar permite inyección de atributos en la etiqueta `<meta>`.

```liquid
<!-- Sin truncate -->
<meta property="og:title" content="{{title | escape}}"/>

<!-- Con truncate: escape al final -->
<meta name="description" content="{{collection_description | truncate: 250, "..." | escape}}">
```

**No se escapa:** `<title>`, texto visible, `image_url`, URLs y números. Dentro de JSON-LD no se usa `escape` (ver [Schema](Schema)).

**Verificación:** buscar `Prueba "X"` → Ver código fuente → `og:title` debe mostrar `Prueba &quot;X&quot;`.