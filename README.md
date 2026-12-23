# El farolero de Qamar — v2.3

Plataformas 2.5D para navegador, para uno o dos jugadores: 7 niveles, dos jefes intermedios, un jefe final y un nivel secreto. Motor gráfico Three.js (WebGL 2) con sombras, bloom, rayos de luz y niebla. Todo está en `index.html`; personajes, texturas, música y sonidos se generan por código. Tarik y Nur se esculpen al cargar como una malla única con esqueleto, tela bordada, pelo por mechones y cara con gestos.

## Niveles

1. Los tejados del zoco
2. Las dunas del simún — cuestas para deslizarse, remolinos, viento y gusanos de arena. Jefe: la sierpe de arena
3. La cisterna de cristal
4. Los jardines colgantes — enredaderas, norias y nenúfares que se hunden. Jefe: la reina del panal
5. La noche de las alfombras — vuelo con avance automático y persecución
6. El palacio de la luna
7. La forja del ifrit — mazos, cintas y lava que sube
8. El ifrit de ceniza (jefe)

**Nivel secreto:** La cara oculta de Qamar, con media gravedad, medusas para rebotar, aros de lanzamiento y lluvia de estrellas. Se abre al reunir las 21 lunas; al terminarlo se consigue el traje Constelación. Para verlo sin las lunas, añade `?secreto` al final de la dirección.

## Bazar

Los luceros de cada nivel terminado van a la bolsa. Con ellos se compran cuatro mejoras y varios trajes. El traje Lunar se consigue con 12 lunas.

## Jugar

https://isialdi.github.io/Farolero/

Para activar la página: Settings → Pages → Deploy from a branch → `main` / `(root)` → Save. Tarda alrededor de un minuto.

Hace falta conexión a internet: carga Three.js 0.187.0 y las fuentes desde un CDN.

## Controles

| | Móvil | Teclado | Mando |
|---|---|---|---|
| Correr | Joystick | Flechas o A / D | Stick izquierdo |
| Saltar y doble salto | ▲ | Espacio, Z, ↑ o W | A |
| Girar el farol | ✦ | X o J | X |
| Trepar y volar | Joystick arriba / abajo | ↑ ↓ o W / S | Stick arriba / abajo |
| Deslizarse, bajar de una plataforma | Joystick abajo | ↓ o S | Stick abajo |
| Planear (mejora) | Mantén ▲ tras el doble salto | Mantén espacio | Mantén A |
| Pausa | Botón de pausa | Esc o P | Start |

## Dos jugadores

Se activa en el menú con el botón «1 jugador / 2 jugadores». Los dos comparten pantalla. No hacen falta dos mandos:

| | Jugador 1 | Jugador 2 |
|---|---|---|
| Mismo teclado | A / D correr, W o espacio saltar, S abajo, F girar | Flechas correr, saltar y bajar, Intro girar |
| Teclado y un mando | Teclado (letras) | Mando |
| Dos mandos | Primer mando | Segundo mando |
| Pantalla táctil | Botones de la izquierda | Botones de la derecha |

- Quien cae, se queda sin vida o se queda atrás vuelve en una burbuja junto al compañero; se rompe con saltar o girar.
- Solo se vuelve al último punto de control si caen los dos.
- Saltar sobre la cabeza del compañero da un impulso extra.

## Tocar el juego

Dentro de `index.html`: `LEVELS` (niveles), `PH` (salto, velocidad, gravedad), `THEMES` (luz y color de cada mundo), `HEROES` (colores de los personajes), `sculptHero` (su forma), `MEJORAS` y `TRAJES` (bazar).

El progreso se guarda en el navegador de cada dispositivo. Las partidas de la v1.0 se conservan.
