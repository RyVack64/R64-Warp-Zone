# Preguntas frecuentes y problemas

### Windows dice "Windows protegió su PC"
El programa es nuevo y no está firmado. Pulsa **Más información** → **Ejecutar de todas formas**.

### "Probar conexión" sale en rojo
- ¿Está abierto **Mario Roguelike R64**?
- ¿Usan el mismo puerto? En el juego: **Opciones › Servidor webhook › Puerto**; en el launcher: **Juegos › Puerto**.
- En el juego, el servidor webhook tiene que estar **encendido**.

### Llegan regalos pero no pasa nada en el juego
- El juego tiene que estar **activo** en el launcher (interruptor en **Juegos**) y la regla encendida.
- Mira **En vivo → Envíos al juego**: si hay fallidos, dice el motivo.
- En el juego, **Recibir spawns** tiene que estar en *SI* (Opciones › Servidor webhook).

### El overlay sale vacío en OBS
- Copia otra vez la URL: si generaste una nueva, la vieja deja de funcionar.
- Las reglas necesitan **Mostrar tarjeta** activado.

### No conecta al directo
El directo tiene que estar empezado. Si dice *offline* justo al empezar, espera unos segundos y vuelve a intentarlo.
Si sale "límite del servidor de firmas", te falta la clave de Euler Stream: crea una cuenta gratis en
[eulerstream.com](https://www.eulerstream.com/register), en su **Dashboard** pulsa **API Keys**, crea una clave y pégala en
**Ajustes → Sign API Key de Eulerstream**. Paso a paso en la [guía del launcher](LAUNCHER.md#5-crea-tu-clave-de-euler-stream-una-sola-vez).

### ¿Puedo usar dos juegos a la vez?
Sí: cada juego tiene su propio puerto. Cambia el de uno en el juego y en el launcher.

### ¿Hay versión de Android?
Todavía no. De momento es solo para Windows.

### Encontré un bug
Abre un [Issue](https://github.com/RyVack64/R64-Warp-Zone/issues/new/choose). Si es del launcher, adjunta el
paquete de **Diagnóstico** (no incluye contraseñas ni sesiones).
