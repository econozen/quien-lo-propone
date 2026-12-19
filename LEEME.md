# ¿Quién lo propone? · Juego en directo (v3)

Juego tipo concurso en directo con 30 citas literales de medidas económicas de los programas del 29-N (PP, PSOE, VOX y Frente Amplio).

- **El alumnado no necesita ninguna cuenta**: entra con el PIN (o el código QR) y un apodo.
- **25 segundos por pregunta**. Se puntúa de 500 a 1000 según la rapidez, con un bonus por racha de aciertos.
- Después de cada pregunta: reparto de votos, respuesta correcta con su fuente, clasificación (top 5) y, al final, el podio.
- Incluye además un modo **Practicar solo**.

## Cómo funciona por dentro

El ordenador del profesor dirige la partida. Los móviles y el ordenador se comunican a través de un canal en tiempo real de **Supabase** (proyecto gratuito `econozen-juegos` de la cuenta de Supabase (organización `econozen`, región UE Frankfurt)). Es una conexión web normal, así que funciona en cualquier navegador (Brave incluido) y en wifis restrictivas. No se guardan datos: los mensajes solo viajan durante la partida. La web no usa ningún servicio de Google.

Por eso:
- **No cierres ni recargues la pestaña del profesor** durante la partida: la partida terminaría.
- Si un alumno pierde la conexión, puede volver a entrar con el mismo PIN desde el mismo dispositivo y conserva sus puntos.
- **Pausa por inactividad:** el plan gratuito de Supabase pausa el proyecto tras una semana sin uso. Antes de la clase entra en supabase.com → proyecto `econozen-juegos` y, si aparece pausado, pulsa **Restore project** (tarda un par de minutos).

## Privacidad y protección de datos

- **Apodo inventado:** el alumnado entra con un apodo, nunca con su nombre real. Se bloquean correos, teléfonos y enlaces. En la sala de espera puedes **pulsar un apodo para quitarlo**. Cuando empieza la partida, ya no puede entrar nadie nuevo.
- **Nada se guarda:** apodos, respuestas y puntos viven solo en la pestaña del profesor y se borran al cerrarla. El navegador del alumno guarda un identificador aleatorio en `sessionStorage`, que se borra al cerrar la pestaña. No hay cookies, analítica ni recursos de Google. Las librerías van alojadas en el propio repositorio.
- **Política de seguridad (CSP):** la página solo puede conectar con el proyecto de Supabase.
- **Aviso al alumnado:** `privacidad.html`, enlazado desde el juego.
- **Para el centro:** el documento `PARA_EL_DPD.md` (no está en el repositorio, solo en tu ordenador) resume el tratamiento para que lo revise el Delegado de Protección de Datos.

## Publicarlo en GitHub Pages (una sola vez, unos 5 minutos)

1. En github.com pulsa **New repository**. Ponle un nombre, por ejemplo `quien-lo-propone`, márcalo como **Public** y pulsa **Create repository**.
2. En la página del repositorio pulsa **uploading an existing file**. Arrastra el archivo `index.html` (y este `LEEME.md` si quieres) y pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En *Build and deployment*, elige *Source: Deploy from a branch*, *Branch: `main`* y la carpeta */ (root)*, y pulsa **Save**.
4. En uno o dos minutos la página estará en `https://TU-USUARIO.github.io/quien-lo-propone/`.

## Usarlo en clase

- **Profesor/a:** abre `https://TU-USUARIO.github.io/quien-lo-propone/#profe` en el ordenador del proyector y pulsa **Crear partida**. El enlace sin `#profe` no muestra ese botón, así que los alumnos no lo ven.
- **Alumnado:** escanea el QR que aparece en pantalla, o entra en la dirección y escribe el PIN.
- Pulsa **Empezar** cuando estén todos. Cada pregunta se cierra sola a los 25 s o cuando ha respondido todo el mundo. Usa **Cerrar respuestas** para adelantarla.

## Antes del primer día

Haz una prueba rápida: crea una partida en el ordenador del profesor y entra desde un móvil. Si el móvil dice «No hay ninguna partida con ese PIN» con el PIN correcto, comprueba que el proyecto de Supabase no está pausado.

## Cambiar las preguntas

Las preguntas están al principio del `<script>` de `index.html`, en `const Q = [...]`. Cada una tiene la cita (`q`), el partido correcto (`a`), la sección (`sec`), la página (`page`), el documento (`doc`) y el enlace (`url`).
