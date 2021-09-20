Es posible obtener los productos relacionados y accesorios desde el carro de compra siempre que los productos agregados al carro posean productos relacionados y/o accesorios  

## Accesorios 
```liquid
{{ card_d | get_accessories_cart: "nombre del componente"}}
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

```liquid
{{ card_d | get_related_cart: "nombre del componente"}}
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