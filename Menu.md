### Nombre de Componente: Pie de pagina > menus

#### Imagen Libro de Reclamaciones: https://dojiw2m9tvv09.cloudfront.net/imagenes/libroReclamaciones.png

### Este componente debe ir adentro del [Componente Pie de Pagina](https://github.com/Bsale-IO/template-docs/wiki/Componente-Pie-de-P%C3%A1gina)

#### Código de componente:


```html
{% for link in menu %}
    <a class="bs-footer__link" href="{{ link.ml_link }}" title="{{ link.ml_name | strip_html | capitalize}}" {% if link.ml_external > 0  %} target="_blank" rel="nofollow noopener noreferrer" {%endif%}>
        {{ link.ml_name | capitalize }}
    </a>
{% endfor %}
```




