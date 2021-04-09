Para registra eventos mediante universal analytics debes tener una cuenta 


## Variable 
Lo primero es crear una variable en google tag manager 

1. Ve al menú variables
2. Baja hasta la tarjeta Variables deficionas por usuario y haz clic en NUEVA
3. Selecciona tipo de variable <ins>Configuración Google Analytics</ins>
4. Configuración de la variable:

   > | Configuración | Valor | 
   > |---|---|
   > | ID de seguimiento | Pon tu código de google analytics <br> Universal Analytics `UA-000000000-0`|
   > | Dominio de la cookie | auto | 
   > | Más Ajustes | Comercio electronico<br> ☑️ Habilitad funciones de comercio electrónico mejorado <br> ☑️ Usar capa de datos | 

## Activadores 

1. Anda al menu activadores y haz clic en el botón NUEVO
2. Clic en Configuración del activador 
3. Selecciona el tipo de activador </ins>**Evento Personalizado**</ins>
4. Eventos que necesitas Configurar, por cada evento debes generar un activador nuevo. 

Título del Activador | Nombre del evento | Este activador se activa en | Ejecutar este activador cuando...
---|---|---|---
Agregar al Carro | addToCart | ☑️ Algunos eventos personalizados | `Event` es igual a `addToCart`
Eliminar del carro | removeFromCart | ☑️ Algunos eventos personalizados | `Event` es igual a `removeFromCart`
Checkout | checkout | ☑️ Algunos eventos personalizados | `Event` es igual a `checkout`
Venta | purchase | ☑️ Algunos eventos personalizados | `Event` es igual a `purchase`
Búsqueda | seach | ☑️ Algunos eventos personalizados | `Event` es igual a `search`


## Etiqueta 
Debe crear una etiqueta 

Configuración de etiqueta | Google Analytics Universal Analytics 