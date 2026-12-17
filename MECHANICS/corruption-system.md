# Sistema de Corrupción — Bedrock

## Implementación recomendada

```json
// scoreboard
/scoreboard objectives add signal_corruption dummy "Signal Corruption"
```

- Cada jugador tiene su propio valor.
- Funciones y tick events aumentan el valor según acciones.
- Molang en entidades y fog puede leer el scoreboard (con trucos de property o via functions).

## Rangos de efecto

| Rango   | Efectos en Bedrock                                      |
|---------|---------------------------------------------------------|
| 0-20    | Sonidos lejanos de estática ocasionales                 |
| 21-40   | Fog más denso + partículas ligeras + mensajes raros     |
| 41-60   | The Watcher aparece, más partículas, títulos de emergencia |
| 61-80   | Fog pesado de color extraño, Crawlers, sonido constante |
| 81-100  | Eventos graves, posible “final”                         |
