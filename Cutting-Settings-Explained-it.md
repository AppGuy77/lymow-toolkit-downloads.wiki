🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Cutting-Settings-Explained-pt) · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · [🇵🇱 Polski](Cutting-Settings-Explained-pl) · [🇭🇷 Hrvatski](Cutting-Settings-Explained-hr) · [🇸🇮 Slovenščina](Cutting-Settings-Explained-sl) · [🇳🇴 Norsk bokmål](Cutting-Settings-Explained-nb) · [🇲🇾 Bahasa Melayu](Cutting-Settings-Explained-ms) · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Le impostazioni di taglio spiegate

Apri **Impostazioni di taglio** dalla mappa nella scheda **[Panoramica](Overview-Tab-it)**. È tutto a
cursori (comodo sul telefono), con un'**anteprima dal vivo dell'angolo di taglio** che disegna le strisce
sulle tue zone mentre trascini.

Un solo pulsante **Salva** salva ciò che hai cambiato, e le tue scelte vengono **ricordate** —
non tornano ai vecchi valori, e sopravvivono a un browser nuovo.

**Vista Tabella** *(v2.13)*: l'interruttore **Modulo / Tabella** in cima mostra ogni zona come una riga e ogni impostazione come una
colonna, con una riga **Tutte le zone** in alto. Modifica le celle che vuoi e premi Salva — ogni cella modificata va alla sua
zona, una modifica nella riga Tutte le zone a ogni zona. Il valore proprio di una zona è segnato in verde, una cella non salvata in arancione. Tocca il
nome di una colonna (sul telefono, il nome di un'impostazione) per ordinare le zone in base a essa, oppure trascina una zona dalla sua maniglia **⇅** (un ordine di
visualizzazione; non cambia l'ordine in cui il robot taglia). Passa sopra o tocca il nome di una zona per vedere le sue linee di taglio; seguono
l'angolo mentre lo scrivi *(v2.14.5)*.

> **Nulla di ciò che c'è qui cambia un taglio già in corso.** *(v1.47.1)* Il robot memorizza queste
> impostazioni e le usa dal **prossimo** taglio — è così che funziona la macchina, non un limite del
> Toolkit. Per provare un'impostazione diversa sull'erba che stai tagliando adesso: ferma il taglio, salva e
> riavvialo. Le versioni precedenti avevano un pulsante **Applica al robot** che lasciava intendere il contrario; è
> stato rimosso, insieme alla divisione tra impostazioni «dal vivo» e «della mappa».

---

## 🔑 L'unica regola che decide dove va un'impostazione

> **Nulla selezionato → le impostazioni sono GLOBALI, per tutte le zone.**
> **Zone selezionate sulla mappa → solo i valori che DIFFERISCONO dal globale diventano le impostazioni
> personalizzate di quelle zone.** Tutto il resto continua a seguire il globale.

È la stessa regola che usa l'app ufficiale. Vale per altezza, velocità, angolo, motivo, taglio incrociato,
distanza tra le passate, perimetro e impostazioni degli ostacoli.

**Più zone selezionate — ognuna conserva le proprie** *(v2.8.5)*: ogni impostazione riporta **Personalizzato** (quella della
zona, salvata sul robot), **Globale** (la zona segue il globale) o **Misto** (le zone selezionate differiscono — ognuna conserva
la propria finché non cambi quell'impostazione). **↺ Usa globale** riporta un'impostazione delle zone selezionate al globale;
prima chiede conferma.

**Salva chiede una cosa sola** *(v2.10.3)*: con delle zone selezionate — **Zone selezionate** (solo quelle zone ricevono le impostazioni) o
**Tutte le zone** (ogni zona riceve le impostazioni che hai cambiato, anche una zona che aveva un proprio valore per una di esse; le sue
altre impostazioni restano). Con nulla selezionato, Salva va a tutte le zone senza chiedere. Vengono scritte solo le impostazioni che hai cambiato,
e la risposta del robot viene riletta.

**Ciò che cambi resta come l'hai impostato** *(v2.12.1)*: il pannello si aggiorna spesso — un nuovo rapporto dal robot, una nuova
selezione — e non sovrascrive mai un controllo che stai modificando; gli altri controlli continuano a seguire il robot. Solo Salva,
o ricaricare la pagina, lascia andare la tua modifica. Un salvataggio **Tutte le zone** viene confermato con il robot zona per zona, e il pannello
mostra subito il nuovo valore.

**Tagliare con modifiche non salvate** *(v2.10.3)* chiede **Taglia con le modifiche** (solo questo taglio — le impostazioni salvate
tornano dopo), **Taglia come salvato** (le tue modifiche restano non salvate), **Salva nelle zone selezionate e taglia** (solo con delle zone
selezionate) o **Salva in tutte le zone e taglia**, e l'ultima riga nomina le zone che taglierà. Un salvataggio non cambia mai quali
zone vengono tagliate: tutte le zone vengono tagliate solo quando nessuna è selezionata. Con nulla di non salvato, Taglia chiede semplicemente
**Avviare il taglio?** e ogni zona taglia con le sue impostazioni salvate.

**Fanno fede le impostazioni delle zone sul robot** *(v2.8.5)*. Il Toolkit e l'app ufficiale leggono e scrivono la stessa
configurazione globale e le stesse configurazioni per zona sul robot. Una modifica fatta nell'app ufficiale compare da sola nel
Toolkit la prossima volta che il robot invia la sua mappa — non c'è più alcun avviso di «disaccordo». Una modifica in attesa di
un robot occupato viene conservata finché il robot non la accetta. La **Velocità delle lame** viene salvata sul robot per ogni
zona e non viene cambiata durante un taglio.

Zone con impostazioni diverse **vengono tagliate insieme in un'unica sessione** — ogni zona porta con sé le proprie impostazioni
sul robot, quindi la sessione non deve essere spezzata.

Le impostazioni per zona sono ✅ **memorizzate sul robot**: distanza tra le passate, motivo, angolo di incrocio, ordine
di taglio, giri e direzione del perimetro, giri delle aree vietate, rilevamento ostacoli, segui il bordo, scarica
in uscita, altezza di taglio, velocità di taglio e velocità delle lame si salvano tutte nella zona che hai selezionato. Le zone che
non hai personalizzato seguono le tue impostazioni globali e cambiano con loro. **Scansiona config mappa (distanza passate ecc.)**
(Dati avanzati → Scansione campi firmware) elenca, per ogni zona, cosa memorizza per conto proprio e con cosa taglierà.

---

## Le impostazioni di taglio ✅

Sono vere impostazioni del robot, quindi le vede anche l'app ufficiale Lymow. Tutte vengono usate dal
tuo prossimo taglio.

| Impostazione | Note |
|---|---|
| **Altezza di taglio** | L'altezza del piatto. |
| **Velocità di taglio** | Quanto veloce avanza mentre taglia. |
| **Distanza tra le passate** | **25 / 30 / 35 cm** — i valori che il robot accetta. |
| **Velocità delle lame** | **Eco · Standard · Power · Turbo**, mostrati come quattro pulsanti con il tuo valore evidenziato *(v1.47.1)* — vedi sotto. |

**Transito nei corridoi** sta in fondo al pannello sotto un titolo tutto suo: **Altezza piatto nei corridoi**,
**Rilevamento ostacoli nei corridoi** (predefinito **Smart**) e **Alza le ruote omnidirezionali nei corridoi**. Queste configurano
i corridoi stessi, quindi valgono per tutta la macchina — si applicano che tu abbia zone
selezionate o no. Vengono salvate dal Toolkit e **riapplicate a ogni avvio del taglio**, così non possono
tornare di nascosto ai valori predefiniti del robot.

### La velocità delle lame è un livello, non un numero di giri

Il robot accetta **quattro livelli di lama** — **Eco**, **Standard**, **Power** e **Turbo**. Dalla
v1.47.1 sono quattro pulsanti in fila nel pannello con quello impostato evidenziato, così vedi
la tua velocità delle lame senza aprire nulla.

Il Toolkit mostra solo i nomi, di proposito. Le versioni precedenti proponevano un valore in rpm (3000–6000),
che il robot limitava al suo massimo — cioè la lama girava **sempre a Turbo**
qualunque cosa avessi impostato. È stato corretto; se in una versione vecchia avevi impostato un valore in rpm, viene convertito
nel livello corrispondente.

(Il numero di giri **misurato** a cui la lama sta davvero girando è una lettura separata, reale — la trovi nella
diagnostica di **[Dati avanzati](Advanced-Data-Tab-it)**.)

### Velocità delle lame per zona ✅

Puoi impostare un livello di lama **per zona**, e viene memorizzato sul robot insieme alle altre impostazioni
di quella zona, pronto per il prossimo taglio di quella zona.

---

## Le impostazioni della mappa ✅ *(salvate nella mappa quando nessuna zona è selezionata)*

Queste vengono scritte nella mappa stessa, con la stessa cura con cui lo fa l'app ufficiale:

> **Il robot deve essere inattivo**, e **viene scritto solo ciò che hai cambiato** (leggi-unisci-scrivi) — così
> salvare un'impostazione non può azzerare per sbaglio le altre.

| Impostazione | Opzioni |
|---|---|
| **Angolo di taglio** | **Ottimizzato**, oppure un angolo fisso 0–180° — anche con il taglio incrociato attivo (v2.12.0) |
| **Angolo di incrocio** | L'angolo di incrocio usato dalla Scacchiera, rispetto alla prima passata |
| **Colore del taglio incrociato** | Il colore con cui la mappa dipinge la passata incrociata (v1.47) |
| **Opacità vernice** | Quanto è trasparente quel colore (20–100%), così puoi confrontare le due passate (v1.47) |
| **Distanza tra le passate** | **25 / 30 / 35 cm** (i valori che il robot accetta) |
| **Ordine di taglio** | **Prima l’interno**, **Prima il perimetro** o **Solo interno** |
| **Giri perimetrali** | Quanti giri di bordo |
| **Direzione perimetro** | **Orario**, **Antiorario** o **Casuale** |
| **Giri bordo aree vietate** | Giri attorno alle aree vietate |
| **Evitamento ostacoli** | **Nessuno**, **Solo contatto**, **Smart** o **Smart (evita le erbacce negli spostamenti)** |
| **Rilevamento ostacoli sul perimetro** | **Nessuno**, **Solo contatto** o **Smart** |
| **Bordi di precisione** | On/Off |
| **Disattiva scarico esterno** | On/Off |

**Ognuna di queste viene confermata sul robot dopo la scrittura** — comprese le impostazioni messe
sul valore «off» o zero. È importante: prima venivano scartate in silenzio lungo la strada verso il
robot, quindi scegliere «Prima il perimetro» (o disattivare qualcosa) sembrava salvato ma non veniva
mai applicato davvero. Se una scrittura non viene confermata, il Toolkit te lo dice invece di dichiarare successo.

---

## 🎨 Motivo di taglio ✅

| Motivo | Cosa fa |
|---|---|
| **Zigzag** | Il classico avanti e indietro. |
| **Scacchiera (taglio incrociato)** | Taglio incrociato / a scacchi — due passate che si incrociano, all'angolo di incrocio che scegli. |
| **Zigzag adattivo** | Zigzag che si adatta alla forma della zona. |

Il motivo a scacchiera viene inviato con l'esatta combinazione di impostazioni di cui il robot ha bisogno per eseguire
correttamente entrambe le passate incrociate — verificato su una macchina vera. Se prima la Scacchiera non sembrava
mai funzionarti, il motivo è questo.

### Vedere cosa ha coperto la passata incrociata *(v1.47)*

Un taglio incrociato taglia la stessa zona **due volte, in due direzioni**. Prima entrambe venivano dipinte dello stesso
verde, quindi non c'era modo di capire se la seconda passata avesse saltato una striscia.

La passata incrociata ora viene dipinta con **un colore tutto suo** — arancione per impostazione predefinita — sopra la prima.
Dove non è ancora arrivata resta visibile sotto come tagliato, quindi una striscia saltata salta all'occhio finché
vale ancora la pena fare qualcosa.

Sia il colore che l'**Opacità vernice** (quanto è trasparente) stanno proprio accanto alla casella **Taglio incrociato**, qui e
nel pannello multipassata. È un'unica impostazione: cambiala in uno dei due posti e l'altro segue. Abbassa
l'**Opacità vernice** per vedere la prima passata attraverso la seconda e confrontarle.

Entrambi i colori restano sulla mappa dopo il taglio — dopo un taglio completato, uno annullato e un rientro
alla base. Avviare un nuovo taglio cancella il colore **solo per le zone che quel taglio taglierà davvero**;
tutto il resto rimane come l'hai lasciato. Il pulsante 🗑️ cancella comunque tutto per quel robot.

> **Corretto nella v1.47.1:** nella v1.47.0 questo colore poteva comparire in un taglio che **non** era incrociato —
> la mappa dipingeva di verde mentre il robot tagliava, poi ricolorava di arancione una parte dietro la macchina. Stava
> trattando un normale confine tra passate (dall'interno ai giri perimetrali, o il passaggio alla zona
> successiva) come l'inizio di una passata incrociata. Il colore di incrocio ora viene usato solo dove la zona è
> davvero impostata sul taglio incrociato. Se hai dell'arancione per questo motivo, sparisce da solo quando aggiorni — la tua
> copertura non ne risente.

---

## ⧉ Taglio multipassata (di recupero) 🧰

Per erba alta o cresciuta troppo — taglia le stesse zone più volte in un'unica sessione, abbassando l'erba
gradualmente invece di raparla. Tutti i dettagli nella pagina della scheda **[Panoramica](Overview-Tab-it)**.

**Ogni passata porta con sé le sue tre impostazioni:**

| Per passata | |
|---|---|
| **Altezza di taglio** | quanto in basso arriva quella passata |
| **Velocità di taglio** | più lenta taglia meglio nell'erba fitta ed è più delicata sul motore delle lame |
| **Velocità delle lame** | Eco / Standard / Power / Turbo per quella passata |
| **Distanza tra le passate** | quanto distanti sono le linee di quella passata (25/30/35 cm) — più larga all'inizio per togliere il grosso, più stretta nella finitura |

Così una sessione a due passate può avanzare piano nella prima a Turbo e 4", poi finire più veloce e silenziosa
a 2". Le tue impostazioni normali vengono rimesse a posto automaticamente quando la sessione termina.

**Le zone più grandi di una carica funzionano.** Se la batteria si scarica a metà passata, il robot rientra alla base,
si ricarica e finisce quella passata da solo (il suo comportamento Ricarica e riprendi) — la sessione resta
valida e la passata successiva viene inviata solo quando quella in corso finisce davvero. La Panoramica mostra
«Multipassata · Passata 1/2 in attesa» mentre aspetta. Se Ricarica e riprendi è disattivata sul robot,
la sessione aspetta alla base finché non riprendi tu stesso la passata incompiuta.

**Funzionano anche le ore di Non disturbare** *(v2.13)*. Se iniziano a metà sessione il robot si mette in sosta per quelle ore con il taglio
non finito; il Toolkit lascia quell'attività com'è, trattiene la passata successiva finché le ore non finiscono, e se il robot non ha
proseguito da solo qualche minuto dopo la loro fine, lo rimanda fuori a finire. Il Registro eventi dice quando le ore
sono iniziate.

### Taglio incrociato di una passata

Lo imposti **direttamente nel pannello multipassata**, sotto Perimetro (bordo) — spunta **Aggiungi una passata a taglio
incrociato (scacchiera)** e scegli:

- **Solo ultima passata** — la scelta abituale. Le passate normali abbassano l'erba; la passata finale è
  a taglio incrociato alla tua altezza definitiva.
- **Solo prima passata**
- **Ogni passata**

Anche l'angolo di incrocio si imposta lì. Dalla v2.12.0 una passata a taglio incrociato mantiene l'angolo delle strisce che
hai scelto (Ottimizzato o il tuo) — l'angolo di incrocio è relativo a quella prima passata, come fa l'app ufficiale
3.0.10. Il tuo motivo normale viene ripristinato quando la sessione finisce.

**Angolo di taglio** permette alle passate non incrociate di usare un angolo fisso anche mentre stai
facendo il taglio incrociato, e **Taglia ogni passata con un angolo diverso** distribuisce le passate a ventaglio *a partire* dal tuo angolo (non
da 0°). Quella casella non è disponibile solo quando non c'è nulla da cui ruotare — un angolo Ottimizzato
senza passata incrociata.

## 🔄 Regola lo scostamento dell'angolo di taglio — non tracciare mai due volte le stesse strisce 🧰

Accanto a **Multipassata**, nella scheda Mappa, c'è **Regola lo scostamento dell'angolo di taglio**. Attivalo e il robot
**sposta un po' il suo angolo di taglio dopo ogni taglio completato**, così non taglia mai due volte di fila nella stessa
direzione — la finitura si uniforma e i solchi sono meno probabili.

Funziona **per zona, esattamente come ogni altra impostazione di taglio**: **seleziona le zone** sulla mappa per impostarlo
solo per quelle zone, oppure **non selezionare nulla** per impostare il **valore predefinito per ogni altra zona**. Una zona che
hai personalizzato prevale sempre sul valore predefinito.

- **Ruota ogni taglio di** — di quanti gradi ruotare ogni taglio (**1–179°**). Oltre i 180° l'angolo riparte da zero.
- Una zona impostata su **Ottimizzato** ruota a partire dalla direzione che il robot sceglierebbe, così anche le zone
  ad angolo automatico variano.
- Le zone in **Scacchiera** e **Zigzag adattivo** vengono lasciate stare — quei motivi scelgono da soli la propria
  direzione.
- **Ripristina rotazione** riporta ogni zona interessata al suo angolo originale; la rotazione prosegue poi da lì.

Viene eseguito **al posto di** un recupero multipassata, non insieme. La **[programmazione](Calendar-and-Scheduling-it)**
ha la stessa idea per i tagli ricorrenti: **Ruota l'angolo di taglio a ogni sessione** ora ti permette di scegliere la rotazione
per sessione (1–179°) invece di un 30° fisso.

## Ricette pratiche

**«L'erba mi è sfuggita di mano.»**
Multipassata, 3 passate, altezze a scalare (es. alta → media → la tua altezza normale), spunta
*Taglia ogni passata con un angolo diverso*, Perimetro = *Solo ultima passata*.

**«Voglio strisce che non lascino un segno permanente sul prato.»**
Attiva **Regola lo scostamento dell'angolo di taglio** nella scheda Mappa e scegli di quanti gradi ruotare ogni taglio; oppure per i
tagli programmati, usa nella **[programmazione](Calendar-and-Scheduling-it)** l'opzione **Ruota l'angolo di taglio a ogni sessione**
con la rotazione che vuoi.

**"Una zona è trascurata e una è il fiore all'occhiello."**
Seleziona la zona trascurata → imposta un'altezza di taglio più alta, lame Power, distanza più ampia → Salva → **Zone selezionate**.
Seleziona l'altra zona → imposta le tue impostazioni normali → Salva → **Zone selezionate**. Entrambe le zone vengono tagliate in un'unica sessione, ciascuna con
le proprie impostazioni.

**«Rapa l'erba vicino al bordo.»**
Prova a disattivare **Bordi di precisione** e meno giri perimetrali, e controlla l'altezza di taglio proprio in quella
zona.

**«L'effetto scacchiera non si vede.»**
**Motivo di taglio** = **Scacchiera (taglio incrociato)**, e imposta un **angolo di incrocio** ben diverso dall'angolo di taglio
principale (45–90° di differenza rende meglio).


## Nelle anteprime compare un motivo che non hai mai selezionato?

Il robot conserva le sue impostazioni finché qualcosa non le riscrive — quindi un taglio incrociato impostato tanto
tempo fa (nel Toolkit o nell'app ufficiale) può essere ancora MEMORIZZATO sul robot anche se nulla
nel Toolkit lo seleziona. Dalla v1.51.1 le anteprime e il riquadro del motivo mostrano onestamente quello stato
memorizzato. Per cancellarlo: deseleziona tutte le zone, apri Parametri di taglio, scegli **Zigzag**,
**Salva** — il robot viene riscritto e ogni anteprima torna pulita, in modo permanente.
