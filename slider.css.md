Es un librería para mejorar el renderizado del sitio


## Instalación
1. Descarga el archivo [slider-helper.css](https://raw.githubusercontent.com/Bsale-IO/template-docs/master/docs/helper/slider-helper.css)
2. Agregalo a los archivos de tu template
2. Inserta el archivo en el componente `style css`
   >```liquid
   ><link rel="stylesheet" media="all" href="{{'slider-helper.css' | asset_url}}">
   >```

## Forma de uso

El slider debe tener la clase `slick-horizontal` y la clase helper de los elementos a mostrar 

#### Ejemplo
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

Construcciones de las clases 
Breakpoint | < 384px | < 576px | < 758px | < 992px | < 1200px | general
-----------|-----|-----|-----|-----|------|--------
Elementos Máximos | 12 | 12 | 12 | 12 | 12 | 12
Elementos Mínimos | 1 | 1 | 1 | 1 | 1 | 1 


1. Quiero que se muestren `3` elementos en `576px`, `5` en `992px` y 6 si es mayor

```
{% capture option_slider %}
        "slidesToShow": 6
        "responsive": [
            {
                "breakpoint": 992,
                "settings": {
                    "slidesToShow": 6 
                }
            },{
                "breakpoint": 992,
                "settings": {
                    "slidesToShow": 6 
                }
            }
{% endcapture %}
<div class="slick-horizontal breakpoint-576-show-3 breakpoint-992-show-5 show-6"...>  
 ```
