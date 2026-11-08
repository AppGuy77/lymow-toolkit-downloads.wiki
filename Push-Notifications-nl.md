🌐 [🇬🇧 English](Push-Notifications) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Pushmeldingen 🔔

Meldingen op het vergrendelscherm van je telefoon — **Maaien gestart**, **Zone klaar: Voortuin**, **Terug naar het laadstation om op te laden — klus nog niet af**,
**Fout: …** — met **geen app om te installeren en geen Home Assistant**. Ze lopen via de eigen browser van je
telefoon, en dat is gratis. *(v2.7.0)*

De Toolkit stuurt elk bericht naar de pushdienst die in je telefoon is ingebouwd (beheerd door Google voor Android,
Apple voor iPhone, Mozilla voor Firefox), versleuteld zodat alleen jouw telefoon het kan lezen. Er is geen
account bij wie dan ook en geen dienst van derden van ons ertussen.

## Aanzetten — vanaf de telefoon

Open **Instellingen → Telefoontoegang & meldingen** *op de telefoon* en scrol naar **Pushmeldingen**. De pagina controleert vier dingen en toont per punt een ✅ of
een ❌ met wat je moet doen:

1. **Beveiligd adres (https).** Browsers staan push alleen toe op een https-pagina, dus open de Toolkit via
   zijn **link voor onderweg** (het adres `mower-xxxx.lymowtk.cc` — zie **[Toegang op afstand en je telefoon](Remote-Access-and-Phone-nl)**),
   niet via het thuisadres `http://192.168…`. Een VPN verandert daar niets aan: je komt nog steeds op http uit.
2. **Geopend via het beginschermpictogram.** Telefoons moeten de Toolkit vanaf zijn pictogram openen.
   - **Android:** tik op **Op deze telefoon installeren** — één tik, en de telefoon vraagt om te installeren.
   - **iPhone:** Apple heeft geen installeerknop. Tik op **Laat zien hoe ik het pictogram toevoeg** voor de twee tikken
     (Delen ⬆️ → **Zet op beginscherm**), en open de Toolkit daarna vanaf het nieuwe pictogram. De schakelaar
     komt vanzelf vrij.
3. **Deze browser ondersteunt push.** Een iPhone heeft iOS 16.4 of nieuwer nodig.
4. **Niet binnen Home Assistant.** Open vanuit de add-on in plaats daarvan de link voor onderweg.

De pagina toont alleen wat past bij het apparaat waarop je zit: een telefoon ziet zijn eigen aanzetkaart en de
lijst met telefoons; een computer ziet de **QR om een telefoon in te stellen**, het adres en zijn eigen kaart
**Deze computer**.

Staan alle vier op ✅, tik dan op **Aanzetten voor deze telefoon**. De telefoon vraagt één keer of de Toolkit
meldingen mag tonen; antwoord Toestaan. Die telefoon staat nu onder **Telefoons die meldingen krijgen**, en
het kanaal gaat aan.

## Wat je krijgt, en waar je het kiest

**Dezelfde korte berichten** als het Home Assistant-kanaal, uit dezelfde lijst: **Welke
meldingen → Kiezen…** opent elk bericht met een eigen aan/uit-schakelaar en een **Test**-knop. **Test
sturen** op de pagina stuurt één test naar elke telefoon in de lijst en meldt wat elke telefoon antwoordde.

**De set meldingen** *(v2.8.5)*: **Maaien gestart** (met de zones die hij maait), **Zone klaar** (met de naam van de
zone), **één bericht per rit naar het laadstation** zodra de afloop bekend is — *Terug naar het laadstation om op te
laden — klus nog niet af* (een laadpauze; „hervat niet vanzelf” als hij niet uit zichzelf weer naar buiten gaat),
*— klus klaar*, *— klus geannuleerd* of *— klus beëindigd bij N%* — **Klus wordt hervat**, fouten en waarschuwingen,
handmatige actie vereist, en **Volledig opgeladen**. **Klus klaar** alleen als de klus echt klaar is (de eigen
voortgang van de maaier heeft het einde bereikt); anders **Klus beëindigd bij N% — onafgemaakt**. De eigen berichten
van Lymow over dezelfde gebeurtenissen worden niet herhaald. **Gepauzeerd**, **Gestopt in de tuin**, **Fout gewist**,
**Toolkit bijgewerkt** en **Multi-pass** zijn in v2.8.5 eenmalig uitgezet — zet ze weer aan in
**Welke meldingen**.

## Eigen berichten van Lymow *(v2.8.1)*

De berichten die de officiële Lymow-app krijgt — **maaien gestart**, **regen**, **laadstoringen** en de rest — komen ook
hier binnen, op welk kanaal er ook aan staat, met de naam van de maaier als titel en in de eigen woorden van Lymow. Elke gebeurtenis is
**één** melding: als Lymow een bericht over iets stuurt, wordt het eigen bericht van de Toolkit over dezelfde gebeurtenis
niet ook nog verstuurd. Er is geen aparte schakelaar — meldingen staan aan of uit.

Hiervoor houdt de Toolkit het **Meldingsniveau** van je maaier op **Alle** (Instellingen → Telefoontoegang &
meldingen → **Eigen meldingen van Lymow**). Het is dezelfde instelling als in de officiële app, dus beide tonen altijd
dezelfde waarde, en hij is daar vergrendeld omdat de Toolkit deze berichten ook gebruikt om wakker te worden en in actie te komen (zie
**[Geavanceerde gegevens](Advanced-Data-Tab-nl)** → Cloudverkeer). Wat je telefoon bereikt, kies je nog steeds in **Welke
meldingen**.

## De regels

- **Eén kanaal tegelijk.** Dit aanzetten zet de **Home Assistant-telefoonmeldingen** uit,
  en die aanzetten zet dit uit. De pagina zegt welke actief is.
- **Elke telefoon in de lijst krijgt elk bericht** tot je bij die telefoon op **Verwijderen** drukt. Twee of drie
  telefoons in een huishouden is de bedoeling.
- **Een telefoon die zijn browsergegevens wist of het pictogram verwijdert** valt vanzelf uit de lijst de
  eerste keer dat een bericht hem niet kan bereiken, en de lijst zegt waarom. Zet het opnieuw aan vanaf die telefoon.
- **Ook computers.** Chrome, Edge of Firefox op een pc kan ze ontvangen zonder installatiestap: druk op die computer op
  **Aanzetten voor deze computer**. Sinds **v2.8.1** is er geen aparte schakelaar meer voor
  desktopbrowsers. Een browser die push blokkeert (Brave bijvoorbeeld) faalt niet stilletjes, maar zegt dat en
  vertelt wat je in plaats daarvan moet aanpassen.
- **Adres voor telefoons.** De link voor onderweg, of **Mijn eigen https-adres** als je zelf https vóór de
  Toolkit draait (een reverse proxy met een echt certificaat). Een gewoon http-adres wordt geweigerd —
  de telefoon zou het ook weigeren.

## Problemen oplossen

- **De knop blijft grijs.** Lees de ❌-regel erboven: die noemt het ene ding dat je moet oplossen.
- **„Meldingen zijn voor deze site geblokkeerd in de browserinstellingen — sta ze toe en probeer het opnieuw”.** Je hebt één keer Niet toestaan geantwoord. Sta ze toe in de
  browserinstellingen van de telefoon voor het adres van de Toolkit, en kom dan terug.
- **Een telefoon krijgt geen berichten meer.** Kijk naar zijn rij: een bericht dat niet bezorgd kon worden toont
  daar de reden. Als de pushdienst het abonnement van de telefoon heeft geweigerd (Apple meldt
  *VapidPkHashMismatch*), vernieuwt de telefoon het vanzelf de volgende keer dat je de Toolkit vanaf zijn
  pictogram opent *(v2.8.1)*. Is de rij weg, dan heeft de telefoon zijn abonnement laten vallen — zet het opnieuw aan vanaf
  die telefoon.
- **iPhone toont niets.** Controleer of je de Toolkit vanaf het pictogram op het beginscherm hebt geopend, en of
  het pictogram is toegevoegd vanaf de https-link voor onderweg (een pictogram dat vanaf het http-thuisadres is toegevoegd kan geen
  push ontvangen).
