## Componente personalizable

Nombre: `Carro desplegable` (por defecto, puede llevar cualquier otro nombre)

* Debe respetar los atributos "**data-**attribute" para la asignación de eventos del carrito de compras
* Adicionalmente puede crear otros componentes para el carro personalizable.
* Para utilizar el componente es necesario el uso del filtro "get_cart_dropdown"
> Uso de get_cart_dropdown: {{ 'Nombre de componente' | get_cart_dropdown }}

```css
<!-- ícono y textos en caso de que el carro esté vacío -->
{% assign iconCart = '<i class="fas fa-shopping-cart"></i>' %}
{% assign txtCart  = 'Tú carro está vacío.' %}
{% assign txtBag   = 'Tú bolsa está vacía' %}

<div id="cart_dropdown" data-bs="cart.dropdown" class="dropdownContent cart_dropdown">
    <!-- Carrito vacío -->
    <div id="containerCartEmpty" data-bs="cart.empty" class="containerCartEmpty d-none" data-txt-cart="{{ txtCart }}" data-txt-bag="{{ txtBag }}">
      <i class="fas fa-shopping-cart"></i>
      <p>${titleCartEmpty}</p>
      <button data-bs="btnCloseDropdown" class="btn btn-primary mx-1 w-50">Cerrar</button>
    </div>
    
    <!-- Template para el dibujado de los items del carrito -->
    <div data-bs="containerItemsCart" class="containerItemsCart">
    </div>
    
    <!-- Resumen del carrito -->
    <div id="footerDropdownCart" data-bs="cart.filled" class="footerDropdownCart d-none"> 
        <hr>
        <div class="containerSubtotal">
          <h5>
            Subtotal: <span data-bs='cart.subtotal'> ${bsale.cart.total}</span>
          </h5>
        </div>
    
        <div class="d-none">
          <button data-bs="cart.keepbuying" class="btn btn-primary" title="Seguir Comprando">Seguir comprando</button>
        </div>
    
        
        <div class="containerButtonGoToPay">
          <button data-bs="btnCloseDropdown" class="btn btn-secondary mx-1">Cerrar</button>
          <a data-bs="cart.continue" href="/cart/display/" class="btn btn-primary mx-1"> Continuar <i class="fas fa-arrow-right"></i></a>
        </div>
    </div>
</div>

<!-- Section (creado para cada item) -->
<section class="cart__item" data-bs="cart.item" data-info="${ item.id }" data-cart-item="cart_item">
    <div class="containerItemCart fadeIn">
      <div class="detailItemCart">
        <div class="bs-img-square">
          <div data-bs="cart.item.discount" class="${item.discount.class} d-none">
              <strong data-bs="cart.item.discount.value">
                -${item.variant.discount}%
              </strong>
          </div>
          <picture>
              <img src="${item.variant.image}" alt="${item.variant.name}" title="${item.variant.name}">
          </picture>
        </div>
    
        <div class="infoItemCart">
          <a href="${item.variant.link}" title="${item.variant.name}">
            ${item.variant.name}
          </a>
          <span class="textPriceUnity">Precio unidad</span>
          <strike data-bs="cart.item.oldPrice">
            ${item.variant.price}
          </strike>
          <div data-bs="cart.item.unitPrice">
            ${item.variant.finalPrice}
          </div>
            <div data-bs="cart.stock.msg" class="d-none"></div>
            </div>
        </div>
      
      <div class="quantityButtons">
          <div class="input-group">
            <div class="input-group-prepend">
              <button data-bs="cart.quantity.minus" class="btn btn-secondary">
                <i class="fas fa-minus"></i>
              </button>
            </div>
            <input data-bs="cart.quantity" class="form-control text-center" type="number" value="${item.quantity}" min="1">
            <div class="input-group-append ">
              <button data-bs="cart.quantity.plus" class="btn btn-secondary">
                <i class="fas fa-plus"></i>
              </button>
            </div>
          </div>
          <button data-bs="cart.remove" data-info="" class="btn btn-secondary btn_cart_remove">
            <i class="fas fa-trash-alt"></i>
          </button>
      </div>
    </div>
</section>

```
***
## Componente fijo!

Nombre: `Carro desplegable` (por defecto, puede llevar cualquier otro nombre)

> Debe respetar las 

```css

```