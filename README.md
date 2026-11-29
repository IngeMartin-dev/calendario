# Calendario de Adviento

Regalo de 9 meses: 28 cajas, una por día, del 27 de noviembre al 24 de diciembre de 2026. Cada caja se abre sola cuando llega su fecha.

## Publicar en Cloudflare Pages

1. En el panel de Cloudflare: Workers & Pages → Create → Pages → Connect to Git.
2. Elige este repositorio y la rama `main`.
3. Framework preset: `None`. Build command: déjalo vacío. Build output directory: `/`.
4. Guarda y despliega. Cloudflare te da una dirección `https://nombre.pages.dev` para mandarle.

Cada `git push` a `main` vuelve a publicar solo.

## Probar antes de tiempo

Agrega `?todos=1` a la dirección para ver todas las cajas abiertas. Para el regalo real, usa la dirección sin eso.

## Personalizar

Los mensajes están en la lista `MSGS` dentro de `index.html`. Cada entrada es `[título, mensaje]`.

## Fotos

Cada caja puede mostrar una foto en formato polaroid. Para el segundo regalo, pon la foto que quieras en `fotos/` y llámala `tiquita.jpg`; al reemplazar ese archivo, la polaroid mostrará la nueva imagen. Usa JPG. El tercer regalo incluye el ramo `fotos/dia-03.svg` y el audio OGG `fotos/3dia.ogg`. Las demás cajas usan estos nombres:

`dia-01.jpg`, `dia-03.jpg`, ... `dia-28.jpg` (el día 2 usa `tiquita.jpg`).

Los días sin foto simplemente no muestran nada. Conviene reducirlas antes (unos 1200 px de ancho, menos de 400 KB cada una) para que carguen rápido.

## Quiz de la caja 4

La caja 4 (30 de noviembre) abre un quiz de 10 preguntas. Las preguntas y las opciones están en la lista `QUESTIONS` dentro de `index.html`, y cambian de orden en cada intento. El premio depende de los aciertos (0-4, 5-7, 8-9 y 10).

Las imágenes de los premios son `fotos/quiz-emm.jpg` (5 a 7), `fotos/quiz-casi.jpg` (8 a 9) y `fotos/quiz-perfecto.jpg` (10 de 10).
