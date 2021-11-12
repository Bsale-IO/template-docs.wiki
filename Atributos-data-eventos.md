# Producto 

## Selección variante 

Si `data-bs="product.variant"` no está presente en la página estará seleccionada la variante por defecto del producto

### Mediante Select 
```liquid
<select data-bs="product.variant">
   {% for var in variant %}
      <option data-info='{{var.id}}' value="{{ forloop.index }}"
              {% if var.id == product.variantId %} selected {% endif %}>
              {{var.sku}} {{ var.title }}
      </option>
   {% endfor %}
</select>
```

### Mediante Radio Button

```liquid
{% for var in variant %}
   <input data-bs="product.variant" data-info="{{var.id}}"
          type="radio" 
          value="{{ forloop.index }}" 
          id="var{{forloop.index}}"
          name="variants"
          {% if var.id == product.variantId %} checked {% endif %}>
    <label for="var{{forloop.index}}">
       {{var.title}}
    </label>
{% endfor %}
```

## Stock

```html
<div data-bs='product.stock' data-info='{"0":"agotado","full":"en stock", "unlimitedStock":"en stock"}'></div>
```
> - ver [[configuración del mensaje de stock acá | Mensaje Stock]]

## SKU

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

## Agregar al Carro 

```html
<button data-bs='cart.add'>
Agregar al Carro
</button>
```

#### ⚠ I M P O R T A N T E 

Es necesario que la pagina tenga al menos `data-bs="product.quantity"` para poder agregar al carro






