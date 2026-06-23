# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Nota:** El `CLAUDE.md` en la raíz del repositorio documenta un proyecto distinto (conversor de audiolibros a MP4). Este archivo cubre únicamente el juego Asteroids.

## Proyecto

Clon del arcade clásico **Asteroids** en HTML5 Canvas puro. Sin frameworks, sin bundler, sin dependencias. Todo el código de juego está en `game.js` (~420 líneas). La pantalla es 800 × 600 px.

## Cómo correr

Abre `index.html` directamente en el navegador (doble clic), o con servidor local:

```bash
npx serve .
# → http://localhost:3000
```

No hay pasos de build, lint ni tests.

## Arquitectura (`game.js`)

El archivo está organizado en secciones en este orden:

| Sección | Qué hace |
|---|---|
| **Input** | `keys{}` (teclas sostenidas), `justPressed{}` + `pressed(code)` (consumo único) |
| **Utils** | `wrap(v, max)` — envolvimiento toroidal; `dist`, `rand`, `randInt` |
| **Clases de entidad** | `Bullet`, `Asteroid`, `Ship`, `Particle` — ver contrato abajo |
| **Estado global** | Variables sueltas: `ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state` |
| **Funciones de estado** | `initGame`, `nextLevel`, `spawnAsteroids`, `explode`, `killShip` |
| **`update(dt)`** | Máquina de estados + colisiones + compactado de arrays |
| **`draw()`** | Limpia a negro → entidades → HUD → overlay de game over |
| **Loop principal** | `requestAnimationFrame`; `dt` en segundos, fijado a máximo 0.05 s |

### Contrato de entidad

Toda entidad sigue el mismo contrato:

```js
class MiEntidad {
  update(dt) { /* mueve con dt; si muere: this.dead = true */ }
  draw()     { /* pinta en ctx */ }
  dead = false;
}
```

Los arrays (`bullets`, `asteroids`, `particles`) se compactan con `.filter(e => !e.dead)` en cada frame.

### Máquina de estados

`state` ∈ `'playing'` | `'dead'` | `'gameover'`

- `'dead'` — la nave explotó, `deadTimer` cuenta 2 s antes de reaparecer.
- `'gameover'` — 0 vidas; `Space` llama a `initGame()`.
- Nivel completo cuando `asteroids.length === 0` → `nextLevel()`.

### Asteroides

Tamaños 1–3 indexados en tres arrays paralelos:

```js
const RADII  = [0, 16, 30, 50];   // radio en px
const SPEEDS = [0, 85, 55, 32];   // velocidad base px/s
const POINTS = [0, 100, 50, 20];  // puntos al destruir
```

`Asteroid.split()` devuelve dos asteroides de `size - 1`; size 1 no se parte.

## Convenciones

- **dt-scaling**: toda posición y velocidad se multiplica por `dt`. Nunca uses valores absolutos por frame.
- **Bordes toroidales**: usa `wrap(x, W)` / `wrap(y, H)` para cualquier entidad que deba cruzar los bordes de pantalla.
- **Constantes de ajuste**: se declaran inline en MAYÚSCULAS (`THRUST`, `ROT`, `DRAG`, `SPEED`, cooldowns). Cámbialas ahí mismo, no las parametrices de más.
- **Idioma**: comentarios y textos de UI en español.

## Gotcha

El `README.md` menciona power-ups y la "estrella fugaz". Esas características pertenecen al demo en línea (`klerith.github.io`) y **no están implementadas** en el `game.js` de este repositorio. Confía en el código, no en el README.
