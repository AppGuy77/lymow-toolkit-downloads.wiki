🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Il tuo robot in Home Assistant

Qui due cose diverse condividono il nome «Home Assistant», e vale la pena sapere quale delle due
vuoi:

| | Cos'è |
|---|---|
| **[L'app (add-on)](Install-Home-Assistant-it)** | L'intera dashboard del Toolkit, in esecuzione sulla tua macchina Home Assistant. |
| **Questa pagina** | Pubblica il tuo robot **dentro** Home Assistant come dispositivo con entità su cui puoi creare automazioni. |

Lavorano insieme, e puoi usare anche una sola delle due. Questa pagina riguarda la seconda.

---

> **Niente Home Assistant?** Le stesse notifiche arrivano sul telefono senza app e senza Home Assistant:
> **[Notifiche push](Push-Notifications-it)**. Un canale alla volta — attivarne uno disattiva l'altro.

## Cosa ottieni

Un dispositivo con circa **70 entità**: batteria, stato ed errori, posizione RTK, precisione, satelliti
ed età delle correzioni, WiFi o 4G con intensità del segnale, altezza di taglio, velocità delle lame e di avanzamento, area
della sessione, tempo e avanzamento, totali complessivi, elenco delle mappe, firmware e numeri di serie.

**RTK fix** è il verdetto del Toolkit, non l'indicatore grezzo: l'indicatore di posizionamento del robot, alzato dalla lettura recente del ricevitore RTK stesso quando dice Fisso o Float — lo stesso valore che la protezione di precisione giudica (v2.2.2). L'indicatore grezzo resta disponibile come **Position quality**.

Le due più utili sono **Zona corrente** e **Corridoio corrente**. Il robot non riporta nessuna delle due — il
Toolkit le ricava dalla sua posizione confrontata con la tua mappa. Dove le zone si sovrappongono, Zona corrente è la zona che si sta tagliando — la zona che il taglio in corso ha selezionato e non ha ancora completato — non un poligono qualsiasi che per caso contiene il robot. **Nel corridoio di rientro** che si attiva è un
ottimo trigger per la porta del garage, molto meglio che indovinare dal solo stato.

Attivare **Consenti a Home Assistant di controllare il robot** aggiunge l'entità robot (avvia, pausa, rientra alla base), Alla base (mantieni lavoro), Alla base e annulla lavoro, Annulla lavoro, Cancella errore, Autodiagnosi e un interruttore Luci, così le tue automazioni e i pulsanti delle notifiche possono agire sul robot. Quando lo attivi, ti chiede se il robot deve restare connesso al cloud o solo rispondere ai comandi *(v2.8.6)* — vedi **Resta sempre connesso** in **[Impostazioni](Settings-Tab-it)**. La guida remota non è un'entità di Home Assistant: è la vista di controllo remoto del Toolkit stesso sulla dashboard. **Il ripristino di fabbrica non viene mai esposto.**

> Dalla v1.50.2 non c'è più un'entità telecamera separata né un interruttore Telecamera — la telecamera dal vivo vive nella
> scheda di controllo remoto della dashboard (la scheda Controllo remoto del Toolkit stesso, incorporata qui sotto). Se avevi la vecchia
> entità telecamera, l'aggiornamento la rimuove per te.

---

## Nomi delle entità

Le entità del robot prendono il nome del robot: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (gli spazi diventano trattini bassi). Le nuove entità ricevono questi nomi da sole. Le entità che
avevi già mantengono i vecchi nomi (come `sensor.device_3ee0c0ecf1e4_battery`) finché non le rinomini in
**Impostazioni → Home Assistant → Nomi delle entità**:

| | |
|---|---|
| **Anteprima** | Mostra il vecchio e il nuovo nome di ogni entità, le automazioni, gli script, le scene e le dashboard che verrebbero aggiornati, e tutto ciò che va cambiato a mano. Non cambia nulla. |
| **Rinomina ora** | Salva un backup, rinomina le entità (la loro cronologia le segue) e aggiorna le automazioni, gli script, le scene e le dashboard che le usano. Gli elementi conservati in file YAML vengono elencati con la modifica esatta da fare a mano. |
| **Scarica** | Salva quegli elementi **come sono ora** o **con gli id col nome del robot**, con sotto un elenco di tutti i vecchi e nuovi nomi per trova e sostituisci. |
| **Ripristina / Aggiorna** | Rimette in Home Assistant un file scaricato (o modificato), dopo aver fatto il backup di ciò che sostituisce. |

Disattivare **Abilita Home Assistant e automazioni** salva prima lo stesso backup; attivarlo dà alle
entità il nome del robot e aggiorna ciò che le usa.

## Attivarlo

**Impostazioni → Home Assistant** ha due riquadri, ciascuno con il proprio interruttore. **Notifiche al telefono** è in alto e
non ha bisogno di altro. **Home Assistant e automazioni** è sotto: un solo interruttore, **Abilita Home Assistant e automazioni**.

Home Assistant parla con dispositivi come questo via MQTT, quindi ha bisogno di un broker: il componente aggiuntivo **broker Mosquitto**.

- **Sul componente aggiuntivo Home Assistant:** se Mosquitto non è ancora installato, un pulsante **Installa Mosquitto** sta sopra
  l'interruttore e apre la pagina del componente aggiuntivo in una nuova finestra; l'interruttore resta grigio finché Mosquitto non è in esecuzione, poi si
  attiva da solo senza ricaricare. Una volta attivo, il componente aggiuntivo prende l'accesso al broker dal Supervisor di Home Assistant,
  e aggiunge da solo l'integrazione MQTT, l'area Lawn e la dashboard. Nessun indirizzo, nessuna password, nessun token di accesso.
  Se in seguito Mosquitto si ferma, la configurazione dice di avviarlo (o installarlo) in Impostazioni → Componenti aggiuntivi → Mosquitto broker — Home
  Assistant non permette a un componente aggiuntivo di avviare altri componenti aggiuntivi *(v2.8.1)*.
- **Su Windows, Docker, Linux o macOS:** apri **Indirizzo Home Assistant e token di accesso (necessari fuori dal componente aggiuntivo)** sopra l'interruttore e inseriscili
  prima (il token viene dal tuo profilo Home Assistant → Sicurezza → Token di accesso a lunga durata). L'interruttore
  configura poi tutto, installando e avviando Mosquitto tramite quel token quando il tuo Home Assistant ha i componenti aggiuntivi.

**Prima di attivarsi** il Toolkit cerca tutto ciò che potrebbe entrare in conflitto e ti chiede conferma: l'integrazione Lymow-HA
(lei e il Toolkit condividono l'unica connessione al cloud Lymow e si buttano fuori a vicenda), automazioni che
fanno già riferimento a Lymow, un'integrazione MQTT che punta a un altro broker — e una precedente installazione del Toolkit, i cui dispositivi
robot, dashboard e area Lawn vengono riutilizzati sul posto e i cui vecchi accessi al broker vengono rimossi.

**Si ripara da solo.** A ogni avvio, appena un robot è in linea, il Toolkit controlla che Home Assistant risponda, che il
broker accetti l'accesso salvato e che le entità del robot ci siano, e rifà da solo la configurazione se
qualcosa non va. L'unica cosa che non può sistemare è un token che Home Assistant rifiuta: il pannello lo dice e ne chiede uno
nuovo. Non devi mai cancellare i dati e ricominciare da capo.

## La dashboard che costruisce

Una dashboard per robot, con il nome del robot: una riga a colpo d'occhio con batteria, stato ed errori, e sotto la
**vista di controllo remoto** del Toolkit stesso — la telecamera dal vivo e il joystick — incorporata dal Toolkit. Nient'altro: la guida
remota non passa dalle entità di Home Assistant, e non ci sono pulsanti di guida, nessuna scheda «Dove si trova» e nessuna
scheda «Comandi». Ogni entità resta nella pagina del dispositivo del robot e nella Panoramica per le tue automazioni.

Su Windows, Docker, Linux e macOS la dashboard è nella barra laterale di Home Assistant con l'icona del robot. Sul componente aggiuntivo
la voce nella barra laterale è il Toolkit stesso, quindi la dashboard si raggiunge dalla Panoramica o dal suo indirizzo.

## Notifiche al telefono

**Impostazioni → Home Assistant → Notifiche al telefono** — un riquadro tutto suo con il proprio interruttore (v1.60.2). **Non** ha
bisogno di Abilita Home Assistant e automazioni, di un broker né di alcuna configurazione: le notifiche passano da Home Assistant stesso, verso
ogni telefono con l'app Home Assistant Companion. Sul componente aggiuntivo non c'è proprio nulla da configurare; su Windows,
Docker o Linux usa l'indirizzo di Home Assistant e il token di accesso del riquadro Home Assistant e automazioni qui sotto.

I messaggi sono brevi di proposito — il telefono mostra il nome del robot come titolo, il corpo dice cosa sta facendo:

| Taglio | Base e ricarica | Problemi | Azioni del Toolkit |
|---|---|---|---|
| Taglio avviato: Davanti, Zona nord | Rientro alla base per la ricarica — lavoro da finire | Errore: motore delle lame bloccato | Programmazione Giorni feriali fallita: … |
| Ripresa del lavoro: Zona nord | Rientro alla base per la ricarica — lavoro completato | ARRESTO DI EMERGENZA | Programmazione Giorni feriali saltata: … |
| Zona completata: Zona nord | Carica completa | Errore cancellato | Toolkit aggiornato alla 1.60.2 |
| Lavoro completato: 3 zone, 412 m², 58 min (41%) | Fermo nel prato | Bloccato in Zona nord | Aggiornamento del Toolkit non riuscito |
| Lavoro annullato / Lavoro terminato al 41% — non completato | | Sollevato | Ha bisogno di te: la ripresa automatica ha rinunciato |
| In pausa in Zona nord / In pausa: RTK basso | | Offline / Di nuovo online | PAUSA NON CONFERMATA, ancora In taglio |
| | | Blocco geo-recinto | Protezione precisione RTK fallita |
| | | Guasto di ricarica | Arresto di sicurezza: … |
| | | Messaggio del robot n. 15 | Passata 1 di 2 completata / Multipassata interrotta: … |
| | | | Accedi di nuovo a Lymow |
| | | | Taglio annullato: non avviato dal Toolkit |

Causa ed effetto sono un'unica notifica: quando il Toolkit mette in pausa il robot per la precisione RTK o per un collegamento con la base perso, la riga
In pausa porta il motivo, e la pausa del robot stesso un attimo dopo non viene ripetuta; una ripresa fatta dal Toolkit viaggia
nella riga Ripresa del lavoro («Ripresa del lavoro: Zona nord, RTK tornato»). **Ripresa del lavoro** nomina la prima zona del lavoro che il
robot non ha finito — dove sta andando, anche quando parte dalla base. **Ogni rientro alla base è una sola
notifica** *(v2.8.5)*, inviata quando se ne conosce l'esito: «Rientro alla base per la ricarica — lavoro da finire» (oppure «lavoro da finire,
non riprenderà da solo» con Ricarica e riprendi disattivato, più «(pioggia)» per un rientro per pioggia), «— lavoro completato», «— lavoro
annullato» oppure «— lavoro terminato al 41%». Una pausa di ricarica è quella notifica e poi «Ripresa del lavoro»; Carica completa non viene inviata
per essa. Il rientro dovuto a un errore è comunicato dalla notifica dell'errore stesso. In rientro, Alla base, Pioggia e il rientro per batteria scarica attivano comunque
l'evento di Home Assistant, ma non vengono inviati al telefono. «Errore» aspetta dieci secondi per il nome del guasto.

**Ogni notifica ha il proprio interruttore.** **Scegli le notifiche…** apre l'elenco completo dei 31 messaggi — una riga
per messaggio, ciascuna con un interruttore, il testo esatto che il telefono mostrerà e un pulsante **Prova** che invia subito quel singolo
messaggio ai tuoi telefoni. Attiva tutte / Disattiva tutte per gruppo, Valori predefiniti e una casella di ricerca; il conteggio accanto al pulsante mostra
quante sono attive. È un solo elenco per tutto l'account, salvato sul Toolkit, quindi ogni browser vede la stessa cosa. Un messaggio
viene inviato solo quando Notifiche push all’app Home Assistant è attivo, il suo gruppo è attivo e il suo interruttore è attivo; l'entità evento continua ad attivarsi
per ogni evento. I messaggi e i loro pulsanti arrivano nella lingua scelta in Impostazioni. I pulsanti **Pausa, Riprendi, Alla base, Ferma e
rientra, Annulla lavoro e Cancella errore** sono sulla notifica e usano la stessa via di comando dei pulsanti della dashboard, quindi
richiedono **Consenti a Home Assistant di controllare il robot**. Ogni evento attiva anche un'**entità evento** di Home Assistant per
robot, per le tue automazioni e gli annunci sugli altoparlanti.

Le notifiche non dipendono dal registro eventi: vengono inviate anche con «Registra eventi» disattivato.

---

## Disattivarlo

Disattiva **Abilita Home Assistant e automazioni**. La pubblicazione si ferma e un elenco ti fa scegliere cosa rimuovere: i
dispositivi robot e le loro entità, e le dashboard e l'area Lawn (entrambi spuntati per impostazione predefinita). L'integrazione MQTT,
il suo accesso e il broker Mosquitto vengono proposti solo quando nient'altro in Home Assistant usa MQTT, e non sono spuntati
per impostazione predefinita — il bridge Zigbee o i sensori di qualcun altro non se ne vanno mai con il Toolkit. Sul componente aggiuntivo,
Mosquitto stesso si rimuove da Impostazioni → Componenti aggiuntivi: Home Assistant non permette a un componente aggiuntivo di rimuovere altri
componenti aggiuntivi, quindi l'elenco lo dice *(v2.8.1)*. Le tue impostazioni e il token vengono conservati, quindi
riattivare è un solo clic. Disattivo resta disattivo, anche sul componente aggiuntivo.

## Problemi?

**«Home Assistant already has an MQTT integration…»** — Home Assistant permette una sola integrazione
MQTT, e nessuna delle entità del tuo robot è arrivata tramite quella che ha, quindi punta a un
broker diverso. Rimuovila in **Impostazioni → Dispositivi e servizi → MQTT**, poi disattiva **Abilita Home Assistant e automazioni** e riattivalo, con le rimozioni non spuntate.
Se hai appena attivato la pubblicazione, aspetta qualche secondo e riprova prima.

**Non compare nulla in Home Assistant** — controlla che **Abilita Home Assistant e automazioni** sia attivo e che il pannello
dica **Attivo.** con un certo numero di entità. Indirizzo del broker, nome utente e password sono i soliti colpevoli.

**Mancano i pulsanti e gli interruttori** — **Consenti a Home Assistant di controllare il robot** è disattivo.
Con questa opzione disattiva non vengono pubblicati affatto, quindi non c'è nulla da trovare in Home Assistant.

**«Home Assistant rejected the token»** — i token possono essere revocati e non sopravvivono ad alcuni ripristini.
Creane uno nuovo e incollalo di nuovo.

**«Questo Toolkit non sta pubblicando: il broker non ha confermato la connessione.»** — di solito l'accesso del broker è stato
cancellato in Home Assistant. Disattiva **Abilita Home Assistant e automazioni** e riattivalo, con le rimozioni non spuntate: si accorge che l'accesso non funziona
più, ne crea uno nuovo e si riconnette. Un broker tuo non viene mai toccato.

Altro in **[Risoluzione dei problemi](Troubleshooting-it)**.
