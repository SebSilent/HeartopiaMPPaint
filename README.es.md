[**English**](README.md) | [简体中文](README.zh-CN.md) | **Español**

# Heartopia Painting Tool · Estudio de pixel art multijugador

**Una herramienta gratuita y de código abierto para diseñar en Heartopia: pinten juntos lienzos, ropa y muebles desde el navegador, sobre las grillas reales del juego, con sus 125 tonos reales y una vista 3D de la prenda que estás pintando.**

**→ Abrir la herramienta: <https://sebsilent.github.io/HeartopiaMPPaint/>**

[![license: MIT](./assets/img/badge-license.svg)](./LICENSE)
[![build: none](./assets/img/badge-build.svg)](#ejecutar-local)
[![platform: any browser](./assets/img/badge-platform.svg)](#funciona-en-todo)
[![palette: 125 shades](./assets/img/badge-palette.svg)](#la-paleta-de-125-tonos-de-heartopia)

*Las insignias son SVG commiteados, generados desde la paleta del propio juego por `tools/build_badges.mjs`: no dependen de un servicio de imágenes de terceros, así que no se rompen cuando el CDN de otro cae, y todas pasan el contraste AA de WCAG.*

Elige un apodo, obtén un código de sala y pásalo. Todos pintan el mismo tablero a la vez, en vivo. Sin instalar, sin cuenta, sin descargar, sin registrarse: es una página web que se comporta como un editor de píxeles y exporta exactamente lo que Heartopia acepta.

---

## Por qué esta herramienta y no otra

Hay buenas referencias de pintura para Heartopia por ahí; esta está construida distinto. Estas son las diferencias que puedes verificar en los primeros dos minutos:

| | **Heartopia Painting Tool (este repo)** | Ayudante de grilla unipersonal típico |
|---|---|---|
| **Multijugador** | Un tablero compartido en vivo. Todos en la sala pintan el mismo diseño al mismo tiempo, con cursores en tiempo real, ficha del color de cada jugador y un historial de deshacer común. | Una persona, una pestaña. |
| **Código abierto** | Licencia MIT, toda la app en GitHub. Sin cuentas, sin analítica, sin muro de pago, sin funciones tras un login. Lee el código, haz fork y aloja. | Sitio cerrado. |
| **Latencia de entrada** | **Cero retardo en tu propia lapicera.** Las pinceladas locales nunca se encolan, limitan ni interpolan: caen en el instante en que dibujás. Sólo la tinta de los jugadores *remotos* se suaviza en el tiempo (~90 ms) para que una ráfaga de paquetes se lea como un trazo y no como un parpadeo. | Variable; el lienzo se redibuja en cada mousemove. |
| **Visor 3D de la prenda** | La malla de tela de la propia prenda, renderizada en vivo en el navegador. Orbita arrastrando, acerca con la rueda, y cada trazo repinta el modelo 3D al instante: ves cómo envuelve la manga, no un rectángulo plano. | Sólo caras planas. |
| **Geometría real del juego** | Dimensiones exactas de los lienzos del juego (los 20 tableros) y los tamaños reales de las caras de 22 objetos: 50 caras en total, hasta 256×128 celdas en una cama doble. | Grillas aproximadas o de un solo objeto. |
| **Siluetas forzadas** | Las celdas que Heartopia se niega a pintar son inpintables para todos en la sala, y el contorno que ves está trazado desde exactamente esas celdas: la guía y el pincel no pueden discrepar. | Una superposición que tienes que calcular a ojo. |
| **Paleta cerrada** | Sólo los 125 tonos del juego, mapeados por distancia de color perceptual (CIE ΔE2000). No hay selector RGB que te tiente con un color que no existe dentro del juego. | Selector libre y después a adivinar. |
| **Sin dependencias** | Sin build, sin framework, sin bundler. Módulos ES y un canvas. El sitio publicado son archivos estáticos en GitHub Pages. | SPA empaquetada. |

**En una línea:** es el único editor de píxeles de Heartopia donde dos personas pueden pintar la misma remera a la vez, girarla en 3D y exportar un PNG que el juego de verdad coincide.

---

## Qué hace

- **La paleta real de Heartopia**: 13 grupos y 125 tonos (negro, gris, blanco, marrón, rojo, naranja, amarillo, verde, cian, azul, violeta, rosa, especiales)
- **Todos los tamaños de tablero que el juego permite**
- **El cursor de cada persona en el tablero**, dibujado como toque, lapicera o mouse, moviéndose en tiempo real
- **Una ficha de color en cada avatar** con el tono que ese jugador tiene en mano, con grupo y hex al pasar por encima, para que una sala pintando en cuatro azules sepa quién es quién
- **Tu tablero queda en tu dispositivo**, y si vuelves a una sala vacía pregunta antes de tocar nada: si decís que no, tu dibujo sigue ahí la próxima
- **Pinza para acercar, dos dedos para desplazar**, así puedes apoyar la mano en la pantalla
- **Reconoce Apple Pencil**: los toques dejan de pintar mientras la lapicera está apoyada
- **Cuentagotas, borrador, cinco tamaños de pincel** (1, 2, 5, 10, 20; los últimos tres son los modos de bloque del juego) y cuatro formas: cuadrado, redondo, spray duro y un **aerógrafo** suave que degrada por tonos reales de la paleta, porque un tablero de Heartopia no tiene alfa
- **Rellenar, rellenar similar, línea, rectángulo, elipse, polígono, pintura espejada**: cada uno es un paso de deshacer y se transmite como una operación
- **Una herramienta de texto bitmap 5×7**, así una firma se compone de celdas que podrías reproducir a mano en el juego
- **Deshacer y rehacer en toda la sala**, un comando por trazo, toque las celdas que toque
- **Exportación PNG al tamaño de píxel exacto del tablero**, lista para copiar al juego
- **Los objetos del juego**: ropa, muebles y el libro, sobre sus caras reales y en sus tamaños reales
- **Siluetas del juego forzadas**: las celdas que Heartopia rechaza quedan inpintables para todos, y el contorno se traza desde esas mismas celdas
- **La forma 3D de la prenda**, la malla de tela que el juego usa, órbita arrastrando, zoom con la rueda, repintada en cada trazo
- **Teléfono, tablet, escritorio. Nada que instalar.**

---

## La paleta de 125 tonos de Heartopia

La paleta de 125 tonos de Heartopia es cerrada a propósito. Cada muestra de esta herramienta es un tono que existe en el juego. La tabla completa (los valores no dependen del idioma) está en el [README en inglés](README.md#the-heartopia-125-shade-color-palette).

## Todos los tamaños de tablero

Los 20 tableros con sus dimensiones exactas están tabulados en el [README en inglés](README.md#every-board-size-the-game-allows).

## Ayudante de grilla de ropa

Las 11 prendas, sus caras y conteos de celdas, en el [README en inglés](README.md#heartopia-clothing-grid-helper).

## Editor de texturas de muebles

Las caras y tamaños de los 10 muebles, en el [README en inglés](README.md#heartopia-furniture-texture-editor).

## Vista 3D de la prenda

La vista 3D renderiza la malla de tela que esa prenda usa de verdad en el juego, no un cubo de muestra. El unwrap coincide con la cara sobre la que pintás, así que la manga que dibujaste en 2D sigue siendo esa manga al girar.

## Pintar juntos

El tablero multijugador es la razón por la que esto existe.

- **Serverless por defecto.** El primer jugador de una sala la hospeda por WebRTC y reenvía a los demás. No hay un servidor que mantener vivo, y así es como un sitio estático de GitHub Pages corre un juego multijugador.
- **El código de sala es la invitación.** Ocho caracteres, `A-Z0-9`. El código en la barra superior copia un enlace que deja a la otra persona dentro de la sala.
- **Cursores en vivo tal como los produjo el dispositivo**: aro de toque, punta de lapicera o flecha de mouse, para ver quién trabaja en qué rincón.
- **Ficha de color en cada avatar** con el tono que tiene en mano, grupo y hex al pasar por encima.
- **Último escritor gana, con una marca Lamport por trazo.** Una sola marca para todo el trazo, reutilizada en cada lote, para que un relleno y una línea a mano resuelvan igual.
- **Reparar, no confiar.** Cada 8 s se compara el checksum del estado y un par divergente se resincroniza: un paquete perdido cuesta un instante, no una imagen distinta para siempre.
- **Respaldo local como rescate.** El tablero se copia a tu dispositivo 1,2 s después de dejar de cambiar y se ofrece si vuelves a una sala vacía. Nunca pisa un tablero ya pintado, y rechazar es seguro: tu dibujo sigue ahí.
- **Servidor de relevo opcional** (`server/relay.js`) para salas que sobreviven a que se vayan todos, salas más grandes de lo que una laptop puede reenviar, o un reloj fijo del lado del servidor.

## Importar una foto, exportar un tablero

**Entrada:** suelta o elige una imagen en cualquier parte del tablero.

- Autoajuste a la cara y luego muestreo a exactamente `cols × rows` celdas
- Vista previa pixelada antes de confirmar nada, con los mismos números que usará la confirmación
- Tramado: ninguno, Bayer 2×2, 4×4, 8×8 y Floyd-Steinberg
- Brillo, contraste, saturación, fuerza de posterizado y un deslizador **Sharpen** con máscara de enfoque

Las opciones de exportación y el resto del detalle están en el [README en inglés](README.md#import-a-photo-export-a-board).

## Atajos de teclado

La tabla de atajos está en el [README en inglés](README.md#keyboard-shortcuts) (las teclas no dependen del idioma).

## Cómo funciona por dentro

- **Sin build y sin dependencias de runtime.** El sitio publicado son módulos ES, un archivo CSS y un canvas. `npm install` es sólo para el relevo opcional (`ws`) y las sondas de desarrollo con Playwright.
- **La grilla es la verdad, la pantalla es una copia.** `assets/js/game/grid.js` está deliberadamente libre de DOM y el servidor de relevo lo importa también, así que navegador y servidor no pueden divergir.
- **Las pinceladas remotas se planifican, las locales no.** La grilla se actualiza en el instante en que llega un paquete en cada máquina; la pantalla pinta desde una copia que libera las ráfagas remotas en tiempo de sala (~90 ms detrás, repartido en ~55 ms). Tu propia lapicera se salta la planificación: de ahí viene la afirmación de "sin retardo", y es una asimetría intencional.
- **Una operación por trazo, un paso de deshacer por trazo.** Un trazo es una pila de parches `{face, indices, from, to}`; una celda tocada dos veces en el mismo trazo se registra una sola vez contra su valor previo. Deshacer reproduce por el mismo camino `paintLocal` + `sendOp` que un trazo en vivo, así que no existe un segundo mecanismo de sincronización que pueda estar mal.
- **Todo es una cara.** Un diseño es una lista de caras, cada una con su grilla. Eso es lo que permite que una remera sea cuatro talles a la vez sin que 32 píxeles de arte se caigan de una manga.
- **Ciencia de color memoizada.** Las búsquedas de tono más cercano por ΔE(2000) se cachean sobre los 125 tonos, para que una importación de 40 megapíxeles no recalcule la métrica por píxel por candidato.
- **Probado donde importa.** Los unit tests de `test/` (`npm test`) cubren grilla, formas, ciencia de color, deshacer, respaldo, formatos de portapapeles y la aritmética de ajuste de importación; los tests de transporte manejan dos pares reales; las sondas Playwright de `tools/` clickean la interfaz real en un navegador real.

## Funciona en todo

Teléfono, tablet y escritorio, la misma página.

- Pinza para acercar, dos dedos para desplazar, así apoyas la mano en la pantalla
- Reconoce Apple Pencil: los toques dejan de pintar mientras la lapicera está apoyada
- La vista previa del pincel dibuja el contorno real, no un cuadrado

## Ejecutar local

```sh
# servir el sitio (estático, cero dependencias)
python3 -m http.server 8000
```

## Desplegar tu propia copia

### 1. El sitio · GitHub Pages (gratis, sin build)

1. Haz fork de este repositorio.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch.**
3. Rama `main`, carpeta `/ (root)`, Save.
4. Tu copia queda en `https://<tu-usuario>.github.io/HeartopiaMPPaint/`.

Esa es toda la instalación. No hay comando de build, ni carpeta de salida, ni variable de entorno: son archivos estáticos, y las salas entre pares funcionan sin nada más corriendo.

Cualquier otro hosting estático sirve igual (Netlify, Cloudflare Pages, `nginx`, un bucket S3): publica la raíz del repositorio.

### 2. Opcional · el servidor de relevo

Sólo hace falta si quieres salas que sigan vivas después de que se vayan todos, salas más grandes de lo que una laptop puede reenviar, o un reloj fijo del lado del servidor. Hay un blueprint `render.yaml` incluido:

1. <https://render.com/dashboard> → **New → Blueprint** → elige tu fork.
2. Crea un servicio web Node gratis que corre `node server/relay.js` con chequeo `/health`.
3. Copia la URL `wss://` que te da.
4. Ponla en `index.html` como `window.HMP_CONFIG.relayUrl`, o agrega `?relay=wss://…` a un enlace.

Variables de entorno: `PORT` (por defecto 8787), `MAX_MEMBERS` (por defecto 24). El relevo debe iniciarse desde la raíz del repositorio, porque importa el modelo de canvas compartido desde `assets/js/`.

### 3. Apuntar la app a tu relevo sin tocar código

```
https://<tu-usuario>.github.io/HeartopiaMPPaint/?relay=wss://my-relay.onrender.com
```

## Estructura del proyecto

El árbol de directorios está en el [README en inglés](README.md#project-layout); las rutas no dependen del idioma.

## Preguntas frecuentes

**¿Es gratis?**
Sí. Sin cuenta, sin login, sin anuncios, sin plan pago. Licencia MIT.

**¿Necesito instalar algo?**
No. Es una página web. En el teléfono, "Agregar a pantalla de inicio" la hace sentir como una app.

**¿Funciona sin conexión?**
`?local=1` abre un tablero que nunca toca la red, y tu trabajo se respalda en tu dispositivo, así que un corte no te cuesta la imagen.

**¿Mi diseño va a coincidir en el juego?**
Ese es exactamente el objetivo. Sólo se pueden elegir los 125 tonos del juego, cada tablero y cada cara tiene el tamaño real, las celdas que el juego rechaza están bloqueadas, y el PNG se exporta a un píxel por celda con el suavizado apagado.

**¿Cuánta gente puede pintar a la vez?**
Las salas entre pares las limita el upstream del anfitrión; el relevo opcional usa `MAX_MEMBERS=24` por sala por defecto.

**¿Se puede pintar ropa y muebles, o sólo lienzos?**
Todo: 20 tableros de lienzo, 11 prendas, 10 muebles y el libro, 50 caras en total.

**¿Tienen relación con Heartopia?**
No. Es una herramienta independiente hecha por fans.

## Fuentes de datos y créditos

Los valores de la paleta, las dimensiones de los lienzos, los tamaños de las caras de los objetos y la geometría de las prendas se compilaron desde documentación de la comunidad sobre los assets del juego, y se verificaron contra lo que el juego acepta de hecho al pintar.

La tabla comparatoria de arriba describe qué hace esta implementación, no la calidad de otras herramientas del rubro.

Heartopia y sus assets pertenecen a sus respectivos dueños. Este repositorio es una herramienta no oficial, hecha por fans.

## Licencia

MIT © [SebSilent](https://github.com/SebSilent) y contribuidores. Ver [LICENSE](./LICENSE).

Los datos del juego (tonos de la paleta, dimensiones de lienzos, tamaños de caras, mallas de prendas) se reproducen por compatibilidad con un juego que el jugador posee.

**¿Encontraste un bug o una dimensión incorrecta?** Abre un issue: una cara que no coincide con el juego se trata como defecto de esta herramienta, no como preferencia.

---

Si esto te sirve, puedes apoyarlo en Ko-fi: https://ko-fi.com/sebsilent

[![ko-fi](https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/sebsilent)
