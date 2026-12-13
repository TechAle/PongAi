---
name: Pong AI
tagline: Due bot che prevedono dove arriva la palla
description: Pong in JavaScript con p5.js e due avversari automatici, che campionano la traiettoria, calcolano i rimbalzi e si posizionano nel punto di arrivo. Scritto al quarto anno, dopo quasi due anni di programmazione.
highlight: Geometria analitica, non machine learning
stack:
  - JavaScript
  - p5.js
languages: [JavaScript]
types: [game, tool]
priority: 5
status: finished
start_date: 2020-01
end_date: 2020-01
---

Un Pong che si gioca da solo, con due avversari che calcolano dove arriverà la palla invece di inseguirla.

## Contesto

Pong è il primo gioco che si prova a rifare quando si impara a programmare: due racchette, una palla, un punteggio. La parte interessante non è il gioco, è l'avversario: come fa un programma a sapere dove mettersi?

Molti risponderebbero "con una rete neurale". Io, al quarto anno di superiori, l'ho risolto con **la geometria analitica**: la palla si muove in linea retta, e una retta si può calcolare.

## Il mio ruolo

Progetto personale, interamente mio: il gioco, la fisica della palla, il punteggio e i due bot.

## Video

La dimostrazione registrata all'open day: https://www.youtube.com/watch?v=YonsX9rwZJw

![Pong con i due bot attivi](https://raw.githubusercontent.com/TechAle/PongAi/master/docs/screenshots/demo.gif)

## Cosa fa

- **Partita**: due racchette, una palla con velocità angolare variabile a ogni rimbalzo, punteggio in alto.
- **Bot attivabili**: ogni lato ha una casella in alto; un clic e quel giocatore diventa automatico, un altro clic e torna umano.
- **Due bot insieme**: con entrambi attivi la partita va avanti da sola, ed è così che si vede se la previsione funziona.

## Come funziona il bot

Tre passi, nessuna rete neurale.

1. **Campiona**: prende due posizioni consecutive della palla e ne ricava la direzione di marcia.
2. **Estende la retta**: calcola il coefficiente e l'intercetta (`y = coef × x + q`) e trova dove la traiettoria tocca la linea del giocatore.
3. **Riflette sui muri**: se il punto di arrivo è fuori dal campo, riflette la traiettoria sul bordo e ricalcola, ripetendo fino a cento rimbalzi.

Alla fine muove la racchetta verso `yDest`, con uno scostamento casuale di qualche pixel: senza, il bot sarebbe perfetto e la partita finirebbe con un pareggio infinito.

Con `DebugMode` attivo il gioco disegna anche le linee della traiettoria calcolata: si vede il rimbalzo previsto prima che accada.

## Il progetto in numeri

- **575 righe** di JavaScript, un file solo.
- Campo di **600×600** pixel, racchette da 40 pixel.
- **Due bot** indipendenti, attivabili separatamente.
- Fino a **100 rimbalzi** calcolati in anticipo per una singola traiettoria.

## Perché è interessante

**La previsione è esatta, il movimento è umano.** La traiettoria viene calcolata, non stimata: il bot sa dove arriverà la palla con qualche rimbalzo di anticipo. Lo scostamento casuale non serve a nascondere un errore, serve a rendere il gioco giocabile, ed è una decisione di design, non un ripiego.

**Un problema di fisica risolto con la matematica che si studia a scuola.** Retta per due punti, intersezione, riflessione: sono gli strumenti del terzo e quarto anno, usati per qualcosa che si vede funzionare. È il progetto in cui ho capito a cosa serviva la geometria analitica.

**Il confronto con oggi.** Questo bot non impara: calcola. Il serpente che ho scritto nello stesso periodo, invece, impara per tentativi. Vederli uno accanto all'altro è il modo più chiaro per spiegare la differenza tra un algoritmo e un modello.

## Scelte tecniche

- **Due campioni invece di uno**: con una sola posizione non si conosce la direzione; con due si ricava la retta, e il costo è di un frame.
- **Riflessione iterativa, non formula chiusa**: il ciclo sui rimbalzi è più semplice da scrivere e da leggere di una formula con modulo, e con un limite di cento iterazioni non può impazzire.
- **Scostamento casuale sul punto di arrivo**: sposta il bersaglio di qualche pixel, così la palla a volte passa e la partita ha un esito.
- **Bot come proprietà del giocatore**: la stessa classe gestisce umano e macchina, e il pulsante cambia solo un flag. Meno codice, meno casi speciali.

## Stato e limiti

Progetto concluso, non più mantenuto: era una dimostrazione per l'open day.

I limiti: il codice è un file unico da 575 righe con variabili globali, e oggi lo dividerei; la palla può rimbalzare in modo poco realistico su angoli estremi; non ci sono test, perché la verifica era guardare la partita; e il nome "AI" è generoso, visto che dentro c'è geometria e nessun apprendimento.
