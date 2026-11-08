🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Push-notifikationer 🔔

Notifikationer på din telefons låseskærm — **Klipning startet**, **Zone fuldført: Forhaven**, **Kører til ladestationen for at lade — job resterer**,
**Fejl: …** — **uden app at installere og uden Home Assistant**. De går gennem din telefons egen
browser, og det er gratis. *(v2.7.0)*

Toolkittet sender hver besked til den push-tjeneste, der er indbygget i din telefon (drevet af Google for Android,
Apple for iPhone, Mozilla for Firefox), krypteret, så kun din telefon kan læse den. Der er ingen
konto hos nogen og ingen tredjepartstjeneste fra os imellem.

## Sådan slår du det til — fra telefonen

Åbn **Indstillinger → Telefonadgang & notifikationer** *på telefonen*, og rul ned til **Push-notifikationer**. Siden tjekker fire ting og viser ✅ eller
❌ med, hvad du skal gøre ved hver:

1. **Sikker adresse (https).** Browsere tillader kun push på en https-side, så åbn Toolkittet fra
   dets **fjernlink** (adressen `mower-xxxx.lymowtk.cc` — se **[Fjernadgang og din telefon](Remote-Access-and-Phone-da)**),
   ikke hjemmeadressen `http://192.168…`. En VPN ændrer ikke på det: du lander stadig på http.
2. **Åbnet fra startskærmsikonet.** Telefoner skal køre Toolkittet fra dets ikon.
   - **Android:** tryk på **Installer på denne telefon** — ét tryk, og telefonen spørger, om den må installere.
   - **iPhone:** Apple har ingen installationsknap. Tryk på **Vis mig, hvordan jeg tilføjer ikonet** for de to tryk
     (Del ⬆️ → **Føj til hjemmeskærm**), og åbn derefter Toolkittet fra det nye ikon. Kontakten
     låses op af sig selv.
3. **Denne browser understøtter push.** iPhone kræver iOS 16.4 eller nyere.
4. **Ikke inde i Home Assistant.** Fra add-on'et åbner du fjernlinket i stedet.

Siden viser kun det, der passer til den enhed, du er på: en telefon ser sit eget kort til at slå til og
listen over telefoner; en computer ser **QR-koden til at sætte en telefon op**, adressen og sit eget kort
**Denne computer**.

Når alle fire er ✅, trykker du på **Slå til for denne telefon**. Telefonen spørger én gang, om Toolkittet må
vise notifikationer; svar Tillad. Den telefon står nu under **Telefoner, der får notifikationer**, og
kanalen slås til.

## Hvad du får, og hvor du vælger det

De **samme korte beskeder** som Home Assistant-kanalen, fra samme liste: **Hvilke
notifikationer → Vælg…** åbner hver besked med sin egen til/fra-kontakt og en **Test**-knap. **Send
test** på siden sender én testbesked til hver telefon på listen og fortæller, hvad hver af dem svarede.

**Udvalget** *(v2.8.5)*: **Klipning startet** (med de zoner, den klipper), **Zone fuldført** (med zonens navn),
**én besked pr. tur til ladestationen**, så snart udfaldet kendes — *Kører til ladestationen for at lade — job resterer*
(en opladningspause; „genoptager ikke af sig selv“, når den ikke selv kører ud igen), *— job fuldført*,
*— job annulleret* eller *— job afsluttet ved N%* — **Genoptager job**, fejl og advarsler, manuel handling påkrævet
og **Fuldt opladet**. **Job fuldført** kun, når jobbet virkelig er fuldført (plæneklipperens egen fremdrift nåede til
ende); ellers **Job afsluttet ved N% — ufærdigt**. Lymows egne beskeder om de samme hændelser gentages ikke.
**På pause**, **Stoppet i haven**, **Fejl ryddet**, **Toolkit opdateret** og **Flere omgange** (omgang færdig) blev
slået fra én gang i v2.8.5 — slå en af dem til igen under **Hvilke notifikationer**.

## Lymows egne beskeder *(v2.8.1)*

De beskeder, den officielle Lymow-app får — **klipning startet**, **regn**, **ladefejl** og resten — kommer også
frem her, på den kanal, der er slået til, med plæneklipperens navn som titel og med Lymows egne ord. Hver hændelse er
**én** notifikation: når Lymow sender en besked om noget, sendes Toolkittets egen besked om den samme hændelse ikke
også. Der er ingen separat kontakt — notifikationer er slået til eller fra.

Til det formål holder Toolkittet din plæneklippers **Notifikationsniveau** på **Alle** (Indstillinger → Telefonadgang &
notifikationer → **Lymows egne notifikationer**). Det er den samme indstilling som i den officielle app, så begge altid viser
den samme værdi, og den er låst dér, fordi Toolkittet også bruger disse beskeder til at vågne op og reagere (se
**[Avancerede data](Advanced-Data-Tab-da)** → Cloudtrafik). Hvad der når frem til din telefon, vælges stadig under **Hvilke
notifikationer**.

## Reglerne

- **Én kanal ad gangen.** Slår du dette til, slås **Home Assistant-telefonnotifikationer** fra,
  og slår du dem til, slås dette fra. Siden siger, hvilken der er aktiv.
- **Hver telefon på listen får hver besked**, indtil du trykker på **Fjern** ved den. To eller tre
  telefoner i en husstand er tanken.
- **En telefon, der rydder sine browserdata eller sletter ikonet**, fjernes fra listen af sig selv, første
  gang en besked ikke kan nå den, og listen fortæller hvorfor. Slå det til igen fra den telefon.
- **Også computere.** En pc's Chrome, Edge eller Firefox kan modtage dem uden installationstrin: tryk på
  **Slå til for denne computer** på den computer. Siden **v2.8.1** er der ingen separat kontakt til
  computerbrowsere. En browser, der blokerer push (Brave, for eksempel), siger det og fortæller, hvad der skal ændres,
  i stedet for at fejle i stilhed.
- **Adresse til telefoner.** Fjernlinket, eller **Min egen https-adresse**, hvis du kører din egen https foran
  Toolkittet (en reverse proxy med et rigtigt certifikat). En almindelig http-adresse afvises —
  telefonen ville også afvise den.

## Fejlfinding

- **Knappen forbliver grå.** Læs ❌-linjen over den: den nævner den ene ting, der skal rettes.
- **„Notifikationer er blokeret for dette websted i browserens indstillinger — tillad dem, og prøv igen“.** Du svarede Tillad ikke én gang. Tillad dem i
  telefonens browserindstillinger for Toolkittets adresse, og kom så tilbage.
- **En telefon får ikke længere beskeder.** Se på dens række: en besked, der ikke kunne leveres, viser
  årsagen der. Hvis push-tjenesten afviste telefonens abonnement (Apple siger
  *VapidPkHashMismatch*), fornyer telefonen det selv, næste gang du åbner Toolkittet fra dets
  ikon *(v2.8.1)*. Er rækken væk, har telefonen opgivet sit abonnement — slå det til igen fra
  den telefon.
- **iPhone viser ingenting.** Sørg for, at du åbnede Toolkittet fra ikonet på hjemmeskærmen, og at
  ikonet blev tilføjet fra https-fjernlinket (et ikon, der er tilføjet fra http-hjemmeadressen, kan ikke modtage
  push).
