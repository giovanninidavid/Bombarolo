<img src="icons/icon-192.png" width="120" alt="Icona: robottino rosso e robottino blu faccia a faccia con una bomba in mezzo">

# Botti nel Labirinto

Gioco in stile arcade, con grafica cartoon, in cui due robottini piazzano bombe in un labirinto, fanno saltare le casse e cercano di colpirsi a vicenda.
Si gioca in due o in quattro sulla stessa tastiera o sullo stesso tablet, oppure contro il computer.

È un'unica pagina HTML, senza installazioni: basta aprire `index.html` nel browser.

## Comandi

| Giocatore | Movimento | Bomba |
|---|---|---|
| Scintilla (rosso) | W A S D | Spazio |
| Bullone (blu) | Frecce | Invio |
| Molla (verde) | I J K L | O |
| Rondella (viola) | 8 4 5 6 del tastierino | 0 del tastierino |

Su tablet e telefono il gioco va a schermo intero, con una croce direzionale (anche in diagonale) e un tasto BOMBA per ogni giocatore. In 2 giocatori i comandi stanno uno per lato (in verticale uno in alto e uno in basso); in 4 giocatori stanno nei quattro angoli, e quelli in alto sono girati verso chi siede dall'altra parte. Con **P** o con il tasto pausa si ferma il gioco.

## Blocchi

- **Pietra grigia** (bordi e colonne): indistruttibile.
- **Cassa di legno**: si rompe con una bomba e ferma la fiamma.
- **Carta**: brucia anche se sta subito dietro una cassa che esplode, e lascia passare la fiamma.
- **Sassi**: alla prima bomba si crepano, alla seconda si rompono.

## Potenziamenti

- Blu: una bomba in più alla volta.
- Rosso: fiammata più lunga.
- Verde: corri più veloce.

## Installarlo come app

Apri la pagina del gioco dal telefono o dal tablet e scegli **Aggiungi alla schermata Home** (su iPhone e iPad dal tasto Condividi di Safari, su Android dal menu di Chrome). Comparirà l'icona di Botti e il gioco si aprirà a schermo intero, come un'app.

## Pubblicarlo con GitHub Pages

In questo repository vai su **Settings → Pages**. Alla voce **Source** scegli **Deploy from a branch**, poi il branch `main` e la cartella `/ (root)`, e salva.
Dopo un minuto il gioco è online all'indirizzo https://giovanninidavid.github.io/Bombarolo/.
