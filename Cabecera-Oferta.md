## Componente Inicio > oferta cabecera

Configuración | valor 
---|---
`show` | `true` se muestra<br>`false` no se muestra


```django
{% assign show = true %}

{% if show %}
<div class="m-0 rounded-0 text-center alert alert-primary alert-dismissible fade show" role="alert">
    <!-- el contenido aca: inicio -->
    
    ¡Esto es una oferta!
    
    <!-- el contenido aca: fin -->
    <button type="button" class="close" data-dismiss="alert" aria-label="Close">
        <span aria-hidden="true">&times;</span>
    </button>
</div>
{% endif %}
```

## Llamado del componente

El componente esta insertado en la <ins>Plantilla Inicio</ins>

```django
<!DOCTYPE HTML>
<html>
    <head>
        {{'head'| get_component }}
    </head>
    <body>
        {{ 'body' | get_component }}
        {{ 'Inicio > oferta cabecera' | get_component }} <!-- acá esta el componente -->
        {{ 'Cabecera'| get_component }}
        <main class="bs-main">
            {{ 'Inicio' | get_component }}
        </main>
        {{ 'Pie de pagina'| get_component }}
    </body>
</html>
```
