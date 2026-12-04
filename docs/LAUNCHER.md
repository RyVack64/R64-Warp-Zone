# Guía del launcher R64 Warp Zone

R64 Warp Zone conecta tu directo de TikTok LIVE con mis juegos. No hay que configurar rutas ni URLs: cada juego
viene con sus acciones (con imagen) y unas reglas listas para usar.

## 1. Descarga e instala

1. En [Releases](https://github.com/RyVack64/R64-Warp-Zone/releases), en la versión más reciente para Windows, baja
   **`R64-Warp-Zone-Setup-….exe`** (o el **Portable**, si no quieres instalar).
2. Ábrelo. Windows mostrará *"Windows protegió su PC"* porque el programa es nuevo y no está firmado:
   pulsa **Más información** → **Ejecutar de todas formas**.

## 2. Conecta el juego

1. Abre **Mario Roguelike R64** y déjalo en la portada.
2. En el launcher ve a **Juegos** y pulsa **Probar conexión**.
3. Si sale en **verde**, ya están conectados. Los dos usan el puerto `8765`.

![Pantalla Juegos con la conexión en verde](img/launcher-juegos.png)

> Si cambias el puerto en el juego (*Opciones › Servidor webhook*), pon el mismo número aquí y pulsa **Guardar**.
> Cada juego tiene su propio puerto, así puedes tener dos abiertos a la vez.

## 3. Elige qué hace cada regalo

El juego ya trae **12 reglas**: puedes empezar sin tocar nada.

![Lista de reglas](img/launcher-reglas.png)

- **Nueva regla** o toca una regla para cambiarla.
- Arriba eliges **cuándo** (regalo, comentario, likes, follow, compartir, entrada o suscripción).
- Abajo eliges **qué pasa en el juego**, por su imagen, entre más de 700 acciones.
- **Cantidad ×** multiplica la acción (3 rosas con ×2 = 6 veces).
- **Probar** simula el evento: el juego lo recibe de verdad, sin estar en directo.
- **Reglas iniciales** vuelve a las que trae el juego.

![Editor de reglas: la acción se elige por su imagen](img/launcher-regla.png)

## 4. Pon el overlay en OBS

1. En **Juegos › Overlay** pulsa **Copiar** en la URL.
2. **OBS:** *Fuente › Navegador*, pega la URL, ancho `1920`, alto `1080`.
3. **TikTok LIVE Studio:** añade una fuente de *enlace* con la misma URL.

![Opciones del overlay y vista previa en vivo](img/launcher-overlay.png)

Al llegar un regalo, su tarjeta salta, sale una moneda y aparece el nombre de quien lo mandó:

![Overlay](img/overlay.png)

Puedes cambiar el tamaño, las columnas, el fondo, las páginas y los sonidos: los cambios llegan al instante.

## 5. Crea tu clave de Euler Stream (una sola vez)

Para leer tu directo de TikTok, el launcher usa el servidor de firmas de **[Euler Stream](https://www.eulerstream.com)**.
Sin una clave propia la conexión puede fallar con *"límite del servidor de firmas"*, así que **créala antes de tu
primer directo**. Es gratis y no pide tarjeta.

1. Entra en [eulerstream.com/register](https://www.eulerstream.com/register) y crea una cuenta gratis
   (con tu email o con Google, GitHub o Microsoft).
2. Ya dentro, ve al **Dashboard**, pulsa el botón **API Keys** y crea una clave nueva.
   **Cópiala en ese momento:** Euler Stream solo la muestra una vez (si la pierdes, creas otra).
3. En el launcher ve a **Ajustes**, pégala en **Sign API Key de Eulerstream** y guárdala.
   Verás solo los últimos caracteres: eso indica que quedó guardada.

> **Tu clave es personal.** No la compartas ni la enseñes en el directo. Si se te escapa, bórrala en el Dashboard
> de Euler Stream y crea otra. El paquete de *Diagnóstico* del launcher nunca la incluye.
>
> El plan gratuito llega de sobra para hacer directos. La guía oficial de Euler Stream está en
> [eulerstream.com/docs](https://www.eulerstream.com/docs).

## 6. ¡A tu directo!

1. Empieza tu directo en TikTok.
2. En **En vivo** escribe tu usuario (sin @) y pulsa **Conectar**.
3. Cada regalo aparece en la lista y llega al juego al instante.

![Pantalla En vivo](img/launcher-envivo.png)

El **Simulador** de esa misma pantalla lanza eventos de prueba sin estar en directo.

## Otras pantallas

- **Historial:** cada directo, evento y envío al juego.
- **Diagnóstico:** errores con detalle y un paquete `.zip` (sin contraseñas ni sesiones) para adjuntar en un Issue.
- **Ajustes:** *Sign API Key* de Euler Stream ([paso 5](#5-crea-tu-clave-de-euler-stream-una-sola-vez)), sesión de
  TikTok (solo para directos con restricción de edad), reintentos y acceso desde la red local.

## Descargas de esta versión

| Archivo | Para qué |
|---|---|
| `R64-Warp-Zone-Setup-0.1.0.exe` | Instalador (recomendado). |
| `R64-Warp-Zone-Portable-0.1.0.exe` | Sin instalar: un solo archivo. |
| `R64-Warp-Zone-Portable-DEBUG-0.1.0.exe` | Igual, pero con consola, para diagnosticar si algo falla. |

Los datos (reglas, historial) se guardan en `%APPDATA%\R64 Warp Zone`.
