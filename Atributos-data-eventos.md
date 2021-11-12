# Producto 

## Stock del producto 
```html
<div data-bs='product.stock' data-info='{"0":"agotado","full":"en stock", "unlimitedStock":"en stock"}'></div>
```
> - ver [[configuración del mensaje de stock acá | Mensaje Stock]]

## SKU producto 

```html
<div data-bs='product.sku'></div>
```
Imprime sku de variante seleccionada 

## Cantidad de producto 

```html
<!-- botón menos -->
<button data-bs="product.quantity.minus">
 - 
</button>

<!-- input cantidad-->
<input data-bs="product.quantity" value="1" min="1">

<!-- boton más -->
<button data-bs="product.quantity.plus">
+
</button>
```
- Muestra la cantidad del producto `data-bs="product.quantity"`, es posible ingresar datos directamente
- Al presionar `data-bs="product.quantity.minus"` se resta una unidad a la cantidad, si la cantidad es `1` no ocurrirá la resta
- Al presionar `data-bs="product.quantity.plus"` se suma una unidad a la cantidad, si la cantidad igual al stock habilitado del producto no ocurrirá nada 




