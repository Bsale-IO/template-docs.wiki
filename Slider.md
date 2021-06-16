En los templates de bsale hay 2 estructuras de slider una mediante un adminitrador que configura las opciones, otra mediante un componente donde es necesario 




## Administrador de Slider
1. Utiliza cómo motor de slider [owl carousel 2.3.4](https://owlcarousel2.github.io/OwlCarousel2/)
2. La configuración del slider se realiza en el mismo administrador
```
Tienda en Línea ⮞ Diseño ⮞ Slider
```
3. ✔️  Sólo permite slider con imágenes
4. **:x: No permite breakpoints**
5. Forma de inserción en el template 

```liquid
{{ "nombre o tag" | get_component: "componente slider" }}
```
6. Lista de componentes para administrador de slider: 
   - [[Slider Carrusel]]

## Slider sin Usar administrador
1. Utiliza [Slick Slider](https://kenwheeler.github.io/slick/)
2. La configuración se realiza en el mismo componente
3. Permite cualquier tipo de slider 
