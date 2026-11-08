🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Opdatering

Fra **v1.44.0** fortæller Toolkittet dig, når der er en ny version, og på Windows, macOS og Linux kan det installere den for dig. Docker og Home Assistant viser beskeden og opdateres, som de altid har gjort.

**Dine data bevares altid.** Login, sikkerhedskopier af kortet, indstillinger, historik, varmekort og det malede klippede område overlever alle opdateringer på alle platforme. Du skal aldrig logge ind igen eller genopbygge dine tidsplaner.

Se **[Versionshistorik](Release-History)** for, hvad der er ændret i hver version.

## Kommer du fra v2-betaen

v2.7.0 er det sidste build på betakanalen, som lukker to uger efter udgivelsen. En Windows-, Linux- eller macOS-installation,
der har taget v2.7.0-opdateringen, følger derefter de officielle udgivelser af sig selv — der er intet at gøre. Home
Assistant-add-on'et og Docker kan ikke skifte af sig selv: en linje „Skift til det officielle repository“ under
overskriften bliver stående, indtil installationen kører fra det officielle repository eller image. Se [Beta](Beta-da) for de to trin.
Dine data bevares uanset hvad.

## Opdateringsbeskeden

En blinkende **⚠️** vises i toppen efter **☕ Donér**, når en ny version er tilgængelig. Klik på den for at se, hvad der er ændret, og derefter **Opdater nu** (Windows, macOS, Linux).

Den vises også, når plæneklipperen er offline, eller når ingen plæneklipper er tilsluttet *(v2.8.4)*: Toolkittet kigger efter,
når siden åbnes, når forbindelsen genoprettes, og når du vender tilbage til siden (højst én gang i timen), ud over den
tidsplan, du vælger på fanen Opdateringer. At den vises, installerer ikke noget — det bestemmer du selv, eller automatiske
opdateringer gør det, hvis du har slået dem til.

Du vil se det stoppe, installere og komme tilbage — siden genindlæser sig selv, når det er færdigt. Det tager cirka et minut.

**Det opdaterer aldrig, mens en plæneklipper arbejder.** Hvis **bare én** plæneklipper på kontoen klipper, er på pause,
kører til ladestationen eller er på vej hjem, venter opdateringen, indtil de alle står i ladestationen eller er inaktive — alle plæneklippere siden v2.8.1,
ikke kun den, der vises på skærmen. En automatisk opdatering, der ville være kørt under en klipning, udskydes — den springes
ikke over. På Linux og macOS installerer opdateringen den nye versions pakker, før den udskifter nogen fil
(v2.8.1); mislykkes det, stopper den med årsagen, og den gamle version kører videre.

## Fanen Opdateringer

Fra **v2.7.1** er Opdateringer **sin egen fane**, ved siden af Oversigt, Fjernstyring og Indstillinger, i stedet for en sektion inde i Indstillinger — så den er let at finde. Alt herunder findes på den fane.

| Indstilling | Hvad den gør |
|---|---|
| **Søg efter opdateringer** (rullemenu) | Hvor ofte der skal kigges: hver 4. eller 12. time, dagligt, ugentligt, månedligt — eller aldrig |
| **Søg efter opdateringer** (knap) | Kig med det samme i stedet for at vente på det næste planlagte tjek |
| **Installer opdateringer automatisk** | Installerer på et tidspunkt, du vælger. **v2.8.1 slår det til én gang for alle installationer**, med en meddelelse — slår du det fra her, forbliver det slået fra |
| **Installer kl.** | Tidspunktet på dagen for automatiske installationer — vælg et, hvor plæneklipperen normalt står i ladestationen |
| **Tilbagerulningsversion** | Gå tilbage til en tidligere version |

**„Installer kl.“ bruger din [Toolkit-tidszone](Settings-Tab-da), ikke uret på den maskine, der kører det.** Før v1.45.0 brugte den værtsmaskinens ur, så „3:00“ på en NAS eller server sat til UTC betød noget helt andet. Sæt tidszonen først.

Kun rigtige udgivelser tilbydes nogensinde. Testbuilds (`-inc`-versioner) annonceres aldrig.

## Rul tilbage

**Opdateringer → Tilbagerulningsversion** installerer en tidligere version.

**Der kan kun rulles tilbage til v1.44.0 og nyere.** Tidligere udgivelser har ingen opdateringsfunktion i sig, så at gå tilbage til en af dem ville efterlade dig uden mulighed for at opdatere igen, bortset fra at hente manuelt. Vælgeren tilbyder dem ikke.

Listen er tom, indtil du har en version at gå tilbage til — det er normalt på en frisk installation, og siden siger det i stedet for at skjule muligheden.

At gå baglæns er mere risikabelt end at gå fremad: en nyere version kan læse ældre indstillinger, men en ældre version har aldrig set noget nyere. Gå kun tilbage, hvis en ny version faktisk har givet dig et problem.

## Windows

Brug **Opdater nu**, eller hent den nyere **`.msi`** og kør den. Den installerer direkte oven på den gamle — en hvilken som helst version over en hvilken som helst anden — og rydder op efter sig selv. Tjenesten genstarter af sig selv, og dit ikon i proceslinjen kommer tilbage.

Kommer du fra en gammel **`.exe`**-installation? Brug **Opdater nu**, eller kør `.msi`-filen — den overtager den samme tjeneste og installationsmappe og fjerner den gamle `.exe`-post fra Tilføj/fjern programmer. Du behøver ikke afinstallere først.

**Diskplads.** Til og med v1.46.1 beholdt alle maskiner, der nogensinde havde opdateret, det installationsprogram, de sidst brugte — cirka **143 MB**, plus installationsloggen — og intet fjernede det nogensinde. Fra v1.46.2 slettes begge dele, når opdateringen er på plads, og alt, der allerede ligger tilbage på din maskine, ryddes op ved næste start. En mislykket opdatering beholder sit installationsprogram og sin log i en uge, så fejlen stadig kan diagnosticeres. Størrelsen, der vises under **Tilføj eller fjern programmer**, er nu også korrekt; den blev tidligere rapporteret et godt stykke over det, der faktisk er installeret.

## macOS

Brug **Opdater nu**. Vil du hellere opdatere manuelt, så hent den nyere `lymow-mac`-version og kør:

```bash
sudo bash install.sh
```

`sudo` er påkrævet fra v1.44.0 — se **[Installer på macOS](Install-macOS-da)** for hvorfor.

## Linux / Ubuntu / Raspberry Pi

Brug **Opdater nu**, eller hent den nyere `lymow-ubuntu`-version, pak den ud, og kør igen:

```bash
sudo bash install.sh
```

Det er idempotent — det genbruger dit login og dine sikkerhedskopier, opdaterer appen og genstarter tjenesten.

## Docker

Toolkittet viser beskeden, men en container kan ikke udskifte sig selv — det ville kræve adgang til
Docker-socketen, som er root på værtsmaskinen. **Vil du have automatiske opdateringer**, har fanen Opdateringer
**Slå automatiske opdateringer til** med nummererede trin og Kopiér-knapper *(v2.8.1)*: en compose-blok til den
vedligeholdte Watchtower-fork (`nickfedor/watchtower`), der kun opdaterer containeren `lymow-toolkit` kl. 03:00 om natten
i din tidszone. Ellers opdaterer du den på den sædvanlige måde:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` fjerner de gamle versioners images, som intet længere bruger — mange Docker-opsætninger beholder ellers hver
gammel version. Containerens egen log er begrænset til 3 × 10 MB af compose-filerne *(v2.8.3)*.

### Opdatering fra en version ældre end v1.44.0 — gør dette én gang

Ældre installationer **bygger imaget på din egen maskine** i stedet for at hente et færdigbygget, så `docker compose pull` gør intet for dem, og hver opdatering bygger forfra.

Erstat din `docker-compose.yml` med den fra den nye `lymow-docker`-download, eller ret build-linjen selv:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Derefter `docker compose pull && docker compose up -d`. Fra da af er opdateringer bare en download. Din `./data`-mappe — login, indstillinger, sikkerhedskopier af kortet — røres ikke.

**Vil du opdatere automatisk**, så kør [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (den vedligeholdte fork, som fanen Opdateringer bruger) ved siden af:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Din `./data`-mappe rører intet af dette.

## Home Assistant

Home Assistant viser en **Opdater**-knap på add-on'ets side, når der er en ny version. Klik på den — det er hele processen.

**Vil du opdatere automatisk**, så slå **Automatisk opdatering** til på samme add-on-side. **Watchdog**
ved siden af genstarter add-on'et, hvis det nogensinde stopper — værd at have slået til for en plæneklipper, der overvåges.
**v2.8.1 slår begge til én gang** for add-on'et (Home Assistant bekræfter det), og Toolkittets fane Opdateringer
viser begge kontakter.

Opdateringer af add-ons hører under Supervisor, som allerede ved, hvordan de gøres sikkert, så Toolkittet forsøger ikke at gøre det selv.

## Hvordan ser jeg, hvilken version jeg har?

Den vises i toppen af dashboardet. Står der nogensinde **0.0.0**, gik noget galt med installationen — nævn det i en [fejlrapport](Reporting-Bugs-and-Security-da).

## Bør jeg opdatere?

Ja, som regel — de fleste udgivelser er fejlrettelser for ting, folk er stødt på i praksis, og [ændringsloggen](Release-History) er skrevet i almindeligt sprog, så du kan se, om en rettelse berører dig. Kun den nyeste version understøttes med fejlrapporter og sikkerhedsrettelser.
