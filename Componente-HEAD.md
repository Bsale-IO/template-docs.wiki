<sub><sup>[[Home]] > [[Componente]] > Componente HEAD </sup></sub>

Es un componente básico que debe ir dentro de la etiqueta `<head>`

Dentro del componente **head** debes llamar a los siguientes componentes

```liquid
<!-- head Bsale 5.5 | version agosto 2020 -->
{{ 'template version' | get_component }}
{{ 'load head' | get_component }}
{{ 'metadata' | get_component }}
{{ 'style css' | get_component }}
{{ 'analytics' | get_component }}
{{ 'tagmanager - head' | get_component }}
{{ 'facebook_pixel' | get_component }}
{{ 'script js' | get_component }}
{{ 'Google Ads Words' | get_component }}
{{ 'certification' | get_component }}
{{ 'schema' | get_component }}
<!-- extensions -->
{{ this | get_extensions }}
```

### Componentes
1.  [[template version]]
1.  [[load head | load-json-Bsale#load-head ]]
1.  [[metadata]]
1.  [[style css]]
1.  [[analytics]]
1.  [[facebook_pixel | Facebook Pixel]]
1.  [[script js]]
1.  [[Google Ads Words]]
1.  [[certification]]
1.  [[schema]]


## Implementación

Donde poner el componente **head** dentro de una [[Plantilla | Plantillas]]
```html
<!DOCTYPE html>
<html lang="es">
   <head>
      {{ 'head' | get_component }}
   </head>
   <body>
      ...
   </body>
</html>
```