# ¿Quién lo propone? · Juego en directo (v3)

Juego tipo concurso en directo con 30 citas literales de medidas económicas de los programas del 29-N (PP, PSOE, VOX y Frente Amplio).

- **El alumnado no necesita ninguna cuenta**: entra con el PIN (o el código QR) y un apodo.
- **25 segundos por pregunta**. Se puntúa de 500 a 1000 según la rapidez, con un bonus por racha de aciertos.
- Después de cada pregunta: reparto de votos, respuesta correcta con su fuente, clasificación (top 5) y, al final, el podio.
- Incluye además un modo **Practicar solo**.

## Cómo funciona por dentro

El ordenador del profesor hace de servidor. Los móviles se conectan directamente a él (WebRTC, con la librería PeerJS). El servidor público de PeerJS solo sirve para que los dispositivos se encuentren. Las respuestas no pasan por ningún servidor ni se guarda nada.

Por eso:
- **No cierres ni recargues la pestaña del profesor** durante la partida: la partida terminaría.
- Si un alumno pierde la conexión, puede volver a entrar con el mismo PIN desde el mismo dispositivo y conserva sus puntos.

## Publicarlo en GitHub Pages (una sola vez, unos 5 minutos)

1. En github.com pulsa **New repository**. Ponle un nombre, por ejemplo `quien-lo-propone`, márcalo como **Public** y pulsa **Create repository**.
2. En la página del repositorio pulsa **uploading an existing file**. Arrastra el archivo `index.html` (y este `LEEME.md` si quieres) y pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En *Build and deployment*, elige *Source: Deploy from a branch*, *Branch: `main`* y la carpeta */ (root)*, y pulsa **Save**.
4. En uno o dos minutos la página estará en `https://TU-USUARIO.github.io/quien-lo-propone/`.

## Usarlo en clase

- **Profesor/a:** abre `https://TU-USUARIO.github.io/quien-lo-propone/#profe` en el ordenador del proyector y pulsa **Crear partida**. El enlace sin `#profe` no muestra ese botón, así que los alumnos no lo ven.
- **Alumnado:** escanea el QR que aparece en pantalla, o entra en la dirección y escribe el PIN.
- Pulsa **Empezar** cuando estén todos. Cada pregunta se cierra sola a los 25 s o cuando ha respondido todo el mundo. Usa **Cerrar respuestas** para adelantarla.

## Antes del primer día: prueba en la wifi del centro

Algunas redes escolares bloquean las conexiones directas entre dispositivos. Haz esta prueba de 2 minutos con la wifi del aula:

1. Crea una partida en el ordenador del profesor.
2. Entra desde un móvil conectado a esa misma wifi.

Si el móvil muestra *«La partida existe, pero no se ha podido conectar…»*, esa red bloquea la conexión directa. Entonces:

- prueba con los **datos móviles** del teléfono, o
- pide al servicio de informática que permita WebRTC, o
- usa el plan B: importa el archivo `kahoot_29N_preguntas.csv` en Kahoot.

## Cambiar las preguntas

Las preguntas están al principio del `<script>` de `index.html`, en `const Q = [...]`. Cada una tiene la cita (`q`), el partido correcto (`a`), la sección (`sec`), la página (`page`), el documento (`doc`) y el enlace (`url`).
