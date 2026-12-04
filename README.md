# APC Mini Control

Aplicación portable para Windows que convierte el **Akai APC Mini MK2** en una superficie de control personalizable para MIDI, audio, Windows y VoiceMeeter. Incluye una interfaz oscura de estilo cyberpunk, perfiles y controles en español e inglés.

![Vista animada de APC Mini Control](apc-mini-control-demo.gif)

> El GIF es una presentación visual de la interfaz. Los cambios de luz son ilustrativos y no representan una sesión MIDI en directo.

## Funciones

### Superficie y asignaciones MIDI

- Muestra los 64 pads RGB, 9 faders, los botones T1–T8, las 8 escenas y Shift.
- Detecta y reconecta el APC Mini MK2 al conectar o desconectar el USB.
- Permite asignar funciones por separado a pads, faders y botones, y guardar varios perfiles.
- Mantiene en pantalla la misma orientación que los pads físicos del controlador.

### Acciones

- Teclas rápidas, interruptores de tecla, clics de ratón, macros y controles multimedia.
- Abrir aplicaciones o URL y escribir texto.
- Controlar el volumen de salidas de Windows y de canales o buses de VoiceMeeter.
- Ajustar con los faders el limitador de ganancia de los canales de entrada de VoiceMeeter.
- Silenciar o activar un micrófono seleccionado. Los LED de los pads muestran verde cuando está activo y rojo cuando está silenciado.

### Audio por pad

- Reproduce archivos MP3 y WAV con un reproductor integrado.
- Cada pad puede detener el audio anterior, reproducirse simultáneamente o pausar la pista actual y reanudarla al terminar.
- Un control global permite respetar el modo de cada pad o forzar la reproducción exclusiva.
- Recuerda la salida de audio elegida para el reproductor, incluida una salida virtual de VoiceMeeter o VB-CABLE.
- Incluye controles para probar y detener el audio. VLC debe estar instalado para proporcionar libVLC y los códecs.

### LED, perfiles y opciones

- Control global de encendido, brillo, velocidad y efectos RGB. Los efectos conservan el color asignado a cada pad.
- Los LED de T1–T8 reflejan la asignación y, en funciones de mute, el estado del canal.
- Guarda perfiles y configuración, incluida la salida del reproductor de audio.
- Opción para iniciar con Windows y para minimizar al área de notificación junto al reloj.
- Interfaz en español e inglés.
- Comprobación de actualizaciones desde la aplicación. El repositorio es público, así que el actualizador consulta las Releases sin token. Cuando aparezca una versión nueva, la aplicación puede descargar el ZIP publicado en esa Release.

## VoiceMeeter Banana y VB-CABLE

La herramienta funciona especialmente bien junto con **VoiceMeeter Banana** para enrutar audio de aplicaciones, controlar niveles y mute desde el APC Mini, y dirigir el reproductor integrado a un canal virtual.

- [Descargar VoiceMeeter Banana desde VB-Audio](https://vb-audio.com/Voicemeeter/banana.htm)
- [Descargar VB-CABLE Virtual Audio Device desde VB-Audio](https://vb-audio.com/Cable/)

VB-CABLE crea una entrada y una salida de audio virtuales que se pueden seleccionar como dispositivo de una aplicación y conectar a VoiceMeeter.

![VoiceMeeter Banana](voicemeeter-banana.png)

![Akai APC Mini MK2](apc-mini-mk2-transparent.png)

## Compatibilidad y límites

- Diseñada para Windows 10 y Windows 11 con el Akai APC Mini MK2.
- El audio integrado requiere VLC y libVLC instalados en Windows.
- La comunicación con VoiceMeeter requiere una instalación local de VoiceMeeter y su interfaz remota. Los parámetros disponibles dependen de la edición instalada.
- Los pads usan mensajes SysEx RGB. Los botones periféricos solo permiten controlar su LED de un color; Shift no expone un LED controlable.
- La acción de limitador está disponible en canales de entrada. VoiceMeeter no expone un parámetro equivalente para los buses.

## Protocolo MIDI

El mapa sigue el [protocolo de comunicaciones APC Mini MK2 v1.0 de Akai](https://cdn.inmusicbrands.com/akai/attachments/APC%20mini%20mk2%20-%20Communication%20Protocol%20-%20v1.0.pdf): pads 0–63; faders CC `0x30`–`0x38`; T1–T8 `0x64`–`0x6B`; botones Scene `0x70`–`0x77`; Shift `0x7A`.

## Aviso de Windows

### El ejecutable de prueba carece de firma Authenticode. Microsoft Defender SmartScreen puede mostrar un aviso de aplicación desconocida al abrir un EXE descargado.

[Cómo funciona SmartScreen](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen/reputation)
