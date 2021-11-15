## Estructura Básica

Los slider en los templates por defecto se inicializan como slick slider 

```liquid
<div data-bs="slider" data-info"{{JSON de configuración}}">
   {% for item in arreglo %}
      <div class="item">
      ...
      </div>
   {% endfor %}
</div>
```

## Estructura para Owlslider

El administrador de slider en Bsale carga la libreria owlcarousel, para que se inicialice es necesario agregar la clase `owl-carousel`, de lo contrario de iniciará como un slick slider 

```liquid
<div class="owl-carousel" data-bs="slider" data-info"{{JSON de configuración}}">
   {% for item in arreglo %}
      <div class="item">
      ...
      </div>
   {% endfor %}
</div>
```

## Arreglos

Es posible consumir diferentes array como por ejemplo 
- Productos de una colección 
- [[Marcas Slider Carousel | Marcas ]]
- Imagenes de un producto
- [[Slider generado con el administrador de Slider | Slider Carrusel ]]