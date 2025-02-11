## Componente por defecto en los templates 

<details>
  <summary>Código Componente Modal Inicio suscripción</summary>

```html
{% assign modal_size = 'lg' %}
{% assign imagen = '25v2.png' %}
{% assign titulo_modal = '¡Suscríbete ahora!' %}
{% assign texto_modal = 'Sé el primero en recibir nuestras promociones y noticias exclusivas.' %}
{% assign modal_activado = true %}

<!-- no soporta esta configuración show, el modal se verá siempre !-->
{% capture config_modal %}
   "delay":15,
   "show":"always"
{% endcapture %}

{% capture modalBody %}
<div class="modal-flex-container">
    <div class="modal-image">
        <picture>
            <source media="(min-width: 1200px)" {{ imagen | source_tag_attributes: 'X' }}>
            <source media="(min-width: 992px)" {{ imagen | source_tag_attributes: 'L' }}>
            <source media="(min-width: 768px)" {{ imagen | source_tag_attributes: 'M' }}>
            <source media="(min-width: 0px)" {{ imagen | source_tag_attributes: 'S' }}>
            <img 
                class="img-fluid" 
                title="{{ site.name }}" 
                alt="{{ site.name }}"
                {{ imagen | img_tag_attributes: 'S' }}>
        </picture>
    </div>
    
    <div class="modal-content-section">
        <div class="logo-container">
            <img
                class="img-fluid" 
                title="{{ site.name }}" 
                alt="{{ site.name }}"
                {{ site.logo | img_tag_attributes: 'S' }}>
        </div>
        <div class="promo-text">
            <h2>{{ titulo_modal }}</h2>
            <p>{{ texto_modal }}</p>
        </div>
        <div class="boton-suscripcion">
            {{ 'Suscripcion modal' | print_form: "Gracias por contactarnos", "Enviar", "", "false" }}
        </div>
    </div>
</div>
{% endcapture %}

{% if modal_activado %}
<div id="modal-suscripcion" class="modal fade show modal-suscripcion" data-bs="modal" data-info='{ {{config_modal | strip_newlines }} }' tabindex="-1" role="dialog">
    <div class="modal-dialog modal-{{modal_size}}" role="document">
        <div class="modal-content custom-modal">
            <button type="button" class="close-button" data-dismiss="modal" aria-label="Close">
                <span aria-hidden="true">&times;</span>
            </button>
            <div id="cambios" class="modal-body no-padding">
               {{modalBody}}
            </div>
        </div>
    </div>
</div>
{% endif %}


```
</details>

<details>
  <summary>Código CSS Modal Inicio suscripción</summary>

```css
/* Animaciones */
@keyframes modalFadeIn {
    from {
        opacity: 0;
        transform: scale(0.95);
    }
    to {
        opacity: 1;
        transform: scale(1);
    }
}

@keyframes backdropFadeIn {
    from {
        background-color: rgba(0, 0, 0, 0);
    }
    to {
        background-color: rgba(0, 0, 0, 0.7);
    }
}

@keyframes shine {
    from {
        transform: translateX(-100%) rotate(45deg);
    }
    to {
        transform: translateX(100%) rotate(45deg);
    }
}

/* Estilos específicos del modal de suscripción */
.modal-suscripcion .modal-flex-container {
    display: flex;
    flex-wrap: wrap;
    align-items: stretch;
    height: 100%;
}

/* Estilo para el fondo del modal */
.modal-backdrop.show {
    animation: backdropFadeIn 0.4s ease-out;
    background-color: rgba(0, 0, 0, 0.7);
}

/* Animación de entrada del modal */
.modal-suscripcion.show .modal-dialog {
    animation: modalFadeIn 0.5s ease-out;
}

/* Estilos de la sección de imagen */
.modal-suscripcion .modal-image {
    flex: 1.8;
    min-width: 280px;
    position: relative;
    overflow: hidden;
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 12px 0 0 12px;
}

.modal-suscripcion .modal-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    position: absolute;
    top: 0;
    left: 0;
}

/* Estilos de la sección de contenido */
.modal-suscripcion .modal-content-section {
    flex: 1.2;
    padding: 11px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    min-width: 280px;
    max-height: 77%;
    margin: auto;
    position: relative;
    overflow: hidden;
}

/* Efecto de brillo */
.modal-suscripcion .modal-content-section::after {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: linear-gradient(
        45deg,
        rgba(255,255,255,0) 0%,
        rgba(255,255,255,0.1) 50%,
        rgba(255,255,255,0) 100%
    );
    animation: shine 3s infinite;
    pointer-events: none;
}

/* Estilos del contenedor del logo */
.modal-suscripcion .logo-container {
    margin-bottom: 15px;
    text-align: center;
    width: 100%;
    height: 0;
    padding-bottom: 39%;
    position: relative;
}

.modal-suscripcion .logo-container img {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    margin: auto;
    max-width: 80%;
    max-height: 80%;
    object-fit: contain;
}

/* Estilos del texto promocional */
.modal-suscripcion .promo-text {
    margin-bottom: 15px;
    text-align: center;
}

.modal-suscripcion .promo-text h2 {
    font-size: var(--suscripcion-titulo-font-size);
    font-weight: var(--suscripcion-titulo-font-weight);
    background: var(--suscripcion-titulo-background);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    margin-bottom: var(--suscripcion-titulo-margin-bottom);
}
.modal-suscripcion .promo-text p {
    font-size: var(--suscripcion-texto-font-size);
    line-height: var(--suscripcion-texto-line-height);
    color: var(--suscripcion-texto-color);
}
/* Estilos del modal personalizado */
.modal-suscripcion .custom-modal {
    position: relative;
    margin-top: 40px;
    overflow: visible;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
    border: none;
    border-radius: 12px;
}

/* Estilos del botón de cierre */
.modal-suscripcion .close-button {
    position: absolute;
    top: 3px;
    right: 3px;
    color: white;
    background-color: rgba(0, 0, 0, 0.7);
    border: 2px solid white;
    border-radius: 50%;
    width: 25px;
    height: 25px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 19px;
    cursor: pointer;
    transition: all 0.3s ease;
    z-index: 1;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.3);
}

.modal-suscripcion .close-button:hover {
    background-color: rgba(0, 0, 0, 0.9);
    transform: scale(1.1);
}

.modal-suscripcion .close-button:focus {
    outline: none;
    box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.5);
}

/* Utilidad para quitar el padding */
.modal-suscripcion .no-padding {
    padding: 0;
}

/* Estilos para el botón de enviar */
.modal-suscripcion .boton-suscripcion .button_form {
    display: block;
    margin: var(--suscripcion-boton-margin);
    text-align: center;
    transition: var(--suscripcion-boton-transition);
    padding: var(--suscripcion-boton-padding);
    font-weight: var(--suscripcion-boton-font-weight);
    border-radius: var(--suscripcion-boton-border-radius);
    background: var(--suscripcion-boton-background);
    border: var(--suscripcion-boton-border);
    color: var(--suscripcion-boton-color);
    text-transform: var(--suscripcion-boton-text-transform);
    letter-spacing: var(--suscripcion-boton-letter-spacing);
}

.modal-suscripcion .boton-suscripcion .button_form:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgb(105 105 105 / 40%);
}

/* Media query para dispositivos móviles */
@media (max-width: 768px) {
    .modal-suscripcion .modal-flex-container {
        flex-direction: column;
    }
    
    .modal-suscripcion .modal-image {
        height: auto;
        flex: 2;
    }
    
    .modal-suscripcion .custom-modal {
        margin-top: 30px;
    }
    
    .modal-suscripcion .close-button {
        top: 2px;
        right: 2px;
        width: 25px;
        height: 25px;
        font-size: 18px;
    }
    
    .modal-suscripcion .logo-container {
        padding-bottom: 30%;
    }
}
```
</details>

<details>
  <summary>Código CSS en hoja de variables</summary>

```css
       /********************************************************************
    Modal Suscripción
    *********************************************************************/ 
    /* Variables para el título del modal de suscripción */
    --suscripcion-titulo-font-size: 1.8rem;
    --suscripcion-titulo-font-weight: var(--font-bold);
    --suscripcion-titulo-background: linear-gradient(45deg, #1c1c1a, #939393);
    --suscripcion-titulo-margin-bottom: 15px;

    /* Variables para el texto del modal de suscripción */
    --suscripcion-texto-font-size: 1.1rem;
    --suscripcion-texto-line-height: 1.6;
    --suscripcion-texto-color: var(--body-txt-default-color);

    /* Variables para el botón de suscripción */
    --suscripcion-boton-padding: 12px 30px;
    --suscripcion-boton-margin: 15px auto;
    --suscripcion-boton-font-weight: bold;
    --suscripcion-boton-border-radius: 25px;
    --suscripcion-boton-background: linear-gradient(45deg, #e00512, #96030c);
    --suscripcion-boton-border: none;
    --suscripcion-boton-color: white;
    --suscripcion-boton-text-transform: uppercase;
    --suscripcion-boton-letter-spacing: 1px;
    --suscripcion-boton-transition: transform 0.2s ease, box-shadow 0.2s ease;
```
</details>

> [!NOTE]  
> 1.- el {{'Modal > Inicio suscripcion'| get_component }} se llama en el INICIO

```django
{{'Modal > Inicio suscripcion'| get_component }}
```
## Instrucciones de su configuración 

EL principio del componente tiene sus variables de configuración la cual son las siguientes: 

```django

{% assign modal_size = 'lg' %}
{% assign imagen = '25v2.png' %}
{% assign titulo_modal = '¡Suscríbete ahora!' %}
{% assign texto_modal = 'Sé el primero en recibir nuestras promociones y noticias exclusivas.' %}
{% assign modal_activado = true %}

<!-- no soporta esta configuración show, el modal se verá siempre !-->
{% capture config_modal %}
   "delay":15,
   "show":"always"
{% endcapture %}

```
> [!IMPORTANT]  
> 1.- La configuración Show no es soportado, ya que show solo funciona en modales solo con imagenes y frames, por lo mismo solo funciona la configuracón delay, que es el tiempo que permanece el modal activo en el viewport