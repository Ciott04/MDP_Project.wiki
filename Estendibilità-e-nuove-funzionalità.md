## Meccanismi per integrare nuove funzionalità

Il sistema è progettato per essere estendibile senza modificare il codice esistente (Principio Open/Closed). I principali punti di estensione sono:

### Nuova classe eroe
Estendere `Hero` e implementare `onLevelUp()` con le statistiche desiderate.
```java
public class Mage extends Hero {
    @Override
    protected void onLevelUp() {
        increaseAttack(5);
        increaseMaxHp(6);
    }
}
```
Nessuna modifica a `GameEngine`, `CombatEngine`, `SaveManager` o alle view di combattimento.
L'unica aggiunta necessaria è un bottone in `HeroSelectionView` e un branch in `GameEngine.toSave()/fromSave()` per la serializzazione.

### Nuovo tipo di oggetto
Implementare `Item`:
```java
public class StrengthPotion implements Item {
    public String getName() { return "Pozione di forza"; }
    public void use(Hero hero) { hero.increaseAttack(5); }
}
```
`Inventory`, `GameEngine` e la view non richiedono modifiche.

### Nuovo generatore di mappa
Implementare `MapGenerator`:
```java
public class FileMapGenerator implements MapGenerator {
    public GameMap generate() { /* carica da file JSON */ }
}
```
`GameEngine` riceve un `MapGenerator` nel costruttore — basta passare la nuova implementazione.

### Nuovo sistema di salvataggio
Implementare `SaveManager`:
```java
public class DatabaseSaveManager implements SaveManager {
    public void save(GameSave save, String name) { /* salva su DB */ }
    public GameSave load(String name) { /* carica da DB */ }
    public boolean saveExists(String name) { /* ... */ }
}
```
`GameApp` e l'intera view non necessitano modifiche, poiché dipendono dall'interfaccia `SaveManager`.

### Nuova piattaforma (mobile, web)
Grazie alla separazione a strati, è possibile sostituire interamente il package `view` con un'implementazione per un'altra piattaforma (es. un'app Android o una REST API), mantenendo invariati `model`, `engine` e `persistence`.

---