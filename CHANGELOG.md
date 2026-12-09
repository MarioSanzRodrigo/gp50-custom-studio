# Cambios

## 1.0.0 «Sunset Drive» · release estable · firmware Sunset Drive + editor 1.0 + app Android 1.0

Primera versión estable. El firmware `GP-50_V1.1.0_Dokken_SunsetDrive.bin` reúne todo lo de las versiones anteriores
(v14 publicada y v15–v17, que no se publicaron por separado) y añade escenas.

### Firmware «Sunset Drive» (Valeton GP-50, base oficial V1.1.0)

- **Escenas BASE / SC1 / SC2**, como en la Pocket Master:
  - el preset guardado es BASE; SC1 y SC2 solo guardan lo que cambias en ellas (volumen, bloques encendidos, modelos
    —también otra IR u otro NAM— y parámetros);
  - **mantén EXIT y pulsa SAVE** en la pantalla principal: FS1/FS2 pasan a ser SC1/SC2. El mismo combo vuelve a FS1/FS2;
  - el cambio de escena solo envía al DSP lo que cambia: sin recarga si son parámetros, y solo el bloque si cambia el modelo;
  - SAVE guarda BASE y las dos escenas en una sola escritura. Los presets sin escenas funcionan igual.
- **Escena activa a la vista:** SC1 en azul y SC2 en rojo, resaltada en los seis diseños custom. En Neon, FS1/FS2 y
  SC1/SC2 en letra grande.
- **Pulsadores al instante:** encender o apagar un efecto (o cambiar de escena) repinta solo la zona de la cadena y los
  pulsadores ~35 ms después, en vez del repintado completo a los 100 ms.
- **Sin microcortes con los diseños custom:** el repintado ya no coincide con la conmutación de bloques del DSP.
- **Batería con 10 ritmos** además del metrónomo: METRO 4/4, ROCK, HARD ROCK, POP, FUNK, SHUFFLE, METAL, BALLAD, DISCO y 6/8 BLUES.
- **Outrun:** el nombre del preset es un rótulo de neón rosa.
- **Desde la v14 (incluido):**
  - 7 diseños: Original, Studio, Amp Panel, Neon, Stack, Matrix y Outrun, cada uno con su Global Settings a juego (v15, v17);
  - cadena libre: DST y EQ en cualquier posición (v17);
  - EQ global en directo en Global Settings (v17);
  - tap tempo promediado con los 4 últimos toques (v16);
  - BPM como metrónomo de los ritmos y vista de cadena más fluida (v14.1, v14.2).

### Editor 1.0 (Windows) y app Android 1.0

- **Panel Escenas** (PC y móvil): interruptor FS1 · FS2 ⟷ SC1 · SC2, pestañas BASE · SC1 · SC2 con el número de cambios
  de cada una e «Igualar a BASE».
- **Colores de escena:** SC1 en azul y SC2 en rojo, también en el arco de los potes. Bajo cada control, solo las escenas
  con un valor distinto, con × para volver a BASE.
- **Cambio de escena casi instantáneo:** el editor prepara la escena y la pedalera solo confirma.
- **Sin microcortes por USB:** ya no lee el preset entero dos veces por segundo; solo un estado corto, y el preset cuando cambia.
- **Conexión estable a la vista:** las lecturas de fondo ya no ponen la cabecera en «Actividad MIDI» ni bloquean «Reconectar».
- **Cadena libre:** arrastra DST y EQ a cualquier posición (firmware v17 o posterior).
- **Diseños y vistas previas** de los 7 diseños; elegir un diseño no admitido ya no desconecta.

## 0.9.8 · editor 0.9.8 + app Android 0.9.8

El firmware no cambia: sigue siendo la v14.

- **Botón Guardar, sin autoguardado.** Antes, cada vez que soltabas un control el editor reescribía el preset entero en la memoria de la pedalera. Ahora:
  - el cambio va al preset activo con los comandos de edición de la GP-50, los mismos que usa Valeton Suite: se oye al momento y la pedalera marca el preset como editado, pero no toca la memoria;
  - **Guardar** (o Ctrl+S) escribe el preset completo con la escritura verificada de siempre;
  - **Descartar** vuelve al preset guardado;
  - al cambiar de preset, salir del editor o cerrar la ventana con cambios pendientes se pregunta: Guardar / Descartar / Cancelar;
  - cada cambio se comprueba leyendo el preset activo; si la pedalera no lo aplica, la escucha en directo se desactiva para la sesión y no se guarda nada hasta que pulses Guardar.
- **Idioma español o inglés:** selector ES / EN en la barra superior y en «Más» (móvil). Se recuerda la elección.
- **Panel del firmware:**
  - pestañas «Sonido» (EQ global y colas, se abre por defecto) y «Apariencia» (tema, diseño, carga, LEDs, arranque, atenuación y carga del DSP);
  - cada bloque se pliega y despliega, y plegado muestra su valor actual.
- **Cadena completa en pantalla:** cuando los 10 bloques no caben en una fila se muestran en dos filas de cinco, en orden de señal (móvil y escritorio). Arrastrar para ordenar funciona en las dos filas.
- **App Android:** botones y controles de al menos 44 px, Guardar el primero, foco visible y la cadena dentro de su tarjeta.
- **Tests:** 35 pruebas, entre ellas 200 ediciones aleatorias reproducidas exactamente por un simulador de la pedalera y la comprobación de que la edición en directo nunca envía comandos que guarden.

## 0.9.7 · editor 0.9.6 + app Android 0.9.7

El firmware no cambia: sigue siendo la v14.

- **Funciones acumulativas:** con el firmware v14 (o cualquier versión posterior) vuelve a funcionar todo lo de v10–v13 en el panel «Firmware Dokken»:
  - EQ global (perfiles y Custom de 4 bandas) y colas de delay/reverb;
  - carga del DSP;
  - diseños de pantalla y animación de carga.
- **Causa:** el refresco de la carga del DSP (cada 2 s) ponía el panel en «Comprobando…» y bloqueaba los controles mientras leía. Por Bluetooth eso era casi todo el tiempo, y las secciones aparecían como «Requiere firmware v11». Ahora el refresco es silencioso, no bloquea nada y una respuesta perdida no cambia el firmware detectado.
- **Avisos de versión:** «Requiere firmware vN o posterior» muestra la versión real de cada sección (v11 EQ y colas, v12 diseños, v13 animación de carga) y solo aparece si la pedalera tiene de verdad un firmware anterior.
- **App Android:** margen de 4 s para leer el firmware custom por Bluetooth.
- **Tests:** nuevas pruebas de que v14 y versiones posteriores conservan todas las funciones anteriores, y de que el refresco lento no bloquea el panel.

## 0.9.6 · GP-50 Custom Firmware v14 + app Android

### Firmware v14 (Valeton GP-50, base oficial V1.1.0)

- **FX Carousel en la vista de cadena (PARA):**
  - ilustraciones animadas para cada bloque: NR, PRE, DST, AMP, CAB, EQ, MOD, DLY, RVB, N→S y EXP;
  - carrusel al girar PARA, con brillo del color del efecto y mapa de la cadena;
  - carga del DSP en la cabecera;
  - el panel de parámetros de abajo se oscurece para encajar con el carrusel.
- **Global Settings con el estilo del diseño elegido:**
  - Studio: tarjetas;
  - Vintage Amp: tolex, placas crema y display ámbar;
  - Neon: synthwave;
  - Pro: lista.
  - En Appearance, Global EQ y Layouts, cada ajuste aparece junto a su control: P, L, M o R.
- **Cuándo se activa:** con cualquier diseño distinto de Original. Con Original, todo es como en la v13.1.

### GP50 Custom Studio para Android 0.9.6 (nuevo)

- **Qué es:** el editor en el móvil, conectado a la GP-50 por **Bluetooth LE**.
- **Conexión:**
  - la app habla con la característica BLE-MIDI de la pedalera directamente, con un paquete por mensaje, tal como lo exige su firmware;
  - las respuestas por Bluetooth, que llegan en tramas de 100 bytes, se convierten a las tramas de 19 bytes de USB;
  - solo muestra «conectada» cuando la pedalera ya ha respondido.
- **Interfaz para el móvil:**
  - tarjeta de conexión compacta;
  - barra fija para cambiar de preset;
  - cadena de pedales que cabe en la pantalla;
  - 4 mandos por fila;
  - pestañas Presets, Editor, Firmware y Más.
- **Diagnóstico Bluetooth:** se puede copiar o compartir.
- **Requisitos:** Android 8 o superior con Bluetooth LE.

### Editor de escritorio

- Sigue siendo la 0.9.5, ya compatible con el firmware v14 (release v0.9.5).
## 0.9.5 · editor + GP-50 Custom Firmware v13.1

### Firmware v13.1 (Valeton GP-50, base oficial V1.1.0)
- **Animación de carga guardada:** la elegida se mantiene al apagar con el USB conectado (en v13 siempre salía Classic).
- **7 animaciones de carga (v13):** Classic, Liquid, Ring, VU, Synth, Logo y Spectrum, con «Custom FW by Dokken», nivel real de la batería y FULL al terminar. Knob R en la casilla Layouts.
- **5 diseños de la pantalla principal (v12–v12.1):** Original, Studio, Vintage Amp, Neon y Pro. Nueva casilla **Layouts** en la 4.ª página de Global Settings (pulsar PARA).
- **BYE BYE al apagar (v11.2):** animación de despedida.
- **EQ global más robusta (v11.2):** sin chasquidos ocasionales con la EQ activada.
- Arranque seguro (A + B al encender): también vuelve al diseño Original y a la animación de carga Classic.
- Incluye todo lo anterior: NAM + CAB a la vez, VOL del CAB hasta +12 dB, EQ global, colas de delay y reverb, medidor de DSP, 12 temas, 15 modos de LED, 3 animaciones de arranque, atenuación automática y enlace con el editor.

### Editor 0.9.5
- Detección fiable del firmware v12/v13: el editor reensambla las respuestas que la pedalera envía en varias tramas (0.9.5).
- Sección **Animación de carga** con vista previa animada (0.9.4).
- Sección **Diseño de la pantalla principal** con vistas previas generadas con el mismo modelo que el pedal (0.9.3).

## 0.9.2 · editor + GP-50 Custom Firmware v11.1

### Firmware v11.1 (Valeton GP-50, base oficial V1.1.0)
- **Global EQ en el pedal:** nueva casilla en una cuarta página de Global Settings. PARA o knob L cambian el perfil y el knob R activa o desactiva las colas.
- **Appearance más legible:** 4 líneas, cada una con su control (`[P]` `[L]` `[M]` `[R]`).
- **EQ global (v11):** 4 bandas al final de la cadena (graves 120 Hz, medios 650 Hz, agudos 2,2 kHz, presencia 4,5 kHz). Off, Custom (±12 dB en pasos de 2 dB) y 15 perfiles: Rock, Hard Rock, Classic Rock, Clean, Blues, Jazz, Funk, Country, Heavy Metal, Metalcore, Djent, Doom/Stoner, Ambient, Live/FRFR y Headphones.
- **Colas de delay y reverb (v11):** si el preset nuevo usa el mismo modelo de DLY o RVB, la cola sigue sonando.
- **Medidor de DSP (v10–v11):** recuadro propio junto al nombre del preset, con colores según la carga.
- Arranque seguro (A + B al encender): también desactiva la EQ y las colas.
- Incluye todo lo anterior: NAM + CAB a la vez, VOL del CAB hasta +12 dB, 12 temas, 15 modos de LED, 3 animaciones de arranque, atenuación automática y enlace con el editor.

### Editor 0.9.2
- Panel del firmware: sección **EQ global** con la curva real de cada perfil y editor Custom.
- Sección **Colas de delay y reverb**.
- Carga del DSP en vivo y opción de ocultar el medidor del pedal (0.9.1).
- Panel del firmware con temas, LEDs, animación de arranque y atenuación (0.9.0).

## 0.8.1
- Primera versión publicada del editor (Windows 11 x64).

