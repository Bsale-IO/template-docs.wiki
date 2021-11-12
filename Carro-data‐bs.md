# Generales 

Las variables generales de `data-bs` para `cart` pueden ser impresas en cualquier pantalla y se ven afectadas de forma dinámica al interactuar con el carro, ya sea agregar o quitar productos de este. 

## Items del carro

```html
<div class="cart.items>0</div>
```
Imprime la cantidad de items del carro de forma dinámica

## Precio total del carro 

```html
<div class="cart.total>{{ 0 | money_filter }}</div>
```
Imprime el precio total del carro de forma dinámica 


# Locales 

Sólo pueden ser consumidas en la plantilla de carro

## Item del carro 

```liquid

{% for item in cart_d %}

<div data-bs="cart.item" data-info="{{item.id}}">
   <div data-bs="cart.item.discount">
     <span data-bs="cart.item.discount.value">
        -{{ item.discount }}%
     </span>
   </div>

   <div  data-bs="cart.item.unitPrice">{{ item.finalPrice | money_filter }}</div>
   <del data-bs="cart.item.oldPrice"> {{ item.price | money_filter }}</del>
                                    
                                    
   <!-- botón menos -->
   <button data-bs="cart.quantity.minus">
      - 
   </button>

   <!-- input cantidad-->
   <input data-bs="product.quantity" value="{{ item.quantity }}" min="1">

   <!-- boton más -->
   <button data-bs="product.quantity.plus">
     +
   </button>

   <!-- boton de borrar -->
   <button data-bs="cart.remove">
      Borrar Producto
   </button>

</div><!-- cart.item end -->
{% endfor %}
```

### Acciones 





