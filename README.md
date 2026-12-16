# ¿Aceptarías una cookie?

Web interactiva que explica qué datos recogen las webs al aceptar las cookies y cómo los usan. Cada scroll explica un tipo de dato con una animación diferente, con una galleta 3D como hilo conductor.

Web publicada: https://jordillatjos.github.io/JordiLlatjosRovira-PROYECTO-WEB-ELISAVA/

## Abrir la web

Abre `index.html` en un navegador. No requiere instalación ni compilación. El juego está en `juego/index.html` y se abre desde el último scroll.

## Recorrido

- **Home**: «ACEPTARIAS UNA COOKIE?» con la galleta girando entre su versión realista y una versión de símbolos y números. Al hacer clic en la galleta da varias vueltas rápidas y frena poco a poco. Solo se puede bajar con el botón ACEPTAR, que muestra el mensaje «Esto es algunas de las cosas que estás aceptando».
- **Scroll 1 · Datos del dispositivo y del navegador**: datos que se escriben solos, como en un terminal.
- **Scroll 2 · Datos relacionados con la privacidad y la actividad en otros sitios**: cristales borrosos y líneas HUD que entran desde los lados.
- **Scroll 3 · Datos de medición y estadísticas**: encuadres que siguen las pepitas de chocolate y drones negros alrededor de la galleta, con un zumbido suave mientras están en pantalla.
- **Scroll 4 · Datos de publicidad**: anuncios que tapan el texto y hay que cerrar.
- **Scroll 5 · Preferencias y ajustes**: un panel de idioma, región, visualización y artículos guardados que la web recuerda entre visitas.
- **Scroll 6 · Cookie Asteroids**: la galleta se parte por la mitad y el botón JUGAR abre el juego en una pestaña nueva.

Entre scrolls, el tono del fondo cambia con un fundido y suena un «whoosh» suave con una nota distinta para cada scroll. Los títulos aparecen con una animación de letras desordenadas.

## El juego · Cookie Asteroids

- Eres una nave en forma de «V»; las galletas hacen de meteoritos y se rompen en trozos más pequeños.
- Antes de la primera partida aparece el mensaje «Cuando te den la oportunidad, rechazalas».
- Las oleadas duran 12 segundos; con cada oleada el fondo se oscurece.
- Las galletas explotan en números y símbolos, como la galleta de la portada.
- Power-up «x3» de vez en cuando: disparo rápido durante 30 segundos.
- Botón HOME para volver a la web.
- Sonidos arcade: disparos, explosiones y subida de oleada.

## Archivos

- `index.html`: la web completa (HTML, CSS y JavaScript en un solo archivo; la galleta 3D se dibuja con WebGL y los sonidos se generan con Web Audio, sin archivos de audio).
- `juego/index.html`: el juego Cookie Asteroids.
- `CONTEXT.md`, `contexto.md`, `criterio.md`, `log.md`, `personalidad.md`, `fichas/`: documentación del proceso.
- `SOUL.md`, `INSTRUCTIONS.md`: plantillas de trabajo con la IA.

Tipografías: Orbitron e Inter, desde Google Fonts. El diseño de cada scroll parte de las plantillas del archivo de Figma «PROYECTO-WEB-FINAL».
