<p align="center"><img src="docs/img/logo.png" alt="R64 Warp Zone" width="560"></p>

<p align="center">
  <b>Juegos interactivos para tus directos de TikTok LIVE</b><br>
  Tus viewers mandan regalos, comentarios y likes… y cambian lo que pasa en el juego.
</p>

<p align="center">
  <a href="https://github.com/RyVack64/R64-Warp-Zone/releases"><b>Descargar el launcher</b></a> ·
  <a href="https://github.com/RyVack64/Mario-Roguelike-R64/releases"><b>Descargar el juego</b></a> ·
  <a href="#android-beta"><b>Android (beta)</b></a> ·
  <a href="https://github.com/RyVack64/R64-Warp-Zone/issues/new/choose">Reportar un bug</a> ·
  <a href="https://ryvack64.github.io">Mi web</a>
</p>

---

Aquí se publican las **descargas del launcher**. Cada versión nueva sale en
[Releases](https://github.com/RyVack64/R64-Warp-Zone/releases), y en
[Issues](https://github.com/RyVack64/R64-Warp-Zone/issues) puedes reportar bugs y proponer ideas.

| Programa | Qué es | Versión |
|---|---|---|
| **R64 Warp Zone** | El launcher: conecta tu directo de TikTok con el juego y pone un overlay en OBS. | 0.1.0 · Windows · 0.3.1 Android (beta) |
| **[Mario Roguelike R64](https://github.com/RyVack64/Mario-Roguelike-R64)** | El juego: niveles aleatorios cada vez más difíciles, salud estilo N64 y un récord que batir. Tiene su propio repositorio y sus propias descargas. | 1.1.3 · Windows y Android (beta) |

## Empieza en 10 minutos

1. **Descarga los dos**, cada uno de sus Releases: el instalador del launcher (`R64-Warp-Zone-Setup-….exe`) desde [los Releases del launcher](https://github.com/RyVack64/R64-Warp-Zone/releases) y el zip del juego (`Mario-Roguelike-R64-….zip`) desde [los Releases del juego](https://github.com/RyVack64/Mario-Roguelike-R64/releases). Baja siempre la versión más reciente.
2. **Instala el launcher.** Windows avisará porque es un programa nuevo: *Más información* → *Ejecutar de todas formas*.
3. **Abre el juego** (descomprime el zip y abre `Mario Roguelike R64.exe`).
4. En el launcher: **Juegos → Probar conexión**. Si sale en verde, ya están conectados.
5. **Juegos → Overlay → Copiar** y pega la URL en OBS (Fuente → Navegador, 1920×1080).
6. **Crea tu clave gratis de Euler Stream** (una sola vez): crea una cuenta en
   [eulerstream.com](https://www.eulerstream.com/register), en su **Dashboard** pulsa **API Keys**, crea una clave y pégala en
   el launcher en **Ajustes → Sign API Key de Eulerstream**. Sin ella la conexión puede fallar.
7. **En vivo**: escribe tu usuario de TikTok y pulsa **Conectar**. ¡Listo!

## Android (beta)

Juega y haz tu directo **solo con el móvil**: el juego y el launcher van en el mismo teléfono.

1. Desde el móvil, descarga los dos APK: [el APK del launcher](https://github.com/RyVack64/R64-Warp-Zone/releases)
   y [el APK del juego](https://github.com/RyVack64/Mario-Roguelike-R64/releases).
2. Ábrelos para instalarlos (Android pedirá permiso para instalar apps de origen desconocido).
3. En el launcher: pega tu clave de Euler Stream en **Ajustes** y acepta **Quitar restricción** de batería.
4. Configura todo **antes** de empezar: Android pausa el juego cuando lo minimizas (no recibe regalos y **Probar conexión** no le llega).
5. **Overlay flotante:** en **Juegos → Overlay** pulsa **Dar permiso** y luego **Mostrar encima de todas las apps**. El overlay sale encima de todo al compartir la pantalla. Arrástralo con un dedo para moverlo y pellízcalo con dos para cambiar su tamaño.
   - ¿Dice **acceso denegado**? Android 13+ lo bloquea en apps que no vienen de Google Play: en **Información de la app** toca los **tres puntos ⋮ → Permitir ajustes restringidos** y vuelve a pulsar **Dar permiso**.
6. **En vivo** → tu usuario → **Conectar**. Empieza tu directo **compartiendo la pantalla** desde TikTok, abre el juego y déjalo en pantalla. El juego trae mando táctil (o conecta un mando).

Requiere Android 7 o superior (64 bits). Es una beta: si algo falla, [abre un Issue](https://github.com/RyVack64/R64-Warp-Zone/issues/new/choose) con la marca y el modelo de tu móvil.

Guías completas, paso a paso y con capturas:

- [Guía del launcher R64 Warp Zone](docs/LAUNCHER.md)
- [Guía de Mario Roguelike R64](https://github.com/RyVack64/Mario-Roguelike-R64#readme)
- [Preguntas frecuentes y problemas](docs/FAQ.md)

## Así se ve

<p align="center"><img src="docs/img/launcher-juegos.png" alt="El launcher: pantalla Juegos con la conexión en verde" width="820"></p>
<p align="center"><img src="docs/img/overlay.png" alt="El overlay en OBS: cada regalo y lo que provoca; al llegar uno, la tarjeta salta y sale el nombre del viewer" width="820"></p>

## Requisitos

- Windows 10 u 11 (64 bits).
- Un directo de TikTok LIVE y OBS o TikTok LIVE Studio.
- El launcher y el juego en el mismo PC (vienen configurados en el puerto `8765`).
- Una cuenta gratuita de [Euler Stream](https://www.eulerstream.com) para la *Sign API Key*.

## ¿Encontraste un bug?

Abre un [Issue](https://github.com/RyVack64/R64-Warp-Zone/issues/new/choose) y cuéntame qué pasó, qué esperabas
y, si puedes, adjunta una captura. Para el launcher ayuda mucho el **paquete de diagnóstico**
(*Diagnóstico → Descargar paquete*).

---

Hecho por **[Ryvack64](https://ryvack64.github.io)** · el más giga pro.

Mario Roguelike R64 está hecho con Gatete Mario Engine 9 (BSD 3-Clause). Mario y todos sus personajes, gráficos y
sonidos son © de Nintendo: es un fan game gratuito y sin ánimo de lucro, sin relación con Nintendo. No se vende.
Más detalles en [docs/CREDITOS.md](docs/CREDITOS.md).
