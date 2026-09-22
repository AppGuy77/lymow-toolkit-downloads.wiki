🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt)

# Push-notifikationer 🔔

Notifikationer på din telefons låseskærm — **Job startet**, **Forhaven færdig**, **I ladestationen, lader**,
**Fejl: …** — **uden app at installere og uden Home Assistant**. De går gennem din telefons egen
browser, og det er gratis. *(v2.7.0)*

Toolkittet sender hver besked til den push-tjeneste, der er indbygget i din telefon (drevet af Google for Android,
Apple for iPhone, Mozilla for Firefox), krypteret, så kun din telefon kan læse den. Der er ingen
konto hos nogen og ingen tredjepartstjeneste fra os imellem.

## Sådan slår du det til — fra telefonen

Åbn **Indstillinger → Telefonadgang & notifikationer** *på telefonen*, og rul ned til **Push-notifikationer**. Siden tjekker fire ting og viser ✅ eller
❌ med, hvad du skal gøre ved hver:

1. **En sikker adresse (https).** Browsere tillader kun push på en https-side, så åbn Toolkittet fra
   dets **fjernlink** (adressen `mower-xxxx.lymowtk.cc` — se **[Fjernadgang og din telefon](Remote-Access-and-Phone-da)**),
   ikke hjemmeadressen `http://192.168…`. En VPN ændrer ikke på det: du lander stadig på http.
2. **Installeret på hjemmeskærmen.** Telefoner skal køre Toolkittet fra dets ikon.
   - **Android:** tryk på **Installer på denne telefon** — ét tryk, og telefonen spørger, om den må installere.
   - **iPhone:** Apple har ingen installationsknap. Tryk på **Vis mig, hvordan jeg tilføjer ikonet** for de to tryk
     (Del ⬆️ → **Føj til hjemmeskærm**), og åbn derefter Toolkittet fra det nye ikon. Kontakten
     låses op af sig selv.
3. **En browser, der understøtter push.** iPhone kræver iOS 16.4 eller nyere.
4. **Ikke inde i Home Assistant.** Fra add-on'et åbner du fjernlinket i stedet.

Siden viser kun det, der passer til den enhed, du er på: en telefon ser sit eget kort til at slå til og
listen over telefoner; en computer ser **QR-koden til at sætte en telefon op**, adressen, computerkontakten og —
kun mens computerbrowsere er tilladt — sit eget kort **Denne computer**.

Når alle fire er ✅, trykker du på **Slå til for denne telefon**. Telefonen spørger én gang, om Toolkittet må
vise notifikationer; svar Tillad. Den telefon står nu under **Telefoner, der får notifikationer**, og
kanalen slås til.

## Hvad du får, og hvor du vælger det

De **samme 31 korte beskeder** som Home Assistant-kanalen, fra samme liste: **Hvilke
notifikationer → Vælg…** åbner hver besked med sin egen til/fra-kontakt og en **Test**-knap. **Send
test** på siden sender én testbesked til hver telefon på listen og fortæller, hvad hver af dem svarede.

## Reglerne

- **Én kanal ad gangen.** Slår du dette til, slås **Home Assistant-telefonnotifikationer** fra,
  og slår du dem til, slås dette fra. Siden siger, hvilken der er aktiv.
- **Hver telefon på listen får hver besked**, indtil du trykker på **Fjern** ved den. To eller tre
  telefoner i en husstand er tanken.
- **En telefon, der rydder sine browserdata eller sletter ikonet**, fjernes fra listen af sig selv, første
  gang en besked ikke kan nå den, og listen fortæller hvorfor. Slå det til igen fra den telefon.
- **Tillad computerbrowsere** lader også en pc's Chrome, Edge eller Firefox modtage dem, uden installationstrin. Fra som standard; pc'er, der allerede står på listen, springes over, mens det er slået fra. Fra **v2.7.1** træder kontakten i kraft, i det øjeblik du slår den til — slå den til, og tryk så på **Slå til for denne computer** — og en browser, der blokerer push (Brave, for én), siger det og fortæller, hvad du skal ændre, i stedet for at fejle i stilhed.
- **Adresse til telefoner.** Fjernlinket, eller **Min egen https-adresse**, hvis du kører din egen https foran
  Toolkittet (en reverse proxy med et rigtigt certifikat). En almindelig http-adresse afvises —
  telefonen ville også afvise den.

## Fejlfinding

- **Knappen forbliver grå.** Læs ❌-linjen over den: den nævner den ene ting, der skal rettes.
- **„Notifikationer er blokeret for dette websted“.** Du svarede Tillad ikke én gang. Tillad dem i
  telefonens browserindstillinger for Toolkittets adresse, og kom så tilbage.
- **En telefon får ikke længere beskeder.** Se på dens række: en besked, der ikke kunne leveres, viser
  årsagen der. Er rækken væk, har telefonen opgivet sit abonnement — slå det til igen fra
  den telefon.
- **iPhone viser ingenting.** Sørg for, at du åbnede Toolkittet fra ikonet på hjemmeskærmen, og at
  ikonet blev tilføjet fra https-fjernlinket (et ikon, der er tilføjet fra http-hjemmeadressen, kan ikke modtage
  push).
