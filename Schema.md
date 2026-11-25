<sub><sup>[[Home]] > [[Componente]] > [[Componentes SEO]] > Schema</sup></sub>

Este componente permite que diferentes plataformas (Google, Facebook, etc.) puedan tomar la información de tu sitio web y mostrar información enriquecida de las páginas de tu sitio. Debe ir dentro del [[Componente Head]].

# ⚠️ Importante

Este componente debe estar dentro del <ins>[[Componente Head]]</ins>. Si tu template no lo tiene dentro del <ins>[[Componente Head]]</ins>, puede generar problemas con algunas extensiones.

> Si tu template tiene la **versión DICIEMBRE 2024**, debes reemplazarla por la **versión NOVIEMBRE 2026**. La versión anterior genera URL inexistentes que Google reporta como errores 404 en Search Console (ver [Cambios](#cambios-respecto-a-la-versión-diciembre-2024)).

## Versión NOVIEMBRE 2026

```liquid
{% comment %} versión NOVIEMBRE 2026 - corrige URLs de WebSite, Breadcrumb y Organization {% endcomment %}

{% comment %} URL de la portada, siempre con https:// y barra final {% endcomment %}
{% assign home_url = site.url | remove: 'https://' | remove: 'http://' | remove: '/' | prepend: 'https://' | append: '/' %}
{% assign price_valid = 'today' | date: '%Y-12-31' %}
{% assign country_lc = site.country | downcase %}

{% capture json %}
<script type="application/ld+json" data-schema="WebSite">
    {
    "@context": "https://schema.org/",
    "@type": "WebSite",
    "url": "{{ home_url }}",
    "potentialAction": {
        "@type": "SearchAction",
        "target": "{{ home_url }}?search_text={search_term_string}",
        "query-input": "required name=search_term_string"
        }
    }
</script>
<script type="application/ld+json" data-schema="Store">
    {
        "@context": "https://schema.org/",
        "@type": "Store",
        "name": "{{site.name | replace: '"','&#34;'}}",
        "description": "{{site.description | replace: '"','&#34;'}}",
        "url": "{{ home_url }}",
        "telephone": [{% for tel in site.contact_numbers %}"{{tel}}"{% unless forloop.last%},{%endunless%}{%endfor%}],
        "priceRange": "$$",
        "image": "{{ site.logo| image_url: 'O' }}",
        "address": {
            "@type": "PostalAddress",
            "addressCountry": "{% if site.currency.isoCode == "CLP" %}CL{% elsif site.currency.isoCode == "MXN" or country_lc == 'mx' or country_lc contains 'mexico' or country_lc contains 'méxico' %}MX{% else %}PE{% endif %}",
            "streetAddress": "{{site.shop_address | replace: '"','&#34;'}}"
        }
    }
</script>
<script type="application/ld+json" data-schema="Organization">
    {
        "@context": "https://schema.org/",
        "@type": "Organization",
        "url": "{{ home_url }}",
        "logo": "{{site.logo}}",
        {% if site.social_networks.size > 0 %}{% capture sameAs %}[{% for x in site.social_networks %}{% assign name = x.title | downcase %}{%if name == "whatsapp" %}{%continue%}{%else%}"{{x.value|strip|downcase}}",{%endif%}{%endfor%}]{%endcapture%}
        "sameAs": {{sameAs|strip|replace: ",]", "]"}},
        {% endif %}
        "contactPoint": [{
            "@type": "ContactPoint",
            "telephone": "{% for tel in site.contact_numbers %}{%if forloop.first%}{{tel}}{%endif%}{%endfor%}",
            "contactType": "customer service"
        }]
    }
</script>
{%if current_url contains '/product/' %}
    {% for var in variant %}
        <script type="application/ld+json" data-schema="Product">
        {
            {% assign _name = product.title | append:" "| append: var.title | strip | replace: '"','&#34;' %}
            {% assign _brand = brand.br_name | replace: '"','&#34;' %}
            "@context": "https://schema.org/",
            "@type": "Product",
            "@id": "{{canonical_url}}#{{product.id}}_{{var.id}}",
            {% if brand.br_name.size > 0 %}"brand": {"@type": "Brand", "name": "{{_brand}}"},{% endif %}
            "name": "{{_name}}",
            "description": "{% if product.description.size > 0 %}{{product.description | strip_html | replace: '"','&#34;'}}{%else%}{{_name}} {{_brand}} {%endif%}",
            "url": "{{canonical_url}}",
            "sku": "{{var.sku}}",
            "gtin": "{{var.gtin}}",
            "image":[{% for i in images %}"{{i.href}}"{% unless forloop.last %},{% endunless %}{%endfor%}],
            "offers":{
                "@type": "Offer",
                "url": "{{canonical_url}}",
                "itemCondition": "https://schema.org/NewCondition",
                "availability" : {% if var.allowNegativeStock > 0 or var.unlimitedStock > 0 %}"https://schema.org/InStock"{% else %} {% assign st =  var.id | get_stock_variant %}{% if st > 0 %}"https://schema.org/InStock"{%else%}"https://schema.org/OutOfStock"{%endif%}{%endif%},
                "price": {{ var.finalPrice | round: site.currency.roundDecimals }},
                "priceCurrency": "{{site.currency.isoCode}}",
                "priceValidUntil": "{{ price_valid }}",
                "priceSpecification": [{
                    "@type":  "PriceSpecification",
                    "priceCurrency": "{{site.currency.isoCode}}",
                    "price": {{ var.finalPrice | round: site.currency.roundDecimals }},
                    "valueAddedTaxIncluded": true
                }],
                "seller": {"@type": "Organization","name": "{{ site.name | replace: '"','&#34;' }}","url": "{{ home_url }}"}
            },
            "additionalProperty": [{
                "@type": "PropertyValue",
                "propertyID": "item_group_id",
                "value": "{{product.id}}"
            }]
        }
        </script>
    {% endfor %}

    {% comment %} Breadcrumb: Inicio > Colección (si existe) > Producto {% endcomment %}
    {% assign bc_col = product.collections.first %}
    {% assign bc_col_url = bc_col.url | strip %}
    {% if bc_col_url.size > 0 %}
        {% unless bc_col_url contains 'http' %}
            {% assign bc_col_url = bc_col_url | remove_first: '/' | prepend: home_url %}
        {% endunless %}
    {% endif %}
    <script type="application/ld+json" data-schema="BreadcrumbList">
    {
        "@context": "https://schema.org/",
        "@type": "BreadcrumbList",
        "itemListElement": [
            {
                "@type": "ListItem",
                "position": 1,
                "name": "Inicio",
                "item": "{{ home_url }}"
            },{% if bc_col_url.size > 0 %}{
                "@type": "ListItem",
                "position": 2,
                "name": "{{ bc_col.name | replace: '"','&#34;'}}",
                "item": "{{ bc_col_url }}"
            },{
                "@type": "ListItem",
                "position": 3,
                "name": "{{ product.title | replace: '"','&#34;'}}"
            }{% else %}{
                "@type": "ListItem",
                "position": 2,
                "name": "{{ product.title | replace: '"','&#34;'}}"
            }{% endif %}
        ]
    }
    </script>
{% elsif current_url contains '/collection/' or current_url contains '/brand/' %}
    <script type="application/ld+json" data-schema="ItemList">
    {
        "@context": "https://schema.org/",
        "@type": "ItemList",
        "name": "{{ title | replace: '"','&#34;'}}",
        "itemListElement": [
        {% for product in collection %}
            {
                "@type": "ListItem",
                "position": {{forloop.index}},
                "item": {
                    "@type": "Product",
                    "name": "{{product.title | replace: '"','&#34;'}}",
                    "url": "{{canonical_url}}#product-{{product.id}}",
                    "image": "{{product.defaultImage| image_url}}",
                    "description": "{% if product.description.size > 0 %}{{product.description | strip_html | replace: '"','&#34;'}}{%else%}{{product.title | replace: '"','&#34;'}} {{product.finalPrice | money_filter}} {%endif%}",
                    {% if product.brand.name.size > 0 %}
                        "brand": {
                        "@type": "Brand",
                        "name": "{{product.brand.name | replace: '"','&#34;'}}"
                        },
                    {% endif %}
                    "offers": {
                        "@type": "Offer",
                        "priceCurrency": "{{site.currency.isoCode}}",
                        "price": {{ product.finalPrice | round: site.currency.roundDecimals}},
                        "priceValidUntil": "{{ price_valid }}",
                        "itemCondition": "https://schema.org/NewCondition",
                        "availability": "https://schema.org/InStock",
                        "url": "{{canonical_url}}",
                        "seller": {
                            "@type": "Organization",
                            "name": "{{ site.name | replace: '"','&#34;'}}",
                            "url": "{{ home_url }}"
                        }
                    }
                }
            }{%unless forloop.last%},{%endunless%}
        {% endfor %}
        ]
    }
    </script>
    <script type="application/ld+json" data-schema="BreadcrumbList">
    {
        "@context": "https://schema.org/",
        "@type": "BreadcrumbList",
        "itemListElement": [
            {
                "@type": "ListItem",
                "position": 1,
                "name": "Inicio",
                "item": "{{ home_url }}"
            },{
                "@type": "ListItem",
                "position": 2,
                "name": "{{title | replace: '"','&#34;'}}",
                "item": "{{canonical_url}}"
            }
        ]
    }
    </script>
{% elsif current_url contains '/article/' %}
    <script type="application/ld+json" data-schema="NewsArticle">
    {
        "@context": "https://schema.org/",
        "@type": "NewsArticle",
        "mainEntityOfPage": {
            "@type": "WebPage",
            "@id": "{{canonical_url}}"
        },
        "headline": "{{article.title | replace: '"','&#34;'}}",
        "image": ["{%if article.image %}{{article.image | strip}}{%else%}{{site.logo}}{%endif%}"],
        "datePublished": "{{article.created | date: "%Y-%m-%dT%H:%M" }}",
        "dateModified": "{{article.modify_date | date: "%Y-%m-%dT%H:%M"}}",
        "author": {
            "@type": "Organization",
            "name": "{{site.name | replace: '"','&#34;'}}",
            "url": "{{ home_url }}"
        },
        "publisher": {
            "@type": "Organization",
            "name": "{{site.name | replace: '"','&#34;'}}",
            "logo": {
                "@type": "ImageObject",
                "url": "{{site.logo}}"
            }
        },
        "description": "{{article.content | strip_html | replace: '"','&#34;' | truncate: 100, "..."}}"
    }
    </script>
    <script type="application/ld+json" data-schema="BreadcrumbList">
    {
        "@context": "https://schema.org/",
        "@type": "BreadcrumbList",
        "itemListElement": [
            {
                "@type": "ListItem",
                "position": 1,
                "name": "Inicio",
                "item": "{{ home_url }}"
            },{
                "@type": "ListItem",
                "position": 2,
                "name": "Blog",
                "item": "{{ home_url }}blog"
            },{
                "@type": "ListItem",
                "position": 3,
                "name": "{{title | replace: '"','&#34;'}}"
            }
        ]
    }
    </script>
{% elsif current_url.size > canonical_url.size and title %}
    <script type="application/ld+json" data-schema="BreadcrumbList">
    {
        "@context": "https://schema.org/",
        "@type": "BreadcrumbList",
        "itemListElement": [
            {
                "@type": "ListItem",
                "position": 1,
                "name": "Inicio",
                "item": "{{ home_url }}"
            },{
                "@type": "ListItem",
                "position": 2,
                "name": "{{ title | replace: '"','&#34;'}}"
            }
        ]
    }
    </script>
{%endif%}
{% endcapture %}
{{json | strip_newlines}}
```

> * Todas las URL de la tienda (buscador, organización, vendedor y migas de pan) se generan desde `home_url`, que siempre es `https://dominio-de-la-tienda/`.
> * Genera **una sola** miga de pan (`BreadcrumbList`) por página:
>   * Producto: Inicio > Colección > Producto. Usa la primera colección del producto (`collection.url`); si no tiene colección queda Inicio > Producto.
>   * Colección / Marca: Inicio > Colección
>   * Artículo: Inicio > Blog > Artículo
>   * Otras páginas: Inicio > Página
> * El país (`addressCountry`) se define así: `CLP` → `CL`, `MXN` o país México → `MX`, el resto → `PE`.
> * La dirección se toma de la configuración de la tienda (`site.shop_address`).

## Cambios respecto a la versión DICIEMBRE 2024

La versión anterior usaba `{{canonical_url}}` (la URL **de la página actual**) en lugares donde corresponde la URL **de la tienda**. Por eso Google encontraba y rastreaba URL que no existen, por ejemplo:

* `/product/nombre?search_text={search_term_string}`
* `/product/nombre/collection/...` y `/product/nombre/brand/...`
* `/article/nombre/blog`

Ejemplo en una ficha de producto (bloque `WebSite`):

```json
// Antes (DICIEMBRE 2024)
"url": "https://tienda.cl/product/nombre-producto",
"target": "https://tienda.cl/product/nombre-producto?search_text={search_term_string}"

// Ahora (NOVIEMBRE 2026)
"url": "https://tienda.cl/",
"target": "https://tienda.cl/?search_text={search_term_string}"
```

| Bloque | Antes | Ahora |
|---|---|---|
| WebSite | `url` y `target` con la URL de la página actual | URL de la tienda |
| Organization | `url` sin `https://` (`www.tienda.cl`) | `https://www.tienda.cl/` |
| Store | Sin `url`; la descripción terminaba con un punto extra | Con `url`; sin punto extra |
| Product | `@id` sin URL (`123_456`); nombre con espacio al final | `@id` con URL (`https://tienda.cl/product/x#123_456`); nombre sin espacio |
| Offer / seller | `seller.url` con la URL de la página actual | URL de la tienda |
| `priceValidUntil` | `20261112` (inválido; `20261131` a fin de mes) | `2026-12-31` (ISO 8601) |
| BreadcrumbList (producto) | Un bloque por marca y por colección, todos apuntando al mismo producto | Un solo bloque: Inicio > Colección > Producto |
| BreadcrumbList (artículo) | `.../article/nombre/blog` (404) | Inicio > Blog (`https://tienda.cl/blog`) > Artículo |
| ItemList | `itemList`, `listItem`, `product`; `position` y `price` como texto | `ItemList`, `ListItem`, `Product`; valores numéricos |
| NewsArticle | Fechas `2026-11-12 15:08`; autor `Person`; espacios en `image` | Fechas `2026-11-12T15:08` (ISO 8601); autor `Organization`; sin espacios |
| `valueAddedTaxIncluded` | `"http://schema.org/True"` | `true` |
| `@context` | `http://schema.org/` | `https://schema.org/` |
| — | `<script>{{variant \| json_encode}}</script>` imprimía JSON suelto en todas las páginas | Eliminado |
| `addressCountry` | `CL` o `PE` | `CL`, `MX` o `PE` |

> Las URL 404 que Search Console ya reportó **no requieren redirecciones**: nunca existieron, por lo que responder 404 es lo correcto. Desaparecen del informe de forma gradual a medida que Google vuelve a rastrear el sitio. Puedes usar **Validar corrección** en el informe de 404 de Search Console.

### Test
Para revisar que los datos estén correctamente cargados puedes testear acá:
- _**[Google rich results](https://search.google.com/test/rich-results)**_ para cualquier página de tu sitio.
- _**[Schema.org validator](https://validator.schema.org/)**_ para cualquier página de tu sitio.
- _**[Facebook microdata](https://business.facebook.com/ads/microdata/debug)**_ sólo para la página de producto.

> ⚠️ Valida siempre **por URL** o copiando el HTML publicado (`Ctrl+U` / `Cmd+Option+U`). Si pegas el código Liquid de este componente en el validador aparecerá el error _"Falta una llave de cierre (}) o el nombre del miembro del objeto"_, porque el validador no interpreta las etiquetas `{% %}`.

Revisión rápida en el código fuente de una ficha de producto:
- [ ] `WebSite` y `Organization` muestran `https://dominio-de-la-tienda/`.
- [ ] `search_term_string` aparece solo en `https://dominio-de-la-tienda/?search_text={search_term_string}`.
- [ ] Hay un solo `BreadcrumbList` y ningún `item` contiene `/product/.../` ni `/article/.../blog`.
- [ ] `addressCountry` corresponde al país de la tienda.

<details>
<summary>Versión DICIEMBRE 2024 (obsoleta, no usar)</summary>

```liquid
(código de la versión DICIEMBRE 2024, sin cambios: está completo en el archivo Schema.md)
```

</details>