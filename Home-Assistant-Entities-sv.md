🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Din klippare i Home Assistant

Två olika saker delar namnet "Home Assistant" här, och det är värt att veta vilken
du vill ha:

| | Vad det är |
|---|---|
| **[Appen (tillägget)](Install-Home-Assistant-sv)** | Hela Toolkit-instrumentpanelen, som körs på din Home Assistant-maskin. |
| **Den här sidan** | Publicerar din klippare **till** Home Assistant som en enhet med entiteter du kan automatisera på. |

De fungerar tillsammans, och du kan köra endera för sig. Den här sidan handlar om den andra.

---

> **Inget Home Assistant?** Samma aviseringar når din telefon utan app och utan Home Assistant:
> **[Pushaviseringar](Push-Notifications-sv)**. En kanal åt gången — slår du på den ena slås den andra av.

## Vad du får

En enhet med omkring **70 entiteter**: batteri, status och fel, RTK-fix, precision, satelliter
och korrektionsdatans ålder, WiFi eller 4G med signalstyrka, klipphöjd, kniv- och körhastighet, sessionens
yta, tid och förlopp, livstidstotaler, kartinventering, firmware- och serienummer.

**RTK fix** är Toolkitens utslag, inte den råa flaggan: robotens positioneringsflagga, höjd av RTK-mottagarens egen färska avläsning när den säger Fast eller Flytande — samma värde som precisionsskyddet bedömer (v2.2.2). Den råa flaggan finns kvar som **Position quality**.

De två mest användbara är **Aktuell zon** och **Aktuell passage**. Klipparen rapporterar ingen av dem — det är
Toolkit som räknar ut dem från sin position mot din karta. Där zoner överlappar är Aktuell zon den zon som klipps — den zon som den pågående klippningen valde och inte är klar med — inte vilken polygon som helst som råkar innehålla klipparen. **I laddningspassagen** som slås på är en
ren utlösare för garageporten, långt bättre än att gissa utifrån enbart status.

Att slå på **styrning** lägger till klipparentiteten (starta, pausa, docka), Docka, Docka och avbryt uppdrag, Avbryt uppdrag, Kvittera fel, Självtest och en belysningsbrytare, så att dina automationer och aviseringsknapparna kan styra klipparen. När du slår på den frågar den om klipparen ska förbli ansluten till molnet eller bara svara på kommandon *(v2.8.6)* — se **Förbli ansluten hela tiden** i **[Inställningar](Settings-Tab-sv)**. Fjärrkörning är inte en Home Assistant-entitet: det är Toolkits egen fjärrvy på instrumentpanelen. **Fabriksåterställning exponeras aldrig.**

> Från v1.50.2 finns ingen separat kameraentitet eller Kamera-brytare — livekameran finns i
> instrumentpanelens fjärrstyrningskort (Toolkits egen Fjärrstyrning-flik, inbäddad nedan). Om du hade den gamla
> kameraentiteten tar uppdateringen bort den åt dig.

---

## Entitetsnamn

Klipparens entiteter namnges efter klipparen: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (mellanslag blir understreck). Nya entiteter får de här namnen av sig själva. Entiteter du
redan hade behåller sina gamla namn (som `sensor.device_3ee0c0ecf1e4_battery`) tills du byter namn på dem under
**Inställningar → Home Assistant → Entitetsnamn**:

| | |
|---|---|
| **Förhandsgranska** | Visar varje entitets gamla och nya namn, de automationer, skript, scener och instrumentpaneler som skulle uppdateras, och allt som måste ändras för hand. Ändrar ingenting. |
| **Byt namn nu** | Sparar en säkerhetskopia, byter namn på entiteterna (deras historik följer med) och uppdaterar de automationer, skript, scener och instrumentpaneler som använder dem. Objekt som ligger i YAML-filer listas med exakt den ändring som ska göras för hand. |
| **Ladda ner** | Sparar de objekten **som de är nu** eller **med id:n efter klipparens namn**, med en lista över varje gammalt och nytt namn nedanför för sök och ersätt. |
| **Återställ / Uppdatera** | Lägger tillbaka en nedladdad (eller redigerad) fil i Home Assistant, efter att ha säkerhetskopierat det den ersätter. |

Att stänga av **Aktivera Home Assistant & automationer** sparar först samma säkerhetskopia; att slå på den namnger
entiteterna efter klipparen och uppdaterar det som använder dem.

## Slå på det

**Inställningar → Home Assistant** har två behållare, var och en med egen brytare. **Telefonaviseringar** ligger överst och
behöver inget annat. **Home Assistant & automationer** ligger under den: en brytare, **Aktivera Home Assistant & automationer**.

Home Assistant pratar med sådana här enheter över MQTT, så det behöver en broker: tillägget **Mosquitto broker**.

- **I Home Assistant-tillägget:** om Mosquitto inte är installerat ännu sitter en knapp **Installera Mosquitto** ovanför
  brytaren och öppnar tilläggets sida i ett nytt fönster; brytaren förblir nedtonad tills Mosquitto körs, och vaknar
  sedan till liv av sig själv utan omladdning. När den är på hämtar tillägget broker-inloggningen från Home Assistants Supervisor,
  och lägger till MQTT-integrationen, området Gräsmatta och instrumentpanelen av sig självt. Ingen adress, inget lösenord, ingen åtkomsttoken.
  Om Mosquitto stoppas senare säger konfigurationen att du ska starta (eller installera) det under Inställningar → Tillägg → Mosquitto broker — Home
  Assistant låter inte ett tillägg starta andra tillägg *(v2.8.1)*.
- **På Windows, Docker, Linux eller macOS:** öppna **Home Assistant-adress & åtkomsttoken** ovanför brytaren och ange
  dem först (token hämtar du från din Home Assistant-profil → Säkerhet → Långlivade åtkomsttoken). Brytaren
  sätter sedan upp allt, och installerar och startar Mosquitto via den token när ditt Home Assistant har tillägg.

**Innan den slås på** letar Toolkit efter allt som kan krocka och ber dig bekräfta: Lymow-HA-
integrationen (den och Toolkit delar på den enda Lymow-molnanslutningen och kastar av varandra), automationer som
redan hänvisar till Lymow, en MQTT-integration som pekar på en annan broker — och en tidigare Toolkit-installation, vars klippar-
enheter, instrumentpaneler och område Gräsmatta återanvänds på plats och vars gamla broker-inloggningar tas bort.

**Det reparerar sig självt.** Vid varje start, så snart en klippare är live, kontrollerar Toolkit att Home Assistant svarar, att
brokern godtar den sparade inloggningen och att klipparens entiteter finns, och kör konfigurationen igen av sig självt om
något är fel. Det enda det inte kan laga är en token som Home Assistant avvisar: panelen säger det och ber om en ny.
Du rensar aldrig data och börjar om.

## Instrumentpanelen den bygger

En instrumentpanel per klippare, uppkallad efter klipparen: en överblicksrad med batteri, status och fel, och under den
Toolkits egen **fjärrvy** — livekameran och joysticken — inbäddad från Toolkit. Inget annat: fjärrkörning
görs inte genom Home Assistant-entiteter, och det finns inga körknappar, inget kort ”Var den är” och inget kort
”Reglage”. Varje entitet finns fortfarande på klipparens enhetssida och i Översikt för dina automationer.

På Windows, Docker, Linux och macOS ligger instrumentpanelen i Home Assistants sidofält med robotikonen. I tillägget
är posten i sidofältet Toolkit självt, så instrumentpanelen nås från Översikt eller via sin adress.

## Telefonaviseringar

**Inställningar → Home Assistant → Telefonaviseringar** — en egen behållare med egen brytare (v1.60.2). Den behöver
**inte** Publicera till Home Assistant, någon broker eller någon konfiguration: pusharna går via Home Assistant självt, till
varje telefon som har Home Assistant Companion-appen. I tillägget finns inget alls att ställa in; på Windows,
Docker eller Linux använder den Home Assistant-adressen och åtkomsttoken från behållaren Entiteter & instrumentpanel nedanför.

Meddelandena är korta med flit — telefonen visar klipparens namn som rubrik, och texten säger vad den gör:

| Klippning | Dockning & laddning | Problem | Toolkit-åtgärder |
|---|---|---|---|
| Jobb startat (med schemats namn) | Dockar (41 %) | Fel: Knivmotorn har fastnat | Schemat Vardagar misslyckades: … |
| Återupptar jobbet: Bakre gräsmattan | Dockar för att ladda (18 %) | NÖDSTOPP | Toolkit uppdaterat till 1.60.2 |
| Bakre gräsmattan klar | Dockad, laddar (41 %) | Fel kvitterat | Toolkit-uppdateringen misslyckades |
| Jobb klart: 3 zoner, 412 m², 58 min (41 %) | Fulladdad | Fastnat i Bakre gräsmattan | Behöver dig: automatisk återupptagning gav upp |
| Pausad i Bakre gräsmattan / Pausad: RTK låg | Stannade på gräsmattan | Lyft | PAUS INTE BEKRÄFTAD, fortfarande Klipper |
| | Regn, dockar | Offline / Online igen | Skyddet RTK-precision misslyckades |
| | | Geostaketlås | Dockar, batteri 15 % |
| | | Laddfel | Säkerhetsstopp: … |
| | | Klipparmeddelande nr 14 | Omgång 1 av 2 klar / Klippning i flera omgångar stoppad: … |
| | | | Logga in på Lymow igen |

Orsak och verkan är en enda push: när Toolkit pausar klipparen för RTK-precision eller en tappad baslänk bär Pausad-
raden orsaken, och klipparens egen Pausad ett ögonblick senare upprepas inte; en återupptagning som Toolkit gjorde åker
med i raden Återupptar jobbet (”Återupptar jobbet: Bakre gräsmattan, RTK tillbaka”). **Återupptar jobbet** namnger den första zonen i jobbet som
klipparen inte är klar med — dit den är på väg, även när den ger sig av från laddstationen. En laddpaus mitt i jobbet är två
pushar, ”Dockar för att ladda” och ”Återupptar jobbet”; Dockad och Fulladdad upprepas inte för den. När varje zon i
jobbet är klar är färden tillbaka ”Jobb klart” med totalerna. ”Fel” väntar tio sekunder på felets namn.

**Varje avisering har en egen brytare.** **Välj aviseringar…** öppnar hela listan med de 31 meddelandena — en rad
per meddelande, var och en med en på/av-brytare, exakt den text telefonen kommer att visa och en **Testa**-knapp som skickar just det
meddelandet till dina telefoner nu. Alla på / Alla av per grupp, Standard och en sökruta; siffran bredvid knappen visar
hur många som är på. Det är en enda lista för hela kontot, sparad i Toolkit, så varje webbläsare ser samma. Ett meddelande
pushas bara när Pushaviseringar är på, dess grupp är på och dess egen brytare är på; händelseentiteten avfyras ändå
för varje händelse. Meddelandena och deras knappar kommer på det språk som är valt i Inställningar. Knapparna **Pausa, Återuppta, Docka, Avbryt
uppdrag och Kvittera fel** åker med på aviseringen och använder samma kommandoväg som instrumentpanelens knappar, så
de behöver **Låt Home Assistant styra klipparen**. Varje händelse avfyrar också en Home Assistant-**händelseentitet** per
klippare, för dina egna automationer och högtalarmeddelanden.

Aviseringar beror inte på händelseloggen: de skickas även när ”Logga händelser” är av.

---

## Slå av det

Slå av **Aktivera Home Assistant & automationer**. Publiceringen stoppas och en lista låter dig välja vad som ska tas bort:
klipparenheterna och deras entiteter, samt instrumentpanelerna och området Gräsmatta (båda ikryssade som standard). MQTT-integrationen,
dess inloggning och Mosquitto-brokern erbjuds bara när inget annat i Home Assistant använder MQTT, och är okryssade
som standard — någon annans Zigbee-brygga eller sensorer följer aldrig med Toolkit. I tillägget tas själva Mosquitto bort
under Inställningar → Tillägg: Home Assistant låter inte ett tillägg ta bort andra tillägg, så listan säger det
*(v2.8.1)*. Dina inställningar och din token behålls, så
att slå på igen är ett klick. Av förblir av, även i tillägget.

## Problem?

**"Home Assistant already has an MQTT integration…"** — Home Assistant tillåter bara en MQTT-
integration, och inga av din klippares entiteter kom in genom den som finns, så den pekar mot en
annan mäklare. Ta bort den under **Settings → Devices & Services → MQTT** och tryck på Konfigurera igen.
Om du just slog på flödet, vänta några sekunder och försök igen först.

**Inget dyker upp i Home Assistant** — kontrollera att **Publicera till Home Assistant** är på och att panelen
säger ansluten. Mäklaradress, användarnamn och lösenord är de vanliga bovarna.

**Knapparna och brytarna saknas** — **Låt Home Assistant styra klipparen** är av.
Med det av publiceras de inte alls, så det finns inget i Home Assistant att hitta.

**"Home Assistant rejected the token"** — token kan återkallas och överlever inte vissa återställningar.
Skapa en ny och klistra in den igen.

**"Not connected. Check the address, port, username and password."** — vanligen har mäklarinloggningen
raderats i Home Assistant. Tryck på **Konfigurera Home Assistant** igen: den märker att inloggningen inte längre
fungerar, skapar en ny och återansluter. En egen mäklare rörs aldrig.

Mer i **[Felsökning](Troubleshooting-sv)**.
