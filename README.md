# GP-50 Custom Firmware by Dokken · GP50 Custom Studio

Firmware custom, editor de escritorio y app Android para **Valeton GP-50**, por [Dokken](https://guitarristas.info/usuarios/dokken7789).

**[Web, wiki y descargas](https://gp50-custom-studio.pages.dev/)** · [Release v1.0.0 «Sunset Drive»](https://github.com/MarioSanzRodrigo/gp50-custom-studio/releases/tag/v1.0.0)

| | Versión | Descarga |
|---|---|---|
| GP-50 Custom Firmware | «Sunset Drive» · release estable (base oficial V1.1.0) | [GP-50_V1.1.0_Dokken_SunsetDrive.bin](https://github.com/MarioSanzRodrigo/gp50-custom-studio/releases/download/v1.0.0/GP-50_V1.1.0_Dokken_SunsetDrive.bin) |
| GP50 Custom Studio para Android | 1.0.0 · Android 8+ · Bluetooth | [APK](https://github.com/MarioSanzRodrigo/gp50-custom-studio/releases/download/v1.0.0/GP50-Custom-Studio-1.0.0-SunsetDrive-Android.apk) · [Fuentes](https://github.com/MarioSanzRodrigo/gp50-custom-studio/releases/download/v1.0.0/GP50-Custom-Studio-1.0.0-SunsetDrive-Sources.zip) |
| GP50 Custom Studio Editor | 1.0.0 · Windows 11 x64 | [Instalador](https://github.com/MarioSanzRodrigo/gp50-custom-studio/releases/download/v1.0.0/GP50-Custom-Studio-1.0.0-SunsetDrive-Setup.exe) |

## Novedades 1.0 «Sunset Drive» (release estable)

- **Escenas BASE · SC1 · SC2**, como en la Pocket Master: cada escena con su volumen, bloques, modelos (también otra IR u otro NAM) y parámetros. Mantén EXIT y pulsa SAVE y FS1/FS2 pasan a ser SC1/SC2. Sin cortes al cambiar solo parámetros.
- **Escena activa a la vista:** SC1 en azul y SC2 en rojo en todos los diseños; en Neon, rótulos grandes.
- **Pulsadores al instante** y **sin microcortes** con los diseños custom.
- **Batería con 10 ritmos** además del metrónomo.
- **Editor y app 1.0:** panel de escenas, potes en azul o rojo según la escena, cambio de escena casi instantáneo, sin microcortes por USB y conexión estable.

## Firmware

- **Escenas BASE · SC1 · SC2** con el combo EXIT + SAVE (1.0).
- **7 diseños** de la pantalla principal: Original, Studio, Amp Panel, Neon, Stack, Matrix y Outrun, con Global Settings a juego.
- **Cadena libre:** DST y EQ en cualquier posición.
- **NAM + CAB a la vez**, con VOL del CAB hasta +12 dB.
- **EQ global** de 4 bandas para todos los presets: Off, Custom y 15 perfiles por estilo. Se oye al momento desde Global Settings.
- **Colas** de delay y reverb entre presets.
- **Medidor de carga del DSP** y **FX Carousel** en la vista de cadena (PARA).
- **Tap tempo** promediado, BPM como metrónomo y **batería con 10 ritmos**.
- **7 animaciones de carga** con la pedalera apagada y el USB conectado, y **BYE BYE** al apagar.
- **12 temas** de pantalla, **15 modos** de LED, **3 animaciones** de arranque y **atenuación** automática.
- **Compatibilidad hacia atrás:** cada versión del firmware conserva todo lo anterior; el editor y la app activan cada función según la versión mínima que la introdujo.
- **Seguridad:** arranque seguro con A + B al encender, y vuelta al firmware oficial con el actualizador de Valeton.

Instrucciones y notas en `FIRMWARE-SunsetDrive.md`, dentro de la release. Guías con capturas en la [wiki](https://gp50-custom-studio.pages.dev/wiki.html).

## App Android

Es el mismo editor en el móvil y se conecta a la GP-50 por **Bluetooth**, sin cables.

- **Funciones:**
  - presets y cadena visual;
  - edición en vivo con botón Guardar;
  - escenas BASE · SC1 · SC2;
  - copias;
  - el panel completo del firmware custom.
- **Interfaz para el móvil:**
  - pestañas Presets, Editor, Firmware y Más, en español o inglés;
  - barra fija para cambiar de preset;
  - 4 mandos por fila.

Para instalarla, descarga el APK en el móvil y permite «Instalar apps desconocidas». Cierra Valeton Suite antes de conectar: la pedalera solo acepta una conexión Bluetooth de datos a la vez.

## Editor de escritorio

- **Funciones:**
  - presets y cadena visual;
  - afinador y nivel USB;
  - NAMs e IRs;
  - copias con SHA-256;
  - TONE3000 integrado.
- **Panel del firmware custom:**
  - escenas BASE · SC1 · SC2;
  - temas, diseños de pantalla y animaciones de carga;
  - LEDs, arranque y atenuación;
  - carga del DSP;
  - EQ global y colas.

Cierra Valeton Suite y otros editores antes de conectar. El instalador no lleva firma digital comercial.

## Repositorio

- **Documentación:** este repositorio solo la contiene.
- **Código:** el código completo va en `Sources.zip`, dentro de cada release. Incluye el editor y, desde la 0.9.6, la app Android. El «Source code» automático de GitHub solo contiene este árbol de documentación.
- **Licencias:**
  - el editor y la app están bajo GPL-3.0-only, con componentes MIT y los avisos de Electron/Chromium conservados;
  - el firmware es una modificación del firmware oficial de Valeton, cuyos derechos pertenecen a Valeton.

Proyecto independiente, sin vinculación oficial con Valeton. Sin garantía: lo instalas bajo tu responsabilidad.
