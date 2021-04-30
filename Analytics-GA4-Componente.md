> ### ¡Importante! ⚠
> Para utilizar este componente es necesario que actualices el componente [load head para Bsale 5.5](load-json-Bsale#load-head-para-bsale-55)

## Componente `analytics`

- Crea un componente con el nombre `analytics`
- Copiar y Pega este código dentro del componente `analytics`

```django
{% if site.google_analytics_id.size > 0 %}
    <script async src="https://www.googletagmanager.com/gtag/js?id={{ site.google_analytics_id | upcase | strip }}"></script>
    <script>
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', '{{ site.google_analytics_id | upcase | strip }}');
    </script>
{% endif %}
```
### Instalación 
Inserta este componente del del [[componente head]]

```js
{{ "analytics" | get_component }}
```
