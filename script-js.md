Componente en el que se insertan las [[Librerías]] JS, se inserta dentro del [[componente head]]

## Componente básico 
```django
<!-- 1. jquery 3.x ----------><script defer src="{{jquery3}}" ></script>
<!-- 2. bootstrap 4.x -------><script defer src="{{bootstrap4_js}}"></script>
<!-- 3. slick.js 1.x --------><script defer src="{{slick1}}"></script>
<!-- 4. Bsaje.js ------------><script defer src="{{bsale5_js}}"</script>
<!-- 5. Tus Modificaciones --><script defer src="{{ "modificaciones.js" | asset_url }}"></script>
```