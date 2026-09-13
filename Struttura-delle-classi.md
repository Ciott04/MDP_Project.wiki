# Struttura delle classi

## Gerarchia del dominio (`model`)
```text
Combatant (interface)
└── GameCharacter (abstract)
    ├── Hero (abstract) + Healable (interface)
    │   ├── Warrior
    │   └── Archer
    └── Monster
        └── Boss + Healable (interface)

Item (interface)
└── HealingPotion

MapGenerator (interface)        [in engine]
└── ProceduralMapGenerator


SaveManager (interface)         [in persistence]
└── JsonSaveManager
```

## Engine
| Classe/Record | Ruolo |
| :--- | :--- |
| `GameEngine` | Orchestratore principale: gestisce lo stato globale della partita |
| `CombatEngine` | Gestisce un singolo combattimento a turni |
| `ProceduralMapGenerator` | Genera la mappa proceduralmente |
| `TurnResult` | Record immutabile con il risultato di un turno |
| `LevelUpInfo` | Record immutabile con i delta di statistiche al level-up |
| `GameState` | Enum degli stati della macchina a stati del gioco |
| `CombatAction` | Enum delle azioni disponibili in combattimento |
| `CombatResult` | Enum degli esiti possibili di un combattimento |