# Simulación de Overlay VHS en Bedrock

Bedrock no permite shaders post-proceso libres como Java. Por eso se simula así:

1. **Fog dinámico**
   - Color grisáceo / verdoso / rojizo según corrupción
   - Densidad que aumenta con el scoreboard

2. **Partículas de estática**
   - Partículas custom o reutilizadas (white ash, redstone, etc.) que siguen al jugador

3. **Textos de emergencia**
   - `/title` y `/actionbar` con mensajes como:
     - NO SIGNAL
     - SIGNAL LOST
     - PLEASE STAND BY
     - ERROR 0x0000

4. **Sonido de tracking**
   - Loop de estática / VHS tracking a volumen variable

5. **Cámara**
   - En corrupción alta se puede forzar un ligero temblor usando animaciones o teleportes micro

Esta combinación crea una sensación de “pantalla corrupta” sin necesitar shaders.
