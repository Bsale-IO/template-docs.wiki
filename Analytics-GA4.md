### $\color{#D29922}\textsf{\Large\&#x26A0;\kern{0.2cm}\normalsize   I M P O R T A N T E}$
- $\color{orange}{\text{Analytics GA4 es la Nueva Versión de analytics}}$ 
- $\color{orange}{\text{Si usas Universal Analytics este dejará de funcionar en Julio 2023}}$ [más información](https://support.google.com/analytics/answer/11583528?hl=es)
- $\color{orange}{\text{Para poder identificar si mi cuenta es de la versión GA4 tengo que revisar que el código de seguimiento comience con:  }}$
```js
G-   
```

- [Como obtener el codigo de seguimiento de analytics GA4](https://user-images.githubusercontent.com/30732226/210891532-8e5d3f18-54ad-4efd-96b1-dd63f4d4374a.mp4)


## ⚠ Requiere Actualización si tienes un template anterior a 2022

Para poder actualizar a la versión GA4 necesitas:

1. Revisar que tu template este usando la versión [⚠Bsale 5.5](Bsale-Versión#55-beta)
2. Actualizar el componente [load head](load-json-Bsale#load-head-para-bsale-55) a la versión compatible con Bsale 5.5
3. Actualizar los componente de [[Tag Manager | Tag Manager Componente]]

## Eventos

- [[Analytics GA4 Eventos]]
- [[Tag Manager con Analytics GA4 Eventos]]

## ¿Tienes problemas con el registro de compras en Analytics?

Algunas razones por lo que esto ocurre son: 
1. Utilizas código de analytics `UA-`, debes migrar a la version `G-`  
2. Pegaste un código de analytics dentro de tu template, esto provoca que los eventos de ecommerce no se envien correctamente. Sólo necesitas insertarlo dentro de la configuración de tu tienda en línea.
3. Utilizas Analytics y Tagmanager con el mismo código de seguimiento de analytics, basta con que insertes el código en la configuracion de analytics. 
4. No estas utilizando el token [ver video](https://user-images.githubusercontent.com/30732226/210891532-8e5d3f18-54ad-4efd-96b1-dd63f4d4374a.mp4), si no utilizas el token bloqueadores de publicidad cuando bloquear el correcto uso de analytics. 
