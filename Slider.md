En los templates de bsale hay 2 estructuras de slider una mediante un adminitrador que configura las opciones, otra mediante un componente donde es necesario 




## Administrador de Slider
1. Utiliza cómo motor de slider [owl carousel 2.3.4](https://owlcarousel2.github.io/OwlCarousel2/)
2. La configuración del slider se realiza en el mismo administrador
   > ```
   > Tienda en Línea ⮞ Diseño ⮞ Slider
   > ```
3. Sólo permite slider con imágenes
4. NO :x: Permite Breakpoint
5. Forma de inserción en el template es mediante `get_slider` y `new_get_slider`

   > ```liquid
   > {{ "nombre del slider" | get_component: "componente slider" }}
   >
   > {{ "tag" | new_get_component: "componente slider" }}
   > ```

6. Lista de componentes para administrador de slider: 
   - [[Slider Carrusel]]

## Slider sin Usar administrador

1. Utiliza [Slick Slider](https://kenwheeler.github.io/slick/)
2. La configuración se realiza en el mismo componente
3. Permite cualquier tipo de contenido
4. SI ✔️ Permite Breakpoint
5. La forma de inserción en el template es mediante get_componente
   >```liquid
   > {{"nombre de componente" | get_component }}
   >```
6. Sliders sin Administrador
   - [[Marcas Slider Carousel]]
   - [[Producto Slider Carousel]]
   - [[Colección Slider Carousel]]