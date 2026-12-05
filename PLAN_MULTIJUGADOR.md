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
- **Acciones que usan la niebla:** *compartir visión* con un compañero (cuesta un poco de Esperanza), *enviar recursos* (comercio entre jugadores), *ping* sobre el mapa y **chat libre** (§1d).
- Estilo visual: la niebla va con el tramado riso que ya usa el lado de noche del planeta. No hace falta un efecto nuevo.

### 1b. La niebla se despeja con el progreso (decisión de Sebas)
Se empieza con una región al azar y poca vista. La niebla se va abriendo así:
- **Expandirte:** cada celda que construyes o reclamas abre un anillo de visión alrededor.
- **Edificios de visión:** ciertas soluciones dan más radio (por ejemplo, **monitoreo satelital de la tierra, agricultura de precisión, redes inteligentes, observatorios de biodiversidad**). Van en las eras 2 y 3, y premian la ciencia: la visión es un efecto de juego más de cada solución, en `data/soluciones.json` (`juego.vision`).
- **Era y año:** al desbloquear una era nueva aumenta el radio base. En la era 4 o 5 se ve **casi todo el mapa**.
- **Compartir visión** con un compañero (cuesta Esperanza) suma su radio al tuyo.
- Lo explorado queda atenuado; el estado actual solo se ve dentro de la visión.
- **Efecto buscado:** la partida empieza como exploración e incertidumbre y termina como un planeta entero que se salva (o no) a la vista de todos. Los parámetros (radio por solución y por era) salen de las pruebas de bots.

### 1c. ELO por persona (decisión de Sebas)
Como en ajedrez, entre mejor eres, más difícil te la ponen. En un juego cooperativo hay que cuidar cuatro cosas:
- **Qué se mide:** un resultado de la partida (victoria, año de victoria, pico de temperatura) frente a la **dificultad esperada** de esa sala. El ELO es **por persona**, no por equipo.
- **"Más difícil":** la sala sube la dificultad (TCRE, tendencia, eventos) según el **ELO promedio** de quienes juegan. El emparejamiento rápido junta ELO parecidos.
- **Medallas individuales** (más Vida aportada, diversidad, ayuda a otros) para que el aporte propio cuente y no solo el del equipo.
- **Anti-trampas:** sin cuenta, el ELO vive en el dispositivo y no sirve de tabla global confiable. **Para la tabla por persona hace falta identidad** (cuenta opcional con correo o Google, con Convex Auth) y que el servidor calcule el puntaje desde el registro de acciones (§2). El ELO sin cuenta puede ser solo local. A decidir.
- Hay que decidir el ELO inicial, las partidas con bots (no cuentan o cuentan menos) y la inactividad.

### 1d. Chat libre (decisión de Sebas)
- Chat de la sala en tiempo real, más pings en el mapa.
- **Sin moderación** en el MVP, pero con un mínimo: silenciar a un jugador, un botón de reportar (guarda el mensaje), límite de ritmo contra el spam y un filtro opcional de groserías en `es.json` y `en.json`. **Ojo antes de publicar con Drawdown:** una marca conocida suele exigir moderación, y las tiendas de apps también (Google Play y App Store piden reportar y bloquear en chat entre usuarios).
- La niebla aplica al chat de forma natural: lo que cuentas de tu región es lo que los demás saben de ella.

### 1e. Incentivar partidas de más de dos jugadores
El 1v1 se mantiene, pero las salas grandes tienen que ser mejores:
- **Seis jugadores, un continente cada uno:** África, Asia, Europa, Norteamérica, Sudamérica, Oceanía (usando `region` de las celdas). Es la sala "Planeta completo".
- **Bonus de equipo:** con más jugadores, más soluciones se abren y el comercio entre regiones se abarata. La **justicia** (el Gini por regiones) premia el reparto entre continentes.
- Más ELO en salas grandes que ganan, y la lista de salas abiertas destaca las que casi se llenan.
- Con 2 o 3 jugadores, cada uno recibe **varias regiones** para que el mapa no quede vacío.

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
- `mensajes`: chat de la sala y pings; `elo`: puntuación por persona (§1c).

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
| Años por turno | 2 o 3 (a decidir con bots; menos salto que 5) | 1 |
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

## 8. Decisiones de Sebas (5 dic 2026) y lo que queda abierto
| # | Tema | Decisión |
|---|---|---|
| 1 | Nombre y alianza | **Drawdown, The Game.** En el correo se propone la alianza: que **Project Drawdown lo publique**. Hasta que respondan, nombre de trabajo. |
| 2 | Licencia | Revisada por Claude, ver §10. |
| 3 | Regiones y niebla | Cada jugador recibe **una región al azar**. La niebla **se despeja con el progreso** (§1b): al terminar la partida se ve todo o casi todo el mapa. |
| 4 | Recursos | **Cada jugador tiene los suyos.** |
| 5 | Vida y Esperanza | **Del equipo.** |
| 6 | Políticas | **Las paga cada jugador** con su Esperanza (que es del equipo: una política cara de uno le cuesta al grupo, así que es un tema de conversación). |
| 7 | Puntaje | **ELO por persona** (§1c), sin tabla global por equipos. |
| 8 | Partida rápida | **Misma victoria, acelerada, pero con menos salto que 5 años por turno.** Se decide con pruebas de bots (§5). |
| 9 | Chat | **Libre.** Sin moderación en el MVP (§1d). |
| 10 | Entrada | **Sin cuenta**; los huecos se **completan con bots**. |
| 11 | Balance por tamaño | Una **fórmula** en `data/parametros.json` calibrada con bots para N = 2 a 6. |
| 12 | GitHub | Ya funciona (push a `claude/plan-multijugador`). |

**Abierto todavía**
- Cómo se despeja exactamente la niebla (los valores de §1b salen de las pruebas).
- La fórmula del ELO con equipos cooperativos (§1c).
- Cuántos años por turno en la partida rápida (§5).

## 9. Primer prompt para mañana (Claude Code, en tu computador)
> Lee `PLAN_MULTIJUGADOR.md`, `CLAUDE.md` y `src/sim/juego.ts`. Haz la **fase 1**: parte `Estado` en `Mundo` y `Jugador` según §3, deja el solitario como una sala de 1 jugador, migra las partidas guardadas a `version: 2`, mantén los 15 tests en verde y añade tests para 2, 4 y 6 jugadores. Corre `npm run balance` con bots para N=1 a 6 y dime qué hay que escalar. No toques la interfaz ni Convex todavía. Actualiza `PROGRESO.md`.

## 10. Licencia y datos (revisado por Claude el 5 dic 2026)
Fuente: [Terms of Use de Project Drawdown](https://drawdown.org/terms-of-use), [FAQ](https://drawdown.org/about/faqs) y las páginas del [Explorer](https://drawdown.org/explorer/deploy-distributed-solar-pv). **No soy abogado: esto es lo que se lee en las páginas, y un abogado o Drawdown tienen que confirmarlo.**
- **Los datos no son de Drawdown por completo.** Cada solución cita su fuente con su propia licencia: por ejemplo, la solar distribuida lista CC BY 4.0 de la IEA y la eólica terrestre lista Copyright de IRENA. Hay que mirar la licencia de **cada una de las 166 páginas**, no una sola.
- **Los materiales propios de Drawdown** tienen derechos de autor de Project Drawdown. Se permite usar y compartir sin alterar, con atribución, **con fines educativos**.
- **Los términos prohíben copiar una parte significativa del contenido** y exigen permiso escrito para usos fuera del servicio. El juego ya tiene los nombres, potenciales y costos de las 166 soluciones transcritos de la página (`data/README_datos.md`), y las fichas y textos de las soluciones. **Esto es lo más delicado para publicarlo en abierto.**
- **Las marcas** "Project Drawdown®" y "Drawdown®" son registradas. Por eso el nombre "Drawdown, The Game" **solo debe usarse con su permiso por escrito** (o como publicado por ellos).
- **Qué hacer:**
  1. El correo debe pedir un **acuerdo escrito** que cubra: uso de nombre y logo, uso de los datos del Explorer y de sus textos, quién publica y cobra, y el crédito al creador.
  2. **Antes de abrir el repo:** no subir `data/raw_drawdown.txt` ni `soluciones.json` con datos de Drawdown a un repo público sin su permiso. Separar en el repo **el código (open source)** de **los datos de Drawdown (bajo su acuerdo)**. El repo hoy es público: conviene revisar qué ya quedó expuesto.
  3. Para los datos con licencia abierta (IEA CC BY 4.0, etc.), guardar la licencia y la atribución de cada uno en `data/` (un archivo `ATRIBUCIONES.md`).
  4. El código propio: MIT, o AGPL si se quiere que las copias queden abiertas. Que el crédito al creador vaya en `LICENSE` y en la pantalla de créditos del juego.

## 11. Pendiente de esta sesión
- El push a la rama `claude/plan-multijugador` ya funciona.
- No se tocó `PROGRESO.md` ni código.
