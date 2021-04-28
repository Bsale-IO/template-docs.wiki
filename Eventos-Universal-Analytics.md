Para poder registrar eventos en google analytics UA (universal analytics) debes: 
1. Tener una cuenta en google analytics 
2. Configurar la cuenta para registrar eventos de comercio avanzado 
3. Poner el código de tracking en la Configuración de la Tienda de Bsale, si es Universal analytics el codigo comenzará con `UA-`
   
   > ```js
   > //Ejemplo
   > UA-12345678-9
   > ```

## Eventos Enviados 

### 1. Purchase (Venta)

Se registra cada vez que un cliente finaliza un proceso de compra, no se diferencia entre ventas por pagar (transferencias) y ventas pagadas

```js
{
        event: 'purchase',
        transaction_id: id,  // ID de la transacción
        currency: "USD",     // Formato de moneda según la moneda configurada en la lista de precio asociada a tu tienda
        value: 30000,        // costo total de la venta 
        items:[{
            id: 1234,                      // sku del producto 
            name: "Camisa Negra Talla L",  // nombre del producto
            quantity: 2,                   // cantidad de unidades del producto
            price: 7500                    // costo unitario del producto
          },{
            id: 6658,                      // sku del producto 
            name: "Pantalon Azul Talla 42",  // nombre del producto
            quantity: 1,                   // cantidad de unidades del producto
            price: 15000                    // costo unitario del producto
         }]

}
```