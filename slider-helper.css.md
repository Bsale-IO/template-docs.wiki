Es un librería para mejorar el renderizado del sitio


## Instalación
1. Descarga el archivo [slider-helper.css](https://raw.githubusercontent.com/Bsale-IO/template-docs/master/docs/helper/slider-helper.css)
2. Agregalo a los archivos de tu template
2. Inserta el archivo en el componente `style css`
   >```liquid
   ><link rel="stylesheet" media="all" href="{{'slider-helper.css' | asset_url}}">
   >```

## Forma de uso

Se debe replicar la configuración del slider utilizando clases para permitir que el slider sea vea cómo está configurado aun cuando no se carga la librería JS

### Ejemplo
```html
{% capture option_slider %}
        "slidesToShow": 6
{% endcapture %}

<div class="slick-horizontal show-6" data-bs='slider' data-info='{ {{option_slider | strip_newlines | replace: '    ', ''}} }'>
    {% for a in array %}
        <div class="item">
            ...
        </div>
    {% endfor %}
</div>
```
- Configuración `option_slider` tiene `"slidesToShow": 6`
- El slider tiene clase `slick-horizontal` y `show-6`
- **_Siempre mostrará 6 elementos_**

### Ejemplo

El slider puede mostrar hasta 12 elementos a la vez 
```html
{% capture option_slider %}
        "slidesToShow": 12
{% endcapture %}

<div class="slick-horizontal show-12" data-bs='slider' data-info='{ {{option_slider | strip_newlines | replace: '    ', ''}} }'>
    {% for a in array %}
        <div class="item">
            ...
        </div>
    {% endfor %}
</div>
```
- Configuración `option_slider` tiene `"slidesToShow": 12`
- El slider tiene clase `slick-horizontal` y `show-12`
- **_Siempre mostrará 12 elementos_**


## Breakpoints 

Los breakpoint son configuraciones de medida de pantalla que permiten indicar al slider que cuando la pantalla cumpla de un ancho especifico cargará una configuración particular, esto permite que el diseño del slider sea responsive 
 
Breakpoint | < 384px | < 576px | < 768px | < 992px | < 1200px 
-----------|-----|-----|-----|-----|------
Elementos Máximos | 12 | 12 | 12 | 12 | 12 
Elementos Mínimos | 1 | 1 | 1 | 1 | 1 

1. Quiero que siempre muestre 6 elementos uso la clase `show-6`
2. Quiero que tenga un breakpoint a los `768px` y muestre `4` elementos, uso la clase `breakpoint-768-show-4`

### Importante
Siempre tengo que igualar la configuración del slider con las clases helper




#### Ejemplo con Breakpoint
```html
{% capture option_slider %}
        "slidesToShow": 6
        "responsive": [
            {
                "breakpoint": 768,
                "settings": {
                    "slidesToShow": 4 
                }
            },
{% endcapture %}

<div class="slick-horizontal show-6 breakpoint-768-show-4" data-bs='slider' data-info='{ {{option_slider | strip_newlines | replace: '    ', ''}} }'>
    {% for a in array %}
        <div class="item">
            ...
        </div>
    {% endfor %}
</div>
```
- Configuración `option_slider` tiene `"slidesToShow": 6` y tiene configurado un breakpoint a los 768 pixeles de 4; _**cuando la pantalla sea inferior a 768px mostrará 4 elementos, si es mayor a 768 mostrará 6**_
- El slider tiene clase `slick-horizontal`, `show-6` y `breakpoint-768-show-4`; _**cuando la pantalla sea inferior a 768px mostrará 4 elementos, si es mayor a 768 mostrará 6**_

### Ejemplo combinar breakpoint
```django
{% capture option_slider %}
        "slidesToShow": 6
        "responsive": [
            {
                "breakpoint": 992,
                "settings": {
                    "slidesToShow": 5 
                }
            },{
                "breakpoint": 576,
                "settings": {
                    "slidesToShow": 3 
                }
            }
{% endcapture %}
<div class="slick-horizontal breakpoint-576-show-3 breakpoint-992-show-5 show-6"...>  
 ```
# Preguntas 
#### ¿puedo crear nuevos breakpoint?
NO
#### ¿puedo crear más de 12 elementos a la vez?
NO