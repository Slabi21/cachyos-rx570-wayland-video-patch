# AMDGPU reset en RX 570 con Wayland: aislamiento de vídeo Qt/FFmpeg

Informe técnico breve y reproducible sobre un reset de una AMD Radeon RX 570
durante la reproducción de un fondo MP4 en Ryogami, y sobre el workaround
aplicado para comparar decodificación por software y por hardware.

Este repositorio comparte la investigación, la evidencia resumida y un parche
experimental para que otras personas puedan revisar, reproducir y mejorar el
aislamiento del problema.

**Estado: beta.** El parche está en fase beta y todavía no constituye una
solución definitiva ni una corrección upstream.

## Advertencia de uso

El parche se proporciona sin garantías y bajo responsabilidad de quien lo
aplique. El autor no se hace responsable por pérdida de datos, inestabilidad,
fallos gráficos, daños de hardware, interrupciones de sesión o cualquier otro
perjuicio que pudiera producir su uso. Revisá el contenido y mantené disponible
el rollback antes de aplicarlo.

## Resumen

En CachyOS rolling, con kernel `6.18.68-1-cachyos-lts`, Mesa `26.3.3`,
Hyprland/Wayland y una AMD Radeon RX 570 Polaris10, un fondo MP4 reproducido
por `ryogami-live` produjo un timeout real del ring `comp_1.0.1`. AMDGPU
realizó un reset BACO, reportó pérdida de VRAM y el dispositivo quedó
temporalmente wedged antes de recuperarse mediante reset. Después fallaron
`ryogami-live` y Hyprland/Aquamarine.

La evidencia prioriza una interacción entre la ruta de vídeo acelerado
Qt/FFmpeg/VA-API, `radeonsi`, DMA-BUF/fences y la presentación DRM/KMS. No
demuestra todavía si el defecto último está en Ryogami/FFmpeg, Mesa/VA-API,
DMA-BUF/fences o AMDGPU/kernel.

El workaround desactiva únicamente la decodificación de vídeo por hardware de
Qt Multimedia. Conserva la aceleración 3D, Wayland, la selección de la RX 570
y la resolución de los monitores.

## Contexto

- Sistema: CachyOS rolling.
- Kernel: `6.18.68-1-cachyos-lts`.
- Mesa: `26.3.3`.
- GPU afectada: AMD Radeon RX 570 Polaris10, PCI `01:00.0`, `renderD128`, 8 GiB.
- iGPU presente: AMD Renoir, PCI `05:00.0`, `renderD129`.
- Sesión: Wayland con Hyprland; Ryogami y Quickshell.
- Selección de GPU conservada durante las pruebas:
  `AQ_DRM_DEVICES=/dev/dri/ryoku-gpu-0000-01-00-0`.

## Portabilidad y alcance

El workaround no es exclusivo de CachyOS, pero tampoco es universal ni debe
aplicarse sin adaptar el entorno. La variable principal puede funcionar en
otras distribuciones cuando se cumplen estas condiciones:

- la aplicación usa Qt Multimedia 6;
- Qt Multimedia usa el backend FFmpeg;
- la versión de Qt respeta `QT_FFMPEG_DECODING_HW_DEVICE_TYPES`.

La ubicación `~/.config/environment.d/` depende de cómo la sesión gráfica
cargue variables de entorno. En otra distribución puede ser necesario usar el
mecanismo equivalente del gestor de sesión, un lanzador de aplicaciones o la
configuración del compositor.

`AQ_DRM_DEVICES=/dev/dri/ryoku-gpu-0000-01-00-0` tampoco es un valor universal:
solo debe conservarse si ese dispositivo existe y corresponde a la GPU que se
quiere seleccionar. En otros equipos hay que identificar el render node y el
mecanismo de selección de GPU correspondiente; no se debe copiar a ciegas.

El workaround no afecta automáticamente a aplicaciones que usen GStreamer,
Chromium, Firefox, mpv u otros backends de vídeo. Desactivar la decodificación
por hardware puede aumentar el uso de CPU, el consumo de energía y la carga
térmica. La aceleración 3D del compositor no se desactiva por este cambio.

## Cronología del incidente principal

Todos los horarios son locales.

- **29/12 23:39:02** — Quickshell terminó con `SIGSEGV` en
  `QQuickLoader::setSourceUrlHelper()`/`setSource()`. Se clasifica como un
  incidente QtQuick/QML separado.
- **23:40:50–23:40:58** — Se observaron 100 fences pendientes de forma
  sostenida. La RX 570 utilizaba aproximadamente 1,04 GiB de 8 GiB y llegó a
  60–61 °C; no hay indicios de saturación de VRAM.
- **23:41:00** — AMDGPU informó timeout de `comp_1.0.1`, con `ryogami-live`
  como proceso señalado, seguido de inicio de reset y reset BACO.
- **23:41:01** — Aparecieron `VRAM is lost due to GPU reset`,
  `device wedged, but recovered through reset` y un VM fault posterior.
- **23:41:01–23:41:02** — `ryogami-live` terminó dentro de
  `radeonsi_drv_video.so`; Hyprland terminó después en su ruta de renderizado
  y Aquamarine.
- **23:41:02** — Se registró `atomic remove_fb failed with -22` y la sesión
  gráfica terminó.

## Hipótesis de trabajo

```text
ryogami-live / Qt Multimedia / FFmpeg / VA-API / radeonsi
        -> DMA-BUF y fences de presentación DRM/KMS
        -> trabajo bloqueado en ring comp_1.0.1
        -> reset BACO y pérdida de VRAM
        -> recursos gráficos inválidos y VM fault posterior
        -> caída de Ryogami y después Hyprland/Aquamarine
```

La hipótesis es una prioridad de aislamiento, no una atribución definitiva.
El proceso señalado y el coredump de Ryogami apuntan a la ruta de vídeo, pero
un coredump de aplicación no prueba por sí solo un bug del kernel o de Mesa.

## Workaround aplicado

Archivo de sesión:

```text
~/.config/environment.d/92-rx570-wayland-video-safe.conf
```

Contenido:

```ini
# Desactiva los backends de decodificación de vídeo por hardware de Qt FFmpeg.
# La aceleración 3D y la selección de la RX 570 no se modifican.
QT_FFMPEG_DECODING_HW_DEVICE_TYPES=,
```

La variable afecta a Qt Multimedia con backend FFmpeg; no es una política
universal para Firefox, Chromium, mpv, GStreamer u otras aplicaciones con
backends de vídeo diferentes.

Rollback: eliminar únicamente ese archivo y reiniciar la sesión gráfica para
que las aplicaciones vuelvan a heredar el entorno anterior.

## Comparación pre/post (A/B operacional)

### A — Condición original

- Fondo MP4 activo en Ryogami.
- Decodificación de vídeo acelerada disponible.
- Se reprodujo el timeout `comp_1.0.1`, reset BACO, pérdida de VRAM,
  `device wedged`, faults posteriores y caída de la sesión.

### B — Workaround

- Se mantuvieron Wayland, Hyprland, la RX 570 seleccionada y los monitores.
- Ryogami heredó `QT_FFMPEG_DECODING_HW_DEVICE_TYPES=`.
- El fondo `motionbgs-5178.mp4` permaneció activo durante aproximadamente
  120 segundos.
- No aparecieron GPU faults, ring timeouts, BACO, pérdida de VRAM, coredumps
  gráficos nuevos ni pérdida visible de señal.
- Las salidas permanecieron sin cambios: HDMI-A-1 a 1920×1080@60 Hz y DP-3 a
  1920×1080.

Esta comparación es evidencia de mitigación, no una prueba estadística ni una
demostración de causalidad. La duración fue corta y aún falta repetirla varias
veces con un protocolo controlado.

## Suspensión/reanudación y Quickshell: incidente separado

Se realizaron dos suspensiones:

- 11:06:16–11:06:57.
- 11:13:14–11:20:10.

En ambas se observó únicamente el `PCI CONFIG reset` normal de suspensión; no
hubo GPU fault, ring timeout, BACO ni pérdida de VRAM. Un monitor AMDGPU/DRM
privilegiado tampoco registró errores de AMDGPU/DRM durante la segunda.

Quickshell sí tuvo crashes posteriores al resume en
`QQuickLoader::setSourceUrlHelper()`, acompañados por avisos QML de contexto
inválido. El informe menciona ambas GPU, pero eso no demuestra que el crash
sea un reset de la RX 570. Este problema debe investigarse como una cuestión
independiente de QtQuick/QML y no mezclarse con el crash de `comp_1.0.1`.

## Limitaciones

- No se ha aislado aún si la causa última está en Ryogami/FFmpeg,
  Mesa/VA-API, importación DMA-BUF/fences o AMDGPU/kernel.
- La prueba post-workaround duró aproximadamente 120 segundos y no constituye
  una repetición larga o estadísticamente controlada.
- Falta comparar la misma carga con VA-API fuera de la presentación Wayland.
- No se incluye un coredump completo, un log completo ni identificadores de
  procesos, sesiones o rutas personales.
- Los crashes de Quickshell posteriores a suspensión no fueron corregidos por
  este workaround y quedan fuera de su alcance.

## Próximos pasos

1. Repetir el escenario con y sin el workaround, manteniendo fijos compositor,
   GPU, monitores y fondo, con varias iteraciones y una ventana de prueba más
   larga.
2. Probar el mismo vídeo con decodificación por hardware fuera de la ruta de
   presentación de Ryogami para separar VA-API de DMA-BUF/fences.
3. Conservar solo fragmentos sanitizados del journal: versión, ring timeout,
   reset y proceso implicado; no adjuntar coredumps ni logs completos.
4. Investigar por separado el crash de QtQuick/QML después de resume, con una
   reproducción mínima y sin atribuirlo a AMDGPU salvo que aparezca evidencia
   directa.
5. Si el fallo se reproduce sin el workaround, preparar un reporte específico
   para el componente responsable con versiones exactas y una reproducción
   mínima.

## Material no incluido

Los coredumps, informes completos de Quickshell, logs completos del kernel,
identificadores de procesos, hashes de coredump, rutas de usuario y capturas
privadas se conservan localmente y no forman parte de este paquete.

