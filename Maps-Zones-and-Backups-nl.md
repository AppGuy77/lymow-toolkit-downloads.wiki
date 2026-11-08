🌐 [🇬🇧 English](Maps-Zones-and-Backups) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt) · [🇨🇳 简体中文](Maps-Zones-and-Backups-zh) · [🇵🇱 Polski](Maps-Zones-and-Backups-pl) · [🇭🇷 Hrvatski](Maps-Zones-and-Backups-hr) · [🇸🇮 Slovenščina](Maps-Zones-and-Backups-sl) · [🇳🇴 Norsk bokmål](Maps-Zones-and-Backups-nb) · [🇲🇾 Bahasa Melayu](Maps-Zones-and-Backups-ms) · [🇮🇳 தமிழ்](Maps-Zones-and-Backups-ta)

# Kaarten, zones en back-ups

Je kaart — zones, doorgangen, verboden zones, het laadstation en het RTK-basisstation — staat op de maaier en in je
Lymow-account. De Toolkit leest hem live uit, tekent hem nauwkeurig en geeft je hulpmiddelen voor back-up en
herstel die de officiële app niet heeft.

> **Kaarten bewerken werkt ook via de cloud** *(v2.11.0)*. Op het **[tabblad Afstandsbediening](Remote-Tab-nl)** kun je zones hernoemen,
> verwijderen, samenvoegen en splitsen, en **✏️ Kaart bewerken** maakt een nieuwe zone, verboden zone of doorgang of tekent een grens opnieuw
> door de maaier met het livebeeld te besturen — zonder Bluetooth. Rondom de kaart voegt de Toolkit dit toe: benoemen, back-uppen,
> herstellen, kopiëren tussen maaiers en maaien over meerdere kaarten.

## Zones selecteren en maaien ✅

Tik op zones op de kaart om ze te selecteren en gebruik daarna de zwevende knop **Geselecteerde zones maaien**.

**Er zijn geen kunstmatige beperkingen.** Met de Toolkit kun je **elke** zone selecteren en maaien — ook
zones verspreid over meer dan één kaart, en zones die je net in de officiële app hebt samengevoegd en die nog geen
naam hebben. Zones worden nooit grijs gemaakt als „onbereikbaar”. Een zone is maaibaar zodra de **maaier**
hem heeft ingeschakeld, dezelfde regel als in de officiële app. Kan de maaier ergens echt niet
komen, dan meldt *hij* „Zone niet bereikbaar” — dat oordeel ligt bij de Lymow-firmware,
niet bij de Toolkit.

**Je selectie overleeft het sluiten van de app.** Vanaf v1.46.2 geldt: kies je zones, start je de maaibeurt en sluit je daarna
de Toolkit, dan brengt opnieuw openen de geselecteerde zones terug **met hun maaivolgordenummers**, zolang
de maaibeurt loopt. Alleen zones die op de nu geladen kaart bestaan worden hersteld, en een
maaibeurt die je vanuit de officiële app hebt gestart wordt hersteld uit de eigen zonelijst van de maaier. Zodra de maaibeurt
klaar is, wordt er niets hersteld — een afgeronde taak tekent zijn selectie nooit opnieuw.

## Een zone hernoemen ✅ — geen Bluetooth nodig

Selecteer **één** zone en druk op **Zone hernoemen**. De naam wordt via de cloud naar de maaier gestuurd — hetzelfde
kanaal dat de officiële app gebruikt — en de Toolkit **leest de kaart daarna terug** en bevestigt
dat de nieuwe naam echt is toegepast voordat hij zegt dat het gelukt is.

Dat is vooral handig voor een net samengevoegde zone die nog geen naam heeft, zodat je hem later
makkelijk terugvindt. De nieuwe naam verschijnt ook in de officiële app.

## 🧩 Meerdere kaarten gebruiken — maaien over meer dan één kaart 🧰

De maaier heeft **één actieve kaart tegelijk**, en daarom kan de officiële app helemaal niet over meerdere
kaarten maaien. De Toolkit werkt daaromheen:

1. Zet **Meerdere kaarten gebruiken** aan en leg de zones van een andere opgeslagen kaart over de huidige.
2. Tik zones op **beide** kaarten aan, in de volgorde waarin je ze gemaaid wilt hebben.
3. Start de maaibeurt — hij loopt als **één taak**.

Achter de schermen groepeert de Toolkit de zones per kaart en zet ze in volgorde: naar het laadstation (een veilig punt
dat alle kaarten gemeen hebben), de actieve kaart wisselen, die groep maaien, en door naar de volgende.

> **Vereiste:** beide kaarten moeten **hetzelfde laadstation** gebruiken. Ze mogen **verschillende RTK-basisstations** gebruiken
> *(v2.7)*: elke opgeslagen kaart legt vast met welk basisstation hij is gemaakt, en wanneer de run overschakelt naar een kaart
> die met een ander basisstation is gemaakt, koppelt de Toolkit de maaier aan dat basisstation, wacht tot de maaier het bevestigt
> en wacht daarna op de RTK-verbinding voordat er gemaaid wordt. Weigert de maaier de koppeling, dan stopt de run en
> zegt hij waarom. Een groot terrein met meerdere basisstations kan in één run worden gemaaid.

Omdat de Toolkit dit aanstuurt, moet de Toolkit de hele maaibeurt blijven draaien. Er is
een knop **Multikaart afbreken** als je halverwege moet stoppen.

## 💾 Kaartback-ups ✅

In **[Instellingen](Settings-Tab-nl)** → Kaarten:

| Actie | Wat het doet |
|---|---|
| **Verbonden maaier back-uppen** | Slaat een kopie van de huidige kaart van de maaier op |
| **Hernoemen** | Geef hem iets betekenisvols — „Voorjaar, vóór samenvoegen” |
| **Herstellen → *maaier*** | Zet een opgeslagen kaart op de maaier die in Instellingen is gekozen — en koppelt het RTK-basisstation waarmee hij is gemaakt, als dat verschilt van het basisstation dat nu gekoppeld is |
| **Verwijderen** | Verwijder een herstelpunt |
| **Back-ups tonen van** | Toon de herstelpunten van een andere maaier. Door er een op deze maaier te herstellen **kopieer je een kaart tussen maaiers** die hetzelfde RTK-basisstation delen |

### Wanneer back-uppen

- **Voordat je zones opnieuw in kaart brengt, samenvoegt of splitst** in de officiële app. Karteerfouten zijn lastig
  terug te draaien, en een back-up kost seconden. (Kaartbewerkingen vanuit het tabblad Afstandsbediening maken eerst zelf een back-up van de kaart.)
- **Vóór een firmware-update.**
- **Voordat je de Toolkit verwijdert**, als je kopieën wilt bewaren (zie
  **[Verwijderen](Uninstalling-nl)**).
- Af en toe, zomaar. Je kaart staat voor echte uren langs de grens lopen.

### Herstellen

Herstellen vervangt de huidige kaart van de maaier. De maaier hoort **inactief en op het laadstation** te staan als je
het doet. Laat de Toolkit na een herstel de kaart opnieuw inlezen — je ziet de zones opnieuw getekend worden — voordat
je een maaibeurt start.

Elke back-up in de lijst toont het **RTK-basisstation** waarmee hij is gemaakt en of dat het basisstation is waaraan de
maaier nu gekoppeld is *(v2.7)*. Een kaart herstellen die met een ander basisstation is gemaakt, koppelt dat basisstation
automatisch, met dezelfde opdracht die de Lymow-app stuurt als je een basisstation koppelt; de Toolkit wacht tot
de maaier het bevestigt en vertelt je het resultaat. Weigert de maaier, dan blijft hij op zijn huidige
basisstation.

> ⚠️ **Een kaart naar een andere maaier kopiëren werkt alleen als beide maaiers hetzelfde RTK-basisstation gebruiken**, omdat
> de coördinaten van de kaart relatief zijn ten opzichte van de werkelijke positie van dat basisstation. Kopieer een kaart naar een maaier
> op een ander basisstation en de zones liggen op de verkeerde plek in de tuin.

## Waar je kaartgegevens staan, en waarom ze gevoelig zijn

Je kaart is de **GPS-grens van je perceel**. De Toolkit bewaart hem op je eigen computer:

| Platform | Locatie |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | in de installatiemap |
| Docker | de map `./data` naast `docker-compose.yml` |
| Home Assistant | de permanente gegevensmap van de add-on |

> 🔒 **Plak nooit ruwe kaart- of GPS-gegevens in een openbare issue, forumpost of Facebook-reactie.**
> Het is de locatie van je huis. Zie
> **[Bugs en beveiligingsproblemen melden](Reporting-Bugs-and-Security-nl)**.

## De satellietfoto uitlijnen 🧰

Satellietbeelden liggen meestal een paar meter verschoven, waardoor je zones er verkeerd uitzien zelfs
als ze perfect zijn. Klik op de kaart op **🔓 Luchtfoto ontgrendelen**, sleep de **foto** tot hij
over je echte zones valt, en zet hem dan weer vast.

**Je zones bewegen nooit — alleen de achtergrondfoto.** De uitlijning wordt per
locatie en luchtfotoleverancier onthouden, gedeeld door elke maaier daar; met twee of meer RTK-basisstations krijgt elk basisstation een eigen uitlijning
(**Instellingen → Multiple RTK → Luchtfoto uitlijnen**).


### 🗺️ Straatnamen op de satellietkaart *(v1.46)*

Met **Luchtfoto** en **Stratenkaart** allebei aan krijg je een hybride weergave: wegen en plaatsnamen
getekend over de luchtfoto, zodat je het gazon ziet en toch weet welke weg welke is. Met
satelliet uit is de Stratenkaart de achtergrond, zoals voorheen. Met allebei uit krijg je een kale achtergrond die
volledig offline werkt.

De labels worden nooit verplaatst door de **🔓 uitlijning van de luchtfoto** — die verschuift de *foto* zodat hij bij je
zones past, en de labels staan al op de goede plek.


## Veiligheid met meerdere maaiers 🔒

De kaart van elke maaier wordt strikt gescheiden gehouden. **Geen enkele kaartwijziging en geen enkele maaibeurt kan worden
verstuurd voordat de eigen livekaart van die maaier is binnengekomen** — een opdracht kan dus nooit op de kaart van een andere
maaier inwerken, wat een robot zijn positie zou kunnen laten verliezen.

Vanaf v1.46.2 blijft het kaartvak intussen niet meer leeg. Je **laatst opgeslagen kaart voor deze
maaier** wordt meteen getekend, met het label *„De kaart uit je Lymow-account wordt getoond (… geleden gelezen) — wijzigingen zijn vergrendeld tot de
maaier zijn eigen kaart stuurt.”*, en wordt vervangen zodra de livekaart binnenstroomt. Elke
kaartactie blijft tot die tijd geblokkeerd, precies zoals eerst — je kunt kijken, maar niets veranderen en geen
maaibeurt starten op een kaart die de maaier niet heeft bevestigd.

Als die stream wordt onderbroken, **vraagt de Toolkit nu zelf opnieuw** in plaats van eindeloos op
„Huidige kaart van deze maaier laden…” te blijven staan. Die toestand kwam vroeger het vaakst voor vlak na
een update, en je moest de officiële app openen om eruit te komen.
