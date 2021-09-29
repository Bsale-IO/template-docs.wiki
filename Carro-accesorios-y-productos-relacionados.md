> ### ⚠️ Este desarrollo está en beta y probablemente aun no lo puedas implementar en tu template

Es posible obtener los productos relacionados y accesorios desde el carro de compra siempre que los productos agregados al carro posean productos relacionados y/o accesorios

Se _**mostrará un máximo de 25 accesorios y 25 productos relacionados**_, los productos a mostrar dependerá de cuantos productos haya en carro. 

- Si hay 5 productos en el carro y cada uno de ellos tiene 8 productos relacionados, se mostrarán 5 productos relacionados por cada producto en carro.
- Si hay 2 productos en el carro, uno de ellos tiene 8 productos relacionados y otro no tiene productos relacionados se mostrarán los 8 productos del primero 
- Si hay 26 productos en carro y cada uno tiene 2 o más productos relacionados, se mostrarán  1 producto relacionado por cada uno de los 25 primeros productos agregados. 
- Si hay dos productos en el carro y ambos tienen los mismos productos relacionados, sólo se mostrarán los productos relacionados del primero (no se repetirán productos relacionados)  

Los componentes de productos relacionados y accesorios, pueden ser utilizados juntos o por separado.

## Accesorios 

Se debe agregar en el componente Carro lo siguiente: 

```liquid
{% if items > 0 %}
   <div class="col-12">
     {{ cart_d | get_accessories_cart: "carro> accesorios relacionados" }}
   </div>
{% endif %}
```
### Estructura 

```liquid
{% for product in accessories %}
	{{product.title}}
	{{product.id}}
	{{product.id_producto}}
	{{product.notice}}
	{{product.variant_price}}
	{{product.variant_id}}
	{{product.default_image}}
	{{product.price_list}}
	{{product.video_url}}
	{{product.link}}
	{{product.description}}
	{{product.has_decimal}}
	{{product.discount_rate}}
	{{product.discount_name}}
	{{product.discount_cant}}
	{{product.final_price}}
{% endfor %}
```

## Productos relacionados
 
Se debe agregar en el componente Carro lo siguiente: 

```liquid
{% if items > 0 %}
   <div class="col-12">
     {{ cart_d | get_related_cart: "carro> productos relacionados" }}
   </div>
{% endif %}
```

### Estructura 

```liquid
{% for product in related %}
	{{product.title}}
	{{product.id}}
	{{product.id_producto}}
	{{product.notice}}
	{{product.variant_price}}
	{{product.variant_id}}
	{{product.default_image}}
	{{product.price_list}}
	{{product.video_url}}
	{{product.link}}
	{{product.description}}
	{{product.has_decimal}}
	{{product.discount_rate}}
	{{product.discount_name}}
	{{product.discount_cant}}
	{{product.final_price}}
{% endfor %}
```