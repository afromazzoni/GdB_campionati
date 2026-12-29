# GdB campionati

App per gestire i campionati di **Heat: Pedal to the Metal** e **PitchCar** (piloti condivisi, gare e statistiche separate): classifica, gare, calendario delle serate con conferma di presenza e riserve, scarti, meteo, upgrade del garage e grafico dell'andamento, scheda di ogni pilota con statistiche e storia del garage.

- Più campionati in contemporanea per lo stesso gioco (Impostazioni > Un altro campionato): iscritti, gare, calendario e punteggi separati, piloti del gruppo in comune.
- Wild card: un ospite corre una sola gara senza entrare in classifica; nelle Impostazioni si sceglie se ruba i punti del suo posto.
- Serate in base ai presenti: una gara, o due con gruppi diversi se si è in tanti; ogni gara assegna i punti pieni nella stessa classifica.
- Colore dell'auto principale nella scheda pilota (usato in classifica), modificabile nella singola gara in caso di sovrapposizioni.
- Sito statico su GitHub Pages (`index.html`), dati su Firebase Firestore.
- Il codice del campionato non è nel repository: arriva dal link condiviso (`#k=...`) e le regole di Firestore (`firestore.rules`, da incollare nella console con il codice vero) accettano solo quello.
