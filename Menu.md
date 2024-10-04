### Nombre de Componente: Pie de pagina > menus

#### Imagen Libro de Reclamaciones: https://dojiw2m9tvv09.cloudfront.net/imagenes/libroReclamaciones.png

### Este componente debe ir adentro del [Componente Pie de Pagina](https://github.com/Bsale-IO/template-docs/wiki/Componente-Pie-de-P%C3%A1gina)

#### Código de componente:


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
```

Documentación del código:

1.- Recorrer el menú:

Utiliza un bucle for para iterar sobre cada elemento del menú (almacenado en la variable menu).

2.- Enlace del menú:

Para cada link en el menú, se genera un elemento <a> (enlace) con la clase bs-footer__link.
El href del enlace se establece en link.ml_link, que debe contener la URL de destino.
Si link.ml_external es mayor que 0, el enlace se abre en una nueva pestaña (target="_blank"), y se agregan atributos de seguridad rel="nofollow noopener noreferrer".
El texto del enlace se establece como link.ml_name.

3.- Verificar si se cumplen las condiciones para mostrar la imagen:

Se normaliza el nombre del enlace (link.ml_name) convirtiéndolo a minúsculas y eliminando espacios en blanco.
Se verifica si el nombre normalizado es igual a "libro de reclamaciones" y si el país del sitio es "Perú".
Si ambas condiciones se cumplen, se asigna el valor "true" a la variable show_image.

4.- Mostrar la imagen al final si se cumplen las condiciones:

Después de recorrer todos los enlaces, se verifica si show_image es "true".
Si es así, se muestra un enlace a un formulario de "Libro de Reclamaciones" que incluye una imagen con atributos de carga diferida (loading="lazy"), el src de la imagen, un alt y un title descriptivos, junto con especificaciones de tamaño (width y height).


***

Intrucciones para menu de pie de pagina sin la actualización 

1.- Antes del cierre del {% endfor %}, agregar el siguiente codigo 

![image](https://github.com/user-attachments/assets/e6dcade6-7186-41bc-9588-1fabd672522c)

```html
<!-- Verificar si se cumplen las condiciones para mostrar la imagen más tarde -->
    {% assign normalized_name = link.ml_name | downcase | strip %}
    {% if normalized_name == "libro de reclamaciones" and site.country == "Perú" %}
        {% assign show_image = "true" %}
    {% endif %}
```

2.- Despues del {% endfor %}, agregar el siguiente codigo 

![image](https://github.com/user-attachments/assets/72667539-e961-4e91-a1f7-b36a5568f4a5)

```html
<!-- Mostrar la imagen al final si se cumplen las condiciones -->
{% if show_image == "true" %}
    <a href="/form/libro-de-reclamaciones" title="Libro de Reclamaciones">
        <img class="img-reclamaciones" 
            loading="lazy" 
            src="https://dojiw2m9tvv09.cloudfront.net/imagenes/libroReclamaciones.png" 
            alt="Libro de Reclamaciones" 
            title="Libro de Reclamaciones" 
            width="150" 
            height="90"
            >
    </a>
{% endif %}
```
***

