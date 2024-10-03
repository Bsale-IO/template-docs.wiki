Nombre de Componente: Pie de pagina > menus

Código de componente:


```html
<!-- Recorrer el menú -->
{% for link in menu %}
    <!-- Enlace del menú -->
    <a class="bs-footer__link" 
       href="{{ link.ml_link }}"
       {% if link.ml_external > 0 %} target="_blank" rel="nofollow noopener noreferrer" {% endif %}
       title="{{ link.ml_name }}">
        {{ link.ml_name }}
    </a>

    <!-- Verificar si se cumplen las condiciones para mostrar la imagen más tarde -->
    {% assign normalized_name = link.ml_name | downcase | strip %}
    {% if normalized_name == "libro de reclamaciones" and site.country == "Perú" %}
        {% assign show_image = "true" %}
    {% endif %}
{% endfor %}

<!-- Mostrar la imagen al final si se cumplen las condiciones -->
{% if show_image == "true" %}
    <a href="/form/libro-de-reclamaciones" title="Libro de Reclamaciones">
        <img class="img-reclamaciones" 
            loading="lazy" 
            src="https://dojiw2m9tvv09.cloudfront.net/imagenes/libroReclamaciones.png" 
            alt="Libro de Reclamaciones" 
            title="Libro de Reclamaciones" 
            width="150" 
            height="90">
    </a>
{% endif %}
