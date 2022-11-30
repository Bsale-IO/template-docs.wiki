## Necesita:
- bootstrap 4 o superior
- modificaciones de container-xxl xxl 

### Archivo: style.css
```css
@media screen and (min-width:1400px){
    .container-xxl, .container{
        max-width:1320px;
        margin-right:auto;
        margin-left:auto;
    }
}
```
### Componente: migas de pan

```liquid
<div class="d-none d-md-block bs-breadcrumb" aria-label="breadcrumb">
    <nav class="container-xxl container">
        <ol class="breadcrumb">
            <li class="breadcrumb-item">
                <a href="/" title="{{site.name | capitalize}}">Inicio</a>
            </li>
            {%if current_url contains "/product/"%}
                {% if product.collections.size > 1 %}
                    <!-- multiple --> 
                    <li class="breadcrumb-item dropdown">
                        <a class="breadcrumb-item dropdown-toggle" type="button" id="breadcrumb-collection" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
                            Colecciones
                        </a>
                        <div class="dropdown-menu" aria-labelledby="dropdownMenuButton">
                            {% for e in product.collections %}
                            <a class="dropdown-item" href="{{e.url}}">{{e.name | capitalize}}</a>
                            {% endfor %}
                        </div>
                    </li>
                {% elsif product.collections.size == 1 %}
                <!-- simple --> 
                    <li class="breadcrumb-item"><a href="{{ product.collections[0].url }}">{{ product.collections[0].name | capitalize }}</a></li>
                {% endif %}
                <li class="breadcrumb-item active" aria-current="page">{{title | capitalize }}</li>
            {% elsif current_url contains "/article/" %}
                <li class="breadcrumb-item">
                    <a href="/blog" title="Blog">Artículo</a>
                </li>
                <li class="breadcrumb-item active" aria-current="page">{{title | capitalize}}</li>
                
            {% elsif current_url contains "/policies/" %}
                <li class="breadcrumb-item">
                    <a href="/policies" title="Políticas">Políticas</a>
                </li>
                <li class="breadcrumb-item active" aria-current="page">{{title | capitalize}}</li>
                
            {% elsif current_url contains "?search_text=" %}
                <li class="breadcrumb-item">
                    <a href="{{current_url}}" title="Buscador">Buscador</a>
                </li>
                <li class="breadcrumb-item active" aria-current="page">{{title | capitalize }}</li>
            {% elsif current_url contains "/cart/" %}
                <li class="breadcrumb-item active" aria-current="page">Carro</li>
            {% else %}
                <li class="breadcrumb-item active" aria-current="page">{{title | capitalize}}</li>
            {% endif %}
        </ol>
    </nav>
</div>
```