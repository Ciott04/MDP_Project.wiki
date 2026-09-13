# Architettura e responsabilità
Il progetto segue un'**architettura a strati** (Layered Architecture) con quattro package distinti, ognuno con responsabilità ben definite e dipendenze unidirezionali:

```text
view  ──>  engine  ──>  model
              │
              ▼
         persistence
```

| Package | Responsabilità |
| :--- | :--- |
| `model` | Entità del dominio: personaggi, stanze, mappa, oggetti |
| `engine` | Logica di gioco: combattimento, orchestrazione, generazione mappa |
| `persistence` | Salvataggio e caricamento dello stato di gioco |
| `view` | Interfaccia grafica JavaFX |

Le dipendenze vanno sempre verso il basso: view conosce engine, engine conosce model, ma model non conosce nessuno degli altri. Questo garantisce che il livello più puro del dominio possa essere modificato o testato in isolamento.