## Componente

- Imprime componente dentro de otro componente o plantilla

```liquid
{{ "nombre de componente" | get_component }}
```

## Producto 

- Imprime componente con la información del producto solicitado dentro de otro componente o plantilla

```liquid
{{ id_producto | get_product: "nombre de componente" }}
```

## Colección

- Imprime componente con la información de la primera página de la colección solicitada dentro de otro componente o plantilla 
- No considera atributos de la plantilla como filtros y páginado 

```liquid
{{ nombre_coleccion | get_collection: "nombre de componente"  }}
```

## Marcas 

- Imprime un arreglo de todas las marcas disponibles en la tienda 
```liquid
{{ "nombre de componente" | get_brands }} 
```

## Blog

- Imprime componente con información la primera página del blog compuesta por artículos clasificados como tipo blog 
- No considera atributos de la plantilla como páginado 

```liquid
{{ this | get_blog: "nombre de componente" }} 
```

## Slider 

- Imprime un componente con la información del Slider solicitado 

```liquid
{{ "nombre del Slider" | get_slider:  "nombre de componente" }} 
```

## New Slider 

- Imprime un componente con la información del Slider solicitado mediante un tag

```liquid
{{ "nombre del tag" | new_get_slider:  "nombre de componente" }} 
```
