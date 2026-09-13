## Classi e interfacce

### Package `model`

| Classe / Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Combatant` | Interfaccia | Contratto per le entità che partecipano al combattimento. Espone attacco, difesa, velocità, HP e `takeDamage`. |
| `Healable` | Interfaccia | Contratto per le entità che possono ricevere cure. Separato da `Combatant` (ISP): non tutti i combattenti sono curabili. |
| `Item` | Interfaccia | Contratto per gli oggetti usabili dall'eroe. Espone `getName()` e `use(Hero)`. |
| `GameCharacter` | Classe astratta | Stato comune a tutti i personaggi (nome, HP, statistiche). Implementa `Combatant`. Fornisce `restoreHp` protetto. |
| `Hero` | Classe astratta | Estende `GameCharacter`. Aggiunge il sistema di progressione (exp, level-up) e l'inventario. Implementa `Healable`. Definisce il metodo hook astratto `onLevelUp()`. |
| `Warrior` | Classe | Implementazione concreta di `Hero`. Definisce le statistiche base del Guerriero e lo scaling al level-up. |
| `Archer` | Classe | Implementazione concreta di `Hero`. Definisce le statistiche base dell'Arciere e lo scaling al level-up. |
| `Monster` | Classe | Estende `GameCharacter`. Aggiunge la ricompensa in exp (`expReward`) assegnata all'eroe alla sua sconfitta. |
| `Boss` | Classe | Estende `Monster`, implementa `Healable`. Aggiunge la cura d'emergenza una tantum (20% HP quando sotto il 30%). |
| `HealingPotion` | Classe | Implementa `Item`. Cura l'eroe di 50 HP quando usata. |
| `Inventory` | Classe | Gestisce la collezione di oggetti dell'eroe raggruppandoli per nome tramite una `Map<String, List<Item>>`. |
| `Room` | Classe | Rappresenta una singola stanza del dungeon. Costruttore privato, creazione tramite factory method statici (`monster`, `treasure`, `empty`, `boss`). |
| `RoomType` | Enum | Tipo della stanza: `MONSTER`, `TREASURE`, `EMPTY`, `BOSS`. |
| `GameMap` | Classe | Contiene la sequenza di stanze e gestisce la posizione corrente del giocatore nella mappa. |

### Package `engine`

| Classe / Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `MapGenerator` | Interfaccia | Contratto per la generazione della mappa. Permette di sostituire la strategia di generazione senza modificare `GameEngine`. |
| `GameEngine` | Classe | Orchestratore principale. Gestisce lo stato globale (`GameState`), coordina esplorazione e combattimento, espone `toSave()` e `fromSave()` per la persistenza. |
| `CombatEngine` | Classe | Gestisce la logica di un singolo combattimento a turni. Determina l'ordine dei turni, applica danni e cure, assegna l'exp. |
| `ProceduralMapGenerator` | Classe | Implementa `MapGenerator`. Genera stanze casuali con probabilità prefissate, scala le statistiche dei mostri con la profondità. |
| `GameState` | Enum | Stato della macchina a stati del gioco: `EXPLORING`, `IN_COMBAT`, `ROOM_COMPLETED`, `GAME_WON`, `GAME_OVER`. |
| `CombatAction` | Enum | Azioni disponibili in combattimento: `ATTACK`, `USE_POTION`. |
| `CombatResult` | Enum | Esito di un turno di combattimento: `IN_PROGRESS`, `HERO_WON`, `HERO_LOST`. |
| `TurnResult` | Record | DTO immutabile con i dati di un turno: danni inflitti/subiti, HP curati, eventuale `LevelUpInfo`. |
| `LevelUpInfo` | Record | DTO immutabile con i delta delle statistiche al level-up (nuovoLivello, +HP, +ATK, +DEF, +SPD). È `null` se non c'è stato level-up. |

### Package `persistence`

| Classe / Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `SaveManager` | Interfaccia | Contratto per la persistenza: `save`, `load`, `saveExists`. Disaccoppia la view dall'implementazione concreta. |
| `JsonSaveManager` | Classe | Implementa `SaveManager` usando Gson. Salva in `saves/<nomefile>.json` con Pretty Printing. |
| `GameSave` | Record | DTO di serializzazione. Contiene `HeroData`, `MapData`, `RoomData`, `MonsterData` come record annidati. |

### Package `view`

| Classe | Tipo | Responsabilità |
|---|---|---|
| `GameApp` | Classe (Application) | Entry point JavaFX e router centrale. Mantiene il riferimento allo `Stage`, al `GameEngine` corrente e al `SaveManager`. |
| `MainMenuView` | Classe (BorderPane) | Schermata iniziale con i bottoni Nuova Partita e Carica Partita. |
| `HeroSelectionView` | Classe (BorderPane) | Schermata di selezione del nome e della classe dell'eroe. Crea il `GameEngine` e avvia la partita. |
| `ExplorationView` | Classe (BorderPane) | Schermata di esplorazione. Mostra la stanza corrente, le statistiche dell'eroe e i bottoni Entra/Avanza/Salva abilitati in base allo stato del gioco. |
| `CombatView` | Classe (BorderPane) | Schermata di combattimento. Mostra HP di eroe e mostro, un log degli eventi e i bottoni Attacca/Usa Pozione. Mostra un dialogo al level-up. |
| `EndGameView` | Classe (BorderPane) | Schermata finale, mostra il messaggio di vittoria o sconfitta con colori distinti. |

---