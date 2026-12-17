# The Anchorman — Bedrock

## Concepto

Figura que aparece sentada o de pie en estudios abandonados o frente a “pantallas”. Habla con voz calmada pero incorrecta. Es la fuente principal de lore coherente.

## Implementación

- Entidad casi estática (`minecraft:movement` 0)
- Al acercarse el jugador:
  - Reproduce sonido de voz distorsionada
  - Envía mensajes de lore con tellraw
  - Aumenta corrupción
- En corrupción muy alta puede volverse agresiva o “salir” de su posición.
