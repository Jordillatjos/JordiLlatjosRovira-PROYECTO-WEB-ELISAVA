# Registro de decisiones y cambios

Las iteraciones no tienen una fecha individual verificable, salvo las del 16/12/2026. Se registran por orden, sin asignar fechas no confirmadas.

## Web anterior · galería de seis galletas

1. Se partió de los archivos HTML, CSS y JavaScript del proyecto. El usuario pidió una portada con seis galletas y un aviso de cookies.
2. Se implementó el aviso inicial, la galería interactiva y una explicación de cada categoría en una pestaña nueva.
3. Se generó una primera hoja de seis galletas; el usuario pidió sustituir las dos galletas centrales por variedades más parecidas al resto. Se creó después una imagen con seis galletas redondas.
4. El usuario pidió eliminar los recuadros de las imágenes, igualar el fondo al de la web y aplicar el zoom solo a cada galleta. Se añadió una imagen de galletas recortadas con fondo transparente.
5. Se ajustaron las filas y los rótulos tras las capturas del usuario para evitar que categorías, números y nombres se solaparan.
6. El usuario pidió acumular las palabras de personalización hasta llenar la pantalla y que entraran desde fuera del marco sin tirones.
7. El usuario pidió tipografía Inter para títulos y Roboto Mono para textos pequeños, y un título que se escribe y se borra en bucle.
8. El usuario pidió retirar el giro de las galletas.
9. El 24/11/2026 se prepararon las notas y las dos fichas de scroll de esta versión (ahora en `fichas/web-anterior/`).

## Web final · «¿Aceptarías una cookie?»

### La galleta
10. Pruebas de la galleta: animación al estilo de una referencia en vídeo, galleta realista, mockup del usuario, galleta tipo píxel y, por último, un render 3D realista en WebGL, que es el que se queda.
11. Se repartieron mejor las pepitas de chocolate (estaban amontonadas arriba) y se hizo más realista la parte de atrás de la galleta.

### Figma
12. En el Figma «PROYECTO-WEB-FINAL» se copiaron como vectores los elementos HUD de una hoja de referencia, para que el usuario pudiera usarlos.
13. Más adelante se actualizó el Figma para que coincidiera con la web (composición, líneas de 1 px, tonos de fondo) y se dibujaron allí los scrolls 4, 5 y 6.

### Home y scrolls 1–3
14. Home y scroll 1 copiados del Figma; la galleta ocupa el círculo de cada plantilla. Fondo único con degradado, sin líneas verticales; la galleta por encima de las líneas del scroll 1.
15. Scroll 1: los rectángulos rojos se sustituyeron por textos pequeños con números que se escriben muy rápido, como datos. Líneas más finas, todas del mismo grosor. Después, datos más oscuros y líneas grises junto a ellos.
16. Scroll 2: cristales borrosos y líneas HUD que entran desde los lados; las líneas, por encima de la galleta. Más espacio entre scrolls.
17. Scroll 3: cuadraditos sobre cada pepita que las siguen y van cambiando de pepita, numerados y unidos con líneas; esquinas que entran en diagonal; galleta de lado; drones 3D negros que entran desde distintos lados de la pantalla.
18. Tono del fondo distinto en cada scroll, con un fundido al llegar y más degradado.
19. Títulos con animación de letras desordenadas al llegar a cada scroll.
20. Home: la galleta gira despacio y pasa de realista a una versión de símbolos y números de arriba abajo, como si cruzara un portal invisible. Galleta más grande y título encima. Al hacer clic da varias vueltas rápidas y frena.

### Scrolls 4–6 y juego
21. Título del home cambiado a «ACEPTARIAS UNA COOKIE?» y botón ACEPTAR que lleva al scroll 1; es la única manera de bajar. Antes del scroll 1 aparece el mensaje «Esto es algunas de las cosas que estan aceptando».
22. Scroll 4 sobre datos de publicidad, con anuncios que tapan los textos y hay que cerrar.
23. Scroll 5 sobre preferencias, idiomas, región, ajustes de visualización y artículos guardados.
24. Scroll 6 con el juego Cookie Asteroids en una pestaña nueva: la galleta se parte por la mitad y el botón queda entre los dos trozos. Juego más difícil, fondo que se oscurece en cada oleada, oleadas más cortas y mensaje «Cuando te den la oportunidad, rechazalas» antes de jugar.
25. Guion para la presentación en un documento aparte.
26. La web anterior del repositorio se sustituyó por esta y se publicó con GitHub Pages.

### 16/12/2026
27. Juego: las galletas explotan en números y símbolos, como la de la portada.
28. Juego: power-ups que aumentan la cadencia de disparo durante 30 segundos.
29. Juego: botón HOME para volver a la web.
30. Web: zumbido bajito de drones, solo en el scroll 3.
31. Web: sonido de movimiento al cambiar de scroll; luego más sutil y con una nota distinta para cada scroll.
32. Web: corrección del mensaje de ACEPTAR a «estás».
33. Web: se probó un sonido de la galleta al partirse y después se quitó a petición del usuario.
34. Juego: sonidos arcade de disparo, explosión y subida de oleada.
35. Actualización de esta documentación.

## Verificación

Cada cambio de la web final se comprobó en Chrome sin interfaz con scripts automáticos (sin errores de página y con el comportamiento pedido). Los sonidos no se escucharon en esas pruebas: solo se comprobó que se activan cuando toca.
