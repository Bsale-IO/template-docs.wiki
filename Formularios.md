<sub><sup>[[Home]] > [[Componente]] > Formulario </sup></sub>


1. [Plantillas de Formularios](#Plantillas-de-Formularios)
2. [Componente de Formulario](#Componente-de-Formulario)
3. [Variables de Formulario](#Variables)
4. [Imprimir Formulario](#Imprimir-Formulario)
5. [Correo de respuesta](#Correo-de-Respuestas)


## Formularios Especiales
1. [Encargar](https://github.com/gmontero/bsale-market-design-doc/wiki/Modal-Producto#modal-encargar-modal--encargar-producto)
2. [Cotización](https://github.com/gmontero/bsale-market-design-doc/wiki/Componente-Carro-Detalle-y-Cotizador#formulario-cotizador)

# Plantillas de Formularios

| Tipo de  plantilla | url |
| ------------------ | ---- |
| `Formulario` | **/form/**`{{nombre formulario}}` |
| `Formulario-exito`, `Formulario-error` | **/form/save/**`{{nombre formulario}}` | 

### Estructura básica Plantilla

```django
<!DOCTYPE html>
<html lang="es">
   <head>
      {{ 'head' | get_component }}
   </head>
   <body>
      {{ 'body' | get_component }}
      {{ 'Cabecera' | get_component }}
      {{ 'Formulario' | get_component }}
      {{ 'Pie de Página' | get_component }}
   </body>
</html>

```


# Componente Formulario

Componente de formulario utilizando estructuras Bootstrap
* El mensaje `{{ msg }}` tiene un filtro `{{ msg | strip_html }}` para evitar que se rompa de la estructura HTML

```django
<div class="row">
   <div class="col-12">
      
      {% if error == false %}
         <!-- mensaje de exito -->
         <div class="jumbotron">
            <h1>{{title}}</h1>
            <p class="lead">{{ msg | strip_html }}</p>

            <p class="lead">
                <a class="btn btn-primary btn-lg" href="/" role="button">Volver al Incio</a>
            </p>
        </div>
      {% elsif error == true %}
         <!-- mensaje de error -->
         <div class="alert alert-danger alert-dismissible fade show" role="alert">
            {{ msg | strip_html }}
            <button type="button" class="close" data-dismiss="alert" aria-label="Close">
               <span aria-hidden="true">&times;</span>
            </button>
         </div>
      {% endif %}

      {% unless error == false %}
         <!-- si el formulario es exitoso no se vuelve a imprimir --> 
         <h1>{{title}}</h1>
         {{ title | print_form: "Gracias por contáctarnos", "Enviar", "", false }}
      {% endunless %}
   </div>
</div>

```
## Variables 

| Código | Descripción |
| ------ | ----------- |
| `{{ title }}` | nombre del formulario , sólo funciona en plantilla formulario |
| `{{ error }}` | `true` Mensaje error <br> `false` Mensaje éxito<br> Si el error es nulo `""` el mensaje también es nulo `""` |
| `{{ msg }}` | Mensaje del formulario, depende de variable `{{ error }}` es editado en la configuración del formulario |


# Imprimir Formulario

```liquid
{{ "nombre formulario" | print_form: "$Mensaje", "$Botón", "$Requerido", $Placeholder }}
```
| Variables | Descripción |
| --------- | ----------- |
| `$Mensaje` | `String` Mensaje de éxito del formulario, aparecera si el formulario no tiene configurado un mensaje personalizado. Debe ir siempre entre comillas | 
| `$Botón` | `String` Texto del botón , debe ir entre comillas |
| `$Requerido` | `String` Texto que aparecerá si el campo es requerido, debe ir entre comillas |
| `$Placeholder` | `Boolean:true` Muestra sólo placeholder |
| `$Placeholder` | `Boolean:false` Muestra  label y  placeholder | 


### Ejemplos
#### 1. Formulario **con label**
```js

{{ "contactanos" | print_form: "Gracias por contáctarnos", "Enviar", "", false }}

```
#### 2. Formulario **sin label**
```js

{{ "contactanos" | print_form: "Gracias por contáctarnos", "Enviar", "", true }}

```
#### 3. Formulario **Botón con icono**

Icono en base a [[fontawesome.com | https://fontawesome.com/v4.7.0/icon/envelope/]]
```js

{{ "contactanos" | print_form: "Gracias por contáctarnos", "<i class='fa fa-envelope'></i>", "*", true }}

```

## Correo de Respuestas

Todos los formularios pueden ser configurados para notificar al cliente la recepción de su correo. Para ello se debe habilitar la opción `Habilitar envío de email al cliente` en la configuración del formulario. 

### Respuestas personalizadas 

Es posible emplear respuestas personalizadas capturando los datos que el cliente llenó en el formulario, esto es posible utilizando la variable `{{data}}`

### Ejemplo de campos 

| nombre de campo de formulario | variable de respuesta |
|---|---|
| nombre | `{{data.nombre}}`
| apellido | `{{data.apellido}}`
| e-mail | `{{data.e-mail}}`
| nombre y apellido | :x: no es posible utilizar nombres con espacio 

### Ejemplo de plantilla de respuesta 

dato | cliente
---|---
nombre | Juan
apellido | González 
e-mail | juangonza@gmail.com


> Hola `{{data.nombre}}` `{{data.apellido}}`:<br>
> Gracias por confiar en nosotros, te responderemos a la brevedad a tu correo `{{data.e-mail}}`


#### Correo que recibe el cliente

```
Hola Juan González:
Gracias por confiar en nosotros, te responderemos a la brevedad a tu correo juangonza@gmail.com
```



