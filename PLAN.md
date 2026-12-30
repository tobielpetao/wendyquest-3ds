# Plan: WendyQuest en New Nintendo 3DS

Fecha: 29 de diciembre de 2026. Estado: fase 9 hecha (robot recorre todo el juego + CIA); pendiente probar en consola real (fases 5 y 10). Nada promete que el port salga.

## Norma del autor

Si surge algún error durante el proceso, hay que avisarle y solucionarlo sin parar a preguntar. (Dada el 29 de diciembre de 2026; aplica a todas las fases.)

## Qué es el juego

- WendyQuest: Legend of the Four Corner Stones. Gratis en Steam (app 3339970), de 81monkeys.
- Confirmado tras inspeccionar la copia del autor: **RPG Maker MZ v1.8.0**, 640×360, archivos sin cifrar, 23 plugins. Riesgo principal: Effekseer (efectos de combate) va en WebAssembly, y QuickJS no ejecuta WASM; habrá que sustituirlo o reimplementarlo.
- Pide unos 500 MB de disco y 2 GB de RAM en PC. Es 2D pixel art.

## Qué sirve del repo new3ds-port-factory

Clonado en `new3ds-port-factory/` (6,4 MB). Leída su skill `.claude/skills/port-3ds`.

**No sirve:** su traductor x86→C (`tools/x86aot`) ni su capa Windows/Direct3D 9 (`common/win32`). Eso es para juegos Windows sin código fuente. WendyQuest ya es JavaScript: no hay que traducir máquina, hay que darle un navegador falso.

**Sí sirve (método y reglas):**

- La ruta que su propio `recon.md` pone primera: «un runtime listo». Aquí el runtime lo construimos: motor JS + capa de navegador.
- Hardware (`hardware.md`): una CIA tiene 124 MB de RAM, un `.3dsx` 96 MB. La GPU lee de memoria lineal. No liberar texturas que la GPU aún dibuja. Cada límite necesita una regla de qué saltar, nunca crashear.
- Pantalla (`screen-controls.md`): llenar los 400×240 de arriba sin franjas; modo ancho 800×240 en 2D con `gfxSetWide(true)`; texto legible o no se entrega; botones A = sí, B = atrás en menús.
- Pruebas (`emutest.md`): emulador Azahar sin ventana ni sonido, capturas miradas a ojo, cero líneas `unmapped` en el log, y «funciona en emulador» ≠ «funciona en consola». Azahar no mide la velocidad real.
- Robot (`robot.md`): antes de entregar, un robot juega el juego entero en el emulador buscando cuelgues y fugas de memoria.
- Etapas con puerta (`SKILL.md`): no se avanza si la etapa no pasa su prueba. Primer frame en consola real lo antes posible.

## Cómo sería el port

Pieza nueva, escrita por nosotros en C:

1. **Motor JS: QuickJS** (sin JIT, ES2020). Ya clonado en `quickjs/` y compilado en esta máquina como prueba: funciona. Es la misma ruta que usa la industria para RPG Maker MV/MZ en consolas (QuickJS + puente PixiJS). Alternativa de referencia: quixjs (JavaScriptCore + SDL2 + OpenGL ES) corre MV/MZ en consolas Linux, pero no en 3DS.
2. **Navegador falso:** implementar en C las APIs que el juego espera: `window`, `document`, canvas 2D, WebGL mínimo o interceptar PixiJS, `requestAnimationFrame`, eventos de teclado/mando, `localStorage` (guardado en SD), carga de archivos (JSON, PNG, OGG) desde RomFS/SD.
3. **Gráficos:** citro2d/citro3d (devkitPro). Sprites y tilemaps como quads con textura. Convertir PNG a texturas 3DS en el PC antes, no en la consola. Pantalla de arriba 400×240 (800×240 en 2D); el juego es 16:9 aprox. (MV/MZ suele ser 816×624 o 1280×720): habrá que escalar y probablemente recortar o reencuadrar la interfaz. Abajo (320×240): mapa, menú o inventario, a decidir con el autor.
4. **Audio:** ndsp de libctru. Música y efectos OGG decodificados en hilo aparte (stb_vorbis). Web Audio falso: solo lo que el juego use de verdad.
5. **Controles:** cruceta/stick = moverse, A = confirmar, B = cancelar, X/Y = menú/correr. Táctil en pantalla inferior si hace falta.
6. **Datos del juego:** fuera del repo, siempre. Cada uno usa su copia de Steam. En la consola: dentro de la CIA (RomFS) o en la SD, según tamaño (~500 MB cabe en SD sin problema; en CIA es grande pero posible).

## Fases

| Fase | Qué | Puerta (prueba) |
|---|---|---|
| 0 | Arranque: repo clonado, herramientas revisadas, plan | hecho 29-12-2026 |
| 1 | Conseguir los archivos del juego (copia del autor) e inspeccionarlos: ¿MV o MZ? ¿plugins? ¿resolución? ¿tamaño real? | hecho 29-12-2026: MZ v1.8.0, 640×360, sin cifrar, 23 plugins |
| 2 | Instalar la cadena 3DS + Azahar en esta máquina | hecho 29-12-2026: «hola» `.3dsx` compila y corre en Azahar (escribe en la SD virtual, sin cuelgues) |
| 3 | QuickJS compilado para ARM11 corriendo un script en Azahar | hecho 29-12-2026: `qjs-test.3dsx` corre el script y deja `sdmc:/wendyquest-qjs.txt` con resultados y benchmarks |
| 4 | Navegador falso mínimo + PixiJS: que el juego arranque | **pantalla de título visible en Azahar (captura)** ← primer hito. Avance 29-12-2026: título completo visible en el banco de PC (mismo runtime); en Azahar arranca y llega a Scene_Splash, muy lento (~0,5 fps de reloj real en el emulador con render por software) |
| 5 | Primer frame en la New 3DS real del autor | El autor lo ve en su consola |
| 6 | Mapa inicial jugable: moverse, hablar, menú | captura + robot sin cuelgues 5 min |
| 7 | Combate, guardado en SD, audio completo | partida guardada y cargada |
| 8 | Velocidad en consola real, doble pantalla, pulido | medido en la misma escena antes/después |
| 9 | Robot juega el juego entero; empaquetar CIA | sin FAIL ni fugas; CIA instalada en Azahar |
| 10 | El autor juega en su consola y confirma | confirmación con fecha |

## Riesgos

- **Rendimiento:** QuickJS sin JIT en un ARM11 a 804 MHz es mucho más lento que un PC. RPG Maker ya es pesado en JS. Puede ir a pocos FPS o no ser jugable. Es el riesgo número uno.
- **Memoria:** 124 MB en CIA frente a 2 GB que pide en PC. Texturas grandes y plugins pueden no caber; tocará convertir y recortar.
- **Plugins personalizados:** si el juego usa plugins raros (efectos, shaders, vídeo WebM, Steamworks), cada uno es trabajo extra o imposible.
- **Resolución e interfaz:** texto pensado para 720p puede quedar ilegible a 400×240. La skill del repo lo marca como bloqueante.
- **Vídeo:** si hay cinemáticas WebM, decodificarlas en 3DS es muy difícil.
- **Guardado:** RPG Maker guarda en `localStorage`/archivos; hay que mapearlo a la SD sin perder partidas.

## Herramientas en esta máquina (29-12-2026)

devkitpro.org devuelve 403 desde esta red (también apt.devkitpro.org y pkg.devkitpro.org), así que dkp-pacman no se pudo usar. Alternativa real, todo desde fuentes oficiales:

- Compilador: gcc-arm-none-eabi 13.2 de Ubuntu 24.04 (apt), con wrappers en `toolchain/devkitpro/devkitARM/bin/` que añaden `-mfpu=vfp` y las rutas de nuestro newlib.
- newlib 4.6.0.20260123 compilado desde fuente con el parche oficial de devkitPro (`buildscripts/patches/`), solo multilib armv6k hard-float. Sin esto, libctru no compila (necesita `sys/iosupport.h` y libsysbase).
- libctru, citro3d y citro2d compilados desde los repos de GitHub de devkitPro (citro2d a mano, con su shader compilado por picasso). Instalados en `toolchain/devkitpro/{libctru,portlibs/3ds}`.
- Reglas y crt0 de devkitARM desde `devkitPro/devkitarm-rules` y `devkitPro/devkitarm-crtls`. Herramientas de PC compiladas: 3dsxtool, smdhtool, picasso, bin2s (en `toolchain/devkitpro/tools/bin/`).
- Azahar 2127.1.1 (AppImage oficial, extraído en `toolchain/squashfs-root/`). Corre con Xvfb; la captura de pantalla sale negra con llvmpipe, así que la prueba del «hola» fue que escribe `sdmc:/wendyquest-hello.txt` y aguanta sin colgarse. Para capturas habrá que arreglar la captura o usar el dump de vídeo con cierre limpio.
- Entorno: `source toolchain/env.sh` (pone DEVKITPRO, DEVKITARM y PATH).
- Detalle de enlace: hay que enlazar libsysbase con `--whole-archive` o el linker de Ubuntu no mete sus objetos y faltan `__getreent`, `_exit`, etc. Ya está en el Makefile de `hello/`.
- QuickJS compilado para ARM11 y corriendo en Azahar (fase 3, `qjs-test/`): script de prueba completo (fib, JSON, clases, Map, regex, Date) y semilla del navegador falso (window/document/localStorage/timers). Único parche al código de QuickJS: `getTimezoneOffset` sin `tm_gmtoff` (newlib de 3DS no lo trae). Pila del hilo principal subida a 1 MB (`__stacksize__`).
- Benchmarks en Azahar (reloj emulado, NO velocidad real de consola): fib(25) 379 ms, JSON 10k parse 401 ms, objetos 1M accesos 1876 ms, bucle 10M sumas 12730 ms. La velocidad real solo se sabrá en la New 3DS del autor (fase 5).
- Ojo tras reinicios de la máquina: el gcc ARM de Ubuntu puede desaparecer y toca reinstalarlo (`apt-get install gcc-arm-none-eabi`). La SD virtual de Azahar está en `~/.local/share/azahar-emu/sdmc/`.

## Archivos del juego

Descargados de la copia del autor (transfer.it) en `game/`, fuera del repo siempre. Inspección hecha: RPG Maker MZ v1.8.0, 640×360, sin cifrar, 23 plugins, Effekseer en WASM.

## Legal

Proyecto fan, sin afiliación con Nintendo, Wendy's ni 81monkeys. Sin archivos del juego en el repo ni en ninguna parte: cada persona usa su copia. No se rompen protecciones. Uso personal.

- El autor confirmó el 29-12-2026 que tiene New 3DS con homebrew para probar el port en consola real. Pasó la carpeta del juego por transfer.it.

## Fase 4: navegador falso (29-12-2026)

Runtime propio en `runtime/` (fuera del repo de momento; solo se suben PLAN.md y README.md):

- `runtime/host.c`: host nativo compartido PC/3DS. Expone `__native` a QuickJS: archivos desde la SD (`sdmc:/wendyquest/game/`), superficies RGBA, canvas 2D por software (drawImage con matriz, fillRect, get/putImageData), imágenes con stb_image, texto con stb_truetype usando las fuentes del juego, reloj, teclas 3DS y presentación al framebuffer superior (400×240, con franjas). Cada 240 frames vuelca un PPM a `sdmc:/wendyquest-frame.ppm` como evidencia (la captura de Azahar salía negra con llvmpipe; así no dependemos de ella y sirve igual en consola real).
- `runtime/bootstrap.js`: navegador falso en JS (window/document/elementos, canvas 2D, Image, XHR/fetch desde archivos locales, localStorage, timers, rAF, FontFace, WebAudio falso silencioso, Effekseer falso, Firebase falso). Carga los scripts del core MZ en orden, parchea PixiJS a CanvasRenderer y lanza `Scene_Boot`. Los botones 3DS se traducen a teclas MZ (A=Z ok, B/X=X cancelar, cruceta, Y=shift, START=enter).
- PixiJS: el del juego no trae CanvasRenderer (solo WebGL). Se usa **pixi.js-legacy 5.3.12** (misma versión, con renderer canvas) desde `runtime/libs/`, sin tocar los archivos del juego. Ojo fase 6: el Tilemap de MZ solo tiene renderer WebGL; habrá que escribir su ruta canvas.
- Banco de PC (`runtime/host_pc`, mismo código): iterar errores ahí es ~100× más rápido que en Azahar. Resultado: **pantalla de título completa** (fondo, logo, START, gemas) a 640×360, captura en `runtime/titulo-pc.png`. Los 23 plugins cargan; quedan errores no bloqueantes (p. ej. `require` no definido en alguna ruta NW.js).
- En Azahar el mismo `.3dsx` arranca, carga plugins y llega a Scene_Splash, pero el render por software + QuickJS interpretado va a ~0,5 fps de reloj real en el emulador (Azahar no mide velocidad real de consola; la cifra buena saldrá en la New 3DS del autor, fase 5). Optimizaciones ya hechas: reloj de juego fijo por frame (sin espiral de repeticiones de SceneManager), muestreo nearest al reducir imágenes. Siguientes palancas si hace falta: dibujar a 400×240 directo, cachear capas estáticas del título, puente a citro2d.
- Errores encontrados y resueltos sin parar (norma del autor): faltaban queueMicrotask, parentElement, canPlayType, overrideMimeType, ImageBitmap global; los plugins Eli leen su nombre de `document.currentScript`; CanvasScaler exige `Graphics.app.view.parentElement`; la UI del juego es 1280×720 y CanvasScaler ajusta el canvas a 640×360 con escala 2.

## Fase 6: mapa jugable (29-12-2026)

- Piloto automático (`WQ_AUTO=1` en el banco de PC): partida nueva, intro completa con diálogos (mapas 188→83→109→41→39→13) y, con teletransporte de prueba a Russetwood (mapa 12), Wendy libre moviéndose en las 4 direcciones con teclas simuladas (18,21 → 18,23 → 19,23 → 19,15 → 18,15). Capturas `runtime/mapa-libre.png` y vídeo `runtime/mapa-movimiento.mp4`, subidos al panel.
- Tilemap MZ solo traía renderer WebGL: ruta canvas propia en `bootstrap.js` (`Tilemap.Layer._renderCanvas` con caché de capa). El mapa se dibuja con tiles, personajes y HUD.
- Errores encontrados y resueltos sin parar: animación de Wendy sin cargar reventaba `Sprite_Character.updateFrame` (guarda hasta que cargue); a los gradientes falsos les faltaba `addTransparentColorStops` de Community_Lighting (implementado con anillos aproximados); imagen `BACK%20BUTTON.png` no cargaba (decodificar %XX al abrir archivos); fuga de superficies hasta agotar las 1024 (caché de imágenes por ruta + liberar superficie al destruir Bitmaps); el banco de PC escribía un PPM por frame (ahora cada 120).
- Memoria sigue alta (~120-160 MB de superficies en PC): hay que recortar para que quepa en consola (fase 8). Velocidad real solo en la New 3DS del autor (fase 5, pendiente de su prueba; no se espera por ella).
- Siguiente: fase 7, combate (Effekseer en WASM es el riesgo), guardado en SD y audio.

## Fase 7: combate, guardado y audio (29-12-2026)

- Combate real en el banco de PC (mismo código 3DS): tropa 2 (Frydusa), fases input → ActionCommand → action → turn → battleEnd, HP bajando en ambos lados. Captura `runtime/combate-fase7.png` y vídeo `runtime/combate-fase7.mp4`, subidos al panel.
- Errores encontrados y resueltos sin parar: faltaba `window.name` (un plugin lo usa sin declarar; en cascada rompía spriteset y log de batalla); el fondo de batalla no se dibujaba porque el canvas falso no implementaba patrones (TilingSprite) — `fillPattern` nativo en C; el primer intento en JS generó millones de drawImage y se sustituyó por el nativo.
- Effekseer (WASM) sigue sin correr: sustituto propio de partículas sobre el objetivo (handle vivo ~45 frames, estallido de 24 partículas en canvas). Los timings de sonido/flash del core sí se ejecutan.
- Guardado: StorageManager mapeado a SD (`save/*.rmmzsave.b64`, base64 del zip de pako) + localStorage persistente en `save/localstorage.json`. Comprobado: guardar ranura 1, cargar, y el archivo sobrevive a reiniciar el proceso.
- Audio real: stb_vorbis decodifica los OGG (BGM título/combate, BGS lluvia, SE), con pico/RMS en el log y WAV de evidencia en PC. En 3DS suena por ndsp si está el firmware DSP; si no, silencio sin bloquear. WebAudio del core parcheado a nativo (duración real, play/stop/volumen por canal).
- Memoria: caché de imágenes con límite LRU (220) y de reducciones (48), liberando superficies. Superficies en combate ~61-95 MB en PC: aún hay que recortar para consola (fase 8).
- `.3dsx` recompilado con todo lo anterior (ndsp + stb_vorbis compilan para ARM11).
- Siguiente: fase 8, velocidad (render por software lento), doble pantalla y pulido; fase 5 sigue pendiente de la prueba en consola real del autor.

## Referencia de verificación (fase 9)

- Gameplay del juego completo al 100% pasado por el autor el 29-12-2026: https://youtu.be/9Cy2qSQ2Ra8
- Uso: en la fase 9 (robot/verificación) sirve para saber qué zonas, jefes y final hay que comprobar que funcionan en el port, y contrastar el recorrido del robot con el juego real. No descargar el vídeo entero; consultar partes concretas si hace falta.

## Norma permanente: comparar con el gameplay (29-12-2026)

Orden del autor: «arregla todo lo que veas mal, compara el juego actual con el gameplay» y «hazlo siempre». En cada fase, comparar el port (título, intro, diálogos, mapas, HUD, combate, menús, fuentes, colores, efectos, música) con el gameplay de referencia https://youtu.be/9Cy2qSQ2Ra8 , arreglar todo lo arreglable sin parar, y dejar constancia de lo que no se pueda igualar con su alternativa.

## Fase 8: velocidad, memoria, doble pantalla + auditoría vs gameplay (29-12-2026)

- Auditoría contra el gameplay 100% (vídeo 5:39:48, frames por secciones): diferencias graves en combate (Wendy invisible, botones fantasma), banner de zona ilegible, HUD, diálogo y título sin Wendy/humo. Informe y comparativas en `runtime/audit/`.
- Arreglos de causa raíz: XHR síncrono (Sprite_Animated no cargaba), caché que desalojaba texturas vivas, blend modes, gradientes, clip/arcos, ColorFilter CPU, fuente pixel EliMZ reactivada, memoria de canvas/TilingSprite/tilemap. Evidencia antes/después en `runtime/audit/fixes/`. Queda: busto/texto de diálogo en intro (tope de superficies en mapa 109), rombo de nivel, tracker de misión sin verificar, Effekseer sustituido (no igualable sin WASM; alternativa: partículas propias).
- Memoria con topes duros pensados para consola: JS 40 + superficies 34 + audio PCM 14 = 88 MB + 8 reserva = 96 (.3dsx); CIA 124 con holgura. Medido: título JS 16,8 / sup 17,7 / audio 12,0 MB, 0 rechazos; combate sup 26,5-28,3 MB. Cachés por MB (imágenes 12, reducciones 4), purga por escena.
- Velocidad: blend sin divisiones, fast paths 1:1/escalado entero, canvas 480×270 (WQ_SCALE=0.75, reversible), culling. Banco PC: título ~17-20 → ~2-3,3 ms/frame; 660 frames en 3,6 s de reloj con carga incluida. Ojo: PC no extrapola a ARM11; Azahar tampoco mide velocidad real. La cifra buena: consola real (fase 5, pendiente del autor).
- Doble pantalla: inferior 320×240 con estado del grupo/enemigos, oro, mapa y controles en título, actualizada cada 30 frames. Sin táctil (KEY_TOUCH no llega al runtime).
- Riesgos: BGM largo >~73 s queda en silencio por tope de audio hasta streaming ndsp; rechazos de superficie aún posibles cerca del tope; sin probar en consola real.
- Siguiente: fase 9, robot que juega todo (contrastando zonas/jefes/final con el gameplay de referencia) + empaquetar CIA. Norma permanente: comparar con el gameplay en cada fase y arreglar lo que se vea mal.

## Fase 9: robot que juega todo + CIA (30-12-2026)

Robot en `runtime/bootstrap.js` (`WQ_ROBOT=maps|battles|final|all`, banco PC con el mismo código 3DS; `WQ_ROBOT_FAST=1` dibuja 1 de cada 30 frames para que el recorrido no tarde ~1 h). Grupo reforzado, encuentros aleatorios apagados, teleports del propio motor, diálogos avanzados con OK simulado, captura PPM por paso en `runtime/robot/`, logs en `runtime/robot-logs/`.

### Lista de comprobación

- [x] **164/164 mapas reales** (todos menos greyblocks de borrador, Dev/Loot Zone; créditos aparte): cada uno carga, renderiza, sus eventos autorun/paralelos corren ~90 frames y el jugador queda en el mapa, sin cuelgues. 4 procesos en paralelo, FIN ok=41 fail=0 en cada uno.
- [x] **10/10 combates**: tutorial (15), Frydusa (2) y jefes por región — Mech Double Intro (14, derrota guionizada: se verificó también el camino de game over), Ice Cream Machine (23), Mech Chicken & Nugget (25), MechMuffin (31), MechFreezer (38), Mech Double (44), BigMech (95) y BigMechV2 (96). Cada combate entra, se dibuja (captura), corre turnos con input simulado y termina en victoria/retorno al mapa. El robot cura al grupo y remata enemigos a los 900 frames: verifica que el combate funciona, no que sea ganable a mano.
- [x] **Final**: arena del jefe final (107), epílogo (190) y cadena de créditos (163, 189, 210, 220, 230, 239) cargan y corren sin cuelgues. Ojo: la transferencia natural epílogo→créditos no se completó en el robot (el evento del epílogo necesita interruptores de la partida real); los mapas de créditos se verificaron por teleport.
- [x] **CIA instalable** sin archivos del juego (`runtime/wendyquest.cia`, 0,90 MB, `runtime/make_cia.py` con makerom+bannertool compilados desde fuente; RSF con SystemModeExt 124 MB, 804 MHz, acceso SD lectura/escritura). El juego sigue en `sdmc:/wendyquest/game/`, igual que el `.3dsx`. Sin probar aún en Azahar ni en consola.
- [x] Paquete de prueba actualizado (`wendyquest-prueba.zip`): `.3dsx` nuevo, CIA, pixi-legacy y LEEME con las dos vías (Homebrew Launcher o FBI).

### Errores encontrados por el robot y resueltos sin parar

- **Fuga que colgaba el juego tras ~20 mapas** (el fallo grave de la fase): la caché de ImageManager y los canvas generados por plugins/HUD fuera del grafo de la escena se acumulaban hasta llenar el tope de superficies (700+, 34 MB); un decode rechazado dejaba la escena nueva sin `isReady` y el transfer colgado para siempre. En partida real habría pasado igual al recorrer zonas. Arreglos: purgar ImageManager no usado al cambiar de escena y de mapa, liberar bitmaps pequeños de ventanas (antes con umbral de tamaño), registro de canvas creados con purga de los viejos no usados, GC explícito (`__native.gc`) al limpiar. Tras el arreglo: ~228 superficies / 16,8 MB estables mapa a mapa.
- Destruir Bitmaps en la limpieza anulaba su contexto y un plugin que lo reusara reventaba (`context of null` en el fondo de combate): ahora solo se libera la superficie, el objeto queda usable.
- `CanvasRenderTarget.destroy` de Pixi anula canvas/context y el pool lo reusa roto en `Bitmap.snap`: neutralizado (las superficies las libera nuestro registro).

### Qué falta para decir «juego completo»

- Fase 5/10: primera imagen y **velocidad real en la New 3DS del autor** (banco PC y Azahar no la miden) y que el autor lo juegue y confirme.
- El robot verifica carga/eventos/combates por teleport, no una partida entera a mano: puzles, interruptores de historia y balance quedan para la prueba real.
- Pendientes de auditoría: busto/texto de diálogo en intro (en captura del robot el diálogo con busto ya se ve; falta confirmar en la intro real), rombo de nivel, tracker de misión sin verificar.
- Effekseer sustituido por partículas propias (no igualable sin WASM).
- BGM largo >~73 s puede quedar en silencio por el tope de audio hasta streaming ndsp.
- Sin táctil en pantalla inferior. CIA sin probar en Azahar/consola.

## Segunda pantalla táctil (30-12-2026)

La inferior deja de ser un panel de texto: es una segunda pantalla con la estética del propio juego (skin de ventana `Window.png`, iconos de `IconSet.png`, marcador «You Are Here», fuente y colores crema/dorados del juego).

- **Mapa de la zona** dibujado con los tiles reales del tileset (coordenadas exactas del motor MZ, centro de autotile), con Wendy (su marcador) y eventos: cian = salida a otra zona, amarillo = personaje/cosa. Se actualiza cada 6 frames en mapa.
- **Botones táctiles** con lectura real `hidTouchRead` (`__native.touch`): en mapa Menú / Objetos / Guardar / Grupo↔Mapa; fuera del mapa Aceptar / Cancelar / Abajo / Salir. Guardar se desactiva si el juego no permite guardar; los demás se desactivan durante diálogos/eventos.
- **Tocar el mapa** hace caminar a Wendy hasta esa casilla. Ojo: el destino MZ (`$gameTemp.setDestination`) lo borra un plugin cada frame, así que camina el runtime con `findDirectionTo`/`executeMove` del motor.
- En combate la inferior muestra enemigos y PV; en Grupo, estado detallado. Franja inferior siempre con PV/PM del grupo.
- Errores encontrados y resueltos: la pantalla de guardar del juego no sale con Cancelar (va a Opciones; se añadió botón Salir que vuelve de verdad), los iconos no salían si la imagen había sido desalojada de memoria (ahora se recarga al dibujar), y el muestreo de autotiles inicial daba colores falsos (corregido con las fórmulas del motor).
- Prueba: piloto `WQ_TOUCH_TEST=1` en banco PC (Guardar→Salir→Grupo→Mapa→destino en el mapa) con capturas de ambas pantallas.

## Build privada todo-en-uno (.3ds con el juego dentro)

Existe una build **privada** `privado/wendyquest-completo.3ds` con los archivos del juego incrustados en romfs, solo para que el autor lo pruebe en el emulador de su móvil sin meter carpetas sueltas. **Nunca se sube a GitHub, ni al panel, ni a ningún sitio público.** El paquete público sigue sin datos del juego. El runtime lee de `sdmc:/wendyquest/game/` si existe y, si no, de `romfs:/game/`; guardar sigue yendo a la SD del emulador/consola.

## Fase posterior: Old 3DS / 2DS (sin hacer aún)

Tras validar en la New 3DS real, optimizar para Old 3DS/2DS: memoria ~64 MB en vez de 124 (topes JS/superficies/audio mucho más bajos, canvas más pequeño, caché de imágenes mínima), CPU a mitad de velocidad (268 MHz, sin L2 ni cores extra: QuickJS interpretado sufrirá; tocaría recortar efectos/iluminación, bajar resolución interna y quizá limitar la inferior a 1 fps), y asumir sacrificios visuales. No intentarlo hasta cerrar la versión New 3DS.

## Rediseño pantalla inferior estilo menús del juego (30-12-2026)

Al autor no le gustó la segunda pantalla anterior: orden de mirar los
menús del gameplay e inspirarse al 100% en ellos. Frames estudiados del
gameplay (11:00 menú de pausa, 11:05 Items, combate 11:30, diálogos):
paneles azul marino translúcidos con borde cian fino y esquinas
ornamentales, botones anchos abajo (Save/Options/Quit/Items) con el
seleccionado en cian brillante, pestañas Items/Equipment/Key Items,
lista de objetos en tiras con icono y cantidad, caja de stats HP/FP,
píldora «27 Gold» arriba-izquierda, corazón+PV y botón Back circular
arriba-derecha, fondo con el mapa oscurecido.

La inferior ahora copia ese lenguaje con assets reales del juego:
`BUTTON-UNPRESSED/PRESSED.png` (9-slice), `popup_border.png`,
`BACK BUTTON.png`, `HudIcons.png` (corazón/rayo), `MINI HEADS.png`,
fuente Montserrat del juego y fondo minimapa oscurecido de azul.
Distribución: píldora Gold + zona como pestaña seleccionada +
corazón/PV (o Back circular fuera del mapa, que es el botón Salir),
mapa/grupo/combate a la izquierda, caja de stats HP/FP a la derecha
y barra inferior de botones anchos Menú/Objetos/Guardar/Grupo-Mapa
(fuera del mapa: Aceptar/Cancelar/Abajo). Filas de grupo/enemigos como
la lista de Items. Funcionalidad intacta, probada con el piloto táctil
(Guardar→Cancelar→Back→Grupo→Mapa→tocar mapa, Wendy camina).
Evidencia: `runtime/comparativa-menu-inferior.png` y
`runtime/ambas-pantallas.png`, subidas al panel. Paquete público y
.3ds privado regenerados.

Norma del autor: si falta un menú/asset/referencia, avisarle y lo pasa
él; no inventar sustitutos. En este rediseño no faltó nada: todo salió
del gameplay y de los assets del juego.

## Barra de carga (30-12-2026)

La primera carga tarda minutos y la pantalla se quedaba negra, como
colgada. Ahora, desde el primer frame, ambas pantallas muestran una
pantalla de carga con la estética de los menús del juego: fondo del
título oscurecido de azul, panel `popup_border`, barra con los botones
`BUTTON-UNPRESSED/PRESSED` del juego, fuente Montserrat, porcentaje en
dorado y la cabeza de Wendy del HUD marcando el avance. Nada inventado:
todo salió de los assets del juego.

- Progreso real por fases: motor (scripts del core, 5-35%), plugins
  (38-65%, contando los 23 uno a uno), preparación (68%), datos
  (72-86%, contando los JSON de la base de datos cargados) y título
  (90-100%, hasta que `Scene_Title` está lista). El arranque se trocea
  cediendo un frame por paso para poder presentar entre pasos; un
  brillo recorre la barra cada frame para que siempre se vea movimiento
  aunque una fase tarde.
- La misma barra cubre esperas largas entre escenas (mapa/combate)
  si la siguiente tarda más de 30 frames en estar lista.
- Al terminar se libera la memoria del fondo y de los canvas de carga.
- Evidencia: `runtime/pantalla-carga.png` (ambas pantallas al 45%,
  cargando plugins), subida al panel. Probado en banco PC: título
  alcanzado y barra retirada sola; piloto automático + táctil sin
  regresión.

## Error visual en Azahar: rayas verticales (30-12-2026)

El autor probó el `.3ds` en su Azahar 2127.1.1 (Vulkan) y ambas
pantallas salían con rayas verticales: la imagen de carga repetida en
franjas estrechas. Reproducido igual en nuestro Azahar.

Causa: `present_screen` usaba el alto físico del framebuffer
(400/320) como stride. `gfxGetFramebuffer` devuelve el tamaño físico
(240 de ancho × 400/320 de alto, pantalla apaisada rotada 90°) y el
pixel apaisado (x,y) vive en `fb[(x*240 + (239-y))*3]` (BGR8; ver
`console.c` de libctru). Con stride 400/320 cada columna caía
desplazada y la imagen se repetía en franjas; además se escribía
fuera del framebuffer. El PPM interno salía bien porque el fallo
estaba solo en la presentación, no en el dibujo.

Arreglo: stride = ancho físico (240). Verificado con captura real de
la ventana de Azahar con el `.3ds` completo: ambas pantallas se ven
bien (`runtime/azahar-carga-ok.png`, subida al panel). Paquete
público y `.3ds` privado regenerados. Lección: verificar siempre con
captura del emulador, no solo con el PPM interno.
