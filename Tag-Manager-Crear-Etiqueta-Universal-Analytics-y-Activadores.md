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

1. Ve al menú etiquetas y haz clic en el botón nuevo 
2. haz Clic en Configuración de la etiqueta y selecciona **<ins>Google Analytics: Universal Analytics</ins>**
3. Configuración 

Configuración |  valor 
---|---
Tipo de etiqueta | Google Analytics: Universal Analytics
Tipo de Seguimiento | Pagina Vista
Configuración de Google Analytics | Selecciona la variable configurada en el paso **Variables**
Configuraciones Avanzadas | Opciones de activación de etiqueta<br> Una vez por evento

4. Agrega el Activador All Pages, Página Vista
5. En activación selecciona los activadores definidos en el paso **Activadores**
6. Clic en el botón Guardar


## Publicación 

Para que los eventos comiencen a registrarse en tu sitio debes publicar la etiqueta y tener configurado tu google analytics para comercio electrónico 
