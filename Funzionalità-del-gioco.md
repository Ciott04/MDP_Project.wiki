# Funzionalità del gioco
Dungeon of the Forgotten è un dungeon crawler a turni in stile roguelike sviluppato in Java 25 con interfaccia grafica JavaFX 25 e build system Gradle 9.

Il giocatore sceglie il proprio eroe tra due classi — Guerriero o Arciere — e lo guida attraverso una serie di stanze generate proceduralmente, combattendo mostri, raccogliendo risorse e puntando a sconfiggere il boss finale per completare il dungeon.

## Modalità di gioco
* **Esplorazione**: ogni partita genera una mappa unica con stanze casuali — stanze mostro, stanze tesoro, stanze vuote e la stanza del boss finale.
* **Combattimento a turni**: nei combattimenti l'ordine dei turni è determinato dalla velocità dell'eroe e del nemico. Il giocatore può attaccare o usare una pozione curativa per recuperare HP.
* **Progressione**: sconfiggere i nemici fa guadagnare punti esperienza. Al raggiungimento della soglia l'eroe sale di livello, aumentando tutte le sue statistiche; l'aumento delle statistiche è personalizzato in base a quale classe si sceglie, il *guerriero* ha un aumento di statistiche differente rispetto all'*arciere*.
* **Boss finale**: l'ultima stanza contiene sempre un boss con la capacità di curarsi una volta sola quando in pericolo di vita.
* **Salvataggio**: la partita può essere salvata tra una stanza e l'altra e ripresa in seguito.

## Classi disponibili (per ora)
| Classe| HP | ATT | DEF | SPEED | Stile |
| --- | --- | --- | --- | --- | --- |
| Guerriero | 120 | 15 | 15 | 5 | Tank, resistente, lento |
| Arciere | 100 | 16 | 10 | 12 | Veloce, attacca per primo |