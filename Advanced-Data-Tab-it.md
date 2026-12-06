🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Scheda Dati avanzati

Tutto ciò che è avanzato in un unico posto, in sezioni richiudibili. Niente di quello che c'è qui serve
per il taglio di tutti i giorni — ma è qui che guardi quando qualcosa è andato storto, ed è ciò che rende
buona una segnalazione di bug.

## Cronologia tagli e totali complessivi 🧰

I tuoi tagli completati e i totali progressivi: area tagliata, tempo impiegato, tagli completati.

**Scaricala.** La sezione Cronologia tagli ha un **Intervallo di esportazione** — Oggi, Questa settimana, Ultimi 30 giorni, Tutti, o un da/a personalizzato — con **📋 Copia · ⬇ CSV · ⬇ TXT**. Il file è organizzato in tre parti: i tuoi **totali complessivi**, **ogni taglio** dell'intervallo (data, zone, area, %, tempo e batteria usata) e un **dettaglio per zona**. Le impostazioni per zona sono le tue impostazioni della mappa **attuali**, perché il robot memorizza quali zone ha tagliato ogni passata e la relativa area/tempo/%, ma non le impostazioni usate in quel momento. Un'esportazione grande di **Tutti** legge tutta la cronologia nel cloud, quindi può richiedere un momento — i pulsanti mostrano un indicatore di caricamento e restano disattivati finché il file non è pronto, così basta un tocco.

## Diagnostica in tempo reale 🧰

- **Stato motore e lame** — i problemi di trazione e lame che il robot segnala, in parole semplici:
  surriscaldamento, inceppamento/resistenza, sovracorrente, bloccato, sollevamento/inclinazione. Qui ci sono
  anche la temperatura del motore e l'assorbimento di corrente; una corrente alta significa che il motore sta
  lottando contro qualcosa.
- **Computer del Toolkit** — spazio libero sull'unità in cui si trovano i dati del Toolkit, in tempo reale. Diventa
  rosso sotto i 2 GB: su Home Assistant è la soglia sotto la quale gli aggiornamenti dei componenti aggiuntivi non
  vengono più offerti e il database può guastarsi. Questo pannello si apre anche quando la pagina Archiviazione di
  Home Assistant non lo fa.
  Indica anche quando l'unità è in **sola lettura** (Linux lo fa dopo un errore del disco: l'unità potrebbe essere
  in avaria): allora non si può salvare nulla, e i comandi al robot partono comunque ma segnalano che nessun backup è stato conservato.
- **RTK / GPS** — qualità della posizione (Nessuna posizione / Float / RTK fisso) come verdetto del Toolkit dall'indicatore di posizionamento del robot e dalla lettura recente del ricevitore RTK stesso (una nota dice quale ha deciso quando non concordano), precisione orizzontale in metri, satelliti seguiti per banda, rapporto segnale/rumore ed età dei dati di correzione dalla base (più bassa = più fresca e migliore).
- **Rete / cellulare** — su quale collegamento si trova il robot, nome e segnale della rete Wi-Fi, segnale LTE, stato
  della SIM.
- **Tutto (tutti i campi decodificati)** — ogni valore che il robot invia, grezzo. Utile quando qualcuno ti chiede di controllare
  qualcosa di specifico.

Passa il mouse sul **?** accanto a qualsiasi valore per una spiegazione in parole semplici di cosa significa.

## 🔋 Batteria e ricarica *(v1.46, rifatto nella v1.49)*

Una batteria fa tre cose diverse, e fino alla v1.49 questo registro riusciva a vederne una sola. Sapeva
se il robot era in carica, quindi **tutto il resto veniva registrato come fermo sulla base** — compresi
i tagli completati. Un taglio che aveva usato il 63% della batteria in due ore compariva come *«Sulla base, non in
carica — 99% → 36%»*, e si trascinava dietro anche il dato del consumo da fermo.

Taglio, ricarica e sosta sulla base ora sono tre cose separate.

**Taglio** — un'uscita dalla base, da quando la lascia a quando ci torna, compreso il viaggio di ritorno
e l'eventuale guida a distanza. Mostra quanto è costata quell'uscita: batteria usata all'ora e **quanto prato
ci hai fatto**, nelle tue unità. Quest'ultimo numero è quello da tenere d'occhio nel corso di una stagione — un calo del prato tagliato per
punto percentuale di batteria è il modo in cui lame smussate, erba folta o un pacco batteria che invecchia si fanno notare prima di
sorprenderti.

**Ricarica** — un rifornimento completo, dalla percentuale con cui il robot è rientrato fino alla carica completa, su una sola riga. Un
Lymow sulla base non si carica fino al 100% e poi si ferma: scende di qualche punto percentuale, si ricarica un po', e
ripete, spesso decine di volte al giorno. Una vera ricarica è distribuita su molti di questi cicli, quindi vengono
rimessi insieme — pause comprese, perché quel tempo fa parte di quanto ci è voluto. Un piccolo rabbocco su un
pacco già carico non conta come ricarica.

**Sulla base** — il lento consumo da fermo, misurato solo sul tempo davvero trascorso in sosta.

Sotto a questi, la cronologia completa di connessioni e disconnessioni è conservata esattamente come prima, perché è ciò che
rende leggibile un guasto di ricarica: ogni errore che il robot ha segnalato in quel momento è mostrato sulla sua riga,
e questo trasforma *«di nuovo l'errore 51»* in *«errore 51 dopo quaranta minuti di carica»*.

Si apre con un riepilogo in parole semplici dell'ultimo giorno, per esempio:

> Il taglio ha usato circa il 27% di batteria all'ora in 2 uscite. La ricarica ha impiegato circa 1,2 ore per
> recuperare il 63%. Fermo sulla base perde circa il 3% all'ora. Un errore è stato segnalato due volte durante la carica:
> Charging not detected.

Le righe registrate **prima della v1.49** restano come sono e non contano per nessuno dei due dati — non possono
dire quale delle due cose erano, e tirare a indovinare rimetterebbe il taglio nel numero della base. Spegnere
e riaccendere **Registra ricarica** avvia un registro pulito.

Una riga per ogni **cambiamento** dello stato di carica, mai una per lettura, così un robot fermo per una settimana non
riempie il file. La registrazione è attiva per impostazione predefinita: legge dati che il robot sta già inviando, quindi non aggiunge
traffico cloud. C'è un interruttore per fermare le nuove righe e un 🗑 per cancellare la cronologia.

## ☁️ Traffico cloud 🧰 *(v2.8.1)*

Quanto il Toolkit comunica con questo robot tramite il cloud Lymow:

- **Messaggi inviati nell'ultima ora.**
- **Modalità** — cosa sta facendo in questo momento, in una riga:
  - **In standby** — disconnesso, nulla inviato, come l'app ufficiale quando è chiusa; il prossimo messaggio di Lymow lo riattiva.
  - **Fermo** — nulla da rilevare, nulla inviato; in standby entro un minuto.
  - **In carica** — la batteria viene letta ogni 5 minuti per la tua notifica *Carica completa*.
  - **In taglio** — un messaggio ogni 30 secondi (il robot invia da solo posizione e stato); con una mappa di
    calore attiva, ogni lettura RTK fatta dalla scheda del robot; con solo una protezione attiva, una ogni 15 secondi.
  - **Questa pagina è aperta** — stato ogni 3 secondi, e la colorazione delle aree tagliate ogni 3 secondi mentre taglia.
  - **Non risponde** — il robot non risponde (spento, senza segnale): un messaggio al minuto, in standby dopo
    5 minuti, a meno che qualcuno non stia guardando.
- **Ultima risposta dal robot** e **Connessione** — connesso, o in standby, e perché viene mantenuto connesso («una
  programmazione del Toolkit sta per partire», «una protezione è in attesa di riprendere il taglio», …).

Quando il robot è fermo senza nulla da rilevare, il Toolkit si disconnette un minuto dopo e si riconnette nel
momento in cui Lymow dice che il robot è partito, ha ripreso o si è fermato per un errore, quando apri la pagina o invii un comando,
prima di una programmazione del Toolkit e per la telecamera. **Resta sempre connesso** (Impostazioni → Connettività)
lo mantiene connesso, come prima. In standby non significa «offline» per Home Assistant, che conserva gli ultimi valori.

## Registro eventi 🧰

**Conserva per (giorni)** *(v2.9.2)*: il Registro eventi, la Cronologia telemetria, Batteria e ricarica e il registro RTK hanno ciascuno una
casella **Conserva per** accanto al proprio interruttore. Ognuno conserva i suoi ultimi 1–365 giorni (30 se non lo cambi); le voci più vecchie
vengono rimosse ogni ora.

Una cronologia con data e ora di tutto ciò che è stato importante. In modalità flotta, **Mostra** sceglie **Robot di questa scheda** o **Tutti i robot** — gli eventi
di ogni robot in un unico elenco in ordine di tempo, con ogni riga che inizia con il nome del robot *(v2.15.0)*; un registro scaricato prende il nome
del robot di cui contiene gli eventi.

- Ogni **cambiamento in ciò che il robot sta facendo** — avviato, ripreso, in pausa, rientro alla base, sulla base,
  in carica, carica completa, in attesa, controllo remoto, aggiornamento — e **chi l'ha causato**: la parte del
  Toolkit che ha inviato il comando (quale pulsante, regola o protezione), oppure **non comandato dal Toolkit** quando
  l'ha fatto l'app ufficiale, un altro Toolkit sullo stesso account o il robot stesso. Un avvio dovuto alla
  programmazione propria del robot viene indicato come tale quando il robot lo segnala. *(v2.8.0)*
- Le righe di avvio, ripresa e fine **indicano le zone** — «2 zone su 5», «tutte le 5 zone» oppure «zone non ancora
  segnalate» seguito da una riga che le nomina non appena il robot le segnala — e marcatori colorati le rendono facili da trovare:
  🟢 avviato, 🟡 in pausa, 🟣 ripreso.
- Ogni **pausa di sicurezza, ripresa automatica e nuovo tentativo** — con la posizione e le letture che
  l'hanno provocata.
- Ogni **errore e avviso che il robot segnala, tradotto in parole semplici** — «Sovracorrente
  lame», «Robot bloccato», «Segnale RTK debole» e così via.
- **Eventi di connessione** — cadute del collegamento, riconnessioni e conflitti sull'account («Un'altra app sta
  usando la connessione di questo account Lymow»).
- **Cambi di base RTK**, con gli ultimi 4 caratteri di ciascun numero di serie e chi l'ha cambiata.
- *(v2.8.1)* **📤 Inviato al robot** — ogni comando che il Toolkit invia, indicando cosa l'ha inviato, così «non su
  comando del Toolkit» si può verificare confrontandolo con l'elenco. Ogni cambiamento in ciò che il robot sta facendo ora viene
  registrato nel momento in cui avviene (non solo quelli colti da un controllo periodico), la guida del robot dalla scheda Controllo remoto
  viene attribuita al Toolkit, un taglio avviato dalla programmazione del robot stesso viene indicato ogni volta, e un avvio che il robot
  annuncia un attimo dopo riceve una riga aggiuntiva.
- *(v2.8.1)* Righe per i **messaggi di Lymow stesso** (📲 «Il taglio è iniziato…»), **Avvisi ed errori salvati** e **Annulla
  i tagli non avviati dal Toolkit: attivo/disattivo**, e righe **😴 Disconnesso dal cloud finché non serve / ⏰ Ricollegato al cloud** con il motivo.

Ogni riga riporta la **data** oltre all'ora.

**Viene conservato su disco**, quindi sopravvive a un riavvio, a un aggiornamento o semplicemente alla chiusura del browser — il
registro che leggi al mattino contiene ancora la notte scorsa.

**Registra eventi** attiva o disattiva i codici di errore e di avviso del robot; **tutto il resto viene sempre
registrato** — avvii, arresti, rientri alla base, i comandi del Toolkit stesso e le azioni di sicurezza. La v2.8.0 l'ha attivato
una volta per tutti.
I codici transitori che vanno e vengono all'avvio (come «Location service init timeout») vengono registrati
con parsimonia per non inondare l'elenco.

**📋 Copia** prende ciò che è sullo schermo; **⬇️ Scarica (.txt)** salva l'intero registro in un file di testo —
è la singola cosa più utile da allegare a una [segnalazione di bug](Reporting-Bugs-and-Security-it).

## Registri RTK 🧰

Per rintracciare problemi della radio LoRa o della navigazione GPS.

- Una lettura in tempo reale di **bit al secondo** e **precisione** nell'intestazione.
- Un **registratore** opzionale che registra insieme i dati GPS e LoRa, **una riga per battito**. Continua
  a registrare **senza alcun browser aperto**.
- Dalla **v1.48.2**, mentre la registrazione è attiva il Toolkit interroga il robot **circa ogni 2 secondi**
  invece dei soliti 30 quando nessuno guarda — alla velocità massima a cui il robot risponde. È importante:
  prima, il registro mostrava quanto spesso *il Toolkit* chiedeva invece di quanto spesso *il tuo robot*
  riportava, quindi un robot che riportava velocemente sembrava identico a uno che riportava lentamente. **Usa
  sensibilmente più dati finché è acceso — spegnilo quando hai finito di registrare.**
- Ordinalo, filtralo per GNSS o LoRa, **📋 copialo** o **esportalo in CSV o TXT** — il download corrisponde
  alla scheda in cui ti trovi.
- Ogni riga inizia con **Robot** — quale macchina l'ha prodotta, così i registri di più macchine restano
  identificabili — seguito da **Stato**: cosa stava facendo quel robot in quel momento (In taglio, In pausa,
  Rientro alla base, In carica, Controllo remoto e così via). Lo stato è il contesto di cui il resto della riga ha bisogno. Una
  posizione debole mentre il robot è fermo sulla base sotto la grondaia è normale; gli stessi numeri durante
  **In taglio** sono il problema che stai cercando. Entrambe le colonne sono anche nei download CSV e TXT, con
  lo stato scritto per esteso.
- Poi l'ora del campione e le letture: la qualità della posizione come indicatore proprio del robot (**Qualità pos.**) e come verdetto del Toolkit (**Posizione** — l'indicatore alzato da una lettura recente del ricevitore RTK, il valore che la protezione di precisione giudica) fianco a fianco, precisione, età delle correzioni, portata LoRa per canale, stato della base e tasso di errore, **satelliti totali e per banda (L1/L2/L5)**, **rapporto segnale/rumore per banda**, **interferenze radio (CW)** e **guadagno del ricevitore (PAG)** per canale, e posizione.
- Anche i registri che hai registrato **prima della v1.41.1** mostrano entrambe le colonne — lo stato veniva sempre
  registrato, solo non veniva mostrato. Non serve registrare nulla di nuovo.

> Non sai cosa significa una colonna? Il **📖 glossario** (accanto alla versione nell'intestazione) definisce ognuna
> di esse, spiega ogni abbreviazione e descrive tutti i 113 codici di errore e avviso del robot.

Se il tuo robot perde a caso il collegamento RTK e vaga, accendi il registratore e lascialo andare —
poi esporta la finestra di tempo attorno all'incidente. Vedi anche il **registro delle cadute** automatico in
**[Mappe di calore RTK e collegamento](RTK-and-Link-Heat-Maps-it)**, che cattura le cadute da solo senza
che tu stia a guardare.

## Cronologia telemetria e scanner dei campi 🧰

Una cronologia scorrevole dei dati del robot, più strumenti di ricerca che analizzano i dati in tempo reale alla ricerca di campi nuovi o
sconosciuti — è così che il Toolkit continua a crescere man mano che il firmware del robot cambia.
**📋 Copia** prende l'intero risultato della scansione.

Sono strumenti di sola osservazione. Puoi eseguirli senza rischi e non cambiano nulla sul
robot.

## Cosa inviare con una segnalazione di bug

1. La tua **versione** (mostrata nell'intestazione).
2. Il **Registro eventi** — **⬇️ Scarica (.txt)** — che copra il momento in cui è andato storto.
3. Cosa ti aspettavi e cosa è successo invece, e l'ora in cui è successo.
4. Se riguarda RTK/collegamento: un'**esportazione del registro RTK**.

> ⚠️ **Prima di incollare in un posto pubblico:** queste esportazioni possono contenere le tue **coordinate GPS**,
> cioè la posizione della tua proprietà. Non incollare dati grezzi di mappa o posizione in una segnalazione
> pubblica. Vedi **[Segnalare bug e problemi di sicurezza](Reporting-Bugs-and-Security-it)**.
