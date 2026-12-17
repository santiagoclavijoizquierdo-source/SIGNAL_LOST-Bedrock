# The Watcher — Bedrock

## Concepto

Figura humanoide alta y distorsionada hecha de estática. Observa al jugador desde la distancia. Si te acercas demasiado, desaparece o se teletransporta más lejos.

## Implementación Bedrock

- Entidad custom (behavior + resource)
- Componentes:
  - `minecraft:navigation.walk` + movement lento
  - `minecraft:behavior.look_at_player`
  - `minecraft:behavior.teleport` o función que lo teletransporta lejos cuando el jugador está cerca
  - Partículas de estática constantes
  - Sin daño directo al principio

- Molang para aumentar corrupción si el jugador lo mira durante X segundos (detectable con raycast o distancia + looking).
