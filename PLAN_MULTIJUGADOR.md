# Plan · Multijugador online con niebla de guerra

> Nombre de trabajo: **Drawdown, The Game** (antes SalvaGaia). Este plan sale de la sesión del 5 dic 2026. Es solo plan: no se escribió código.

## 0. Decisiones ya tomadas (Sebas)
| Tema | Decisión |
|---|---|
| Modo | **Cooperativo en equipo** contra el clima, en un solo planeta compartido. Cada jugador lleva su región. |
| Turnos | **Los dos modos**: asíncrono (a tu ritmo, con plazo) y en vivo (todos a la vez). El creador de la sala elige. |
| Backend | **Convex** (base de datos en tiempo real y funciones del servidor, todo en TypeScript). |
| Hosting | Vercel, o Cloudflare Pages (ver §7). |
| Duración | **Partidas de 3 minutos** o **de una hora**. Tiene que ser muy fácil entrar. |
| Tamaño de sala | **Máximo 6 jugadores**, y salas de 2, 3, 4, 5 o 6 a elección, como Lichess: sala pública (aparece en una lista y se entra con un toque), sala privada (enlace o código) y emparejamiento rápido. |
| Calidad | Primero un MVP bien hecho. Cuando esté pulido, un correo a Project Drawdown con videos y las condiciones de propiedad intelectual open source con crédito al creador. |

## 1. Por qué la niebla importa en un juego cooperativo
Hoy todo está a la vista. En cooperativo, la niebla crea tensión y conversación entre jugadores:
- **Ves** tu región y un radio alrededor de tus edificios y ciudades. **Lo explorado** queda atenuado (terreno que recuerdas, no el estado de hoy). **Lo desconocido** está oculto.
- **Siempre es público** (el equipo comparte el destino): temperatura, emisiones, Vida, Esperanza, año y eventos globales.
- **Es privado**: qué construyó cada compañero y en qué nivel, mientras esté fuera de tu visión. Las trampas ya se esconden por diseño; ahora también las esconde la distancia.
- **Acciones que usan la niebla:** *compartir visión* con un compañero (cuesta un poco de Esperanza), *enviar recursos* (comercio entre jugadores), *ping* sobre el mapa y mensajes predefinidos (sin chat libre al inicio: evita moderación).
- Estilo visual: la niebla va con el tramado riso que ya usa el lado de noche del planeta. No hace falta un efecto nuevo.

## 2. Regla de oro: el servidor manda
- El cliente **solo envía intenciones** ("construir X en la celda Y"). El servidor las valida con las mismas funciones de `src/sim/` y devuelve el resultado.
- La niebla es **del servidor**: las consultas de Convex devuelven a cada jugador solo lo que ve. Si el cliente recibe el estado completo, cualquiera lo lee desde la consola.
- Aviso: `data/soluciones.json` ya viaja al navegador con la marca `es_trampa`. Para cooperativo no importa, pero si algún día hay modo competitivo hay que sacar esa marca del paquete del cliente.
- `src/sim/` ya es TypeScript puro y determinista con semilla, así que corre tal cual dentro de las funciones de Convex. Mantener sin `Math.random`, `Date` ni DOM.
- Guardar el **registro de acciones** de cada partida. Sirve para validar puntajes y para **repeticiones** (§6, fase 6).

## 3. Cambio central: partir el `Estado`
Hoy `Estado` mezcla el planeta, el clima y al jugador. Se parte en dos:

| `Mundo` (compartido, uno por sala) | `Jugador` (uno por persona) |
|---|---|
| año, `rng`, temperatura (`tBase`, `tCo2Base`, `tSlcf`, `cumCo2`), aerosoles, ENSO, inflexiones, historia, `fin`, `tPico`, racha | energía y materiales |
| Vida y Esperanza (el equipo gana o pierde junto) | edificios (por celda) y `nivelesHistoricos` |
| `base` de emisiones por sector, `adopcion` global, `degradadas`, políticas | región(es) asignadas, celdas exploradas, listo para el año |
| soluciones desbloqueadas (el árbol es del equipo) | aportes individuales (para las medallas finales) |

Consecuencias que hay que resolver (están en las preguntas, §8):
- **Adopción y saturación:** hoy `niveles_saturacion` es por mundo. Con N jugadores construyendo, el mundo se descarbonizaría N veces más rápido. Hay que escalar costos, `base` o la saturación con N, y recalibrar con `npm run balance` (el bot ya existe: `src/sim/bot.ts`).
- **Eventos:** un huracán puede dañar edificios de varios jugadores; ya funciona porque el daño se aplica por celda.
- **Justicia** (el Gini por regiones) pasa a medir también el reparto **entre jugadores**.
- **Un jugador solo = sala de 1.** Un único camino de código para solitario y multijugador. Las partidas guardadas pasan a `version: 2` con migración.

## 4. Convex: datos y funciones
**Tablas**
- `salas`: código de 4 letras, **tamaño (2 a 6), visibilidad (pública o privada)**, modo (asíncrono o en vivo), duración (rápida, estándar, larga), estado (esperando, jugando, terminada), año, plazo, semilla, dificultad, anfitrión.
- `mundos`: el `Mundo` de la sala.
- `jugadores`: sala, token del dispositivo, nombre, color, regiones, `Jugador`, celdas exploradas, listo.
- `acciones`: registro ordenado (sala, año, jugador, acción, resultado).
- `informes`: el resumen de cada año (público) para la tarjeta del año.
- `senales`: pings y mensajes predefinidos.

**Funciones**
- `crearSala(tamaño, visibilidad, modo, duración)`, `unirse(código)`, `listarSalasAbiertas` (consulta en vivo de las públicas que aún tienen cupo, filtrable por tamaño, modo y duración), `emparejar(tamaño, modo, duración)` ("Jugar ya": te mete en una sala pública compatible con cupo o crea una, y arranca sola al llenarse o a los 30 s con bots), `empezar`, `rellenarConBots` (los huecos los llena `bot.ts`: así una partida de 3 minutos se juega a solas o con un amigo).
- `accion(construir | mejorar | demoler | politica | comerciar | enviar | pingear)`: valida y aplica sobre el `Jugador` de quien llama.
- `listo(sala)`: marca; si todos están listos, llama a `cerrarAnio`.
- `cerrarAnio`: corre `siguienteAnio` sobre el `Mundo` con todos los `Jugador`, guarda el informe, reinicia los "listo" y programa el próximo plazo (`ctx.scheduler.runAt`). Los jugadores que no jugaron pierden el turno (el bot puede jugar por ellos si el anfitrión lo activa).
- `vistaDelJugador(sala)`: **consulta con niebla**. Devuelve el clima, el estado propio completo, y de los demás solo lo visible. Convex la actualiza en vivo.
- Los autenticados: arrancar con **identidad anónima por dispositivo** (sin cuenta, para entrar rápido con un enlace). Cuentas y puntaje global, después.

**Verificar antes de construir:** tamaño del paquete de funciones con los JSON de datos (`soluciones.json` 190 KB, `mapa_h3_r1.json` 270 KB), límites de tamaño por documento y de tiempo por función, y que `cerrarAnio` cabe en una sola transacción con 6 jugadores.

## 5. Modos de partida (la clave del "muy fácil")
| | Rápida (~3 min) | Estándar (~1 h) |
|---|---|---|
| Años por turno | 5 (simula 5 años por vez) | 1 |
| Tiempo por turno | 20 s, en vivo | libre o 24 h por turno (asíncrono) |
| Arranque | eras 1 y 2 abiertas, recursos extra | como hoy |
| Guía | sin guía, con una sola ayuda | la guía de Ceiba |
| Jugadores | 1 a 4 (con bots), salas de 2 a 4 | salas de 2 a 6 |
Reto de balance: ganar hoy exige 10 años de bajada con emisiones negativas (hacia 2053-2059). La partida rápida necesita un `paso` (años por turno) y parámetros propios en `data/parametros.json`, calibrados con el bot. **Hay que decidir si "rápida" es la misma victoria acelerada o una meta más corta** (por ejemplo, bajar de 1,3 °C).

## 6. Fases
Cada fase termina con la prueba que la valida y una entrada en `PROGRESO.md`.

1. **Partir el estado** (`Mundo` y `Jugador`) con los 15 tests actuales en verde y el solitario igual que hoy. Balance para N = 2 a 6 jugadores con bots.
2. **Visibilidad pura:** `visibilidad(mundo, jugador)` en `src/sim/` (radio con las `vecinas` de H3, explorado acumulado), con tests. **Modo en una sola pantalla para 2 jugadores** (pasa el celular): sirve para probar las reglas sin red.
3. **Convex:** esquema, salas, unirse, acciones, `cerrarAnio`, `vistaDelJugador`. Dos pestañas jugando entre sí.
4. **Pantallas:** portada con **lista de salas abiertas estilo Lichess** (tamaño, modo, duración, cupos), botón "Jugar ya", crear sala (tamaño 2 a 6, pública o privada), entrar con enlace o código, sala de espera, barra de jugadores con "listo", niebla dibujada en `planeta.ts`, tarjeta del año del equipo, reconexión, textos en `es.json` y `en.json`.
5. **Modos y plazos:** en vivo y asíncrono, partida rápida, bots que cubren huecos o jugadores ausentes. Notificaciones de "es tu turno" (push web o correo) porque lo asíncrono las necesita.
6. **Repeticiones y videos:** como el juego es determinista, un reproductor de repeticiones desde el registro de acciones sirve para grabar los videos del correo a Drawdown. Pings, medallas por aporte individual y un tutorial multijugador.
7. **Calidad:** pruebas con 3 a 5 amigos, rendimiento en un celular de gama media, accesibilidad, revisión de la niebla (que nadie pueda ver lo oculto) y el despliegue.

El orden hace que las fases 1 y 2 se puedan hacer y probar **sin servidor**, y los riesgos grandes (balance y visibilidad) salen antes que la red.

## 7. Hosting
- **Convex es el backend** sin importar dónde se aloje la página: la app es un sitio estático que habla con Convex desde el navegador.
- **Sí se puede con Cloudflare:** Cloudflare Pages sirve el sitio estático igual que Vercel. Como el dominio de sebasvillo.com ya está pensado en Cloudflare, es lo más directo. Vercel da una vista previa por cada rama, útil para probar con amigos antes de publicar.
- **GitHub Pages también funcionaría** (hoy ya publica ahí). Un solo detalle: la URL de Convex y su clave pública van como variables de entorno del build.
- **Recomendación:** Cloudflare Pages para producción, o seguir en GitHub Pages hasta tener dominio. Vercel solo si quieres las vistas previas.

## 8. Preguntas para Sebas
1. **Nombre.** "Drawdown" es el nombre de Project Drawdown. Antes de usarlo en público, pregúntales en el correo si pueden permitirlo o si prefieres un nombre propio ("... basado en Project Drawdown"). Hasta entonces, nombre de trabajo.
2. **Licencia y datos.** El repo ya incluye datos derivados de Drawdown (`raw_drawdown.txt`, `soluciones.json`). **Revisar sus condiciones de uso antes de abrir el código** y separar licencias: el código (MIT, o AGPL si quieres que las copias queden abiertas) y los datos (los términos de Drawdown). Pide su visto bueno por escrito en el correo.
3. **Regiones.** ¿Cada jugador recibe una región al azar, la elige, o empieza con un puñado de celdas y se expande como en Polytopia? Propuesta MVP: regiones asignadas, y se puede construir una celda más allá de la propia.
4. **Recursos.** ¿Cada jugador tiene su energía y materiales (propuesta) o hay una reserva común?
5. **Vida y Esperanza.** ¿Del equipo (propuesta) o de cada región? Si son del equipo, un jugador que construye trampas arrastra a todos, lo cual es buen drama.
6. **Políticas.** ¿Se votan, o las paga cualquiera con su Esperanza?
7. **Puntaje.** Puntaje del equipo, más medallas individuales (más Vida aportada, más diversidad, más ayuda a otros). ¿Hay tabla global por equipos?
8. **Victoria en la partida rápida.** ¿Misma meta acelerada, o una meta más corta?
9. **Mensajes.** ¿Solo pings y frases predefinidas al inicio (propuesta)? Un chat libre exige moderación.
10. **Jugadores.** Decidido: máximo 6, salas de 2 a 6. Falta decidir si entran por enlace sin cuenta (propuesta) y si el "Jugar ya" completa con bots tras 30 s (propuesta) o espera sin bots.
11. **Balance por tamaño.** Cada tamaño (2 a 6) necesita su propia escala de costos y saturación (§3). Propuesta: una fórmula en `data/parametros.json` calibrada con el bot para N=2..6, no seis tablas.

## 9. Primer prompt para mañana (Claude Code, en tu computador)
> Lee `PLAN_MULTIJUGADOR.md`, `CLAUDE.md` y `src/sim/juego.ts`. Haz la **fase 1**: parte `Estado` en `Mundo` y `Jugador` según §3, deja el solitario como una sala de 1 jugador, migra las partidas guardadas a `version: 2`, mantén los 15 tests en verde y añade tests para 2, 4 y 6 jugadores. Corre `npm run balance` con bots para N=1 a 6 y dime qué hay que escalar. No toques la interfaz ni Convex todavía. Actualiza `PROGRESO.md`.

## 10. Pendiente de esta sesión
- La sesión **no pudo hacer push** a `sebasvillo/salvagaia`: falta instalar la app de Claude en GitHub (https://github.com/apps/claude/installations/select_target). Este archivo vive solo aquí; cópialo a la raíz del repo.
- No se tocó `PROGRESO.md` ni código.
