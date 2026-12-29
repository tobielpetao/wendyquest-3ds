# WendyQuest en New Nintendo 3DS


Proyecto fan para portar **WendyQuest: Legend of the Four Corner Stones** (RPG Maker, gratis en Steam) a la **New Nintendo 3DS**, para jugarlo en la consola con tu propia copia del juego.

## Qué es esto

WendyQuest es un juego de RPG Maker MV/MZ: por dentro es HTML5 y JavaScript (PixiJS) envuelto en NW.js. No hay navegador en la 3DS, así que el port consiste en construir un «navegador falso» nativo:

- **QuickJS** como motor JavaScript (sin JIT, apto para consola).
- Una capa en C que imita las APIs del navegador que el juego usa (canvas, PixiJS, Web Audio, teclado/mando, guardado).
- **citro2d/citro3d** (devkitPro) para dibujar en las dos pantallas.
- Audio con ndsp de libctru.

El método de trabajo sigue el enfoque de [bars-bass/new3ds-port-factory](https://github.com/bars-bass/new3ds-port-factory): etapas con pruebas, emulador Azahar sin ventana, capturas revisadas, un robot que juega el juego entero antes de entregar, y primer frame en consola real lo antes posible. Su traductor x86→C no aplica aquí porque el juego ya es JavaScript.

## Uso de IA

Este proyecto se desarrolla con ayuda de IA, de forma abierta:

- **Muse** (agente de IA de Meta) investiga, escribe el código del runtime, compila, prueba en emulador y documenta cada etapa.
- Un humano (el autor) decide, prueba en la consola real y aprueba cada entrega.
- Nada se da por bueno solo porque la IA lo diga: cada etapa tiene una prueba comprobable (captura, log, robot sin cuelgues) y «funciona en emulador» no se vende como «funciona en consola».

## Herramientas

- [devkitPro](https://devkitpro.org/) — libctru, citro2d, citro3d, picasso, 3dstools, reglas y crt0 de devkitARM, newlib con los parches de devkitPro. Nota: en la máquina de desarrollo, devkitpro.org devolvía 403, así que el compilador ARM es el de Ubuntu (gcc-arm-none-eabi 13.2) y el resto se compiló desde los repos oficiales de GitHub de devkitPro.
- [QuickJS](https://github.com/bellard/quickjs) — motor JavaScript.
- [Azahar](https://azahar-emu.org/) — emulador de 3DS para pruebas.
- Referencia de método: [new3ds-port-factory](https://github.com/bars-bass/new3ds-port-factory) y su skill `port-3ds`.
- Referencia de runtime RPG Maker sin navegador: [quixjs](https://github.com/lowlevel-1989/quixjs) (consolas Linux; no 3DS).

## Estado

Fase 4 en curso (29 de diciembre de 2026):

- Juego inspeccionado: **RPG Maker MZ v1.8.0**, 640×360, archivos sin cifrar, 23 plugins. El riesgo técnico principal es Effekseer (efectos) en WebAssembly.
- Cadena de compilación funcionando: un homebrew mínimo de prueba compila a `.3dsx` y corre en el emulador Azahar (escribe un archivo en la SD virtual y no se cuelga).
- **QuickJS ya corre en la 3DS emulada**: un homebrew de prueba ejecuta JavaScript (funciones, clases, JSON, Map, regex…) y deja el resultado en un archivo de la SD virtual, con benchmarks. También incluye la semilla del «navegador falso» (window, document, localStorage, timers).
- **Navegador falso funcionando**: el juego arranca entero (core MZ + los 23 plugins) sobre QuickJS con un canvas 2D por software y PixiJS en modo canvas. En el banco de pruebas de PC ya se ve la **pantalla de título completa**; en el emulador Azahar el mismo programa arranca y llega a la pantalla de logos, de momento muy lento. El siguiente paso es ver el título en el emulador y después en la consola real.

El plan por fases, con riesgos, está en `PLAN.md`.

Sin promesas: el riesgo principal es el rendimiento. QuickJS sin JIT en el ARM11 de la New 3DS puede no dar para que el juego sea jugable, y la memoria (124 MB en CIA) es mucho menor que los 2 GB que el juego pide en PC.

## Legal

- Proyecto fan, sin afiliación con Nintendo, Wendy's ni 81monkeys.
- **Este repo no contiene archivos del juego**: ni código, ni gráficos, ni música, ni datos. Solo el runtime y la documentación escritos para el proyecto.
- Para usarlo necesitas tu propia copia legal de WendyQuest (es gratis en Steam).
- No se rompe ninguna protección. Uso personal.

## Actualizaciones y versiones

Aquí se irán subiendo las actualizaciones del proyecto y las versiones del runtime a medida que avancen las fases del plan. Las builds nunca incluirán archivos del juego.
