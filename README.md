# Pong AI

Pong in JavaScript con p5.js, con due avversari automatici che si possono attivare con un clic.

Il bot non usa machine learning: campiona la traiettoria della palla, calcola la retta, considera i rimbalzi sulle pareti e si posiziona nel punto in cui la palla arriverà.

## Come si gioca

- **Giocatore sinistro**: `w` su, `s` giù.
- **Giocatore destro**: `i` su, `k` giù.
- **Bot**: clic sulle due caselle in alto, una per lato, per attivare o disattivare l'avversario automatico.

## Come funziona il bot

1. Raccoglie due posizioni consecutive della palla per ricavare la direzione.
2. Calcola la retta del movimento (`y = coef * x + q`) e la estende fino alla linea del giocatore.
3. Se l'intersezione cade fuori dal campo, riflette la traiettoria sul muro e ripete, fino a un massimo di cento rimbalzi.
4. Muove la racchetta verso il punto di arrivo, con un piccolo scostamento casuale per non essere impossibile da battere.

## Avvio

Apri `index.html` in un browser moderno. p5.js è incluso in `libraries/`, quindi non serve una connessione.

## Struttura

- `index.html`: la pagina, con i due script.
- `sketch_191214b.js`: gioco, classi `Palla` e `Giocatore`, e logica dei bot.
- `libraries/p5.min.js`: la libreria grafica.
