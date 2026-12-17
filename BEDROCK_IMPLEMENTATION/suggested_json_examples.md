# Ejemplos orientativos de JSON (Bedrock)

Estos son ejemplos de estructura, no código final listo para copiar-pegar sin ajustar.

## Ejemplo de item (Cinta VHS)

```json
{
  "format_version": "1.20.0",
  "minecraft:item": {
    "description": {
      "identifier": "signal:vhs_tape",
      "category": "Items"
    },
    "components": {
      "minecraft:max_stack_size": 1,
      "minecraft:use_duration": 3,
      "minecraft:icon": {
        "texture": "vhs_tape"
      }
    }
  }
}
```

## Idea de entidad The Watcher (simplificada)

```json
{
  "format_version": "1.20.0",
  "minecraft:entity": {
    "description": {
      "identifier": "signal:watcher",
      "is_spawnable": true,
      "is_summonable": true
    },
    "components": {
      "minecraft:type_family": { "family": ["watcher", "signal"] },
      "minecraft:health": { "value": 100, "max": 100 },
      "minecraft:movement": { "value": 0.15 },
      "minecraft:navigation.walk": {},
      "minecraft:behavior.look_at_player": {
        "priority": 1,
        "look_distance": 64,
        "probability": 1.0
      },
      "minecraft:physics": {},
      "minecraft:pushable": { "is_pushable": false }
    }
  }
}
```

La lógica de “si el jugador se acerca demasiado → teletransporte / desaparición” se maneja mejor con functions + eventos.
