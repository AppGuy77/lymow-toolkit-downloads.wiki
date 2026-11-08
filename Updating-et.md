🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Uuendamine

Alates versioonist **v1.44.0** annab Toolkit teada, kui uus versioon on väljas, ning Windowsis, macOS-is ja
Linuxis saab selle sinu eest ka paigaldada. Docker ja Home Assistant näitavad teadet ja neid uuendatakse
nii nagu alati.

**Sinu andmed jäävad alati alles.** Sisselogimine, kaardi varukoopiad, seaded, ajalugu, soojuskaardid ja
niidetud ala värving elavad iga uuenduse igal platvormil üle. Sa ei pea kunagi uuesti sisse logima ega
ajakavasid uuesti looma.

Iga versiooni muudatused leiad lehelt **[Väljalasete ajalugu](Release-History)**.

## Tuled v2 Beetalt

v2.7.0 on beetakanali viimane ehitus; kanal suletakse kaks nädalat pärast selle väljalaset. Windowsi, Linuxi või
macOS-i paigaldus, mis võttis v2.7.0 uuenduse vastu, järgib sellest hetkest ametlikke väljalaskeid ise — midagi pole
vaja teha. Home Assistanti lisandmoodul ja Docker ei saa ise ümber lülituda: päise all püsib rida „Koli ametlikku
hoidlasse“, kuni paigaldus töötab ametlikust hoidlast või tõmmisest. Need kaks sammu leiad lehelt [Beeta](Beta-et).
Sinu andmed säilivad mõlemal juhul.

## Uuenduse teade

Kui uus versioon on saadaval, ilmub päises nupu **☕ Toeta** järele vilkuv **⚠️**.
Klõpsa sellel, et näha, mis muutus, ja seejärel **Uuenda kohe** (Windows, macOS, Linux).

Teade on näha ka siis, kui niiduk pole võrgus või ükski niiduk pole ühendatud *(v2.8.4)*: Toolkit kontrollib uuendusi lehe avamisel,
uuesti ühendumisel ja siis, kui sa lehele tagasi tuled (kõige rohkem kord tunnis), lisaks ajakavale, mille vahelehel
„Uuendused“ valid. Teate nägemine ei paigalda midagi — otsustad sina või automaatsed uuendused, kui oled need sisse lülitanud.

Näed, kuidas see seiskub, paigaldab ja tuleb tagasi — leht laadib end lõpus ise uuesti. See võtab
umbes minuti.

**Uuendust ei tehta kunagi ajal, kui mõni niiduk töötab.** Kui **ükskõik milline** niiduk kontol niidab, on pausil,
sõidab laadimisjaama või naaseb, ootab uuendus, kuni kõik on laadimisjaamas või ootel — alates versioonist v2.8.1 iga niiduki
puhul, mitte ainult ekraanil oleva puhul. Automaatne uuendus, mis oleks toimunud niitmise ajal, lükatakse edasi, mitte ei
jäeta vahele. Linuxis ja macOS-is paigaldab uuendus uue versiooni paketid enne, kui ühtki faili välja vahetab
(v2.8.1); kui see ebaõnnestub, peatub uuendus ja ütleb põhjuse ning vana versioon töötab edasi.

## Uuenduste vaheleht

Alates **v2.7.1**-st on Uuendused **omaette vaheleht** Ülevaate, Kaugjuhtimise ja Seadete kõrval, mitte enam Seadete sisene jaotis — nii on seda lihtne leida. Kõik allolev asub sellel vahelehel.

| Seade | Mida see teeb |
|---|---|
| **Kontrolli uuendusi** (rippmenüü) | Kui tihti vaadata: iga 4 või 12 tunni järel, iga päev, iga nädal, iga kuu — või mitte kunagi |
| **Kontrolli uuendusi** (nupp) | Kontrollib kohe, mitte ei oota järgmist plaanitud kontrolli |
| **Paigalda uuendused automaatselt** | Paigaldab sinu valitud kellaajal. **v2.8.1 lülitab selle igas paigalduses ühe korra sisse** ja annab sellest teada — lülita see siin välja ja see jääb väljas |
| **Paigalda kell** | Automaatse paigaldamise kellaaeg — vali aeg, mil niiduk on tavaliselt laadimisjaamas |
| **Tagasipööramise versioon** | Mine tagasi varasemale versioonile |

**„Paigalda kell“ kasutab sinu [Toolkiti ajavööndit](Settings-Tab-et), mitte selle arvuti kella, kus
Toolkit töötab.** Enne versiooni v1.45.0 kasutas see hosti kella, nii et „3:00 AM“ tähendas UTC-ajale seatud
NAS-il või serveril hoopis midagi muud. Sea kõigepealt ajavöönd.

Pakutakse ainult päris väljalaskeid. Testversioone (`-inc` versioonid) ei kuvata kunagi.

## Tagasipööramine

**Uuendused → Tagasipööramise versioon** paigaldab varasema versiooni.

**Tagasi saab pöörata ainult versioonile v1.44.0 või uuemale.** Varasemates väljalasetes uuendajat ei ole,
nii et neile tagasi minnes ei saaks sa enam kuidagi uuendada — ainult käsitsi uuesti alla laadides.
Valija neid ei paku.

Loend on tühi, kuni sul on versioon, kuhu tagasi minna — värskel paigaldusel on see tavaline ja
leht ütleb seda otse, selle asemel et valikut peita.

Tagasiminek on riskantsem kui edasiminek: uuem versioon oskab lugeda vanemaid seadeid, aga vanem
versioon pole kunagi näinud midagi uuemat. Mine tagasi ainult siis, kui uus versioon on sulle päriselt
probleeme tekitanud.

## Windows

Kasuta nuppu **Uuenda kohe** või laadi alla uuem **`.msi`** ja käivita see. See paigaldatakse otse vana
peale — ükskõik milline versioon ükskõik millise peale — ja koristab enda järelt. Teenus taaskäivitub ise
ja süsteemisalve ikoon tuleb tagasi.

Tuled vanalt **`.exe`**-paigalduselt? Kasuta **Uuenda kohe** või käivita `.msi` — see võtab üle sama teenuse ja
paigalduskausta ning eemaldab vana `.exe` kirje loendist Add/Remove Programs. Eelnevalt eemaldada pole vaja.

**Kettaruum.** Kuni versioonini v1.46.1 hoidis iga kunagi uuendanud arvuti alles viimati kasutatud paigaldaja —
umbes **143 MB** koos paigalduslogiga — ja miski ei eemaldanud seda kunagi. Alates versioonist v1.46.2
kustutatakse mõlemad, kui uuendus on paigas, ja kõik, mis sinu arvutisse on juba maha jäänud, koristatakse
järgmisel käivitamisel. Ebaõnnestunud uuendus hoiab oma paigaldaja ja logi nädala alles, et tõrget saaks
ikka veel diagnoosida. Ka jaotises **Rakenduste lisamine või eemaldamine** näidatav suurus on nüüd õige;
varem näidati seda tegelikult paigaldatust palju suuremana.

## macOS

Kasuta nuppu **Uuenda kohe**. Kui soovid uuendada käsitsi, laadi alla uuem `lymow-mac` väljalase ja käivita:

```bash
sudo bash install.sh
```

Alates versioonist v1.44.0 on `sudo` nõutav — miks, loe lehelt **[Paigaldamine macOS-ile](Install-macOS-et)**.

## Linux / Ubuntu / Raspberry Pi

Kasuta nuppu **Uuenda kohe** või laadi alla uuem `lymow-ubuntu` väljalase, paki see lahti ja käivita uuesti:

```bash
sudo bash install.sh
```

See on idempotentne — kasutab sinu sisselogimist ja varukoopiaid uuesti, uuendab rakenduse ja taaskäivitab teenuse.

## Docker

Toolkit näitab teadet, aga konteiner ei saa ennast ise välja vahetada — selleks oleks vaja ligipääsu
Dockeri soklile, mis on hostis root-õigus. **Automaatseteks uuendusteks** on vahelehel „Uuendused“ jaotis
**Lülita automaatsed uuendused sisse** nummerdatud sammude ja nuppudega „Kopeeri“ *(v2.8.1)*: compose-plokk
Watchtoweri hooldatud harule (`nickfedor/watchtower`), mis uuendab ainult konteinerit `lymow-toolkit` kell 3:00 öösel
sinu ajavööndis. Muul juhul uuenda seda tavalisel viisil:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` eemaldab vanade versioonide tõmmised, mida miski enam ei kasuta — paljud Dockeri seadistused hoiavad
muidu alles iga vana versiooni. Konteineri enda logi piiravad compose-failid mahuga 3 × 10 MB *(v2.8.3)*.

### Uuendamine versioonist, mis on vanem kui v1.44.0 — tee seda ühe korra

Vanemad paigaldused **ehitavad tõmmise sinu enda arvutis**, selle asemel et valmis tõmmis alla tõmmata, nii et
`docker compose pull` ei tee nende puhul midagi ja iga uuendus ehitab kõik nullist uuesti.

Asenda oma `docker-compose.yml` uues `lymow-docker` allalaadimises olevaga või muuda build-rida ise:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Seejärel `docker compose pull && docker compose up -d`. Sellest alates on uuendus lihtsalt allalaadimine.
Sinu `./data` — sisselogimine, seaded, kaardi varukoopiad — jääb puutumata.

**Automaatseks uuendamiseks** käivita selle kõrval [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (hooldatud haru, mida vahekaart Uuendused kasutab):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Sinu kausta `./data` ei puuduta miski sellest.

## Home Assistant

Kui uus versioon on väljas, näitab Home Assistant lisandmooduli lehel nuppu **Update**. Klõpsa
sellel — see ongi kogu protsess.

**Et uuendada automaatselt**, lülita samal lisandmooduli lehel sisse **Automaatne uuendamine**. Selle kõrval olev
**Valvur** (Watchdog) taaskäivitab lisandmooduli, kui see peaks kunagi seiskuma — jälgitava niiduki puhul tasub see sisse lülitada.
**v2.8.1 lülitab lisandmoodulil mõlemad ühe korra sisse** (Home Assistant kinnitab selle) ja Toolkiti vahelehel
„Uuendused“ on mõlemad lülitid näha.

Lisandmoodulite uuendused kuuluvad Supervisorile, kes juba oskab neid turvaliselt teha, seega Toolkit ei
ürita seda ise teha.

## Kuidas ma tean, milline versioon mul on?

See on näha töölaua päises. Kui seal on kunagi **0.0.0**, läks paigaldusega midagi valesti — kirjuta
sellest [veateates](Reporting-Bugs-and-Security-et).

## Kas ma peaksin uuendama?

Üldiselt jah — enamik väljalaskeid on parandused vigadele, millega inimesed on päriselt kokku puutunud, ja
[muudatuste logi](Release-History) on kirjutatud lihtsas keeles, nii et näed, kas parandus puudutab
sind. Veateateid ja turvaparandusi toetatakse ainult uusima versiooni puhul.
