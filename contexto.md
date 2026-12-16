# Contexto del proyecto

## Proyecto

**Datos personales como material para publicidad.** La pregunta de partida es para qué sirven las cookies y cómo las webs las usan con fines publicitarios. La web final se titula «¿Aceptarías una cookie?» y explica qué tipo de datos recogen las webs al aceptar las cookies y cómo los usan.

## Enfoque y tono

- Tono definido en `CONTEXT.md`: educativo, formal y directo.
- Decisión de diseño: relacionar las cookies digitales con una galleta literal. En la versión final es una galleta 3D que recorre todos los scrolls.
- Estética minimalista y futurista, en escala de grises y blancos, con las tipografías Orbitron (títulos) e Inter (textos). Referentes en `CONTEXT.md`: Stone Island, Nothing, Locomotive, Focus Industries y Studio Freight.
- Todas las líneas de la web tienen el mismo grosor (1 px).

## Cómo se ha trabajado

- El diseño se hace por «scrolls» (secciones de escritorio de 1440 × 1024) en el archivo de Figma «PROYECTO-WEB-FINAL». Cada plantilla se pasa a la web en HTML; el círculo de cada plantilla marca dónde se coloca la galleta.
- La IA no inventa contenido que no se le haya dado y pregunta antes de cambiar el diseño.

## Datos y límites

- `CONTEXT.md` indica que existe una exportación de una cuenta personal de TikTok. La web no visualiza esa exportación.
- Los textos de los scrolls 1, 2 y 3 vienen de las plantillas de Figma. Los textos de los scrolls 4 (publicidad) y 5 (preferencias) los redactó la IA a partir de la petición «que hable sobre los datos de publicidad» y de la lista «preferencias, idiomas, región, ajustes de visualización o artículos guardados».
- Los datos que se escriben en el scroll 1 y los números de los anuncios son ejemplos ficticios, no datos reales del usuario.
- Las hipótesis sobre aceptar cookies sin mirar, la dificultad para rechazarlas y el valor de la visualización siguen sin comprobar (`CONTEXT.md`).

## Contenido de la web

Home con la pregunta y el botón ACEPTAR, seis scrolls (dispositivo y navegador; privacidad y actividad en otros sitios; medición y estadísticas; publicidad; preferencias y ajustes; juego) y el juego Cookie Asteroids en `juego/index.html`. El detalle está en `README.md` y en las fichas de `fichas/`.

## Estado documentado

- Web publicada con GitHub Pages desde la rama `main`: https://jordillatjos.github.io/JordiLlatjosRovira-PROYECTO-WEB-ELISAVA/
- Comprobada en navegador (Chrome sin interfaz) tras cada cambio: sin errores en la consola, el bloqueo del home funciona, los anuncios se cierran, el juego abre y arranca, y los sonidos se activan en el scroll que toca.
- Los sonidos no se han escuchado durante las pruebas automáticas; su volumen y carácter se ajustaron según las indicaciones del usuario.
- La web anterior (galería de seis galletas con `style.css`, `script.js` y `cookies-cutouts.png`) se sustituyó por esta y sigue disponible en el historial del repositorio.
