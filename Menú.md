| variante | descripcion |
| -------- | ----------- |
| `{{menu}}`| `objeto` conjunto de enlaces del menu |
| `{{item}}`| `objeto` elemento de iteracion |
|`{{ item.ml_id }}` | id del elemento en el menú |
| `{{ item.ml_name }}` | nombre del elemento en el menú |
| `{{ item.ml_link }}` | enlace del elemento en el menú |
| `{{item.ty_id}}` | tipo de enlace | 

```js
   {% for item in menu %}
      {{ item.ml_id }}
      {{ item.ml_name }}
      {{ item.ml_link }}
   {% endfor %}
```

### Sub menú
Para trabajar con submenú debes definir una variable local y usar el filtro `get_sub`, en bsale se puede dibujar un menú de diferentes niveles, sin embargo `no se recomienda trabajar con más de 3 niveles de profundidad`.

```js
{% assign menuLv2 =  item.ml_id | get_sub %}
```
#### Construcción de submenú

```liquid
   {% for item in menú %}
      <!-- nivel 1 -->
      
      <a href="{{ item.ml_link }}" title="{{ item.ml_link }}">
         {{ item.ml_link }}
      </a>

      {% assign menuLv2 =  item.ml_id | get_sub %}
      {% for itemLv2 in menuLv2 %}
         
         <!-- nivel 2 -->
      
         <a href="{{ itemLv2.ml_link }}" title="{{ itemLv2.ml_link }}">
            {{ itemLv2.ml_link }}
         </a>

         {% assign menuLv3 =  itemLv2.ml_id | get_sub %}
         {% for itemLv3 in menuLv3 %}
            
           <!-- nivel 3 --> 
     
            <a href="{{ itemLv3.ml_link }}" title="{{ itemLv3.ml_link }}">
               {{ itemLv3.ml_link }}
            </a>

         {% endfor %}

      {% endfor %}

   {% endfor %}
```

