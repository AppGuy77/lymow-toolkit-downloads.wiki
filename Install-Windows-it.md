🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Installazione su Windows

Windows 10 o 11, 64 bit. È l'installazione più semplice — un solo file, e si configura da solo come servizio in background sempre attivo.

## 1. Scarica

Dall'**[ultima versione](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)** scarica:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

Il file `.msi` è l'installer per Windows — l'unico pubblicato. Windows Defender non lo blocca.
Il vecchio installer `.exe` non viene più rilasciato; un'installazione `.exe` esistente passa al `.msi` da
sola (vedi **Aggiornamento** più sotto).

## 2. Installa

Fai doppio clic sul file `.msi` e segui le istruzioni. Servono i diritti di amministratore, perché installa un servizio di Windows.

Ecco cosa fa esattamente:

| Cosa | Dove |
|---|---|
| File del programma | `C:\Program Files\Lymow Toolkit` |
| I tuoi dati (accesso, mappe, backup, impostazioni) | `C:\ProgramData\Lymow` |
| Log del servizio | `C:\ProgramData\Lymow\logs\service.log` |
| Servizio di Windows | **`LymowToolkit`** — si avvia automaticamente all'accensione |
| Firewall | Regole in entrata per **TCP 8787-8789 e 8792-8799** (la dashboard: 8787, o la porta libera successiva) e **UDP + TCP 18788-18799** (l'immagine della telecamera WiFi per i browser sugli altri PC della tua rete), così telefoni e altri PC sul tuo Wi-Fi possono raggiungerlo *(v2.9)* |
| Collegamenti | Desktop: **Lymow Toolkit** (apre la dashboard). Menu Start: **Lymow Toolkit** e **Lymow Toolkit — Read Me**. Cartella Esecuzione automatica: **Lymow Tray**, così il Tray parte quando accedi a Windows |

Include il proprio Python, `go2rtc` (la telecamera dal vivo) e `cloudflared` — non devi installare nient'altro.

## 3. Aprilo

Fai doppio clic sul collegamento **Lymow Toolkit**, oppure apri nel browser:

```
http://localhost:8787
```

Poi segui **[Primo avvio e accesso](First-Run-and-Sign-In-it)**.

Dal **telefono o da un altro PC** sullo stesso Wi-Fi usa invece l'indirizzo LAN del computer — esegui `ipconfig` in PowerShell e usa l'**Indirizzo IPv4**, ad es. `http://192.168.1.50:8787`. Vedi **[Accesso remoto e telefono](Remote-Access-and-Phone-it)**.

## L'icona nell'area di notifica

**Lymow Tray** è un piccolo gestore nell'area di notifica — parte quando accedi a Windows e ti permette di avviare, fermare e riavviare il servizio e di aprire la dashboard senza toccare la console dei Servizi. È solo un pannello di controllo: **il Toolkit continua a funzionare che il Tray sia aperto o no**, perché il lavoro vero lo fa il servizio `LymowToolkit`.

## Tienilo in esecuzione

I tagli programmati, le protezioni di sicurezza e la registrazione dello storico girano tutti da questo computer. Il servizio se ne occupa automaticamente — parte all'accensione e resta in esecuzione **senza alcuna finestra aperta e senza scheda del browser aperta**. Solo, non spegnere il computer nell'orario in cui hai programmato un taglio, e non metterlo in sospensione. (Una macchina in sospensione non fa partire la programmazione.)

## Gestire il servizio a mano

Se mai ti servisse, in un PowerShell **con privilegi elevati**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

I log si trovano in `C:\ProgramData\Lymow\logs\service.log`.

## Aggiornamento

Scarica il file `.msi` più recente ed eseguilo — installa direttamente sopra, qualsiasi versione sopra qualsiasi altra. Accesso, mappe e impostazioni in `C:\ProgramData\Lymow` vengono conservati. Vedi **[Aggiornamento](Updating-it)**.

> **Vieni da una vecchia build `.exe`?** Esegui semplicemente il file `.msi` (o premi **Aggiorna ora**, che lo scarica). Prende
> il controllo dello stesso servizio `LymowToolkit` e della stessa cartella di installazione e rimuove la vecchia voce `.exe` da
> Installazione applicazioni; i tuoi dati vengono conservati. Non serve disinstallare prima.

## Disinstallazione

Impostazioni → App → **Lymow Toolkit** → Disinstalla. Vedi **[Disinstallazione](Uninstalling-it)** — compreso come eliminare i dati salvati, che il programma di disinstallazione lascia di proposito al loro posto.

## Problemi?

- **La pagina non si carica / «Impossibile raggiungere il sito»** → il servizio potrebbe non essere in esecuzione. Controlla con `Get-Service LymowToolkit` e vedi **[Risoluzione dei problemi](Troubleshooting-it)**.
- **Funziona su questo PC ma non dal telefono** → firewall o indirizzo IP sbagliato. **[Risoluzione dei problemi](Troubleshooting-it)** spiega entrambi i casi.
