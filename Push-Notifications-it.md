🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Notifiche push 🔔

Notifiche sulla schermata di blocco del telefono — **Taglio avviato**, **Zona completata: Prato davanti**, **Rientro alla base per la ricarica — lavoro da finire**,
**Errore: …** — **senza app da installare e senza Home Assistant**. Passano dal browser del
telefono, che è gratuito. *(v2.7.0)*

Il Toolkit invia ogni messaggio al servizio push integrato nel telefono (gestito da Google per Android,
da Apple per iPhone, da Mozilla per Firefox), cifrato in modo che solo il tuo telefono possa leggerlo. Non c'è nessun
account presso nessuno e nessun servizio di terzi nostro in mezzo.

## Attivarle — dal telefono

Apri **Impostazioni → Accesso dal telefono e notifiche** *sul telefono* e scorri fino a **Notifiche push**. La pagina controlla quattro cose e mostra un ✅ o
una ❌ con cosa fare per ciascuna:

1. **Indirizzo sicuro (https).** I browser permettono il push solo su una pagina https, quindi apri il Toolkit dal
   suo **link da fuori** (l'indirizzo `mower-xxxx.lymowtk.cc` — vedi **[Accesso remoto e telefono](Remote-Access-and-Phone-it)**),
   non dall'indirizzo di casa `http://192.168…`. Una VPN non cambia nulla: ti porta comunque su http.
2. **Aperto dall'icona nella schermata Home.** I telefoni devono aprire il Toolkit dalla sua icona.
   - **Android:** tocca **Installa su questo telefono** — un tocco, il telefono propone di installare.
   - **iPhone:** Apple non ha un pulsante di installazione. Tocca **Mostrami come aggiungere l'icona** per i due tocchi
     (Condividi ⬆️ → **Aggiungi alla schermata Home**), poi apri il Toolkit dalla nuova icona. L'interruttore
     si sblocca da solo.
3. **Questo browser supporta il push.** L'iPhone ha bisogno di iOS 16.4 o più recente.
4. **Non dentro Home Assistant.** Dal componente aggiuntivo, apri invece il link da fuori.

La pagina mostra solo ciò che si adatta al dispositivo che stai usando: un telefono vede la propria scheda di attivazione e
l'elenco dei telefoni; un computer vede il **QR per configurare un telefono**, l'indirizzo e la propria scheda **Questo computer**.

Quando tutte e quattro sono ✅, tocca **Attiva per questo telefono**. Il telefono chiede una volta se il Toolkit può
mostrare notifiche; rispondi Consenti. Quel telefono compare ora sotto **Telefoni che ricevono le notifiche**, e
il canale si attiva.

## Cosa ricevi, e dove sceglierlo

Gli **stessi messaggi brevi** del canale Home Assistant, dallo stesso elenco: **Quali
notifiche → Scegli…** apre ogni messaggio con il proprio interruttore e un pulsante **Prova**. **Invia
prova** nella pagina invia una prova a ogni telefono in elenco e riporta cosa ha risposto ciascuno.

**I messaggi** *(v2.8.5)*: **Taglio avviato** (con le zone che sta tagliando), **Zona completata** (con il nome della zona),
**un solo messaggio per ogni rientro alla base** quando se ne conosce l'esito — *Rientro alla base per la ricarica — lavoro da
finire* (una pausa di ricarica; «non riprenderà da solo» quando non ripartirà da solo), *— lavoro completato*, *— lavoro
annullato* o *— lavoro terminato al N%* — **Ripresa del lavoro**, errori e avvisi, intervento manuale richiesto e **Carica completa**.
**Lavoro completato** solo quando il lavoro è davvero completato (l'avanzamento del robot stesso è arrivato alla fine); altrimenti
**Lavoro terminato al N% — non completato**. I messaggi di Lymow stesso per gli stessi eventi non vengono ripetuti. **In pausa**,
**Fermo nel prato**, **Errore cancellato**, **Toolkit aggiornato** e **Multipassata** sono stati disattivati una sola
volta con la v2.8.5 — riattiva quelli che vuoi in **Quali notifiche**.

## I messaggi di Lymow stesso *(v2.8.1)*

I messaggi che riceve l'app ufficiale Lymow — **taglio avviato**, **pioggia**, **guasti di ricarica** e tutto il resto —
arrivano anche qui, sul canale attivo, con il nome del robot come titolo e con le parole di Lymow stesso. Ogni evento è
**una** sola notifica: quando Lymow invia un messaggio su qualcosa, il messaggio del Toolkit per lo stesso evento non viene
inviato in aggiunta. Non c'è un interruttore separato — le notifiche sono attive o disattivate.

Per questo il Toolkit mantiene il **Livello di notifica** del tuo robot su **Tutti** (Impostazioni → Accesso dal telefono e
notifiche → **Notifiche di Lymow stesso**). È la stessa impostazione dell'app ufficiale, quindi entrambe mostrano sempre
lo stesso valore, ed è bloccata lì perché il Toolkit usa questi messaggi anche per riattivarsi e agire (vedi
**[Dati avanzati](Advanced-Data-Tab-it)** → Traffico cloud). Cosa arriva sul tuo telefono si sceglie comunque in **Quali
notifiche**.

## Le regole

- **Un canale alla volta.** Attivare questo disattiva le **notifiche al telefono di Home Assistant**,
  e attivare quelle disattiva questo. La pagina dice quale è attivo.
- **Ogni telefono in elenco riceve ogni messaggio** finché non premi **Rimuovi** su di esso. L'idea è due o tre
  telefoni in una famiglia.
- **Un telefono che cancella i dati del browser o elimina l'icona** viene tolto dall'elenco da solo la
  prima volta che un messaggio non lo raggiunge, e l'elenco dice perché. Riattivale da quel telefono.
- **Anche i computer.** Chrome, Edge o Firefox di un PC possono riceverle senza nessun passaggio di installazione: premi
  **Attiva per questo computer** su quel computer. Dalla **v2.8.1** non c'è più un interruttore separato per i
  browser desktop. Un browser che blocca il push (Brave, per esempio) lo dice, indicando cosa cambiare, invece di
  fallire in silenzio.
- **Indirizzo per i telefoni.** Il link da fuori, oppure **Il mio indirizzo https** se hai un tuo https davanti
  al Toolkit (un reverse proxy con un certificato vero). Un semplice indirizzo http viene rifiutato —
  lo rifiuterebbe anche il telefono.

## Risoluzione dei problemi

- **Il pulsante resta grigio.** Leggi la riga ❌ sopra di esso: indica l'unica cosa da sistemare.
- **«Le notifiche sono bloccate per questo sito nelle impostazioni del browser — consentile, poi riprova».** Hai risposto Non consentire una volta. Consentile nelle
  impostazioni del browser del telefono per l'indirizzo del Toolkit, poi torna qui.
- **Un telefono ha smesso di ricevere messaggi.** Guarda la sua riga: un messaggio che non è stato consegnato mostra
  lì il motivo. Se il servizio push ha rifiutato l'iscrizione del telefono (Apple dice
  *VapidPkHashMismatch*), il telefono la rinnova da solo la prossima volta che apri il Toolkit dalla sua
  icona *(v2.8.1)*. Se la riga è sparita, il telefono ha perso la sua iscrizione — riattivale da quel
  telefono.
- **L'iPhone non mostra nulla.** Assicurati di aver aperto il Toolkit dall'icona nella schermata Home, e che
  l'icona sia stata aggiunta dal link da fuori https (un'icona aggiunta dall'indirizzo di casa http non può ricevere
  il push).
