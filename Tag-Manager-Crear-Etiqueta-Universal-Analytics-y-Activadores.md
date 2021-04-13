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


## Etiquetas 

Por cada evento se debe crear una etiqueta 

### 1. Etiqueta UA agregar al carro

Configuración de la etiqueta | Valor 
---|---
Tipo de etiqueta | Google Analytics: Universal Analytics
Tipo de seguimiento | Evento
Categoría | Ecommerce
Acción | Add to Cart
Etiqueta | Tu ID de analytics
Configuración de Google Analytics | Tu variable de analytics 
Activación | Activador Agregar al Carro

### 2. Etiqueta UA Remove from Cart

Configuración de la etiqueta | Valor 
---|---
Tipo de etiqueta | Google Analytics: Universal Analytics
Tipo de seguimiento | Evento
Categoría | Ecommerce
Acción | Remove from Cart
Etiqueta | Tu ID de analytics
Configuración de Google Analytics | Tu variable de analytics 
Activación | Activador Eliminar del Carro

### 3. Etiqueta UA Purchase

Configuración de la etiqueta | Valor 
---|---
Tipo de etiqueta | Google Analytics: Universal Analytics
Tipo de seguimiento | Página Vista
Configuración de Google Analytics | Tu variable de analytics 
Activación | Activador Venta






## Publicación 

Para que los eventos comiencen a registrarse en tu sitio debes publicar la etiqueta y tener configurado tu google analytics para comercio electrónico 
