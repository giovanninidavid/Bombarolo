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
- **Scudo da pompiere** (giallo): per 5 secondi le fiamme non ti fanno niente e il robot porta l'elmetto da pompiere.
- **Bomba perforante** (rosa, con la freccia): la prossima bomba che piazzi attraversa tutte le casse di legno in fila, invece di fermarsi alla prima.
- **Ghiaccio** (azzurro, con il fiocco di neve): tutti gli altri robot restano congelati per 2 secondi.
- **Teschio** (viola): da evitare! Chi lo prende va a metà velocità per 4 secondi.
- **Telecomando** (violetto): la prossima bomba non scoppia da sola, la fai scoppiare tu premendo di nuovo BOMBA (dopo 9 secondi scoppia comunque).
- **Calcio** (arancione): camminando contro una bomba la fai scivolare finché trova un ostacolo. Vale per tutto il round.
- **Pattini** (verde acqua): velocità massima per 8 secondi.
- **Cuore** (rosa chiaro): la prima fiamma che ti prende non ti elimina.
- **Calamita** (rosso scuro): per 10 secondi gli oggetti a due caselle da te ti vengono incontro (il teschio no).
- **Fantasma** (grigio): per 5 secondi passi dentro le casse di legno. Se finisce mentre sei dentro, vieni spostato nella casella libera più vicina.
- **Scambio** (verde oliva): ti scambi di posto con un avversario a caso.
- **Mina** (grigio scuro): la prossima bomba diventa invisibile dopo un secondo e scoppia quando qualcuno ci passa sopra.
- **Cazzuola** (marrone): al posto della bomba costruisci un blocco di pietra nella casella davanti a te. Il blocco si rompe con due bombe.
- **Fumogeno** (grigio-blu): sullo schermo degli altri giocatori la nebbia sale in 2 secondi, per 2 secondi non si vede niente (nemmeno il proprio robot), poi in 2 secondi si dirada. Compare solo quando ognuno ha il suo schermo: in rete o contro il computer.
- **Cambia scenario** (fucsia): chi lo raccoglie fa cambiare lo scenario a tutti, a sorpresa.
- **Mina di gas** (verde acido, una sola per schema): si piazza come una mina e sparisce. Chi ci passa sopra viene avvelenato: diventa giallo-verde, gli vengono le macchie viola, barcolla, e dopo 30 secondi è eliminato. Lo scudo da pompiere protegge dal gas e il cuore guarisce.

Nel menu, alla voce **Oggetti speciali**, si sceglie se giocare con **Nessuno**, con **Tutti** oppure con **Scelgo io**, accendendo e spegnendo gli oggetti uno per uno. In rete li sceglie chi crea la partita.

## Labirinto: Normale, Maxi, Due piani

Nel menu, alla voce **Labirinto**, si sceglie la forma del campo. Maxi e Due piani funzionano solo quando ognuno ha il suo schermo, cioè contro il computer o in rete (li sceglie chi crea la partita).

- **Maxi**: il campo è grande circa il doppio e lo schermo segue il tuo robot. In alto a destra c'è una piccola mappa con i puntini di tutti i giocatori.
- **Due piani**: due labirinti, uno sopra e uno sotto, collegati da tre scalette. Salendo su una scaletta si sbuca sull'altro piano. Ognuno vede solo il piano dove si trova e le bombe colpiscono solo quel piano. Sulle scalette non si possono piazzare bombe. Il passaggio segreto collega il lato sinistro del piano di sopra con il lato destro del piano di sotto.

## Fantasmini

Chi viene eliminato non resta a guardare: dopo un attimo diventa un fantasmino che gira sul bordo del campo, sopra il muro esterno. Si muove con i soliti comandi e ogni 10 secondi può lanciare una bomba verso l'interno con BOMBA: la bomba vola sopra muri e casse e cade sulla prima casella libera a partire da tre caselle di distanza, lungo la riga o la colonna davanti a lui. Un'ombra rossa avvisa dove cadrà. Il fantasmino non può essere colpito e non torna in vita; la sua bomba ha sempre fiammata corta. Negli angoli non può lanciare. Nel labirinto a due piani resta sul bordo del piano dove è stato eliminato.

## Schermo TV

In "Gioca in rete" c'è il pulsante "Schermo TV": il dispositivo che lo preme (il browser della TV, oppure un computer o un tablet collegato alla TV) non gioca, mostra il codice e poi tutto il campo in grande. Tablet e telefoni entrano con il codice come sempre e fanno da comando; uno dei giocatori preme "Inizia" e, a fine round, "Prossimo round" dal proprio dispositivo. Fino a 5 giocatori. Con Maxi e Due piani la TV mostra tutto il labirinto intero.

## Squadre

Nel menu (e nella sala d'attesa della partita in rete) si può scegliere "A squadre": Stella ★ contro Luna ☾. Vale in 4 giocatori sullo stesso schermo e in rete da 3 robot in su; i posti si alternano (Scintilla, Molla e Dado sono Stella; Bullone, Rondella e Vite sono Luna). Un anello sotto i piedi, giallo o bianco, dice di che squadra è ogni robot. Vince il round la squadra che resta in piedi e il punto va a tutta la squadra. Ghiaccio, fumogeno e scambio colpiscono solo gli avversari, ma le bombe fanno male anche ai compagni.

I fantasmini si possono accendere o spegnere dal menu.

## Replay

Alla fine di ogni round il colpo decisivo viene rimostrato al rallentatore, con la scritta REPLAY. Per saltarlo basta premere BOMBA.

## Passaggio segreto

A metà campo c'è un'uscita viola su ogni lato. Esci da una parte e rientri dall'altra. Le fiamme non ci passano.

## Giocare in rete (stesso Wi-Fi)

Ognuno gioca sul proprio telefono o tablet, fino a 6 giocatori. Il quinto è Dado (arancione) e il sesto è Vite (verde acqua).

Nel menu si sceglie anche lo scenario: **Classico**, **Pasticceria** (biscotti, cioccolato, zucchero filato, e lo scoppio è uno schizzo di panna) **Isola dei pirati** (sabbia, rocce, barili, mappe del tesoro e forzieri) oppure **Natale** (neve, camini innevati, pacchi regalo, pupazzi di neve, blocchi di ghiaccio, fiocchi che scendono e scoppi di neve e stelline).

1. Aprite tutti il gioco dall'indirizzo GitHub Pages, collegati allo stesso Wi-Fi.
2. Su un dispositivo premete **Gioca in rete → Crea partita**: compare un codice, per esempio `TIGRE42`. Chi crea la partita è Scintilla.
3. Sugli altri dispositivi premete **Gioca in rete → Entra con il codice**, toccate la parola e i due numeri e premete **Entra**.
4. Chi ha creato la partita sceglie se dare i posti liberi al computer e preme **Inizia**.

Il numero di round è quello scelto nel menu da chi crea la partita.

I dispositivi si parlano direttamente tra loro. Serve Internet solo all'inizio, per trovarsi con il codice: lo fa il servizio gratuito PeerJS.

Se non si collegano, a volte la colpa è di una rete "ospiti" o aziendale che isola i dispositivi tra loro. In quel caso provate l'hotspot di un telefono.

## Installarlo come app

Apri la pagina del gioco dal telefono o dal tablet e scegli **Aggiungi alla schermata Home** (su iPhone e iPad dal tasto Condividi di Safari, su Android dal menu di Chrome). Comparirà l'icona di Botti e il gioco si aprirà a schermo intero, come un'app.

## Pubblicarlo con GitHub Pages

In questo repository vai su **Settings → Pages**. Alla voce **Source** scegli **Deploy from a branch**, poi il branch `main` e la cartella `/ (root)`, e salva.
Dopo un minuto il gioco è online all'indirizzo https://giovanninidavid.github.io/Bombarolo/.
