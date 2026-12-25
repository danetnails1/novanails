# Memoria de trabajo con Claude

Este archivo es la memoria compartida entre sesiones. Claude lo lee al empezar y lo actualiza al terminar.
Lo más nuevo va arriba en cada sección.

⚠️ Este repositorio es PÚBLICO. Aquí solo va información del negocio que ya es pública.
Nada de teléfonos de clientas, correos, contraseñas ni datos de pago.

## Datos clave
- Página web real: https://novanails-lyart.vercel.app/ (se publica sola desde la rama `main` en Vercel).
- Enlace corto en redes sociales: https://bit.ly/danetlacase
  - Problema: al tocarlo desde las redes pasa por páginas intermedias antes de llegar.
  - Recomendación dada: poner en las redes el enlace directo de Vercel en lugar del de Bitly.
- Copia vieja de la página en Claude (NO recibe cambios): https://claude.ai/artifact/VAd2EvKJ3Z4vGKdVuADhq3
- Otras cosas que Danet tiene en Claude (artefactos): "Mis biles del mes", "Clientas de Danet",
  "Fichero de clientas", "Nova Nails SMS Terms and Privacy Policy", "Tarjeta Flores Bonitas",
  "3 cuidados para tus pies", "Borrador página Danet Lacase Nail Studio".

## Pendiente
- Nada urgente. Danet confirmó que todo lo anterior ya está hecho y funciona.
- Ideas futuras: lista de precios, promociones de temporada, recordatorios de citas, control de gastos.

## Historial (lo más nuevo arriba)
### 2026-12-25
- Danet aprobó la versión corta de la felicitación `regalo/`: sin secciones de Manos y Pies, letra más legible
  (Playfair Display y Lora), "Tu manicurista Estelar" resaltado y 26 fotos suyas que se turnan al abrir la caja
  (ahora están dentro de `regalo/`). La imagen del correo (`portada.jpg`) lleva la misma letra. El enlace no cambió.
### 2026-12-22
- Se publicó la felicitación de fin de año "Un regalo para ti" en `regalo/` (https://novanails-lyart.vercel.app/regalo/):
  caja que se abre, fotos de manos y pies, carta de Danet y música de fiesta. No está en el menú de la página;
  se comparte por enlace el 31 de diciembre. Las fotos salen de `img/`.
### 2026-12-21
- Se agregaron 8 fotos a la Galería de mis trabajos (Manicura), de primeras: 5 de personajes animados
  (`img/mani-22.jpg` a `img/mani-26.jpg`), negra con dorado (`mani-19`), blanca con líneas rojas (`mani-20`)
  y cuadros rojos con lazos (`mani-21`). Manicura ya tiene 26 fotos. Publicado en la página real.
### 2026-12-17
- Se agregaron 2 fotos a la Galería de mis trabajos (Manicura), de primeras: francés rojo con brillo y
  líneas doradas (`img/mani-17.jpg`) y almendra rojo con brillo (`img/mani-18.jpg`). Manicura ya tiene 18 fotos. Publicado.
- Se agregó una foto navideña: rojas con renos, copos de nieve, árbol y brillo dorado
  (`img/inv-22.jpg` y `img/mani-16.jpg`). Va de primera en Invierno (ya tiene 22 fotos) y en
  la Galería de mis trabajos (Manicura). Publicado en la página real.
### 2026-12-14
- Se agregaron 2 fotos navideñas: manos rojo brillante con árbol de piedras doradas y esfera de copos
  (`img/inv-20.jpg` y `img/mani-15.jpg`) y pies rojo con brillo (`img/inv-21.jpg` y `img/pedi-13.jpg`).
  Van de primeras en Invierno (ya tiene 21 fotos) y en la Galería de mis trabajos (Manicura y Pedicura). Publicado en la página real.
### 2026-12-11
- Se agregó una foto navideña nueva a la galería de Invierno (`img/inv-19.jpg`, francés rojo con dorado,
  estrellas y piedras). Va de primera. Invierno ya tiene 19 fotos. Publicado en la página real.
- También se le escribió a Danet un texto (caption) para Facebook sobre ese set navideño.
### 2026-12-10 (tercera sesión)
- Danet preguntó cómo darle a Claude acceso a su computadora desde el teléfono.
  Se le explicó: GitHub, la memoria, Gmail, Calendario y Drive ya funcionan desde el teléfono.
  Para archivos de la computadora: abrir la app Claude de escritorio, activar Remote Control
  (Ajustes, Claude Code, Remote Control), elegir una carpeta y dejar la computadora prendida.
  Pendiente: que Danet lo active; todavía no hay carpetas conectadas.
- Se revisó GitHub: los biles y la lista de clientas NO están ahí (bien). Siguen guardados en Claude, privados.
  El único teléfono en la página es el del salón, que es público a propósito.
### 2026-12-10 (segunda sesión)
- Danet confirmó: cambió los enlaces en redes, revisó Bitly, le gusta la franja de "Agenda tu cita" y todo se ve bien.
- Danet prefiere hablar en vez de escribir y escuchar en vez de leer. Se le explicó: micrófono del teclado
  para dictar, y la lectura en voz alta del celular para escuchar. Claude no puede mandar audio en estas sesiones.
- Se le explicó cómo volver a esta sesión desde la app de Claude en su teléfono (sección Code),
  y que cualquier sesión nueva con este repositorio lee MEMORIA.md, así no se pierde nada.
### 2026-12-10
- Se creó `CLAUDE.md` con las preferencias de Danet y la guía del proyecto.
- Se anotó que la página debe verse bien en computadora y en celular (antes en computadora se veía angosta, en el medio).
  Se revisó con capturas: ya ocupa toda la pantalla en computadora.
- Danet pidió respuestas cortas y fáciles de escuchar (leer le cuesta trabajo). No se pudo mandar audio:
  esta sesión no tiene acceso a un servicio de voz. Se le explicó cómo usar la lectura en voz alta del celular.
- El botón flotante "Agenda tu cita" ahora es una franja fija abajo con fondo propio, que no tapa otros botones,
  y se esconde cuando ya se ve otro botón de agendar. Publicado en la página real.
- Se le explicó cómo cambiar el enlace en Instagram, Facebook, TikTok y WhatsApp Business.
- Se creó este archivo `MEMORIA.md` para no perder el hilo entre sesiones.
