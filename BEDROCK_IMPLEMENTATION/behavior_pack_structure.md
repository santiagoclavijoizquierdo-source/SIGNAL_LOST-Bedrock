# Estructura recomendada del Behavior Pack

```
SIGNAL_LOST_BP/
├── manifest.json
├── pack_icon.png
├── entities/
│   ├── watcher.json
│   ├── static_crawler.json
│   └── anchorman.json
├── items/
│   └── vhs_tape.json
├── functions/
│   ├── corruption/
│   │   ├── add.mcfunction
│   │   └── check_effects.mcfunction
│   ├── broadcasts/
│   │   └── random_broadcast.mcfunction
│   └── tick.mcfunction
├── structures/
│   └── broadcast_tower.mcstructure
├── loot_tables/
│   └── entities/static_crawler.json
└── texts/
    └── en_US.lang
```

Notas:
- Usar `tick.json` o un sistema de funciones para el loop de corrupción y broadcasts.
- Scoreboards son la forma más limpia de guardar el nivel de corrupción por jugador.
