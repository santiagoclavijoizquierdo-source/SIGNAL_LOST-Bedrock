# Sistema de Broadcasts (Bedrock)

## Métodos

- `/tellraw` con formato especial (colores grises/rojos, prefijos)
- Sound events personalizados (radio_static, emergency_tone, distorted_voice)
- Títulos grandes en pantalla

## Frecuencia

Controlada por funciones que se ejecutan cada X ticks o al detectar proximidad a torres.

Ejemplo de mensaje:

```
{"rawtext":[{"text":"§7[EMERGENCY BROADCAST SYSTEM]§r\nThis is not a test.\nDo not look at the screen."}]}
```
