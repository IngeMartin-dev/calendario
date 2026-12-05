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

## Cajas 5, 6 y 7

- **Caja 5 (1 de diciembre):** un gato amarillo al que se acaricia. Cada caricia muestra un mensaje; hay un 10 % de probabilidad de que salga el mensaje especial. Los mensajes están en `CAT_MSGS` y `CAT_RARE` dentro de `index.html`.
- **Caja 6 (2 de diciembre):** rasca y gana con 6 premios (lista `PRIZES`). El premio queda fijo en el navegador de ella después de abrir la tarjeta.
- **Caja 7 (3 de diciembre):** nueve fotos en orden, `fotos/dia-07-1.jpg` a `fotos/dia-07-9.jpg`, y un mensaje al final.

## Liberar cajas a mano

Cada caja se abre solo si ya llegó su fecha (00:00, hora de Bogotá) y además está liberada. La variable `LIBERADAS` en `index.html` guarda el último día autorizado: `9` significa que hasta el día 10 está listo. Para liberar el siguiente día se sube ese número en 1 y se hace push; ella lo ve al recargar la página. `?todos=1` sigue abriéndolo todo para probar.

## Caja 8: frasco de papelitos

Nueve papelitos "Ábreme cuando…" dentro de un frasco, con el atardecer que se vuelve noche y nueve estrellas que se van apagando al leer cada papelito. Los textos están en `JAR_PAPERS` y `JAR_END` dentro de `index.html`.

## Caja 9: ruta de planes

Ella elige y ordena 9 planes (los sugeridos en `RT_SUGGEST` o los que escriba) y al completar los nueve se envían por correo con Web3Forms. Para activarlo: entra a web3forms.com, escribe el Gmail donde quieres recibirlos, copia la llave que te llega y pégala en `WEB3FORMS_KEY` dentro de `index.html`. Mientras esté vacía, el botón avisa que el envío no está conectado.

## Caja 10: árbol de Navidad y carta a Santa

Ella decora un árbol (10 tipos de adorno, 5 colores de árbol, luces; los adornos se arrastran y todo se guarda en su teléfono). Al terminar escribe una carta a Santa con 3 deseos que se envía por correo con la misma llave de Web3Forms (`WEB3FORMS_KEY`). Los adornos están en `AR_ORN` y los colores en `AR_TREES`.
