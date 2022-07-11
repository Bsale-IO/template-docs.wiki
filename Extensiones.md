Para poder agregar extensiones a tu sitio web es necesario agregar el filtro `get_extensions` al componente `head`

```liquid

<!-- head Bsale 5.5 -->
{{ 'load head' | get_component }}
{{ 'metadata' | get_component }}
{{ 'style css' | get_component }}
{{ 'analytics' | get_component }}
{{ 'tagmanager - head' | get_component }}
{{ 'facebook_pixel' | get_component }}
{{ 'script js' | get_component }}
{{ 'Google Ads Words' | get_component }}
<!-- extensions -->
{{ this | get_extensions }}
```
