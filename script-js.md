Componente en el que se insertan las [[Librerías]] JS, se inserta dentro del [[componente head]]

- Si necesitas agregar scripts puedes hacerlo desde la librería _**modificaciones.js**_
- ⚠ Si borras cualquiera de las librerías pueden ocurrir errores de funcionamiento

## Componente básico 
```django
<!-- 1. jquery 3.x ----------><script defer src="{{ jquery3 }}" ></script>
<!-- 2. bootstrap 4.x -------><script defer src="{{ bootstrap4_js }}"></script>
<!-- 3. slick.js 1.x --------><script defer src="{{ slick1 }}"></script>
<!-- 4. Bsaje.js ------------><script defer src="{{ bsale5_js }}"></script>
<!-- 5. Tus Modificaciones --><script defer src="{{ 'modificaciones.js' | asset_url }}"></script>
```

## Quiero insertar una nueva librería

Si necesitas insertar una librería diferente debes agregarla a [[archivos]] y llamarla utilizando el [[Filtros de enlaces e Imágenes | Liquid Bsale Filtros de enlaces e Imágenes]] 

#### Ejemplo

Es importante de utilices el atributo `defer` al momento de insértalo para no perjudicar el tiempo de carga de tu sitio

```django
<script defer src="{{ 'mi_archivo_nuevo.js' | asset_url }}"></script>
```

Al agregarlo debe ser después de las otras librerías  

```django
<!-- 1. jquery 3.x ----------><script defer src="{{ jquery3 }}" ></script>
<!-- 2. bootstrap 4.x -------><script defer src="{{ bootstrap4_js }}"></script>
<!-- 3. slick.js 1.x --------><script defer src="{{ slick1 }}"></script>
<!-- 4. Bsaje.js ------------><script defer src="{{ bsale5_js }}"></script>
<!-- 5. Tus Modificaciones --><script defer src="{{ 'modificaciones.js' | asset_url }}"></script>

<script defer src="{{ 'mi_archivo_nuevo.js' | asset_url }}"></script>
```