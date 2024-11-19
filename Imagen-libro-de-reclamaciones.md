### Nombre de Componente: Pie de pagina > menus

#### Imagen Libro de Reclamaciones: https://dojiw2m9tvv09.cloudfront.net/imagenes/libroReclamaciones.png

### Este componente debe ir adentro del [Componente Pie de Pagina](https://github.com/Bsale-IO/template-docs/wiki/Componente-Pie-de-P%C3%A1gina)

#### Código de componente:


```html
{% if site.country == "Perú" %}
    <div class="text-sm-left text-center">
        <a href="/form/libro-de-reclamaciones" title="Libro de Reclamaciones">
            <img class="img-reclamaciones" 
                loading="lazy" 
                src="https://dojiw2m9tvv09.cloudfront.net/imagenes/libroReclamaciones.png" 
                alt="Libro de Reclamaciones" 
                title="Libro de Reclamaciones" 
                width="100" 
                height="70">
        </a>
    </div>
{% endif %}
```
> [!IMPORTANT]
>
> ### Explicación de la validación:
> Condicional {% if site.country == "Perú" %}: Esta línea verifica si el país del sitio es Perú. Solo si esta condición se cumple, se renderiza el contenido dentro del bloque.
>
>Esto significa que el código que sigue solo se ejecutará y mostrará el enlace al libro de reclamaciones si el sitio está configurado para el país Perú. Si el país es diferente, ese contenido no aparecerá en la página.
>
