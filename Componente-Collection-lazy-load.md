Componente cascarón

Nombre: `Inicio > coleccion lazy load`

```css
{% for collection in collections %}
    <section class="row" style="height: 100vh;">
        <div class="col-12 lazy__load"
             data-slug="{{collection.link}}"
             data-param-limit="{{collection.limit}}"
             data-param-offset="{{collection.offset}}"
             data-param-title="{{collection.title}}"
             data-param-style_component="{{collection.style_component}}">
            <div class="product__content">
                {{ 'Lazy loading skeleton' | get_component }}
            </div>
        </div>
    </section>
{%endfor %}
```

