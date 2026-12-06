🌐 [🇬🇧 English](Fleet-Mode) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Vlootmodus

Vlootmodus bestuurt **twee of meer maaiers als één geheel**. Het is de reden dat v2 bestaat. Alles hier vereist de 🚜-schakelaar in de koptekst, die alleen verschijnt als je Lymow-account meer dan één maaier heeft.

## De schakelaar

🚜 in de koptekst. **Aan:** elke maaier op de gekozen locatie staat op één kaart en de maaibediening werkt op de vloot. **Uit:** de Toolkit voor één maaier precies zoals voorheen, met de maaierkeuze in de koptekst. De keuze wordt op de server onthouden en overleeft herstarts, andere browsers en updates.

## Locaties

**Instellingen → Locaties.** Maak benoemde locaties ("Thuis", "Verhuur") en wijs elke maaier aan één toe. De maaierkeuze in de koptekst wordt in vlootmodus een **locatiekeuze**: de kaart, de camera's, de vlootkiezers en elke maaierkeuze tonen alleen de maaiers van die locatie. "Alle locaties" toont elke maaier. Een niet-toegewezen maaier is alleen onder "Alle locaties" te zien.

**Instellingen → Tijdzone → Tijdzones per locatie:** elke locatie kan een eigen zone hebben. Geplande maaibeurten, het nachtlicht en de schema's van de officiële app van de maaiers op die locatie lopen erop. Laat een locatie op "Tijdzone van de Toolkit" staan om de zone hierboven te gebruiken; zonder locaties geldt die ene zone voor elke maaier.

## De vlootkaart

De zones van elke maaier op één kaart, de omtrek van elke maaier in zijn **eigen kleur**, plus zijn live positie tijdens het maaien of zijn dock wanneer hij stilstaat. De kaart zoomt bij het openen naar de locatie. De overlays die je inschakelt — gemaaid gebied, versheid, precisieheat, linkheat — worden voor elke maaier getekend. Gemaaid gebied en versheid komen uit de eigen cloudgeschiedenis van elke maaier, dus elke installatie toont hetzelfde beeld.

**Maaierkleuren:** de stip naast de naam van een maaier in het overzicht is een kleurkiezer. Een kleur die een andere maaier al gebruikt wordt geweigerd. De kleur wordt op de server opgeslagen en gebruikt op de kaart, in de legenda, de kalender en het cameraraster.

**De statuspil** boven de kaart telt de vloot: "1 Maaien · 1 Laden · 0 Gepauzeerd", plus Wachten, Docken, Fout of Afstandsbediening wanneer een maaier in die staat is.

## Maaibediening in vlootmodus

De zwevende balk blijft. Wat verandert is waar een commando heen gaat:

- **Maaien starten:** de knop Maaien starten staat altijd in de balk, ook terwijl een andere maaier buiten is of gepauzeerd is, zodat je de maaiers één voor één kunt laten uitrijden. Kies zones op de vlootkaart — van welke maaier dan ook — en elke zone gaat naar de maaier waarvan hij is. Niets gekozen = je kiest welke maaiers al hun zones maaien. Hoe dan ook toont de kiezer alleen maaiers die nu kunnen starten — een die al maait, onderweg is naar het laadstation of een onvoltooide maaibeurt heeft om te hervatten staat er niet bij.
- **Wie maait wat** *(v2.15.0)*: als gekozen zones op de kaart van meer dan één maaier liggen, opent Maaien starten **Maaien starten —
  wie maait wat**: één rij per deel van het gazon met de maaier die het maait (zijn eigen maaier als die vrij is; een maaier die
  bezig is kan niet worden gekozen) en **Daarna**, een optionele **tweede beurt** door een andere maaier over dezelfde grond — bijvoorbeeld
  eerst een Lymow One, daarna een Lymow One Plus. De tweede beurt start op het moment dat de eerste maaier die zone als klaar meldt; hij wacht
  zolang die maaier bezig is of in zijn Niet storen-uren zit, en vervalt, met een regel in het gebeurtenislogboek, als de eerste
  maaibeurt eindigt voordat de zone af is of na een dag.
- **Pauzeren, Hervatten, Docken, Taak annuleren, Fout wissen:** er opent een kiezer met **alleen de maaiers waarop de actie nu van toepassing is** — maaiende maaiers voor Pauzeren, gepauzeerde voor Hervatten, maaiers met een fout voor Fout wissen. Tik om te kiezen, bevestig. Een gepauzeerde maaier krijgt altijd een **Hervatten**-knop, op elke pagina, ook terwijl een andere maaier maait.
- Een maaier die laadt met een **onvoltooide maaibeurt** krijgt **Hervatten** aangeboden, nooit Maaien starten (Starten zou de rest van de beurt weggooien). Docken is verborgen zolang een maaier dockt, laadt of opgeladen is.
- **Meervoudig maaien** in vlootmodus: kies zones, stel de beurten in, Start — elke maaier doet zijn eigen meervoudige beurt met zijn zones.

Elk commando dat de vloot stuurt wordt in het gebeurtenislog van die maaier vastgelegd: "🧹 ‘Storing wissen’ verzonden — door de Vlootkiezer".

## Tabbladen per maaier

In vlootmodus krijgen **Afstandsbediening**, **Geavanceerde gegevens** en **Instellingen** bovenaan een **Maaier**-keuze met de maaiers op de gekozen locatie. Kies een maaier en alles op het tabblad laadt opnieuw voor hem: Afstandsbediening verbindt zijn socket en camera opnieuw, Geavanceerde gegevens laadt elk log en paneel opnieuw, Instellingen laadt zijn secties per maaier opnieuw (Waarschuwingen & fouten, Opladen & hervatten, Maaiopties, Kaarten). De locatie in de koptekst wijzigen vult de keuzelijsten opnieuw en zet elk tabblad op een maaier van die locatie.

## De kalender

De kalender toont de zones van elke maaier. Kies zones van welke maaier dan ook — elke maaier doet zijn eigen — of plan "alle zones" voor elke maaier op de locatie. Het schema wordt per maaier opgeslagen (één kopie elk, aan elkaar gekoppeld), dus Aan / uit, ▶ Nu, Overslaan en Verwijderen gelden voor de kopie van elke maaier. Multi-kaartkeuzes worden ook per maaier gegroepeerd.

## Camera's

- **Camerakeuze:** de kaartcamera heeft een maaierkeuzelijst — richt hem op elke maaier.
- **Cameraraster:** 📷 op de kaart opent in vlootmodus de camera's van alle maaiers tegelijk. Tik op een beeld om alleen die camera op volledig scherm te zien (de andere feeds stoppen); ⊞ Raster brengt het raster terug en start ze opnieuw. Elke tegel heeft een eigen **Auto / WiFi / 4G**-verbinding (één instelling per maaier, gedeeld met het tabblad Afstandsbediening en de Overzichtscamera, opgeslagen op de server), een rode **✕** om een feed te verwijderen, een **Aanhouden**-schakelaar (die camera blijft live als de pagina op de achtergrond is; de andere stoppen en starten opnieuw als je terugkeert), de lichtknop, de telemetriepil en de eigen taakknoppen van de maaier.
- **Buitenshuis** (de link voor buitenshuis, Nabu Casa) neemt elke tegel meteen de Toolkit-relay in plaats van een
  directe verbinding te proberen die niet door de tunnel kan (v2.1.8) — de beelden komen binnen enkele seconden, niet pas na een halve minuut.
- **Telefoons:** het raster is één kolom rechtop en twee kolommen liggend; veeg voor de rest. Volledig scherm is **alleen liggend**: tik rechtop op ⛶ en het beeld wordt zijwaarts getoond tot je de telefoon draait; draai terug naar rechtop en volledig scherm eindigt.
- 4G-feeds gebruiken de eigen databundel van de maaier. Er is geen limiet aan de kant van de Toolkit — elke tegel beslist zelf.

## Cutting settings opslaan en versturen

In Vlootmodus gaat **Opslaan** zonder selectie naar **alle zones van elke maaier op de kaart**; met geselecteerde zones
vraagt het **Geselecteerde zones** of **Alle zones**, en de instellingen van elke zone gaan naar de maaier die hem bezit *(v2.10.3)*.
**Instellingen → Sturen naar andere maaiers** stuurt de maaiinstellingen die in Overzicht staan met één knop, **Sturen naar alle zones**, naar alle zones van de maaiers die je kiest
(elke maaier is om te beginnen geselecteerd). De schrijfactie van elke maaier wordt teruggelezen en
bevestigd in zijn gebeurtenislog. **Maaien starten** zonder selectie vraagt nog steeds eerst welke maaiers, zodat je alle zones van
slechts één maaier kunt maaien.

## Waarschuwingen & fouten (per maaier)

**Automatisch hervatten na een stop** werkt nu zelfstandig. Een fout stopt de maaier, de Toolkit wacht je vertraging af, wist de fout en stuurt Hervatten, tot **Pogingen** keer. In de foutenlijst **zet je een fout uit** (de maaier wacht dan op jou) of geef je er een eigen aantal pogingen aan. **Automatische veiligheidspauze aan** bepaalt alleen of de Toolkit de maaier zelf stopt wanneer tijdens het maaien een fout of weerstand optreedt. Elke fout wordt met naam vastgelegd, wat de schakelaars ook zeggen, met wat de Toolkit eraan deed.
