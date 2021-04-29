<sub><sup>[[Home]] > [[Liquid Bsale]] > [[Filtros | Liquid Bsale Filtros]] > Filtros de Stock</sup></sub>

Dentro de las plantillas de `Colección`, `Marca`,`Búsqueda` y `Producto` es posible obtener el stock de un producto. Para esto es necesario emplear un filtro get_stock

## Stock del Producto

```
{{ product.id  | get_product_stock }}
```

## Stock de la Variante
Sólo puede ser obtenida desde el plantilla el [[producto | Plantilla Producto]], para obtener esta variable es necesario consultar por cada variable utilizando en [[arreglo for | Liquid-Bsale-Estructuras-Lógicas#loop-for]] y [[definir una nueva variable | Liquid-Bsale-Cómo-usar-Variables#definir-una-nueva-variable]] llamada `variant_stock`.

```js
// variante 1 = 20, variante 2 = 7 
{% for v on variant %}
   {% assign variant_stock = v.id | get_stock_variant %}
   {{stock_variant}}
{% endfor %}
```
Resultado
```js
20
7
```
