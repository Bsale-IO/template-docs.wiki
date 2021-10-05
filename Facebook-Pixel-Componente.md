
Artículo Principal [[facebook pixel]]

## Componente Nuevo _(desde `Bsale 5.5`)_

Se debe crear un componente llamado facebook_pixel y pegar el siguiente código

#### Componente `facebook_pixel`
``` django
<!-- facebook_pixel Bsale 5.5 -->
{% if site.facebook_pixel_id.size > 0 %}
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', '{{ site.facebook_pixel_id }}');
  fbq('track', 'PageView');
</script>
<noscript><img height="1" width="1" style="display:none"
  src="https://www.facebook.com/tr?id={{ site.facebook_pixel_id }}&ev=PageView&noscript=1"
/></noscript>
{% endif %}
```
#### Instalación

Insertar el componente facebook_pixel en [[Componente HEAD]]

```js
{{ 'facebook_pixel' | get_component }}
```

### Errores 

#### window.fbq

Si comentas o borras este componente es posible que se levante un mensaje de error con el texto 

```
window.fbq is not a function
```

Para evitar ello no borres el componente. 

## Componente Antiguo _(hasta `Bsale 5.4`)_

Se debe crear un componente llamado facebook_pixel y pegar el siguiente código

#### Componente `facebook_pixel`
``` django
{% if site.facebook_pixel_id.size > 0 %}
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', '{{ site.facebook_pixel_id }}');
  fbq('track', 'PageView');
  window.INIT.config.pixel = true
</script>
<noscript><img height="1" width="1" style="display:none"
  src="https://www.facebook.com/tr?id={{ site.facebook_pixel_id }}&ev=PageView&noscript=1"
/></noscript>
{% endif %}
```
#### Instalación

Insertar el componente facebook_pixel en [[Componente HEAD]]

```js
{{ 'facebook_pixel' | get_component }}
```