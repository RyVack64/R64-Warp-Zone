# Guía de Mario Roguelike R64

<p align="center"><img src="img/mario-roguelike-r64.png" alt="Portada de Mario Roguelike R64" width="640"></p>

Niveles aleatorios cada vez más difíciles. Llega a la puerta, sobrevive y bate tu récord. En directo, tus viewers
lanzan enemigos, poderes y obstáculos con sus regalos.

## 1. Descarga y abre

1. En [Releases](https://github.com/RyVack64/R64-Warp-Zone/releases/tag/mario-roguelike-r64-v1.0.0) baja
   **`Mario-Roguelike-R64-1.0.0.zip`**.
2. Descomprímelo donde quieras. **No se instala.**
3. Abre **`Mario Roguelike R64.exe`** y pulsa **COMENZAR**.

## 2. Controles

| Tecla | Acción |
|---|---|
| ← → | moverse |
| ↑ | subir / entrar en puertas |
| ↓ | agacharse |
| Shift | saltar / aceptar |
| Ctrl | correr / disparar |
| Espacio | especial |
| Retroceso | usar el objeto de reserva |
| Enter o Esc | pausa |

También funciona con mando. Se cambian en **Opciones › Teclado** y **Opciones › Mando**.

## 3. Cómo se gana

- Llega a la **puerta** de cada nivel. El siguiente es de otro mundo, aleatorio y más difícil.
- Tienes **4 puntos de salud** (estilo N64). Los champiñones curan. **No hay vidas.**
- Si te quedas sin salud vuelves al **nivel 1**. Solo se guarda tu **récord**.

## 4. Tus viewers deciden

1. Abre el launcher [R64 Warp Zone](LAUNCHER.md) y conecta tu directo.
2. Cada regalo lanza algo en tu partida (con el nombre de quien lo mandó encima).

Las 12 reglas que trae por defecto:

| Directo | En el juego |
|---|---|
| 50 likes de un viewer | Goomba |
| Follow (una vez por directo) | Champiñón (cura) |
| Compartir | Flor de fuego |
| GG | Koopa |
| Finger Heart | Boo |
| Rosa | Bullet Bill |
| Doughnut | Hermano Martillo |
| Confetti | Thwomp |
| Hand Hearts | Estrella |
| Corgi | Chain Chomp |
| Gem Gun | Banzai Bill |
| Galaxy | Puerta: salta de nivel |

Las cambias en el launcher, en **Juegos → Reglas**.

## Opciones del juego (Esc o Start)

- **Opciones:** volumen, pantalla completa, tamaño de ventana, FPS, cómo se ve el nivel y el récord, teclado, mando.
- **Servidor webhook:** encender o apagar, **puerto** (por defecto `8765`), pausar lo que mandan los viewers, máximo
  de cosas a la vez, nombres de los viewers y un botón para lanzar un goomba de prueba.
- **Debug:** ayudas para probar. Con trucos activos la partida no guarda récord.
