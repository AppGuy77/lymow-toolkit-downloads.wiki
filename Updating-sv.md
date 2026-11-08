🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Uppdatera

Från **v1.44.0** talar Toolkit om när en ny version finns ute, och på Windows, macOS och Linux kan det installera den åt dig. Docker och Home Assistant visar meddelandet och uppdateras på samma sätt som alltid.

**Dina data behålls alltid.** Inloggning, kartsäkerhetskopior, inställningar, historik, värmekartor och målningen av klippt yta överlever varje uppdatering på alla plattformar. Du behöver aldrig logga in igen eller bygga om dina scheman.

Se **[Versionshistorik](Release-History)** för vad som ändrats i varje version.

## Kommer du från v2-betan

v2.7.0 är det sista bygget på betakanalen, som stängs två veckor efter att den släpptes. En Windows-, Linux- eller
macOS-installation som tog uppdateringen till v2.7.0 följer de officiella utgåvorna av sig själv från och med då — inget att
göra. Home Assistant-tillägget och Docker kan inte byta av sig själva: en rad ”Gå över till det officiella arkivet” under
sidhuvudet står kvar tills installationen körs från det officiella arkivet eller den officiella avbilden. Se [Beta](Beta-sv) för de två stegen.
Dina data behålls i båda fallen.

## Uppdateringsmeddelandet

En blinkande **⚠️** visas i sidhuvudet, efter **☕ Donera**, när en ny version finns tillgänglig. Klicka på den för att se vad som ändrats, och sedan **Uppdatera nu** (Windows, macOS, Linux).

Den visas även när klipparen är offline eller ingen klippare är ansluten *(v2.8.4)*: Toolkit kollar när sidan öppnas,
när den återansluter och när du kommer tillbaka till den (högst en gång i timmen), utöver schemat du väljer på fliken
Uppdateringar. Att den visas installerar ingenting — det väljer du, eller automatiska uppdateringar om du har slagit på dem.

Du ser det stanna, installera och komma tillbaka — sidan laddas om av sig själv när det är klart. Det tar ungefär en minut.

**Det uppdaterar aldrig medan en klippare arbetar.** Om **någon** klippare på kontot klipper, är pausad,
dockar eller är på väg tillbaka väntar uppdateringen tills alla är dockade eller inaktiva — alla klippare sedan v2.8.1,
inte bara den på skärmen. En automatisk uppdatering som skulle ha körts under en klippning skjuts upp, den hoppas
inte över. På Linux och macOS installerar uppdateringen den nya versionens paket innan den byter ut någon fil
(v2.8.1); om det misslyckas stannar den och anger orsaken, och den gamla versionen fortsätter att köras.

## Fliken Uppdateringar

Från **v2.7.1** är Uppdateringar **en egen flik**, bredvid Översikt, Fjärrstyrning och
Inställningar, i stället för en sektion inne i Inställningar — så det är lätt att hitta. Allt
nedan finns på den fliken.

| Inställning | Vad den gör |
|---|---|
| **Sök efter uppdateringar** (rullgardinsmeny) | Hur ofta det ska kollas: var 4:e eller var 12:e timme, dagligen, varje vecka, varje månad — eller aldrig |
| **Sök efter uppdateringar** (knapp) | Kolla nu direkt, i stället för att vänta på nästa schemalagda kontroll |
| **Installera uppdateringar automatiskt** | Installerar vid en tid du väljer. **v2.8.1 slår på det en gång för varje installation**, med ett meddelande — slår du av det här förblir det avstängt |
| **Installera kl.** | Tiden på dygnet för automatiska installationer — välj en då klipparen normalt är dockad |
| **Version att återgå till** | Gå tillbaka till en tidigare version |

**”Installera kl.” använder din [Toolkit-tidszon](Settings-Tab-sv), inte klockan på maskinen som kör det.** Före v1.45.0 användes värddatorns klocka, så ”03:00” på en NAS eller server inställd på UTC betydde något helt annat. Ställ in tidszonen först.

Bara riktiga versioner erbjuds. Testbyggen (`-inc`-versioner) annonseras aldrig.

## Återgå till en tidigare version

**Uppdateringar → Version att återgå till** installerar en tidigare version.

**Det går bara att återgå till v1.44.0 och nyare.** Tidigare versioner har ingen uppdaterare inbyggd, så att gå tillbaka till en av dem skulle lämna dig utan något sätt att uppdatera igen annat än att ladda ner manuellt. Väljaren erbjuder dem inte.

Listan är tom tills du har en version att gå tillbaka till — det är normalt på en ny installation, och sidan säger det i stället för att dölja alternativet.

Att gå bakåt är mer riskabelt än att gå framåt: en nyare version kan läsa äldre inställningar, men en äldre version har aldrig sett något nyare. Gå bara tillbaka om en ny version faktiskt har orsakat dig problem.

## Windows

Använd **Uppdatera nu**, eller ladda ner den nyare **`.msi`**-filen och kör den. Den installeras rakt över den gamla — vilken version som helst över vilken annan som helst — och städar upp efter sig. Tjänsten startar om av sig själv, och din ikon i meddelandefältet kommer tillbaka.

Kommer du från en gammal **`.exe`**-installation? Använd **Uppdatera nu** eller kör `.msi` — den tar över samma tjänst och installationsmapp och tar bort den gamla `.exe`-posten från Lägg till/ta bort program. Du behöver inte avinstallera först.

**Diskutrymme.** Fram till v1.46.1 behöll varje maskin som någonsin uppdaterat det installationsprogram den senast använde — ungefär **143 MB**, plus installationsloggen — och inget tog någonsin bort det. Från v1.46.2 tas båda bort när uppdateringen har landat, och sådant som redan lämnats kvar på din maskin städas upp vid nästa start. En misslyckad uppdatering behåller sitt installationsprogram och sin logg i en vecka så att felet fortfarande kan diagnostiseras. Storleken som visas i **Lägg till eller ta bort program** är också korrekt nu; den brukade rapporteras långt över vad som faktiskt är installerat.

## macOS

Använd **Uppdatera nu**. För att uppdatera manuellt i stället laddar du ner den nyare `lymow-mac`-versionen och kör:

```bash
sudo bash install.sh
```

`sudo` krävs från v1.44.0 — se **[Installera på macOS](Install-macOS-sv)** för varför.

## Linux / Ubuntu / Raspberry Pi

Använd **Uppdatera nu**, eller ladda ner den nyare `lymow-ubuntu`-versionen, packa upp den och kör igen:

```bash
sudo bash install.sh
```

Det är idempotent — det återanvänder din inloggning och dina säkerhetskopior, uppdaterar appen och startar om tjänsten.

## Docker

Toolkit visar meddelandet, men en container kan inte byta ut sig själv — det skulle kräva åtkomst till
Docker-socketen, vilket är root på värden. **För automatiska uppdateringar** har fliken Uppdateringar
**Slå på automatiska uppdateringar** med numrerade steg och Kopiera-knappar *(v2.8.1)*: ett compose-block för den
underhållna Watchtower-forken (`nickfedor/watchtower`) som bara uppdaterar containern `lymow-toolkit` kl. 03.00
i din tidszon. Annars uppdaterar du den på vanligt sätt:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` tar bort avbilderna från gamla versioner som inget längre använder — många Docker-uppsättningar behåller annars varje
gammal version. Containerns egen logg begränsas till 3 × 10 MB av compose-filerna *(v2.8.3)*.

### Uppdatera från en version äldre än v1.44.0 — gör det här en gång

Äldre installationer **bygger avbilden på din egen maskin** i stället för att hämta en färdigbyggd, så `docker compose pull` gör inget för dem och varje uppdatering bygger om från grunden.

Byt ut din `docker-compose.yml` mot den i den nya `lymow-docker`-nedladdningen, eller ändra build-raden själv:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Sedan `docker compose pull && docker compose up -d`. Från och med då är uppdateringar bara en nedladdning. Din `./data` — inloggning, inställningar, kartsäkerhetskopior — rörs inte.

**För att uppdatera automatiskt** kör du [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (den underhållna förgrening som fliken Uppdateringar använder) vid sidan av:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Din `./data`-mapp rörs inte av något av detta.

## Home Assistant

Home Assistant visar en **Uppdatera**-knapp på tilläggets sida när en ny version finns ute. Klicka på den — det är hela processen.

**För att uppdatera automatiskt** slår du på **Automatisk uppdatering** på samma tilläggssida. **Watchdog**,
bredvid, startar om tillägget om det någonsin stannar — värt att ha på för en klippare som övervakas.
**v2.8.1 slår på båda en gång** för tillägget (Home Assistant bekräftar det), och fliken Uppdateringar i Toolkit
visar båda reglagen.

Tilläggsuppdateringar hör till Supervisor, som redan vet hur de görs på ett säkert sätt, så Toolkit försöker inte göra det självt.

## Hur vet jag vilken version jag har?

Den visas i instrumentpanelens sidhuvud. Om det någonsin står **0.0.0** gick något fel med installationen — säg det i en [buggrapport](Reporting-Bugs-and-Security-sv).

## Ska jag uppdatera?

Ja, i regel — de flesta versioner är buggfixar för saker som folk har stött på i verkligheten, och [ändringsloggen](Release-History) är skriven på vanlig engelska så att du kan se om en fix berör dig. Bara den senaste versionen får support för buggrapporter och säkerhetsfixar.
