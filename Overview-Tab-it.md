🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Overview-Tab-pt) · [🇨🇳 简体中文](Overview-Tab-zh) · [🇵🇱 Polski](Overview-Tab-pl) · [🇭🇷 Hrvatski](Overview-Tab-hr) · [🇸🇮 Slovenščina](Overview-Tab-sl) · [🇳🇴 Norsk bokmål](Overview-Tab-nb) · [🇲🇾 Bahasa Melayu](Overview-Tab-ms) · [🇮🇳 தமிழ்](Overview-Tab-ta)

# 📊 Scheda Panoramica

La tua schermata principale: stato in tempo reale, la mappa e i comandi che muovono davvero il robot.

> **Due etichette usate in tutto questo wiki**
> ✅ **Anche nell'app ufficiale** — modifica un'impostazione reale sul robot o sul tuo account, quindi
> anche l'app ufficiale Lymow la vede.
> 🧰 **Solo Toolkit** — l'app ufficiale non può farlo. Agisce comunque sul tuo robot vero, ma
> solo mentre il Toolkit è in esecuzione.

## Disponi la pagina 🧩 🧰 *(v2.9)*

**🔒 Layout**, all'estremità destra della riga delle schede, sblocca la Panoramica (e, nella sua scheda, il Controllo remoto) così
puoi disporla. Ogni caricamento della pagina parte bloccato, così niente si sposta per errore, e uscire dalla pagina la blocca di nuovo.

- Trascina una sezione dalla sua maniglia **⠿**. L'indicatore mostra dove verrà collocata:
  - una **linea blu attraverso la riga** — *Nuova riga*: lì ottiene una riga tutta sua;
  - una **linea arancione su una sezione** — *Stessa colonna*: si impila nella colonna di quella sezione, sopra o sotto di essa;
  - un **contorno arancione** con una linea su un lato — *Accanto*: una nuova colonna accanto a essa, da quel lato (fino a tre
    colonne in una riga).
- Trascina il **bordo tra due colonne** per impostarne la larghezza, e il **bordo inferiore** di una sezione per impostarne l'altezza
  (fai doppio clic su quel bordo per annullare).
- **Gli elementi della barra di stato** *(v2.9.2)*: mentre è sbloccato, la barra di stato della mappa mostra ogni elemento come un chip — toccane uno per
  mostrarlo (✓) o nasconderlo (+): GPS / RTK, Batteria, WiFi, 4G, Stato, Avanzamento del taglio, Posizione, Ultimo taglio completato. Il Controllo remoto
  mantiene una propria scelta per le sue viste della telecamera; un telefono e un computer mantengono ciascuno la propria.
- Il layout viene salvato sul Toolkit, così ogni browser mostra la stessa pagina. Un telefono mostra una sola colonna, nello stesso
  ordine; girato in orizzontale ne sfrutta la larghezza.
- **Ripristina layout** (visibile mentre è sbloccato) riporta la pagina com'era in origine.

**Su un telefono** *(v2.9.2)*, in verticale o in orizzontale, l'intestazione e le schede si trovano nel menu **☰** nell'angolo in alto
a destra — il selettore del robot e la sua connessione, le schede, 🔒 Layout, i pulsanti di aiuto e dell'account, e il collegamento
di questa rete — così la pagina inizia dall'alto.

## Barra di stato 🧰

Una barra compatta in alto, che compare anche sopra la telecamera a schermo intero e sopra la mappa:

- **Indicatore di precisione RTK** — verde = Fisso (precisione centimetrica), arancione = Float (approssimata), rosso = nessuna posizione — con il valore dal vivo, per es. ±0,02 m. Il colore è il verdetto del Toolkit da due letture, l'indicatore di posizionamento del robot e lo stato recente del ricevitore RTK stesso; quando non concordano, il testo al passaggio del mouse sul segnaposto dice quale ha deciso.
- Indicatore e percentuale della **batteria**.
- Parola di **stato** — In taglio, In pausa, Rientro alla base, In carica, Errore e così via.
- Icone **WiFi** e **4G** — quale collegamento sta usando davvero il robot.

- **% di avanzamento** del taglio in corso.
- **📡 velocità collegamento** — bit al secondo in tempo reale sul collegamento radio RTK.

## Dashboard 🧰

I riquadri **sopra la mappa** mostrano le stesse cose per esteso: **Batteria**, **Stato**, **GPS / RTK**,
**WiFi / 4G** (prima la riga WiFi, sotto quella 4G), **Posizione**, **Avanzamento del taglio** e **Ultimo taglio
completato**. Accanto al titolo Dashboard ci sono tre pulsanti: la 💡 **luce** rotonda — la stessa della
telecamera (accesa = luce accesa, scura = spenta, tratteggiata = il robot non ha ancora riferito lo stato della luce); toccala per cambiare
la luce, e vedi la **[scheda Controllo remoto](Remote-Tab-it)** per come il Toolkit la conferma con il robot — la
📷 **telecamera**, che apre la finestra della telecamera dal vivo di questo robot (anche in modalità flotta: solo questo robot, mai
la griglia), e 🎯 **centra**, che porta la mappa su questo robot. In modalità flotta ogni riga ha i suoi tre.

- **▾ / ▸ espande o riduce** la dashboard. Espansa mostra ogni riquadro; ridotta mostra solo i
  riquadri che hai tenuto, in un'unica striscia compatta con un conteggio — o solo la riga del titolo se non ne tieni nessuno.
- **Tocca un riquadro per tenerlo.** Con la dashboard espansa, un tocco tiene un riquadro per la vista ridotta e gli dà un
  bordo verde; tocca di nuovo per toglierlo. Niente caselle. Batteria, Stato e GPS / RTK sono tenuti
  all'inizio; toglili tutti e nessuno torna da solo.
- **Cosa viene ricordato e dove.** Aperta o chiusa è una scelta di visualizzazione, quindi viene ricordata su questo dispositivo —
  aperta su un computer, ridotta su un telefono finché non decidi altrimenti. I riquadri tenuti vengono salvati per
  quel robot sul server, così ogni browser e ogni telefono mostra la stessa striscia.
- **In modalità flotta** la dashboard è un albero: una riga per robot, ciascuna con i propri ▾ / ▸, colore del
  bordo, 💡 luce e riquadri. Il pulsante Dashboard riduce tutto l'albero a una sola riga (quanti
  robot); il pulsante di una riga riduce quel robot ai suoi riquadri tenuti.
- **I riquadri riempiono la larghezza** *(v2.9)*, e un riquadro con più cose da dire ottiene più spazio.
- **Minimale** *(v2.9)*, l'interruttore nell'intestazione della dashboard, mostra solo il titolo e il valore di ogni riquadro, su una riga quando ci stanno; i
  dettagli di un riquadro sono nel suo suggerimento. I telefoni partono in Minimale, e un telefono e un computer mantengono ciascuno la propria scelta.

Se la connessione al cloud Lymow non è in salute, l'intestazione lo dice con onestà —
«riconnessione in corso…», oppure «un'altra app sta usando questo account» quando qualcos'altro si è preso
l'unica connessione consentita al tuo account (vedi **[Risoluzione dei problemi](Troubleshooting-it)**).

## La mappa 🧰

Le tue zone RTK reali, disegnate sopra le immagini satellitari o la mappa stradale.

- **Satellite** e **Mappa stradale** si attivano in modo indipendente. Spegnili **entrambi** per nascondere
  del tutto lo sfondo e mostrare solo le tue zone — completamente offline, e molto più pulito su una
  connessione lenta. La stessa scelta vale per la mini-mappa nelle viste della telecamera.
- **🔓 Sblocca immagini** / **🔒 Blocca immagini** — le foto satellitari sono di solito spostate di qualche metro. Sblocca,
  **trascina la foto** finché non coincide con le tue zone reali, poi bloccala di nuovo. **Le tue zone
  non si spostano mai — solo l'immagine di sfondo**. L'allineamento è **un'unica impostazione per posizione e
  fornitore di immagini**: tutti i robot di quel giardino, ogni browser, le mini-mappe delle telecamere e il link per il telefono usano
  lo stesso (un robot senza posizione assegnata condivide un allineamento per l'intero account). Con
  **due o più basi RTK**, ogni base ha il proprio allineamento *(v2.8.0)* — vedi
  **[Basi RTK multiple](RTK-and-Link-Heat-Maps-it)**; l'etichetta accanto al lucchetto indica allora per quale base sono
  allineate le immagini.
- Il robot, la base e la stazione base RTK sono disegnati **in dimensione reale** (il robot è largo
  56 cm) e restano correttamente proporzionati mentre ingrandisci. Il robot scivola in modo fluido tra un
  aggiornamento GPS e l'altro invece di saltare.
- **📷 Icona telecamera** (in alto a destra) apre la vista dal vivo senza uscire dalla mappa. La telecamera non è più solo di visualizzazione: **Avvia taglio / Pausa / Riprendi**, **Alla base** (che diventa **⚠ Cancella errore** in caso di errore) e **Annulla attività** si trovano proprio sull'immagine, così puoi agire su ciò che vedi — cancellare un errore, mandare alla base, annullare — senza chiudere la telecamera. Un banner ti avvisa se il robot si è fermato per un errore. Un interruttore **Tieni la telecamera accesa** (nella finestra pop-up e nella sua schermata a schermo intero) mantiene attiva la vista dal vivo quando fai clic su un'altra finestra o la riduci a icona, invece di fermarsi per risparmiare dati — riguarda solo questa telecamera, mai il controllo remoto, e con il 4G continua a usare dati cellulari mentre la finestra è nascosta.
- **🎯 Centra sul robot** (subito sotto l'icona della telecamera) porta la mappa sul robot e ingrandisce
  su di lui — per quando ti sei spostato a guardare tutta la proprietà, o sei dentro una zona
  e non trovi la macchina. In modalità flotta, con più robot sulla stessa mappa, apre un elenco per farti scegliere su quale robot centrare; un robot che non ha ancora comunicato una posizione in tempo reale viene mostrato ma in grigio. Muove solo la mappa: il robot non viene toccato, e i tuoi overlay e
  l'allineamento delle immagini restano com'erano. Ingrandisce **soltanto**, quindi toccarlo quando sei già
  vicino ricentra senza riportarti indietro, e dopo non continua a seguirlo.

### Le impostazioni della mappa si ripiegano

Ogni comando della mappa sta in un unico riquadro **Impostazioni della mappa** sopra la mappa — lo sfondo e le
immagini (Satellite, Mappa stradale, fornitore, blocco delle immagini, mappe aggiuntive, ricarica) e le sovrapposizioni
(Tagliato, Mappa di calore precisione, Mappa di calore collegamento, Freschezza, Marcatura su errore). Si ripiega alla riga del titolo con il ▸
accanto al nome. Ripiegare nasconde i comandi, non il disegno: una sovrapposizione che hai attivato resta sulla
mappa. *(v2.9.2)* Aperto o chiuso viene salvato per tutti i telefoni o per tutti i computer, così tutti i tuoi telefoni mostrano lo stesso stato; all'inizio chiuso su un
telefono. A schermo intero la mappa riempie lo schermo e questi interruttori stanno sotto la barra di stato.

### Overlay della mappa

### Il selettore del robot

Il menu a tendina in alto sceglie quale robot sta controllando il Toolkit — ogni scheda lo segue. La
parola dopo il nome è la raggiungibilità di quel robot. Dalla **v1.48.2** viene ricontrollata mentre usi il
Toolkit, e finché sei connesso deriva dai dati che arrivano davvero da quel robot; prima
veniva letta una sola volta all'avvio e mai più, quindi un robot che in quel momento dormiva poteva
risultare **(offline)** per tutta la durata del Toolkit, con i suoi dati in tempo reale sullo schermo. Se lo stato
non può essere confermato, viene mostrato solo il nome anziché una parola che non si può garantire.

Una fila di interruttori controlla cosa viene disegnato sopra. Ognuno ricorda se l'hai lasciato attivo.

| Overlay | Cosa mostra |
|---|---|
| **Tagliato** | L'area effettivamente tagliata, così come la riporta il robot stesso — tratti mancati inclusi |
| **🛰 Mappa di calore precisione** | Quanto è buona la posizione GPS/RTK sulla tua proprietà |
| **📡 Mappa di calore collegamento** | Quanto è sano il collegamento radio stazione base RTK ↔ robot in ogni punto |
| **Freschezza** | Ogni zona colorata in base a quanto tempo è passato dall'ultimo taglio completo |
| **📍 Marcatura su errore** | Colloca un marcatore nel punto in cui un robot ha incontrato un codice di guasto scelto da te — nell'intera flotta |

**Mappa di calore precisione** e **Mappa di calore collegamento** hanno una pagina tutta loro:
**[Mappe di calore RTK e collegamento](RTK-and-Link-Heat-Maps-it)**. La **Freschezza** è spiegata in
**[Calendario e programmazione](Calendar-and-Scheduling-it)**.

### L'overlay Tagliato nel dettaglio

È quello che ti mostra **le strisce saltate e le sovrapposizioni**.

- Colora **il terreno che il robot dichiara di aver tagliato** — non una stima, e non una sottile scia di
  punti campionati. Usa il resoconto dell'area tagliata fatto dal robot stesso, la stessa cosa che disegna l'app
  Lymow, e include le **chiazze non tagliate rimaste dentro una zona**, che restano visibili
  così vedi esattamente cosa è stato saltato.
- **Si aggiorna mentre il taglio è ancora in corso**, così puoi guardare il prato riempirsi invece di
  aspettare la fine del taglio.
- Solo dove il robot taglia davvero (dentro le tue zone), in **blu** dove sta attraversando un
  corridoio, e **mai** dentro le aree vietate o in campo aperto.
- **La colorazione mostra solo ciò che il tuo robot ha riportato di aver tagliato.** Fino alla v1.48.1 una zona veniva
  riempita per intero nel momento in cui il robot diceva di averla finita — il che copriva terreno che il robot non aveva mai raggiunto:
  attorno agli ostacoli, strisce saltate, angoli in cui non riusciva a entrare. Dalla **v1.48.2** quel
  riempimento dell'intera zona non c'è più, quindi una zona finita può mostrare buchi reali. È voluto: un buco sulla
  mappa è un buco sul prato. Vale allo stesso modo per i tagli normali e per quelli incrociati.
- Mostra la **sessione di taglio in corso**, e sopravvive a pause e ricariche a metà taglio.
- **Dalla v1.47 un nuovo taglio cancella la colorazione solo per le zone che quel taglio taglierà davvero** —
  che venga dal Toolkit, dall'app ufficiale o da una programmazione. Taglia il davanti e il retro
  resta esattamente come l'hai lasciato. Prima della v1.47, qualsiasi taglio cancellava l'intera mappa di quel robot.
- **La passata incrociata di un taglio incrociato viene colorata con un colore tutto suo** (arancione per impostazione predefinita), sopra la
  prima passata, così una striscia che non ha ancora raggiunto risulta comunque tagliata sotto e si distingue.
  Il colore e la sua trasparenza si impostano accanto alla casella **Taglio incrociato** — vedi
  [Impostazioni di taglio](Cutting-Settings-Explained-it). Entrambi i colori restano sulla mappa dopo il taglio,
  anche dopo un annullamento e un rientro alla base.
- Il **campione di colore** accanto all'interruttore è il quadratino che mostra il colore scelto per la colorazione;
  cliccalo per cambiarlo. La tua scelta viene salvata per tutti i browser.
- Il **pulsante 🗑️** cancella la colorazione a mano. Quella cancellazione è **permanente** — non
  ricompare più tardi, e sopravvive ai riavvii — finché non tagli di nuovo.
- Spegnere l'interruttore **nasconde soltanto** la colorazione. La registrazione continua in sottofondo.
- Conservata **per ogni robot**, e sopravvive a spostamenti, zoom, riconnessioni, riavvii dell'app e cambio
  di robot.

**Tagli avviati dall'app ufficiale Lymow.** Quando un taglio viene avviato dall'app ufficiale — o da una
programmazione impostata al suo interno — il robot non dice mai al Toolkit quali zone coprirà quel taglio; riporta
solo le zone man mano che le finisce. I tagli avviati dal Toolkit non ne risentono. In pratica: se un
taglio avviato dall'app viene annullato a metà, il Toolkit non può sapere a quale zona appartiene quella colorazione
parziale, quindi viene cancellata all'avvio del taglio successivo invece di essere conservata. Le zone che vengono finite sono registrate
correttamente in entrambi i casi.

### Marcatura su errore in dettaglio 🧰

L'interruttore **📍 Marcatura su errore** colloca un **marcatore colorato e toccabile sulla mappa nel punto esatto in cui un robot ha incontrato un guasto** — così puoi andare direttamente nel punto problematico del tuo prato invece di indovinare dove si è verificato un errore.

- Apri il suo **⚙️** e scegli i **codici di errore o di avviso** che ti interessano (per esempio *E#44 — Paraurti bloccato*). L'elenco è lo stesso catalogo di guasti che il robot segnala, quindi non diverge mai. Premi **＋** per aggiungere un codice, **✕** per rimuoverne uno, poi **Salva**.
- I codici e il colore del marcatore sono **globali — si applicano a ogni robot**. Questa è la Modalità flotta: i guasti di ogni robot compaiono **in tempo reale** sull'unica mappa condivisa, e ogni marcatore è **etichettato con il robot** che lo ha generato (passa il puntatore su un marcatore, o toccalo, per vedere quale sia), così i marcatori sovrapposti non sono mai ambigui.
- Ogni guasto viene marcato **dove si trovava il robot** quando si è verificato — la stessa posizione della sua icona sulla mappa *(v2.9)*.
  Quando quel momento non riportava alcuna posizione, il marcatore usa l'**ultima posizione nota** del robot ed è contrassegnato come
  **approssimativo** (un contorno tratteggiato e una `~` sull'etichetta). Non inventa mai una posizione.
- **Ogni occorrenza viene marcata** *(v2.9)*. Lo stesso codice nello stesso punto si unisce in un solo marcatore (**E16 ×3**, con ogni
  orario nel suo popup); un altro punto riceve il proprio marcatore.
- I guasti vengono marcati dal momento in cui **attivi l'overlay**; non c'è marcatura retroattiva dei guasti più vecchi. I marcatori
  **restano dopo ricaricamenti e riavvii**, anche per i robot che non sono connessi.
- In Modalità flotta con due o più basi RTK, i marcatori si spostano con le zone del loro robot. Una mappa senza posizione GPS dice
  perché non può marcare, e se il flusso dei guasti non funziona lo segnala.
- Un unico **colore del marcatore** per tutti i guasti, impostato nel ⚙️ come gli altri colori della mappa, e salvato tra i browser. Tocca un marcatore per vedere il robot, il codice, l'ora e la posizione esatta.

### La mappa ricorda dove l'hai lasciata *(v1.47)*

Spostamento e zoom vengono conservati **per ogni robot**, quindi aprire il Toolkit ti riporta dov'eri
invece di allargare a tutto il giardino. Il **pulsante 🔄️**, subito sotto il pulsante schermo intero,
riporta la vista a tutto il giardino.

### Anteprima dell'angolo di taglio ✔️

Quando selezioni più zone insieme, le anteprime dell'angolo di taglio e del taglio incrociato disegnano **l'angolo
proprio di ogni zona** invece di forzare un unico angolo condiviso su tutte — così un'anteprima a scacchiera
su più zone è davvero accurata.

### Selezionare le zone da tagliare ✅

Tocca le zone sulla mappa per selezionarle.

- **Nessun limite artificiale.** Il Toolkit ti lascia selezionare e tagliare **qualsiasi** zona — comprese zone
  su più di una mappa, e zone che hai appena unito nell'app ufficiale e che non hanno ancora
  un nome. Non disattiva né blocca zone come «non raggiungibili». Una zona si può tagliare ogni volta che
  il **robot** la ha abilitata, che è la stessa regola usata dall'app ufficiale. Se il robot
  davvero non riesce ad arrivare da qualche parte, è *lui* a segnalare «Zone not reachable» — quella decisione spetta al
  firmware Lymow, non al Toolkit.
- **Rinomina una zona — senza bisogno del Bluetooth.** Seleziona una zona e premi **Rinomina zona**. Il nuovo nome
  arriva al robot tramite il cloud (lo stesso canale usato dall'app ufficiale), e il Toolkit
  **rilegge la mappa** per confermare che sia stato applicato prima di dire fatto. Comodo per dare un nome a una zona appena
  unita. La rinomina compare anche nell'app ufficiale.

Altro: **[Mappe, zone e backup](Maps-Zones-and-Backups-it)**.

## Barra dei comandi flottante 🧰 — questa muove il robot vero

Tre grandi pulsanti ancorati in fondo allo schermo, così restano fermi mentre scorri:

- **Avvia taglio / Pausa / Riprendi** — un unico pulsante che segue lo stato del robot. Se un taglio **si è interrotto
  a metà** — è tornato a ricaricarsi, oppure il suo rientro automatico in caso di errore l'ha riportato a casa — qui si legge
  **Riprendi**, non Avvia taglio, perché il lavoro non è finito. (Avvia taglio in quel caso comincerebbe un
  taglio tutto nuovo e butterebbe via il resto del lavoro.) Mentre il robot **sta guidando verso la base**
  l'unica scelta è **Pausa**.
- **🏠 Alla base** — lo manda a casa, proponendo *Alla base: ricarica e riprendi* oppure *Alla base e annulla: torna a casa, abbandona*.
  Diventa automaticamente **⚠ Cancella errore** quando il robot ha un errore, così puoi cancellarlo
  dallo stesso punto.
- **Annulla attività** — ferma il taglio dov'è, senza rientrare alla base. Resta disponibile per un
  taglio non finito fermo sulla base, così puoi buttarlo via invece di riprenderlo.

Un taglio non finito compare anche come **Taglio in attesa** con quanto è avanzato, al posto del risultato del
taglio precedente.

**Gli avvisi in questa pagina riguardano solo gli errori** — errori e avvisi del robot, e i tentativi del Toolkit
di cancellarli e riprendere. Gli eventi di routine (taglio avviato, rientrato alla base, impostazioni scritte) finiscono
nel **[Registro eventi](Advanced-Data-Tab-it)** senza interromperti.

Ogni azione che conta (Avvia, Annulla, Alla base) chiede prima una rapida conferma, e le
conferme compaiono al **centro dello schermo** così non possono nascondersi dietro nulla.

## Impostazioni del robot — accanto alla mappa ✂️

Le quattro impostazioni con cui viene eseguito ogni taglio stanno in una colonna tutta loro **a destra della mappa** su uno
schermo largo (sotto di essa sul telefono): **Altezza di taglio**, **Velocità delle lame** (Eco / Standard / Power / Turbo
come quattro pulsanti), **Velocità di taglio** e **Distanza tra le passate**. **Salva** chiede **Zone selezionate** o **Tutte le zone**
quando ci sono zone selezionate; senza nulla di selezionato salva in tutte le zone *(v2.10.3)*. Rilegge i valori dal
robot prima di dire che sono stati applicati. Mentre è visibile la vista **Tabella** delle Impostazioni di taglio *(v2.14.5)*, questa colonna
è nascosta — le sue quattro impostazioni sono le prime colonne della tabella — e la mappa e la tabella occupano tutta la larghezza; durante
un taglio resta solo **Solo questo taglio**. Torna quando passi a Modulo o chiudi il pannello.

### Solo questo taglio *(v2.13.1)* ✅

Mentre un taglio è in corso, un riquadro **Solo questo taglio** sta in cima alle Impostazioni del robot: **Altezza di taglio**, **Velocità delle lame**
e **Velocità di taglio** per il taglio in corso — ogni sua zona — senza toccare le impostazioni salvate delle tue zone. Sono
le impostazioni «attività in corso» dell'app ufficiale. Premi **Applica a questo taglio**: se il robot sta tagliando, il Toolkit
**lo mette in pausa, applica la modifica e lo fa riprendere**; se è già in pausa, la modifica viene applicata e il robot **resta in pausa** finché
non lo fai riprendere tu quando sei pronto. Il riquadro dice se il robot ha **accettato o rifiutato** la modifica — decide il robot,
il Toolkit non dice mai soltanto «inviato». Un robot fermo per un errore va prima sbloccato cancellando l'errore.

## Impostazioni di taglio ✂️

Il riquadro **Taglio e programmazione** — sotto la mappa su uno schermo largo, dopo le impostazioni del robot su un telefono —
contiene il pulsante **Parametri di taglio**, **Programma un taglio**, **Multipassata (recupero)** e **Regola lo scostamento dell'angolo
di taglio**. I parametri di taglio aprono tutto il resto di *come* taglia, in quattro gruppi che si
aprono e si chiudono con il ▸ accanto al loro nome — **Schema di taglio** (schema, angolo,
ordine di taglio, anteprima dal vivo delle strisce), **Ostacoli**, **Perimetro** (giri del bordo e direzione) e
**Impostazioni dei corridoi**. Ogni gruppo ricorda se l'hai lasciato aperto, su questo dispositivo. Un solo
pulsante **Salva** conserva ciò che hai cambiato, e il robot lo usa dal tuo prossimo taglio.

**Modulo o Tabella** *(v2.13)*: l'interruttore in cima a Impostazioni di taglio. **Modulo** è il pannello descritto sopra.
**Tabella** mostra ogni zona come una riga e ogni impostazione di taglio come una colonna, con una riga **Tutte le zone** in alto, così
puoi confrontare le zone e cambiarne diverse insieme — premi Salva e ogni cella modificata va alla sua zona, una modifica nella
riga Tutte le zone a ogni zona. Il valore proprio di una zona è segnato in verde, una cella non salvata in arancione (un conteggio accanto
all'interruttore dice quante sono), e l'angolo di incrocio compare solo su una riga Scacchiera. Tocca il nome di una colonna (sul telefono, il nome di
un'impostazione) per **ordinare** le zone in base a essa, e tocca di nuovo per invertire l'ordine *(v2.14.5)*; oppure trascina una zona dalla sua maniglia **⇅** per
metterla dove vuoi. L'ordine viene ricordato per ogni browser e telefono e non cambia l'ordine in cui il robot
taglia. Passa sopra o tocca il nome di una zona per vedere **le sue linee di taglio** con l'angolo mostrato dalla tabella; mentre cambi il suo Angolo delle
strisce, il Motivo o l'Angolo di incrocio, l'immagine sta accanto alla casella e segue quello che scrivi — sul telefono, sopra la
tastiera *(v2.14.5)*. Sul telefono la griglia si gira di lato con i nomi delle impostazioni fissati; in Modalità flotta ogni
robot ha la sua tabella. La scelta viene ricordata.

C'è una regola che decide se un'impostazione viene salvata su zone specifiche o su tutto, e
vale la pena capirla prima di cambiare qualsiasi cosa:

👉 **[Impostazioni di taglio spiegate](Cutting-Settings-Explained-it)**

## Taglio multipassata (recupero) ⧉ 🧰

Per erba alta o trascurata: taglia le zone selezionate **più volte in un'unica sessione**, ogni passata alla
**propria altezza di taglio**, così abbassi l'erba gradualmente invece di scalparla.

- Attiva **⧉ Multipassata (recupero)** sotto i comandi della mappa.
- Trascina **Numero di passate** (1–9) — compaiono altrettante barre di altezza di taglio, una per passata.
- Se vuoi, spunta **Taglia ogni passata con un angolo diverso** per una finitura incrociata più pulita.
- **Perimetro (bordo)** decide quando viene tagliato il bordo: **Ogni passata (consigliato)** (predefinito),
  **Solo prima passata** oppure **Solo ultima passata**.
- Ogni passata può avere anche la propria **distanza tra le passate**, **velocità di taglio**, **velocità delle lame** e
  **motivo** — non solo l'altezza. Ogni passata viene impostata sul robot e confermata prima che inizi a
  tagliare, e se una passata non può essere impostata la sessione **si ferma e ti dice quale impostazione non è riuscita**
  invece di tagliare con le impostazioni della passata precedente.
- Premi **Avvia taglio**. Gira **sul tuo computer** — puoi chiudere la pagina. La scheda di avanzamento
  mostra **Passata X/N** e la percentuale complessiva.
- **Non torna a casa tra una passata e l'altra.** Normalmente il robot rientra alla base nel momento in cui un taglio
  finisce; tra le passate quel viaggio non taglia nulla, quindi il Toolkit fa ripartire la passata successiva da dove
  si trova il robot. Se la batteria è davvero scarica, gli è permesso andare a ricaricarsi come al solito.
- L'altezza di taglio e l'angolo salvati vengono **ripristinati automaticamente** quando la sessione finisce o viene
  annullata.
- **Ore di Non disturbare** *(v2.13)*: se iniziano a metà sessione, l'attività del robot viene lasciata com'è (il robot si mette in sosta
  per quelle ore), la passata successiva aspetta che finiscano, e se il robot non ha proseguito da solo qualche minuto
  dopo la loro fine, il Toolkit lo rimanda fuori a finire. Il Registro eventi dice quando le ore sono iniziate.

## Usa più mappe 🧩 🧰

Sovrapponi le zone di un'altra mappa salvata a quella attuale, tocca le zone su **entrambe** le mappe
nell'ordine che vuoi, e tagliale tutte in un'unica sessione. Entrambe le mappe devono usare la stessa base e la stessa stazione base RTK
perché coincidano. L'app ufficiale non può affatto tagliare su più mappe.
Vedi **[Mappe, zone e backup](Maps-Zones-and-Backups-it)**.

## Sicurezza con più robot 🔒 🧰

Se hai più di un robot, la mappa di ciascuno è tenuta isolata. Cambiando robot compare
**«Caricamento della mappa attuale di questo robot…»** finché non è arrivata la mappa in tempo reale di quel robot, così un
comando non può mai essere inviato sulla mappa di un altro robot — cosa che potrebbe far perdere la
posizione a un robot.

## Completamento, storico e notifiche 🧰

- **Completamento accurato.** Quando un taglio finisce, il Toolkit legge il **rapporto di fine lavoro del robot
  stesso** — così ottieni l'esatta percentuale di completamento e se è **Completato** o
  **Annullato**, non una stima. Ogni taglio finito (percentuale, area, durata) viene salvato nel
  tuo storico.
- **Notifiche** nel momento in cui il robot inizia a tagliare, va in pausa, riprende, torna verso la
  base o inizia a caricarsi — più gli avvisi del robot stesso, come pioggia rilevata → rientro alla
  base, problemi di ricarica e nuovo firmware disponibile.

## Diagnostica in tempo reale 🧰

Sotto la mappa: **stato di motore e lame** (surriscaldamento, inceppamento/resistenza, sovracorrente, bloccato,
sollevamento/inclinazione) in parole semplici, più le letture **RTK/GPS** e **rete/cellulare**. Il set completo
è in **[Dati avanzati](Advanced-Data-Tab-it)**.
