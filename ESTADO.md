# ESTADO.md

## Objetivo actual
Crear una tarjeta de regalo en HTML desde cero: una tarjeta interactiva de aniversario (primer año de novios, 10 de diciembre) para **Zulema Anai Mamani Tito** (en la tarjeta se usa **Anai**), firmada por **Marcelo Antonio Mamani** (en la tarjeta, **Marcelo**), pensada para enviarse por WhatsApp y abrirse en el navegador del celular.

## Hecho
- Se crearon los archivos `CLAUDE.md` y `ESTADO.md` en la raíz del proyecto.
- Se creó `index.html` (archivo único y autocontenido) con la tarjeta completa:
  - **Portada:** sobre rosado con sello de bellota que se abre al tocarlo, con el texto *"Para Anai"* y *"Toca para abrir tu regalo"*.
  - **Hero:** ardilla en SVG abrazando una bellota, título *"Feliz primer aniversario"*, apodo *"mi ardilla preciosa"* e insignia con la fecha (10 de diciembre · 365 días).
  - **Carta:** el mensaje completo de Marcelo, solo con ortografía corregida y dividido en párrafos legibles para pantalla de celular; nada del contenido fue eliminado ni suavizado. Cierra con *"Te amo, mi ardilla preciosa"* y la firma *— Marcelo*.
  - **Confeti** de corazones, bellotas y ardillas al abrir la tarjeta y al final, más corazones flotantes suaves durante la visita.
- Se implementaron las **4 bellotas sorpresa** con dibujos que se trazan en vivo sobre un canvas (estilo línea que se dibuja sola, como en los videos):
  1. 💗 Un corazón que se traza y revela **"Anai"**, con su nombre completo *"Zulema Anai Mamani Tito"* debajo.
  2. 🌷 Un **ramo de lirios rosados** (las flores favoritas de Anai): tallos, hojas, papel del ramo, moño dorado y 5 lirios que aparecen pétalo a pétalo con estambres.
  3. 🐿️ Una **ardilla minimalista con su bellota**: líneas simples (cola de medialuna, cuerpo rellenito de una pieza, pancita clara, ojito, nariz, sonrisita y mejilla rosada), sin silueta detallada.
  4. 💗 Un corazón con **"Marcelo ♥ Anai"** y la fecha *"10 · 12 — 365 días contigo"*, rodeado de un aro dorado punteado con 12 corazoncitos.
  - Cada bellota conserva una frase de la carta como pie, queda marcada con brillo dorado al tocarla, puede volver a tocarse para repetir el dibujo, y la vista baja automáticamente hasta el dibujo (pensado para el celular).
- Se verificó que el archivo **no tiene referencias externas** (sin fuentes, imágenes ni archivos enlazados): funciona sin internet y puede renombrarse libremente conservando la extensión `.html` (ej. `Para-Anai.html`).

## En progreso
- Revisión visual de la tarjeta por parte de Marcelo, especialmente de los dibujos animados de las bellotas (lirios y ardilla minimalista son los más nuevos).
- Verificación automática realizada el 10/12: sintaxis JS válida, etiquetas balanceadas, los 9 ids del código coinciden con el HTML, sin referencias externas. Pendiente solo la revisión visual en el navegador/celular.

## Decisiones técnicas
- **Stack:** HTML5 + CSS + JavaScript puros, sin frameworks, sin build step.
- **Un solo archivo autocontenido:** todo el CSS y el JS embebidos en `index.html`, para que al enviarlo por WhatsApp **como documento adjunto** funcione igual en cualquier celular, sin servidor. Se puede renombrar; solo debe conservar `.html` (recomendado: sin espacios, tildes ni emojis en el nombre).
- **Tema visual:** rosado (el color favorito de Anai; todo su cuarto es rosado) con ardillas y bellotas (le gustan mucho; *"mi ardilla preciosa"* es el apodo que usa Marcelo en su carta).
- **Las bellotas ya no muestran solo un texto:** tras la primera versión (frases de la carta), se decidió que cada bellota **dibuje una sorpresa en vivo** con canvas (trazos Bézier rosados/dorados), porque es más vistoso en el celular y dura unos 4–5 segundos por dibujo.
- **Cambios de diseño acordados durante el día:**
  - Bellota 2: una flor suelta → reemplazada por un **ramo de lirios rosados**, por ser las flores favoritas de Anai.
  - Bellota 3: una mariposa → reemplazada por una **ardilla con su bellota**; la primera versión era una silueta detallada que no convenció, así que se rediseñó en **estilo minimalista** de líneas simples.
  - Bellota 4: las iniciales "M ♥ A" → reemplazadas por los nombres **"Marcelo ♥ Anai"** dentro del corazón.
- **Accesibilidad/móvil:** respeta `prefers-reduced-motion` (muestra los dibujos completos sin animación), tamaños táctiles grandes, diseño responsive para celular y scroll suave hacia cada dibujo al tocar su bellota.
- **Sin música:** los navegadores móviles bloquean el audio sin un toque previo; se omitió para no complicar la apertura en WhatsApp.
- **Nota de verificación:** no se encontraron referencias externas (sin fuentes, imágenes ni archivos enlazados). El archivo se revisó manualmente, pendiente abrirlo en un navegador.

## Próximo paso
1. **Mañana, primero:** abrir `index.html` en el navegador del celular (idealmente probándolo como lo vería Anai) y recorrer toda la tarjeta: portada que se abre, confeti, las 4 bellotas una por una y la carta completa.
2. Ajustar lo que se vea mal o no convenza (sobre todo forma/color de la ardilla minimalista y de los lirios, velocidad de trazo o tamaño de los nombres) y, si se desea, renombrar el archivo a `Para-Anai.html` conservando la extensión.
3. **Enviar por WhatsApp como documento adjunto** (no como imagen) a Anai, de preferencia el **10 de diciembre** por la mañana, para celebrar el primer aniversario.
