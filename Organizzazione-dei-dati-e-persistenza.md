## Organizzazione dei dati e persistenza

### Struttura del salvataggio

Lo stato della partita è serializzato in un file JSON nella cartella `saves/` tramite la libreria **Gson**. Il file viene scritto con Pretty Printing per garantire leggibilità.

La struttura del record `GameSave` è la seguente:

```
GameSave
├── HeroData
│   ├── type ("WARRIOR" | "ARCHER")
│   ├── name, maxHp, currentHp, attack, defense, speed
│   ├── level, currentExp, expToNextLevel
│   └── inventory: Map<String, Integer>  (nome oggetto → quantità)
├── MapData
│   ├── currentRoomIndex
│   └── rooms: List<RoomData>
│       └── RoomData
│           ├── type ("MONSTER" | "TREASURE" | "EMPTY" | "BOSS")
│           ├── completed (boolean)
│           ├── rewardItemName (nullable)
│           └── monster: MonsterData (nullable)
│               ├── name, maxHp, attack, defense, speed, expReward
│               └── isBoss (boolean)
└── gameState ("EXPLORING" | "ROOM_COMPLETED" | ...)
```

### Scelte progettuali sulla persistenza

**Perché JSON?** È un formato testuale, leggibile, non richiede dipendenze pesanti e si integra facilmente con Gson.

**Perché Gson?** Libreria leggera e affidabile, supporta record Java e serializzazione automatica senza configurazioni complesse.

**Perché salvare solo tra stanze?** Salvare durante un combattimento richiederebbe di serializzare lo stato parziale di `CombatEngine` (HP corrente del mostro, chi ha già attaccato nel turno, ecc.), aumentando significativamente la complessità. Il vincolo `IN_COMBAT → salvataggio vietato` è applicato sia nella logica (`GameEngine.toSave()` lancia `IllegalStateException`) che nell'interfaccia grafica (bottone Salva disabilitato).

**Ripristino**: `GameEngine.fromSave(GameSave)` è un factory method statico che ricostruisce l'intero stato — eroe con tutte le statistiche e l'inventario, mappa con lo stato di completamento di ogni stanza e l'indice corrente — e restituisce un `GameEngine` pronto per riprendere la partita.

---