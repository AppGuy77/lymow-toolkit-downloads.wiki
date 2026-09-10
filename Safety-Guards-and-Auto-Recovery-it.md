🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Protezioni di sicurezza e ripristino automatico

🧰 **Solo Toolkit.** Gira in sottofondo, osserva sia lo **stato** del robot sia i suoi
**codici di errore e di avviso**, e interviene da solo — mettendo in pausa il taglio quando le condizioni
peggiorano, e cancellando gli errori e riprendendo quando si tratta dei soliti falsi allarmi di tutti i giorni.

Configuri tutto in **[Impostazioni](Settings-Tab-it)**. Ogni opzione ha un **?** al passaggio del mouse che la spiega
in parole semplici, e ogni parte può essere attivata o disattivata in modo indipendente.

> ### ⚠️ Leggi questo prima di fare affidamento su una qualsiasi di queste funzioni
> - **Funziona solo mentre il Toolkit è in esecuzione.** Ecco perché il servizio in sottofondo
>   sempre attivo è importante. Toolkit spento = nessuna protezione.
> - **Non sostituisce la supervisione.** Nulla di tutto questo rende il robot sicuro da lasciare
>   vicino a persone, animali o mani. Vedi **[Sicurezza e responsabilità](Safety-and-Disclaimer-it)**.
> - **Il firmware del robot ha comunque l'ultima parola.** Si rifiuterà di muoversi finché un pericolo
>   reale — come essere sollevato o inclinato — persiste, qualunque cosa chieda il Toolkit. Ed è
>   esattamente così che deve essere.

---

## Ogni sistema di sicurezza ha il proprio interruttore

*(v1.55)* Ci sono tre sistemi indipendenti, e spegnerne uno non disattiva mai un altro:

| Sistema | Dove | Cosa fa |
|---|---|---|
| **Pausa automatica di sicurezza** | Impostazioni → Avvisi ed errori | Ferma il robot quando compare un guasto o una resistenza mentre sta ancora muovendosi |
| **Cancella i guasti e riprendi automaticamente** | Impostazioni → Avvisi ed errori | Cancella l'errore, attende, riprende, conferma, fino a **Tentativi** volte |
| **Protezione precisione RTK** e **protezione collegamento RTK** | Scheda Mappa | Mettono in pausa quando il fix o il collegamento radio peggiora, riprendono quando si ripristina |

Un'impostazione che richiede un altro interruttore è **disattivata finché quell'interruttore non è acceso, nella stessa schermata**, e altrimenti il Toolkit rifiuta di accenderla. Prima della v1.55 l'interruttore principale di Avvisi ed errori disattivava silenziosamente tutti gli altri quando era spento.

## Ogni guasto viene riavviato a meno che tu non lo escluda

*(v1.55)* In **Impostazioni → Avvisi ed errori**, un interruttore (**Cancella i guasti e riprendi automaticamente**), un numero di **Tentativi** (da 1 a 100 – non esiste «per sempre») e un'**Attesa prima del riavvio** coprono ogni guasto. L'elenco guasti mostra **ogni codice che il robot può segnalare**, raggruppato per la parte della macchina da cui proviene – **Lama e taglio, Trazione e ruote, Blocco / slittamento / ostacoli, Base / ricarica / batteria, Navigazione e percorso, RTK e posizionamento, Sensori e telecamera, Interno, Altri** – e ciascuno viene riavviato a meno che tu non lo spenga lì. Una riga può avere un proprio numero di tentativi invece di quello globale, così un urto del paraurti può riprovare una dozzina di volte mentre una telecamera guasta ne ha uno.

**Un errore DISATTIVATO non viene ignorato.** Il robot si ferma comunque, tu vieni comunque avvisato, e
finisce comunque nel Registro eventi. Il Toolkit semplicemente non lo riavvia al posto tuo — che è esattamente come si
comporta il robot senza il Toolkit installato.

### Attivi per impostazione predefinita

*(v1.55)* **Tutto**, tranne un arresto che non segnala alcun codice di guasto («Fermato, nessun codice di guasto segnalato» sotto Interno), che parte escluso perché non c'è nulla da consultare. Se avevi configurato singoli guasti prima della v1.55, i tuoi numeri di tentativi sono stati mantenuti come sovrascritture per riga.

### Errori che hanno sempre bisogno di te

**Sollevato, sollevamento bloccato, pendenza pericolosa, inclinazione eccessiva, fuori dai confini e due avvisi di sicurezza delle lame.** Finché uno di questi è attivo il Toolkit non invia **assolutamente nulla** al robot – non cancella l'errore, non lo riavvia e nemmeno lo mette in pausa. Il firmware si è fermato per un motivo, e un robot sollevato che riparte significa lame che girano dove ci sono le mani. Sono elencati sotto **Critico per la sicurezza**, bloccati, così vedi esattamente quali guasti spettano a te.

### Come funziona un riavvio

Il Toolkit **cancella l'errore**, aspetta il conto alla rovescia di **Attesa prima del riavvio**, invia **Riprendi**, e
ripete fino al numero di tentativi di quell'errore prima di arrendersi e avvisarti. Gli avvisi indicano l'errore effettivo —
es. *«Segnale telecamera perso (#32)»*.

Un riavvio non può far sparire per forza un errore reale. Se la causa è ancora lì il robot si ferma semplicemente di nuovo,
ed è a questo che serve il numero di tentativi.

**La ripresa viene confermata, non data per scontata** (v1.45.0). Inviare il comando e dichiarare successo non
è la stessa cosa del robot che si muove — prima della v1.45.0 il Toolkit faceva la prima cosa, e dopo un
piatto di taglio alzato solo circa un robot su quattro ripartiva davvero. Ora osserva lo
stato del robot stesso e **continua a reinviare finché il robot non sta davvero lavorando**, poi registra
l'esito nel registro eventi: **`resume_confirmed`** con il numero di tentativi che ci sono voluti, oppure
**`resume_not_confirmed`** con lo stato in cui il robot è rimasto bloccato. Se il tuo robot non riparte,
quella seconda voce è quella da cercare — e vale la pena includerla se lo segnali.

### Cosa è cambiato di posto nella v1.46

Queste avevano le proprie caselle e ora sono l'impostazione sulla riga del rispettivo errore. Le tue scelte esistenti
sono state conservate.

| Prima | Ora |
|---|---|
| Includi gli avvisi delle lame nel monitoraggio | Le righe W#11 / W#12 / W#13 / W#32 sotto **Lame e taglio** |
| Cancella automaticamente paraurti bloccato (E44) + Tentativi massimi di cancellazione E44 | La riga **Paraurti bloccato (#44)** sotto Ostacoli e paraurti |
| Tentativi massimi di riavvio (un unico limite per tutto) | Il numero di tentativi di ogni singolo errore |
| Con batteria scarica (#31), torna alla base | La riga **Batteria scarica (#31)** — torna a ricaricarsi, quindi non ha un numero di tentativi |

**Motore surriscaldato (#2)** e **Surriscaldamento lame (W#11)** prima della v1.46 venivano ritentati come qualsiasi altro errore
e ora aspettano te, a meno che tu non li attivi.

### Ripristino dopo errore RTK

*(v1.55)* Gli **errori** RTK e di posizionamento del firmware stesso sono righe sotto **RTK e posizionamento** nell'elenco guasti, riavviati se non esclusi come tutto il resto. Ciò che li rende speciali è invariato: un fix scadente è una condizione, non un evento, quindi il Toolkit attende che il fix torni e **resti** prima di ogni tentativo, e un tentativo trattenuto non costa nulla. È una cosa diversa dalle protezioni di precisione e collegamento qui sotto – quelle osservano la qualità misurata e mettono in pausa finché non si **ripristina**, senza contare nulla.

## 🛟 Alza il piatto per liberarsi

Un robot impantanato nell'erba folta di solito segnala **lame inceppate**; uno che tocca terra su un terreno irregolare
segnala **bloccato** o uno **slittamento ruote**. In entrambi i casi alzare il piatto di taglio normalmente è tutto quello che serve
per lasciarlo uscire.

Con questa opzione attiva, il ripristino diventa: **cancella l'errore → alza il piatto al massimo → riprendi**.
Poi torna alla tua altezza normale una volta che il robot ha tagliato **senza intoppi** per il tempo che hai
impostato — ogni nuovo errore fa ripartire quel conteggio, così il piatto non viene mai riabbassato direttamente nel punto
che l'aveva inceppato.

| Impostazione | |
|---|---|
| **Alza il piatto per liberarsi** | On/Off — **disattivo per impostazione predefinita**, perché cambia l'altezza di taglio sul tuo prato |
| **Tentativi con piatto alzato** | 1–5, predefinito **2** |
| **Torna all'altezza normale dopo** | Secondi di taglio senza intoppi, predefinito **90** |

- Usato **solo** per errori di inceppamento / blocco / slittamento. Un errore di paraurti, batteria, GPS o telecamera non alza mai il
  piatto — un piatto più alto non risolve nessuno di quelli.
- **Limitato di proposito.** Esauriti i tentativi il Toolkit si ferma, lascia il robot in pausa e
  ti avvisa. Una lama davvero inceppata, o un robot davvero bloccato anche alla massima altezza, non
  deve essere ritentato all'infinito.
- L'altezza viene **sempre rimessa a posto** — anche se il taglio finisce, se annulli, o se il Toolkit si riavvia
  a metà del salvataggio. Non viene mai lasciata alzata.
- Ogni alzata e ogni ritorno finiscono nel **Registro eventi** con le altezze e il numero del tentativo.

## Resistenza delle lame — inceppamento, blocco, sovracorrente, surriscaldamento

Rileva una lama in difficoltà o ferma **anche quando il robot segnala ancora di essere «In taglio»**.
Mette in pausa il robot e ripristina con le stesse impostazioni di cui sopra.

È questa che salva un motore delle lame dal cuocersi nell'erba bagnata e fitta.

## Paraurti bloccato (errore 44 / «E44»)

Il **falso allarme** più comune su queste macchine. Quando è attivo, il Toolkit **lo cancella e
riprende**, ritentando ogni pochi secondi — decidi tu quanti tentativi, oppure illimitati.

Dalla v1.45.0 aspetta prima il tempo di **Attesa prima del riavvio (secondi)**, come ogni altro errore. Prima
cancellava all'istante qualunque cosa avessi impostato lì, il che faceva sembrare rotta l'impostazione.

## Bloccato / resistenza («Si sta liberando»)

Mette in pausa il robot quando sta lottando per liberarsi, invece di lasciarlo consumarsi.

*(v1.56.4)* **«Escaping» è la manovra del robot stesso**, quindi il Toolkit non lo mette più in pausa nell'istante in cui inizia. Quando il robot urta qualcosa e indietreggia per liberarsi, ha **30 secondi** per uscirne da solo prima che la regola di resistenza lo metta in pausa, proprio come fa l'app ufficiale. Un robot ancora bloccato dopo quel tempo, o che segnala un vero codice di blocco o inceppamento, viene messo in pausa subito come prima. È questo che stava dietro alle «pause casuali che non so spiegarmi», soprattutto dove il segnale RTK è debole e il robot devia e slitta di più: interrompere quella manovra nell'istante in cui iniziava poteva lasciare il robot fermo senza alcun errore mostrato e senza notifica dall'app Lymow. Il registro eventi annota ogni manovra — «si sta liberando», poi il robot che si libera oppure la pausa — e per ogni pausa inviata dal Toolkit nomina che cosa ha messo in pausa il robot (una pausa senza un motivo del Toolkit è indicata come l'app ufficiale, Home Assistant o un secondo Toolkit sullo stesso account). Uscire dal controllo remoto non mette più in pausa un taglio che non è mai stato sotto controllo remoto.

## 🛰 Protezione precisione RTK

Mette in pausa il taglio quando **la qualità della posizione peggiora** — cielo poco visibile, posizione che deriva — e riprende
quando si ripristina, così non taglia mentre non è sicuro di dove si trova.

Scegli tu cosa la attiva:

- un cursore **«precisione peggiore di»**
- **pausa con posizione Float**
- **pausa su Nessuna posizione** (nessuna posizione satellitare, o Punto singolo semplice preciso al metro). Giudicata da due letture: l'indicatore di posizionamento del robot e lo stato del ricevitore RTK stesso, richiesto dalla protezione ogni pochi secondi — una lettura recente Fisso o Float del ricevitore conta come posizione, perché l'indicatore da solo mostra Punto singolo per 5-30 secondi dopo ogni partenza dalla base mentre il ricevitore resta Fisso con precisione centimetrica (v1.56.3)

*(v1.55)* **La pausa su Float funziona con i numeri reali di qualità del fix del robot.** Le versioni precedenti leggevano un fix Float come «RTK fixed» (il robot riporta 0 = nessun segnale, 1 = punto singolo, 2 = RTK Float, 3 = RTK Fixed), così la regola Float non poteva mai scattare e ogni schermata mostrava un fix Float in verde. Un fix Float ora si mostra come Float, in arancione, ovunque. La protezione riporta anche cosa ha fatto: una pausa che il robot ignora viene registrata come `rtk_pause_unconfirmed`, e un Float o Nessun fix entro il raggio di tolleranza della base come `rtk_guard_blocked` con il motivo. Finché una protezione è armata il robot viene controllato ogni 5 secondi.

Le soglie possono essere impostate **per zona o per corridoio** — severe accanto a una strada, permissive in campo aperto —
con un **raggio di tolleranza attorno alla base** dove il controllo viene saltato (la posizione è normalmente scadente
proprio alla base, e senza la tolleranza il robot non potrebbe mai uscire). Vedi
**[Mappe di calore RTK e collegamento](RTK-and-Link-Heat-Maps-it)**.

Ogni pausa e ogni ripresa vengono **registrate con la posizione e la precisione** di quel momento.

## 📡 Protezione collegamento RTK

Una protezione **separata e indipendente** che mette in pausa il taglio nel momento in cui **il collegamento radio tra la
stazione base RTK e il robot cade**.

È il caso in cui un robot smette di ricevere le correzioni e **deriva fuori dai confini**,
ed è un problema diverso da una posizione satellitare scadente — ecco perché è una protezione diversa.

- **Si ferma sul posto**, aspetta, e **riprende da sola** una volta che il collegamento è tornato stabile.
- Di proposito **non rientra alla base da sola**, perché anche il rientro ha bisogno del collegamento.
- Opzionale: *pausa anche quando il collegamento è solo debole*, non solo quando è caduto del tutto.
- **Per zona e per corridoio:** le zone d'ombra LoRa seguono il terreno, e in molte di esse il robot
  si orienta bene con la telecamera — quindi ogni zona o corridoio può essere impostato su **Pausa normale**, **Solo con
  perdita totale** (ignora lì un collegamento debole), oppure **Non mettere mai in pausa qui**. Dove si sovrappongono vince
  la più severa, e un'impostazione per zona può solo essere più permissiva di quella globale.
- **Salta vicino alla base:** una base in un garage o in un fienile è una zona d'ombra permanente; puoi dire alla
  protezione di lasciare in pace il robot entro una certa distanza da lei, così smette di restare bloccato proprio
  nell'unico posto da cui deve poter uscire.

Entrambe si impostano nella 📡 **Mappa di calore collegamento ⚙️** della mappa — vedi
**[Mappe di calore RTK e collegamento](RTK-and-Link-Heat-Maps-it)**.

Usala insieme alla protezione precisione, da sola, oppure nessuna delle due — collaborano, quindi non si
contendono mai il momento in cui riprendere. Ogni pausa e ogni ripresa vengono registrate con la posizione e
i valori del collegamento.

## Batteria scarica (#31) → torna alla base

Un errore di batteria scarica manda il robot a **ricaricarsi e poi riprendere da solo**, invece di lasciarlo
abbandonato da qualche parte nel giardino.

---

## 🏠 Il «torna alla base in caso di errore» del robot stesso

Il tuo robot ha una **sua** impostazione che lo manda a casa nel momento in cui incontra un errore qualsiasi. È la stessa
impostazione dell'app ufficiale Lymow, e ora il Toolkit la mostra e la imposta (**Impostazioni → Sicurezza**)
così le due non possono mai essere in disaccordo.

**Ha la precedenza sulla ripresa automatica, e vince sempre.** Il robot agisce entro pochi secondi da un errore, mentre
la ripresa automatica aspetta di proposito (15 secondi per impostazione predefinita) prima di cancellare e riprendere. Quindi con questa
attiva, il risultato abituale è un robot trovato **in carica sulla base con un taglio incompiuto** invece di
uno che è ripartito da solo.

- Lasciala **attiva** se preferisci che un robot in difficoltà si parcheggi al sicuro a casa.
- **Disattivala** se vuoi che la ripresa automatica lo faccia ripartire dove si è fermato.

Dato che le due non possono funzionare insieme, **attivare Attiva pausa automatica di sicurezza la disattiva sul
robot** — lo invia davvero, e mostra l'interruttore bloccato su Off con il motivo. Prima della v1.45.0 il
Toolkit diceva di averlo fatto ma non inviava nulla, così il robot continuava a tornare a casa da solo mentre
lo schermo diceva il contrario.

In entrambi i casi, il Toolkit registra il passaggio di consegne nel registro eventi.

**Se poi rimandare fuori il robot è una decisione tua, non del Toolkit.** Dalla v1.46.2, un
taglio incompiuto viene ripreso dopo la ricarica solo quando **Attiva ricarica automatica e riprendi** è attivo
(**Impostazioni → Ricarica automatica**, memorizzato sul robot) — ed esce al **tuo** livello di «Riprendi dopo la
ricarica al». Con quell'impostazione disattivata, il taglio resta parcheggiato finché non lo riprendi tu.

**Il rientro è un'istruzione.** Se mandi il robot a casa con il pulsante Base, resta a casa anche
con ricarica automatica e riprendi attivo. Solo **Riprendi**, o l'avvio di un nuovo taglio, lo manda di nuovo
fuori. Prima della v1.46.2 il Toolkit poteva farlo uscire di nuovo da solo una volta ricaricato — anche
quando l'avevi fatto rientrare di proposito, per toglierlo dalla pioggia.

## 📡 Segnale RTK debole (#15)

Il segnale RTK debole è una **condizione, non un evento isolato**. Cancellare l'errore mentre il segnale è ancora
debole lo fa semplicemente ricomparire, quindi dalla v1.46.2 il ripristino **aspetta che la posizione torni e resti
stabile** prima di cancellare. I tentativi trattenuti durante l'attesa **non contano nel tuo limite di tentativi**, così un
robot che perde la posizione sotto un albero per qualche minuto non viene dato per perso dopo tre tentativi.

Il suo interruttore e il numero di tentativi stanno con gli altri controlli RTK, in **Mappa di calore precisione** sulla Mappa — non
nell'elenco Avvisi ed errori.

## Cosa viene registrato

Ogni pausa di sicurezza, ripresa automatica e tentativo finisce nel **Registro eventi** in
**[Dati avanzati](Advanced-Data-Tab-it)**, con data e ora, la posizione e le letture che
l'hanno attivato. Le azioni di sicurezza vengono **sempre** registrate, anche se hai disattivato il flusso
generale di errori/avvisi.

**Il registro viene conservato su disco.** Sopravvive a riavvii, aggiornamenti e alla chiusura del browser — così «cosa ha
fatto il Toolkit alle 3 di notte?» è una domanda a cui puoi davvero rispondere la mattina dopo.

**📋 Copia** su quel registro è ciò da allegare a una segnalazione di bug.

## Configurazione iniziale consigliata

| Protezione | Consigliato |
|---|---|
| Cancella i guasti e riprendi automaticamente | **Acceso**, **Tentativi** circa 5; escludi ogni guasto che preferisci guardare prima di persona |
| Resistenza delle lame | **On** |
| Protezione precisione RTK | **On**, permissiva a livello globale, severa nelle zone vicino a strade o dislivelli |
| Protezione collegamento RTK | **On** se ti è mai capitato che il robot andasse offline a metà taglio — poi escludi le zone d'ombra specifiche che hai confermato sulla mappa di calore collegamento |
| Batteria scarica → base | **On** |
| Alza il piatto per liberarsi | **On** se tagli erba alta o terreno irregolare — 2 tentativi, ritorno dopo 90 s |

Inizia in modo prudente, poi guarda il **Registro eventi** dopo una settimana. Se una protezione mette in pausa
di continuo, il problema non è la protezione — ti sta dicendo qualcosa di vero su quel punto.

---

## ⚠️ Aiuta a migliorarlo

Il ripristino dagli errori ha bisogno di **riscontri dal mondo reale** — là fuori ci sono più codici di errore di quanti
un singolo prato ne produrrà mai. Se il tuo robot dà un codice e il Toolkit lo gestisce bene, o
lo gestisce male, per favore dillo:

- **Quale codice** era (il Registro eventi lo indica)
- **Cosa è successo** — si è ripristinato, è andato in loop, o si è arreso?
- **Cosa ti aspettavi**

Pubblicalo nel [gruppo Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) o apri una
[segnalazione](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). È
davvero così che la logica di ripristino migliora.
