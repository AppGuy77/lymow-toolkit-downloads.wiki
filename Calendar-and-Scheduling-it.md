🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Calendar-and-Scheduling-pt) · [🇨🇳 简体中文](Calendar-and-Scheduling-zh) · [🇵🇱 Polski](Calendar-and-Scheduling-pl) · [🇭🇷 Hrvatski](Calendar-and-Scheduling-hr) · [🇸🇮 Slovenščina](Calendar-and-Scheduling-sl) · [🇳🇴 Norsk bokmål](Calendar-and-Scheduling-nb) · [🇲🇾 Bahasa Melayu](Calendar-and-Scheduling-ms) · [🇮🇳 தமிழ்](Calendar-and-Scheduling-ta)

# 🗓️ Calendario e programmazione

La scheda che l'app ufficiale non ha: un vero calendario dello storico dei tagli, una mappa della freschezza che ti dice
cosa è in scadenza, e un programmatore con regole che il robot da solo non può gestire.

> ### 🖥️ Le programmazioni partono dal *tuo computer*
> Queste regole avanzate — sequenze nello stesso giorno, giorni pari/dispari, impostazioni per attività, multi-mappa,
> rotazione dell'angolo — non esistono sul robot, quindi il Toolkit avvia ogni taglio al momento giusto
> dalla macchina su cui è installato. **La pagina web non deve restare aperta**, ma il
> programma sì, deve essere in esecuzione. Se il Toolkit è spento (o il computer è in sospensione) all'orario
> programmato, quel taglio non partirà. Su Windows e Linux gli installer lo configurano come
> servizio in background sempre attivo; Docker e Home Assistant se ne occupano mantenendo in esecuzione il container.

## Calendario dello storico dei tagli 🧰

Un calendario **Giorno / Settimana / Mese** dei tuoi **tagli completati**, ricavato dallo storico
reale dei tagli del tuo account Lymow — gli stessi dati che usa l'app ufficiale.

Ogni giorno mostra quali zone sono state tagliate. Toccane uno per vedere:

- **% di completamento**, **area**, **durata** e **batteria consumata**
- una **miniatura del percorso esatto seguito dal robot**, con il vero **angolo di taglio** di ogni zona disegnato
  sopra

**Tutto viene tracciato per zona.** Ogni zona di un taglio ha il suo colore di freschezza verde/arancione/rosso
— i giorni trascorsi da quando *quella* zona è stata tagliata l'ultima volta, a oggi — e il colore complessivo dell'elemento segue
la sua **zona più in ritardo**. Quindi una zona ritagliata ieri può apparire verde dentro il taglio della settimana scorsa.

I tagli sono etichettati **Completato** o **Interrotto**, e **solo i tagli davvero completati contano**
per la freschezza e lo storico.

## 🌱 Sovrapposizione freschezza

Sulla mappa, l'interruttore **Freschezza** colora ogni zona in base a **quanto tempo è passato dall'ultimo taglio
completo**:

- 🟢 **verde** — tagliata di recente
- 🟠 **arancione** — quasi in scadenza
- 🔴 **rosso** — in ritardo, o mai tagliata

Le soglie in giorni le decidi tu. È il modo più rapido per vedere cosa va tagliato per primo. Passa il mouse su una zona
per vedere la data 🗓 **«Ultimo taglio»**.

Attiva **Avanzate** per includere **tutti i robot del tuo account**, così una zona condivisa viene accreditata
al robot che l'ha tagliata per ultimo, chiunque sia.

> **Non tira mai a indovinare.** La freschezza accredita solo le zone che un taglio **completato** ha
> davvero riportato come tagliate. Un taglio che non ha riportato alcun elenco di zone non colora *nulla* — il Toolkit non
> presume che «probabilmente ha fatto tutto». Ecco perché una zona può restare rossa finché un taglio non la
> copre davvero.

La tua scelta on/off viene ricordata e ricontrollata ogni volta che ti connetti o cambi robot.

> ### ⏳ Perché il primo caricamento richiede un momento
> Il Calendario e la Freschezza non sono inventati: leggono il tuo **storico reale dei tagli dal cloud
> Lymow**, pagina per pagina, più il dettaglio di ogni singolo taglio. Il Toolkit lo fa il più in fretta
> possibile (una sola connessione riutilizzata, cache, caricamento in parallelo) e **prepara entrambi nel momento in cui
> ti connetti**, così di solito sono pronti prima che li apri. Un taglio appena finito compare
> subito. Ma alla prima apertura, o con una connessione internet lenta, aspettati una breve rotellina di caricamento. Lasciare il
> Toolkit in esecuzione li mantiene pronti.

## 📅 Il programmatore

Parti da **Programma un taglio** nella scheda Panoramica o Calendario.

**Quando parte** *(v2.9.2)*: un taglio programmato aspetta che la batteria raggiunga il livello di ripresa di **Ricarica e riprendi**
(**80%** quando Ricarica automatica e riprendi è disattivato) e, con **Non disturbare** attivo, parte solo entro la sua fascia **Ora di inizio – Ora di fine**
— che Ricarica automatica e riprendi sia attivo o no *(v2.12)*. Con Non disturbare disattivato può partire a qualsiasi ora. Se quella fascia si esaurisce per la giornata, il taglio viene **saltato** e ti viene comunicato (registro eventi e notifica sul telefono). Un
avvio a cui il robot non dà seguito viene ritentato.

**Ordine delle zone** *(v2.9.2)*: **Scegli zone…** elenca le tue zone nell'**Ordine di taglio** in cui le spunti; trascinane una per spostarla.
Le zone su altre mappe salvate vengono tagliate mappa per mappa, nell'ordine in cui ogni mappa compare per la prima volta.

### Regole di ripetizione

- **Una volta (una data)**, **Settimanale (giorni)** oppure **Giorni pari** / **Giorni dispari**.
- **Più tagli nello stesso giorno**, eseguiti **uno dopo l'altro** — il successivo parte quando
  il precedente è finito. (La durata di un taglio non si può sapere in anticipo, quindi metterli in catena è
  l'unico modo per farlo correttamente.)

### Impostazioni per attività

Ogni attività programmata può avere la propria altezza di taglio, velocità di taglio, velocità delle lame, motivo, distanza tra le passate,
giri e direzione del perimetro, impostazioni di ostacoli e corridoi, angolo di taglio e impostazioni della
scacchiera — oppure può semplicemente usare le tue impostazioni salvate. Vedi
**[Impostazioni di taglio spiegate](Cutting-Settings-Explained-it)**.

> ⚠️ **Controlla la velocità delle lame nelle programmazioni create prima della v1.45.2.** L'elenco delle velocità delle lame qui usava una
> numerazione vecchia, quindi scegliendo **Power** si programmava in realtà **Eco**, e con **Turbo** si programmava
> **Standard**. Ora è corretto — ma una programmazione salvata con il vecchio elenco non si distingue da
> una corretta, quindi risulta Eco o Standard finché non apri l'attività e scegli di nuovo la velocità.

### Chicche

- **Ruota l'angolo di taglio a ogni sessione** di un valore che scegli tu (1–179°, prima erano 30° fissi), così non traccia
  sempre le stesse identiche strisce — meglio per il prato e usura meno evidente.
- **Programma su più mappe** in una sola attività.
- **Salta** una singola occorrenza, oppure **Elimina** un'intera serie.
- Un taglio programmato in corso può essere **fermato in sicurezza** — rientra prima alla base quando è la cosa
  giusta da fare.

### Conosce anche le programmazioni dell'app ufficiale

Il Toolkit **legge le programmazioni che hai creato nell'app ufficiale Lymow**, le mostra sul
calendario, **ti avvisa quando una si sovrappone a un taglio del Toolkit** e può **eliminare** per te una programmazione
dell'app ufficiale. Così eviti il classico problema di due programmatori che si contendono lo stesso
robot.

*(v2.9.2)* Vengono eseguite dal robot stesso, quindi le regole del Toolkit (carica, orari) non si applicano a loro — il calendario
lo indica. Aprine una e premi **✎ Modifica nel Toolkit**: quando salvi, diventa una programmazione del Toolkit e viene rimossa
dall'app Lymow. Il Toolkit verifica con il robot che sia stata rimossa, così non viene mai eseguita due volte; se il robot non lo conferma,
la tua copia nel Toolkit resta disattivata e ti viene comunicato. Ogni zona viene tagliata con le proprie impostazioni di taglio salvate.

*(v2.8.1)* Aprendo il calendario vengono rilette dal robot, e una riga sotto il calendario indica quando sono
state lette l'ultima volta (**📱 Programmazioni dell'app ufficiale: lette dal robot 2 min fa**). **Annulla i tagli non
avviati dal Toolkit** (Avvisi ed errori) non annulla mai un taglio avviato da una di queste programmazioni — vedi
**[Protezioni di sicurezza](Safety-Guards-and-Auto-Recovery-it)**.

## 🔁 Taglia di nuovo

Su qualsiasi taglio del calendario, **Taglia di nuovo** ripete quelle stesse zone **subito**, oppure
apre il programmatore **già compilato** con le zone e le impostazioni di quel taglio.

## Risoluzione dei problemi delle programmazioni

**Un taglio programmato non è partito.** In ordine di probabilità:

1. **Il Toolkit non era in esecuzione** in quel momento — computer spento, in sospensione, servizio fermo o
   container giù. È di gran lunga la causa più comune.
2. **Fuso orario.** Le programmazioni partono al loro orario **locale**, impostato in **Impostazioni → Fuso orario** — una
   sezione a sé dalla v1.45.0, e la prima cosa da controllare. Quel fuso decide anche **sotto quale giorno** viene
   registrato ogni taglio in questo calendario; prima della v1.45.0 usava il fuso del browser, quindi un
   taglio a tarda sera poteva comparire nel giorno sbagliato.
3. **Il robot non è riuscito a partire** — alla base con un errore, batteria scarica, oppure «Taglio con la pioggia» disattivato
   mentre pioveva. Controlla il **Registro eventi** in **[Dati avanzati](Advanced-Data-Tab-it)**.
4. **Un'attività precedente dello stesso giorno non era finita** — le attività in catena aspettano quella prima.
5. **Conflitto di connessione** — se l'app ufficiale o una seconda installazione del Toolkit stava occupando
   l'unica connessione consentita del tuo account. Vedi **[Risoluzione dei problemi](Troubleshooting-it)**.

Il **Registro eventi** annota cosa è successo, in parole semplici, ed è il primo posto dove
guardare.
