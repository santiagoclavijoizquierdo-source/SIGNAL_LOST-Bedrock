# SIGNAL_LOST — Diseño Principal (Bedrock Edition)

## Visión

Convertir Minecraft Bedrock en una experiencia de **terror analógico**.  
El miedo no viene de monstruos que corren, sino de la sensación de que el juego mismo está siendo interferido por una señal que no debería existir.

Estética: VHS, estática, mensajes de emergencia, figuras distorsionadas, silencio inquietante.

---

## Diferencias clave con un mod de Java

| Aspecto              | Java (Fabric/Forge)          | Bedrock (este diseño)                     |
|----------------------|------------------------------|-------------------------------------------|
| Efectos visuales     | Shaders post-proceso potentes| Limitados → usar fog, particles, UI, cámara|
| Overlay VHS completo | Fácil con shaders            | Simulado con partículas + fog + UI text   |
| Entidades            | Código Java libre            | JSON + Molang + componentes               |
| Sonido               | Muy flexible                 | Sound definitions + eventos               |
| Estructuras          | Jigsaw / código              | Structure templates + features            |
| Corrupción           | Variables custom             | Scoreboards + Molang + properties         |

El diseño se adapta a estas limitaciones sin perder la atmósfera.

---

## Sistemas Principales

### 1. Sistema de Corrupción (Scoreboard)

- Objetivo scoreboard: `signal_corruption`
- Rango 0–100
- Aumenta al:
  - Encontrar/usar cintas
  - Acercarse a Torres de Transmisión
  - Mirar a The Watcher demasiado tiempo
  - Escuchar broadcasts

Efectos progresivos controlados por funciones y Molang.

### 2. Simulación de Overlay VHS (Bedrock-friendly)

Como no hay shaders libres potentes:

- **Fog denso y de color raro** que aumenta con la corrupción
- **Partículas de estática** (white ash / custom particles) alrededor del jugador
- **Textos en pantalla** usando `/title` y `/actionbar` con mensajes de emergencia
- **Cámara ligeramente temblorosa** en niveles altos (usando camera o animaciones)
- **Sonidos de tracking y estática** constantes a volumen variable

### 3. Broadcasts

- Mensajes con `/tellraw` con formato de emergencia
- Sonidos de radio/TV distorsionados
- Eventos que se disparan por tick o por proximidad a estructuras

### 4. Cintas (Items)

Ítems custom que al usarse:
- Reproducen un sonido de lore
- Suben la corrupción
- Pueden dar avances o desbloquear zonas

---

## Entidades

- **The Watcher** → Entidad custom que observa y se teletransporta lejos si te acercas
- **Static Crawler** → Entidad hostil con movimiento errático y partículas de estática
- **The Anchorman** → Entidad estática que aparece en estructuras y habla (sonidos + tellraw)

---

## Estructuras

- Torres de Transmisión (structure templates)
- Estudios Fantasma (interiores)
- Pequeños señalizadores

---

## Progresión

Misma filosofía que la versión conceptual general:
- Resistir la señal
- Sintonizar con ella
- Ser consumido por ella

Los finales se manejan con scoreboards altos + funciones que cambian el mundo o matan al jugador de forma narrativa.
