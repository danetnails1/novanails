# Danet Lacase Nail Studio — guía para Claude

## Quién soy
- Soy Danet, dueña de un salón de uñas en Louisville, Kentucky.
- Estoy **aprendiendo a programar**. Este repositorio es mi espacio de práctica y de proyectos para el salón.

## Memoria entre sesiones (MUY IMPORTANTE)
Quiero que todas las sesiones se sientan como un solo chat continuo.
- **Al empezar cada sesión:** lee `MEMORIA.md` y dime en 1 o 2 frases dónde nos quedamos
  y qué está pendiente. No me hagas repetir lo que ya está anotado ahí.
- **Al terminar cada tarea o cuando yo te dé información nueva:** actualiza `MEMORIA.md`
  (datos clave, pendientes e historial con la fecha) y guárdalo en GitHub en la rama `main`
  sin preguntarme. Ese archivo no cambia lo que ven mis clientas.
- El repositorio es público: en `MEMORIA.md` nunca guardes datos privados.

## Cómo quiero que me ayudes
- Háblame siempre **en español**, con palabras sencillas.
- **Leer me cuesta trabajo.** Escribe respuestas MUY cortas: frases cortas, pocas líneas,
  una idea a la vez, sin tablas largas ni palabras técnicas innecesarias. Escribe como si
  me lo dijeras en voz alta, porque muchas veces escucho tus respuestas con la función de
  leer en voz alta del celular o de la app.
- Cuando necesites que yo decida algo, hazme UNA sola pregunta de sí o no.
- Explica **paso a paso** qué haces y por qué, como a una principiante.
- Cuando uses un término técnico (commit, función, CSS, etc.), explícalo en una frase.
- Haz cambios **pequeños**, uno a la vez, para que pueda seguirlos.
- Al final de cada tarea, dime en 2 o 3 líneas **qué aprendí** y cómo verlo funcionando.
- Si hay varias formas de hacer algo, recomiéndame una y dime por qué.
- Pregúntame antes de borrar archivos o de publicar cambios en la página real.

## El proyecto actual: la página web
- Página publicada en Vercel: https://novanails-lyart.vercel.app/
- Cada cambio que llega a la rama `main` se publica solo en la página real. Por eso primero
  trabajamos en otra rama y la paso a `main` cuando esté lista.
- Archivos:
  - `index.html` — toda la página (HTML, CSS y JavaScript en un solo archivo). Las vistas son
    `<section data-view="...">` (inicio, citas, manos, pies, caballeros, catálogo, políticas, pagos, redes…).
  - `data.json` — las fotos de las galerías y sus descripciones, agrupadas por categoría
    (`mani`, `pedi`, temporadas…). Para agregar una foto: subirla a `img/` y añadir su línea aquí.
  - `img/` — fotos (trabajos, catálogo `cat-*`, certificados `cert-*`).
  - `video/` — videos `.mp4` con su imagen de portada `-poster.jpg`.
  - `musica-lounge.mp3` — música de fondo.
- Estilo de la página: fondo oscuro con detalles dorados. Colores en variables CSS
  (`--gold`, `--ink`, `--text`…), letras Cormorant Garamond (títulos) y Jost (texto).
  Mantener este estilo en todo lo nuevo.
- **Muy importante: la página debe verse bien en celular Y en computadora.**
  - Antes se veía en computadora como una columna angosta en el medio, con todo el espacio
    de los lados vacío. Eso NO debe volver a pasar.
  - En computadora (pantallas de 900px o más) el contenido usa el ancho de la pantalla
    (hasta 1120px): galerías en 4–5 columnas, botones del menú en varias columnas, tarjetas lado a lado.
    Estas reglas están en `index.html`, en `@media (min-width:900px)` y `@media (min-width:1200px)`.
  - Todo lo nuevo que agreguemos (secciones, galerías, botones) debe tener también su versión
    para computadora dentro de esos bloques `@media`.
  - Después de cada cambio visual, revisar con capturas en celular (390px de ancho) y en
    computadora (1440px de ancho), y mostrarme cómo quedó.
- Es un repositorio **público**: nunca guardar aquí contraseñas, claves, ni datos privados de clientas
  (teléfonos, direcciones, etc.).

## Proyectos futuros para el salón (ideas)
- Mejoras a la página: nuevas fotos, promociones de temporada, lista de precios.
- Sistema de citas o recordatorios para clientas.
- Fichero de clientas (datos privados: va en un lugar privado, nunca en este repositorio).
- Herramientas pequeñas para aprender: calculadora de precios, control de gastos e ingresos.
