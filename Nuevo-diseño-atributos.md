Para los atribut


## **Componente Producto > detalle > atributos**



## **Coleccion Buscador Marca > Filtros**

```
{% assign deleteAttibutes = "Atributo_borrado1,Atributo_borrado2" | split: ',' %}

{% comment %} VERSION SEPTIEMBRE 2022{% endcomment %}
<aside class="bs-collection-filter">
    <form id="bs-collection-filter-form">
        <section class="row">
            <div class="col-12 h3 d-none d-lg-block">
                    Filtros
            </div>
            <div class="col-12 d-flex d-lg-block align-items-center justify-content-between mb-1">
                <a  class="btn btn-secondary order-lg-2"
                    href="{{ paginate.link }}">
                    <i class="fas fa-undo-alt"></i>
                    <span class="d-none d-sm-inline">Limpiar</span>
                </a>
                <a class="d-lg-none btn btn-link collapsed" href="#filter-toggle" data-toggle="collapse" role="button" title="Filtros">
                        Filtros
                        <i class="fas fa-caret-down"></i>
                </a>
                
                <button class="btn btn-secondary" type="submit">
                    <i class="d-none d-lg-inline fas fa-filter"></i>
                    Filtrar
                </button>
            </div>
        </section>
        <section class="collapse d-lg-block" id="filter-toggle" >
            {% if collection.limitPrice.minPrice != collection.limitPrice.maxPrice %}
                <div id="bs-collection-filter-price" class=" my-1">
                    <ul class="list-group">
                        <li class="list-group-item">
                            <div
                                data-bs="filter.range"
                                data-min="{{ collection.limitPrice.minPrice }}"
                                data-max="{{ collection.limitPrice.maxPrice }}"
                        >
                            </div>
                        </li>
                    </ul>
                </div>
            {% endif%}
        
            {% for attr in collection.attributes %}
                {%assign flagAttr = false %}
                {% for del in deleteAttibutes %}
                    {% if attr[0] == del %}
                        {%assign flagAttr = true %}
                        {{break}}
                    {% endif %}
                {% endfor %}
                <!-- elimina marca si esta en la url /brand/ -->
                {% if attr[0] == "Brands" and current_url contains "/brand/" %}
                    {% assign flagAttr == true %}
                {% endif %}
                <!---------------------------->
                {% if flagAttr == false %}
                    {% if attr[1].values.size > 0 %}
                            <div class="panel-heading my-1">
                                <a
                                    class="btn d-flex justify-content-between align-items-center bs-filter-btn collapsed" 
                                    data-toggle="collapse" 
                                    href="#{{ attr[1].code }}">
                                    {{ attr[1].name }}<i class="fas fa-angle-down"></i>
                                </a>
                            </div>
                            <div id="{{ attr[1].code }}" class="panel-collapse collapse my-1 {% if attr[1].isColor == 1 %} panel-color{%endif%}">

                            {% if attr[1].isColor == 1 %}
                                <style>
                                    .bs-filter-color-input{
                                        display:none;
                                    }
                                    .bs-filter-color-label{
                                        max-width:300px;
                                        display:flex;
                                        position:relative;
                                        align-items:center;
                                        margin:0;
                                    }
                                    .bs-filter-color-label::before{
                                        content:"";
                                        background: var(--attr-code);
                                        display:block;
                                        width:2rem;
                                        height:2rem;
                                        border-radius:2rem;
                                        position:relative;
                                        box-shadow: 0px 0px 0px 2px rgba(0,0,0,0.5) inset;
                                        margin-right:.5rem;
                                    }

                                    .bs-filter-color-input:checked+.bs-filter-color-label::after{
                                        content:"";
                                        width:1rem;
                                        height:1rem;
                                        display:block;
                                        position:absolute;
                                        bottom:0;
                                        left:1rem;
                                        background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' width='8' height='8' viewBox='0 0 8 8'%3e%3cpath fill='%23fff' d='M6.564.75l-3.59 3.612-1.538-1.55L0 4.26l2.974 2.99L8 2.193z'/%3e%3c/svg%3e"); 
                                        background-repeat: no-repeat;
                                        background-position:center center;
                                        background-color:var(--primary-color, black);
                                        outline:2px solid white;
                                        border-radius:4px;
                                    }
                                   
                                </style>
                                <ul class="list-group">
                                {% for color in attr[1].attrDetails %}
                                    <li class="list-group-item py-2">
                                        <input id="{{ attr[1].code | url_encode}}-{{ forloop.index }}"
                                                class="bs-collection-filter-input bs-filter-color-input"
                                                type="checkbox"
                                                value="{{ color.name | url_encode }}"
                                                title="{{ color.name | capitalize }}"
                                                data-filter="{{ attr[1].code | url_encode }}[]">
                                        <label class="bs-filter-color-label" style="--attr-code:{{color.code}}" for="{{ attr[1].code | url_encode}}-{{ forloop.index }}" data-tooltip="{{ color.name | capitalize }}">
                                        {{ color.name | capitalize }} {{color.id_color}}
                                        </label>      
                                {% endfor %}
                                    </li>
                                </ul>
                            {% else %}
                                <ul class="list-group">
                                    {% assign data = attr[1].code %}
                                    {% for item in attr[1].values %}
                                        {% if item.size > 0 %}
                                            <li class="list-group-item py-2">
                                                <div class="custom-control custom-checkbox">
                                                    <input
                                                        id="{{ attr[1].code | url_encode}}-{{ forloop.index }}"
                                                        class="custom-control-input bs-collection-filter-input"
                                                        type="checkbox"
                                                        value="{{ item | url_encode }}"
                                                        data-filter="{{ attr[1].code | url_encode }}[]">
                                                    <label class="custom-control-label" for="{{ attr[1].code | url_encode }}-{{ forloop.index }}">
                                                        {{ item }}
                                                    </label>
                                                </div>
                                            </li>
                                        {% endif %}
                                    {% endfor %}
                                </ul>
                            {% endif %}
                            </div>
                   
                    {% endif %}
                {% endif %}
                {%assign flagAttr = false %}
            {%endfor%}
        </section>
    </form>
</aside>
```