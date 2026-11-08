🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Push-varsler 🔔

Varsler på telefonens låseskjerm — **Klipping startet**, **Sone fullført: Forplenen**, **Kjører til ladestasjonen for å lade — gjenstår av jobben**,
**Feil: …** — med **ingen app å installere og ingen Home Assistant**. De går gjennom telefonens egen
nettleser, og det er gratis. *(v2.7.0)*

Toolkit sender hver melding til push-tjenesten som er innebygd i telefonen din (drevet av Google for Android,
Apple for iPhone, Mozilla for Firefox), kryptert slik at bare telefonen din kan lese den. Det finnes ingen
konto hos noen og ingen tredjepartstjeneste fra oss imellom.

## Slå det på — fra telefonen

Åpne **Innstillinger → Telefontilgang og varsler** *på telefonen* og bla ned til **Push-varsler**. Siden sjekker fire ting og viser en ✅ eller
en ❌ med hva du skal gjøre for hver:

1. **Sikker adresse (https).** Nettlesere tillater bare push på en https-side, så åpne Toolkit fra
   **lenken utenfra** (adressen `mower-xxxx.lymowtk.cc` — se **[Fjerntilgang og telefonen din](Remote-Access-and-Phone-nb)**),
   ikke hjemmeadressen `http://192.168…`. En VPN endrer ikke dette: den sender deg fortsatt til http.
2. **Åpnet fra ikonet på Hjem-skjermen.** Telefoner må kjøre Toolkit fra ikonet.
   - **Android:** trykk **Installer på denne telefonen** — ett trykk, så spør telefonen om å installere.
   - **iPhone:** Apple har ingen installeringsknapp. Trykk **Vis meg hvordan jeg legger til ikonet** for de to trykkene
     (Del ⬆️ → **Legg til på Hjem-skjermen**), og åpne så Toolkit fra det nye ikonet. Bryteren
     låses opp av seg selv.
3. **Denne nettleseren støtter push.** iPhone trenger iOS 16.4 eller nyere.
4. **Ikke inne i Home Assistant.** Fra tillegget åpner du lenken utenfra i stedet.

Siden viser bare det som passer enheten du er på: en telefon ser sitt eget påslåingskort og
listen over telefoner; en datamaskin ser **QR-koden for å sette opp en telefon**, adressen og sitt eget **Denne datamaskinen**-kort.

Når alle fire er ✅, trykker du **Slå på for denne telefonen**. Telefonen spør én gang om Toolkit kan
vise varsler; svar Tillat. Den telefonen vises nå under **Telefoner som får varsler**, og
kanalen slås på.

## Hva du får, og hvor du velger det

De **samme korte meldingene** som Home Assistant-kanalen, fra den samme listen: **Hvilke
varsler → Velg…** åpner hver melding med sin egen av/på-bryter og en **Test**-knapp. **Send
test** på siden sender én test til hver telefon i listen og viser hva hver av dem svarte.

**Settet** *(v2.8.5)*: **Klipping startet** (med sonene den klipper), **Sone fullført** (med sonens navn),
**én melding per tur til ladestasjonen** når utfallet er kjent — *Kjører til ladestasjonen for å lade — gjenstår av jobben* (en
ladepause; «gjenopptas ikke av seg selv» når den ikke drar ut igjen av seg selv), *— jobb fullført*, *— jobb avbrutt* eller
*— jobben endte på N %* — **Gjenopptar jobben**, feil og advarsler, manuell handling kreves, og **Fulladet**.
**Jobb fullført** bare når jobben virkelig er fullført (klipperens egen fremdrift nådde slutten); ellers **Jobben
endte på N % — uferdig**. Lymows egne meldinger for de samme hendelsene gjentas ikke. **Pauset**, **Stoppet i
hagen**, **Feil fjernet**, **Toolkit oppdatert** og **Flere omganger** ble slått av én gang i v2.8.5 — slå hvilken som helst av dem
på igjen i **Hvilke varsler**.

## Lymows egne meldinger *(v2.8.1)*

Meldingene den offisielle Lymow-appen får — **klipping startet**, **regn**, **ladefeil** og resten — kommer også
hit, på den kanalen som er på, med klipperens navn som tittel og med Lymows egne ord. Hver hendelse er
**ett** varsel: når Lymow sender en melding om noe, sendes ikke Toolkits egen melding for den samme hendelsen
i tillegg. Det finnes ingen egen bryter — varsler er på eller av.

For dette holder Toolkit klipperens **Varselnivå** på **Alle** (Innstillinger → Telefontilgang og
varsler → **Lymows egne varsler**). Det er den samme innstillingen som i den offisielle appen, så begge viser alltid
den samme verdien, og den er låst der fordi Toolkit også bruker disse meldingene til å våkne og handle (se
**[Avanserte data](Advanced-Data-Tab-nb)** → Skytrafikk). Hva som når telefonen din, velges fortsatt i **Hvilke
varsler**.

## Reglene

- **Én kanal om gangen.** Slår du på denne, slås **Home Assistant-telefonvarsler** av,
  og slår du på dem, slås denne av. Siden sier hvilken som er aktiv.
- **Hver telefon i listen får hver melding** til du trykker **Fjern** på den. To eller tre
  telefoner i en husholdning er tanken.
- **En telefon som sletter nettleserdataene sine eller ikonet**, fjernes fra listen av seg selv
  første gang en melding ikke når frem til den, og listen sier hvorfor. Slå det på igjen fra den telefonen.
- **Datamaskiner også.** Chrome, Edge eller Firefox på en PC kan motta dem uten noe installeringstrinn: trykk
  **Slå på for denne datamaskinen** på den datamaskinen. Siden **v2.8.1** finnes det ingen egen bryter for
  nettlesere på datamaskin. En nettleser som blokkerer push (Brave, for eksempel), sier fra om det med hva du skal endre i stedet for
  å feile i stillhet.
- **Adresse for telefoner.** Lenken utenfra, eller **Min egen https-adresse** hvis du kjører din egen https
  foran Toolkit (en omvendt proxy med et ekte sertifikat). En ren http-adresse avvises —
  telefonen ville avvist den også.

## Feilsøking

- **Knappen forblir grå.** Les ❌-linjen over den: den nevner den ene tingen som må fikses.
- **«Varsler er blokkert for dette nettstedet i nettleserens innstillinger — tillat dem, og prøv igjen».** Du svarte Ikke tillat én gang. Tillat dem i
  telefonens nettleserinnstillinger for Toolkits adresse, og kom så tilbake.
- **En telefon sluttet å få meldinger.** Se på raden dens: en melding som ikke kunne leveres, viser
  årsaken der. Hvis push-tjenesten avviste telefonens abonnement (Apple sier
  *VapidPkHashMismatch*), fornyer telefonen det av seg selv neste gang du åpner Toolkit fra
  ikonet *(v2.8.1)*. Hvis raden er borte, har telefonen droppet abonnementet sitt — slå det på igjen fra den
  telefonen.
- **iPhone viser ingenting.** Sørg for at du åpnet Toolkit fra ikonet på Hjem-skjermen, og at
  ikonet ble lagt til fra https-lenken utenfra (et ikon lagt til fra http-hjemmeadressen kan ikke motta
  push).
