<sub><sup>[[Home]] > [[Componente]] > [[Componentes SEO]] > Schema</sup></sub>

Este componente permite que diferentes plataformas (google, facebook,etc...) puedan tomar la información de tu sitio web y mostrar información enriquecida de las paginas de tu sitios, debe ir dentro del [[Componente Body]] 

### Test 
Para poder revisar que los datos estén correctamente cargados puedes testear acá 
- _**[google rich data](https://search.google.com/test/rich-results)**_ para cualquier pagina de tu sitio. 
- _**[Facebook microdata](https://business.facebook.com/ads/microdata/debug)**_ Sólo para la página de producto

## Versión Agosto 2021
```liquid
<!-- versión agosto 2021-->
<script>
    {{variant | json_encode}}
</script>
{% capture collection_description %} {{title}}: {%for product in collection%}{{product.title}}{% if forloop.last%}.{%else%}, {%endif%}{%endfor%}{%endcapture%}

{% capture json %}
    <script type="application/ld+json">
        {
            "@context": "http://schema.org/",
            "@type": "Store",
            "name": "{{site.name | replace: '"','&#34;'}}",
            "description": "{{site.description | replace: '"','&#34;'}}.",
                "telephone": [{% for tel in site.contact_numbers %}"{{tel}}"{% unless forloop.last%},{%endunless%}{%endfor%}],
            "priceRange": "$$",
            "image": "{{ site.logo| image_url: 'O' }}",
            "address": {
                "@type": "PostalAddress",
                "addressCountry": "{% if site.currency.isoCode == "CLP" %}CL{%else%}PE{%endif%}",
                "streetAddress": "{{site.shop_address | replace: '"','&#34;'}}"
            }
        }
    </script>
    <script type="application/ld+json">
        {
            "@context": "http://schema.org/",
            "@type": "Organization",
            "url": "{{canonical_url}}",
            "logo": "{{site.logo}}",
            "contactPoint": [{
                "@type": "ContactPoint",
                "telephone": "{% for tel in site.contact_numbers %}{%if forloop.first%}{{tel}}{%endif%}{%endfor%}",
                "contactType": "customer service"
            }]
        }
    </script>   
        {%if current_url contains '/product/' %}
            {% for var in variant %}
                <script type="application/ld+json">
                {
                    {% assign _name = product.title | append:" "| append: var.title | replace: '"','&#34;' %}
                    {% assign _brand = brand.br_name | replace: '"','&#34;' %}
                    "@context": "http://schema.org/",
                    "@type": "Product",
                    {% if brand.br_name %}"brand": {"@type": "Thing", "name": "{{_brand}}"},{% endif %}
                    "name": "{{_name}}",
                    "description": "{% if product.description.size > 0 %}{{product.description | strip_html | replace: '"','&#34;'}}{%else%}{{_name}} {{_brand}} {%endif%}",
                    "url": "{{current_url}}",
                    "sku": "{{var.sku}}",
                    "image":[{% for i in images %}"{{i.href}}"{% unless forloop.last %},{% endunless %}{%endfor%}],
                    "offers":{
                        "@type": "Offer",
                        "itemCondition": "https://schema.org/NewCondition",
                        "availability" : {% if var.allowNegativeStock > 0 or var.unlimitedStock > 0 %}"https://schema.org/InStock"{% else %} {% assign st =  var.id | get_stock_variant %}{% if st > 0 %}"https://schema.org/InStock"{%else%}"https://schema.org/OutOfStock"{%endif%}{%endif%},
                        "price": {{ var.finalPrice | round: site.currency.roundDecimals }},
                        "priceCurrency": "{{site.currency.isoCode}}",
                        "priceValidUntil": "{{'today' | date: '%Y%m%d' | plus: 1}}",
                        "priceSpecification": [{
                            "@type":  "PriceSpecification",
                            "priceCurrency": "{{site.currency.isoCode}}",
                            "price": {{ var.finalPrice | round: site.currency.roundDecimals }},
                            "valueAddedTaxIncluded": "http://schema.org/True"
                        }],
                        "seller": {"@type": "Organization","name": "{{ site.name | replace: '"','&#34;' }}","url": "{{canonical_url}}"},
                        "url": "{{current_url}}"
                    }
                }
                </script>
            {% endfor %}
            {% if product.brand or product.collections.size > 0 %}
                {% if product.brand %}
                <script type="application/ld+json">
                {
                    "@context": "http://schema.org/",
                    "@type": "BreadcrumbList",
                    "itemListElement": [
                        {
                            "@type": "ListItem",
                            "position": 1,
                            "name": "{{ product.brand.name | replace: '"','&#34;'}}",
                            "item": "{{canonical_url}}{{brand.link}}"
                        },{
                            "@type": "ListItem",
                            "position": 2,
                            "name": "{{title | replace: '"','&#34;'}}"
                            
                        }
                    ]
                }
                </script>
                {%endif%}
                {% for collection in product.collections %}
                    <script type="application/ld+json">
                    {
                        "@context": "http://schema.org/",
                        "@type": "BreadcrumbList",
                        "itemListElement": [
                            {
                                "@type": "ListItem",
                                "position": 1,
                                "name": "{{ collection.name | replace: '"','&#34;'}}",
                                "item": "{{canonical_url}}{{collection.link}}"
                            },{
                                "@type": "ListItem",
                                "position": 2,
                                "name": "{{title | replace: '"','&#34;'}}"
                        
                            }
                        ]
                    }
                </script>
                {% endfor%}
            {% else %}
                <script type="application/ld+json">
                {
                        "@context": "http://schema.org/",
                        "@type": "BreadcrumbList",
                        "itemListElement": [
                            {
                                "@type": "ListItem",
                                "position": 1,
                                "name": "{{product.title | replace: '"','&#34;'}}"
                                
                            }
                        ]
                }
            </script>
            {% endif %}
        {% elsif current_url contains '/collection/' or current_url contains '/brand/' %}
        <script type="application/ld+json">
        {
            "@context": "http://schema.org/",
            "@type": "ItemList",
            "name": "{{ title | replace: '"','&#34;'}}",
            "description": "{%if collection.description.size > 0%}{{collection.description | strip_html | replace: '"','&#34;'}}{%else%}{{collection_description | strip_html | replace: '"','&#34;' }}{%endif%}",
            "itemListElement": [
            {% for product in collection %}
                {
                    "@type": "listItem",
                    "position": "{{forloop.index}}",
                    "item": {
                        "@type": "product",
                        "name": "{{product.title | replace: '"','&#34;'}}",
                        "url": "{{canonical_url}}{{link}}#product-{{product.id}}",
                        "image": "{{product.defaultImage| image_url}}",
                        "description": "{% if product.description.size > 0 %}{{product.description | strip_html | replace: '"','&#34;'}}{%else%}{{product.title | replace: '"','&#34;'}} {{product.finalPrice | money_filter}} {%endif%}",
                        {% if product.brand.name %}
                            "brand": {
                            "@type": "Thing",
                            "name": "{{product.brand.name | replace: '"','&#34;'}}"
                            },
                        {% endif %}
                        "offers": {
                            "@type": "Offer",
                            "priceCurrency": "{{site.currency.isoCode}}",
                            "price": "{{ product.finalPrice | round: site.currency.roundDecimals}}",
                            "priceValidUntil": "{{'today' | date: '%Y%m%d'}}",
                            "itemCondition": "https://schema.org/NewCondition",
                            "availability": "https://schema.org/InStock",
                            "url": "{{product.link}}",
                            "seller": {
                                "@type": "Organization",
                                "name": "{{ site.name | replace: '"','&#34;'}}",
                                "url": "{{canonical_url}}"
                            }
                        }
                    }
                }{%unless forloop.last%},{%endunless%}
            {% endfor %}
            ]
        }
        </script>
        <script type="application/ld+json">
        {
            "@context": "http://schema.org/",
            "@type": "BreadcrumbList",
            "itemListElement": [
                {
                    "@type": "ListItem",
                    "position": 1,
                    "item": "{{canonical_url}}{{collection.link}}",
                    "name": "{{title | replace: '"','&#34;'}}"
                    
                }
            ]
        }</script>
        {% elsif current_url contains '/article/' %}
        <script type="application/ld+json">
        {
            "@context": "http://schema.org/",
            "@type": "NewsArticle",
            "mainEntityOfPage": {
                "@type": "WebPage",
                "@id": "{{article.link}}"
            },
            "headline": "{{article.title | replace: '"','&#34;'}}",
            "image": ["{%if article.image %} {{article.image}} {%else%} {{site.logo}} {%endif%}"],
            "datePublished": "{{article.created | date: "%Y-%m-%d %H:%M" }}",
            "dateModified": "{{article.modify_date | date: "%Y-%m-%d %H:%M"}}",
            "author": {
                "@type": "Person",
                "name": "{{site.name | replace: '"','&#34;'}}"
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
        <script type="application/ld+json">
        {
            "@context": "http://schema.org/",
            "@type": "BreadcrumbList",
            "itemListElement": [p
                {
                    "@type": "ListItem",
                    "position": 1,
                    "item": "{{canonical_url}}/blog",
                    "name": "Blog"
                    
                },{
                    "@type": "ListItem",
                    "position": 2,
                    "name": "{{title | replace: '"','&#34;'}}"
                    
                }
            ]
        }</script>
        {% elsif current_url.size > canonical_url.size %}
        <script type="application/ld+json">
        {
            "@context": "http://schema.org/",
            "@type": "BreadcrumbList",
            "itemListElement": [
                {
                    "@type": "ListItem",
                    "position": 1,
                    "name": "{{ title | replace: '"','&#34;'}}"
                    
                }
            ]
        }</script>
        {%endif%}
        <script type="application/ld+json">
        {
            "@context": "http://schema.org/",
            "@type": "WebSite",
            "url": "{{canonical_url}}",
            "potentialAction": {
                "@type": "SearchAction",
                "target": "{{canonical_url}}/search?search_text={search_term_string}",
                "query-input": "required name=search_term_string"
            }
        }
        </script>

    {% endcapture %}
    {{ json | strip_newlines }}
```