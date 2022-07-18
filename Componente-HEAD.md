<sub><sup>[[Home]] > [[Componente]] > Componente HEAD </sup></sub>

Es un componente básico que debe ir dentro de la etiqueta `<head>`

Dentro del componente **head** debes llamar a los siguientes componentes

```liquid
<!-- head Bsale 5.5 -->
{{ 'template version' | get_component }}
{{ 'load head' | get_component }}
{{ 'metadata' | get_component }}
{{ 'style css' | get_component }}
{{ 'analytics' | get_component }}
{{ 'tagmanager - head' | get_component }}
{{ 'facebook_pixel' | get_component }}
{{ 'script js' | get_component }}
{{ 'Google Ads Words' | get_component }}
{{ 'certificacion' | get_component }}
<!-- extensions -->
{{ this | get_extensions }}
```

### Componentes
- [[template version]]
- [[load head | load-json-Bsale#load-head ]]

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