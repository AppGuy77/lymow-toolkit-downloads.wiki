🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Kaitsed ja automaatne taastumine

🧰 **Ainult Toolkit.** See töötab taustal, jälgib nii niiduki **olekut** kui ka selle **vea- ja
hoiatuskoode** ning sekkub automaatselt — pannes niitmise pausile, kui tingimused halvenevad, ning
kustutades rikkeid ja jätkates, kui tegu on tavaliste valehäiretega.

Seadista see kõik jaotises **[Seaded](Settings-Tab-et)**. Igal valikul on **?** kohthõljuk, mis seletab
seda lihtsas keeles, ja iga osa saab eraldi sisse või välja lülitada.

> ### ⚠️ Loe see läbi, enne kui millelegi siit toetud
> - **See töötab ainult siis, kui Toolkit töötab.** Just seepärast on tähtis alati-töötav
>   taustateenus. Toolkit väljas = kaitseid pole.
> - **See ei asenda järelevalvet.** Miski siin ei tee niidukit ohutuks, et jätta see inimeste,
>   lemmikloomade või käte lähedale. Vaata **[Ohutus ja vastutusest loobumine](Safety-and-Disclaimer-et)**.
> - **Niiduki enda püsivaral on ikka viimane sõna.** See keeldub liikumast, kuni püsib päris
>   oht — nagu ülestõstmine või kaldu olek —, ükskõik mida Toolkit palub. See on
>   täpselt nii, nagu peab.

---

## Iga turvasüsteem seisab omal lülitil

*(v1.55)* On kolm sõltumatut süsteemi ja ühe väljalülitamine ei keela kunagi teist:

| Süsteem | Kus | Mida see teeb |
|---|---|---|
| **Turva-automaatpaus** | Seaded → Hoiatused ja vead | Peatab niiduki, kui sõidu ajal ilmneb viga või takistus |
| **Vigade automaatne kustutamine ja jätkamine** | Seaded → Hoiatused ja vead | Kustutab vea, ootab, jätkab, kinnitab, kuni **Katsete** arv korda |
| **RTK täpsusvalvur** ja **RTK ühendusvalvur** | Kaardi vahekaart | Paus, kui fiks või raadioside halveneb; jätkamine, kui see taastub |

Säte, mis vajab teist lülitit, on **halliks muudetud, kuni see lüliti on sees, samal
ekraanil**, ja muidu keeldub tööriistakomplekt seda sisse lülitamast. Enne v1.55 keelas Hoiatuste ja vigade
pealüliti vaikselt kõik teised, kui see oli väljas.

## Iga viga taaskäivitatakse, kui sa seda ei välista

*(v1.55)* Jaotises **Seaded → Hoiatused ja vead** katavad üks lüliti (**Vigade automaatne kustutamine ja jätkamine**), üks
**Katsete** arv (1 kuni 100 — "igavesti" ei ole) ja üks **Ootamine enne taaskäivitust** iga
vea. Vigade loend näitab **iga koodi, millest niiduk saab teatada**, rühmitatuna masina osa järgi, kust
see tuleb — **Tera ja niitmine, Ajam ja rattad, Kinnijäämine / libisemine / takistused, Dokkimine / laadimine /
aku, Navigeerimine ja rada, RTK ja positsioneerimine, Sensorid ja kaamera, Sisemine, Muu** — ja iga neist
taaskäivitatakse, kui sa seda seal välja ei lülita. Rida võib kanda oma katsete arvu globaalse
asemel, nii et põrkeraua löök võib proovida tosin korda, samal ajal kui surnud kaamera saab ühe.

**Väljalülitatud riket ei eirata.** Niiduk peatub ikka, sind hoiatatakse ikka ja see läheb ikka
Sündmuste logisse. Toolkit lihtsalt ei taaskäivita seda sinu eest — mis on täpselt see, kuidas niiduk
käitub ilma paigaldatud Toolkitita.

### Vaikimisi sees

*(v1.55)* **Kõik**, välja arvatud peatus, mis ei teata ühtegi veakoodi ("Peatunud, veakoodi
ei teatatud" jaotises Sisemine), mis on algusest välistatud, sest pole midagi, mida otsida. Kui olid
enne v1.55 seadistanud üksikuid vigu, kandusid sinu katsete arvud üle ridade kaupa ülekirjutustena.

### Rikked, mis vajavad alati sind

**Tõstetud, tõstmine blokeeritud, ohtlik langus, liigne kalle, piiridest väljas ja kaks tera-turvahoiatust.**
Kuni üks neist on aktiivne, ei saada tööriistakomplekt niidukile **mitte midagi** — see ei kustuta
viga, ei taaskäivita niidukit ega pane seda isegi pausile. Püsivara peatus põhjusega, ja
tõstetud niiduki taaskäivitamine tähendab pöörlevaid terasid seal, kus on käed. Need on loetletud
**Turvakriitiliste** all, lukustatuna, et näeksid täpselt, millised vead on sinu omad.

### Kuidas taaskäivitus töötab

Toolkit **kustutab vea**, ootab sinu **Oota enne taaskäivitust** loenduse, saadab **Jätka** ja kordab
kuni selle rikke enda arvuni, enne kui alla annab ja sind hoiatab. Hoiatused nimetavad tegeliku
rikke — nt *„Camera signal lost (#32)“*.

Taaskäivitus ei suru päris riket eemale. Kui põhjus on endiselt olemas, peatub niiduk lihtsalt uuesti,
milleks katsete arv ongi.

**Jätkamine kinnitatakse, mitte ei eeldata** (v1.45.0). Käsu saatmine ja edu teatamine pole sama, mis
niiduki liikumine — enne v1.45.0 tegi Toolkit esimest ja pärast tõstetud lõikepead sai tegelikult
uuesti käima vaid umbes iga neljas niiduk. Nüüd jälgib see niiduki enda olekut ja **saadab uuesti,
kuni niiduk tõesti töötab**, ning salvestab seejärel tulemuse sündmuste logisse:
**`resume_confirmed`** koos katsete arvuga, mis selleks kulus, või **`resume_not_confirmed`** koos
olekuga, milles niiduk kinni on. Kui sinu niiduk ei taaskäivitu, on just seda teist kirjet vaja
otsida — ja seda tasub kaasata, kui sellest teatad.

### Mis muutus versioonis v1.46

Neil olid omad lahtrid ja need on nüüd seade nende endi rikke real. Sinu senised valikud kandusid üle.

| Oli | Nüüd |
|---|---|
| Include blade warnings in monitoring | W#11 / W#12 / W#13 / W#32 read jaotises **Terad ja lõikamine** |
| Auto-clear bumper jam (E44) + Max E44 clear tries | **Põrkeraud kinni (#44)** rida jaotises Takistused ja põrkeraud |
| Max restart tries (üks ülempiir kõigele) | Iga rikke enda arv |
| On low battery (#31), return to dock | **Aku tühi (#31)** rida — see naaseb laadima, seega sel pole katsete arvu |

**Mootor ülekuumenenud (#2)** ja **Tera ülekuumenemine (W#11)** taaskäivitati enne v1.46 nagu kõike
muud ja nüüd ootavad sind, kui neid sisse ei lülita.

### RTK rikkest taastumine

*(v1.55)* Püsivara enda RTK ja positsioneerimise **vead** on read jaotises **RTK ja positsioneerimine**
vigade loendis ja neid taaskäivitatakse nagu kõike muud, kui neid ei välistata. Nende eripära on
muutumata: halb fiks on seisund, mitte sündmus, nii et tööriistakomplekt ootab enne iga katset, et fiks tuleks tagasi ja
**jääks** tagasi, ja kinni hoitud katse ei maksa midagi. See on eraldi asi allpool olevatest
täpsus- ja ühendusvalvuritest — need jälgivad mõõdetud kvaliteeti ja panevad pausile, kuni see **taastub**,
üldse ilma loendamiseta.

## 🛟 Tõsta lõikepea vabanemiseks

Paksu rohtu takerdunud niiduk teatab tavaliselt **tera kinnijäämisest**; maapinnale kinni jäänud
teatab **kinnijäämisest** või **ratta libisemisest**. Mõlemal juhul piisab lõikepea tõstmisest
tavaliselt selleks, et see saaks välja sõita.

Kui see on sees, muutub taastumine selliseks: **kustuta viga → tõsta lõikepea kõige kõrgemale
seadele → jätka**. Seejärel naaseb see sinu tavakõrgusele, kui niiduk on **puhtalt** lõiganud sinu
määratud aja — iga uus rike käivitab selle kella uuesti, nii et lõikepead ei langetata kunagi kohe
tagasi laiku, mis selle kinni jättis.

| Seade | |
|---|---|
| **Tõsta lõikepea vabanemiseks** | Sees/väljas — **vaikimisi väljas**, kuna see muudab sinu muru lõikekõrgust |
| **Lõikepea tõstmise katsed** | 1–5, vaikimisi **2** |
| **Naase tavakõrgusele pärast** | Puhta niitmise sekundeid, vaikimisi **90** |

- Kasutatakse **ainult** kinnijäämise / takerdumise / libisemise rikete puhul. Põrkeraua, aku, GPS-i
  või kaamera rike ei tõsta kunagi lõikepead — kõrgem lõikepea ei paranda ühtki neist.
- **Meelega piiratud.** Kui sinu katsed on otsas, Toolkit peatub, jätab niiduki pausile ja hoiatab
  sind. Tera, mis on tõesti kinni, või niiduk, mis on ka maksimaalsel kõrgusel tõesti kinni, ei tohi
  lõputult uuesti proovida.
- Kõrgus **pannakse alati tagasi** — sealhulgas siis, kui niitmine lõpeb, sa tühistad või Toolkit
  taaskäivitub keset päästmist. Seda ei jäeta kunagi tõstetuks.
- Iga tõstmine ja tagasiviimine jõuab **Sündmuste logisse** koos kõrguste ja katse numbriga.

## Tera takistus — kinnijäämine, kinni, ülevool, ülekuumenemine

Püüab kinni raskustes või seisma jäänud tera **isegi siis, kui niiduk ikka teatab, et „niidab“**.
See paneb niiduki pausile ja taastub samadel seadetel nagu ülal.

See on see, mis päästab teramootori märjas paksus rohus enda ära kõrvetamisest.

## Põrkeraua kinnijäämine (viga 44 / „E44“)

Kõige tavalisem **valehäire** neil masinatel. Kui lubatud, Toolkit **kustutab selle ja jätkab**,
proovides uuesti iga paari sekundi tagant — sa määrad, mitu katset, või piiramatult.

Alates v1.45.0 ootab see enne **Oota enne taaskäivitust (sekundites)** ära, nagu iga teine rike. Varem
kustutas see kohe, mis iganes seal seadsid, mistõttu seade näis katki olevat.

## Kinni / takistus („Vabaneb“)

Paneb niiduki pausile, kui see rabeleb end vabaks, selle asemel et lasta sel edasi tampida.

*(v1.56.4)* **„Escaping" on niiduki enda manööver**, seega ei pane Toolkit seda enam pausile hetkel, mil see algab. Kui niiduk sõidab millegi otsa ja annab tagurpidi, et end vabastada, saab ta **30 sekundit**, et omal jõul välja pääseda, enne kui takistusreegel selle pausile paneb — samamoodi nagu ametlik rakendus. Niiduk, mis on pärast seda ikka kinni, või mis annab teada tõelisest kinnijäämis- või ummistuskoodist, pannakse kohe pausile nagu varem. Just see oli „juhuslike pauside, mida ma ei oska seletada" taga, kõige sagedamini seal, kus RTK-signaal on nõrk ja niiduk kaldub ja libiseb rohkem: selle manöövri katkestamine kohe alguses võis jätta niiduki seisma ilma ühegi kuvatud veata ja ilma Lymow rakenduse teavituseta. Sündmuste logi salvestab iga manöövri — „vabaneb", seejärel kas niiduki, mis pääseb lahti, või pausi — ja nimetab iga pausi puhul, mille Toolkit saadab, mis niiduki pausile pani (Toolkiti põhjuseta paus nimetatakse ametlikuks rakenduseks, Home Assistantiks või teiseks Toolkitiks samal kontol). Kaugjuhtimisest väljumine ei pane enam pausile niitmist, mis polnud kunagi kaugjuhtimise all.

## 🛰 RTK täpsuse kaitse

Paneb niitmise pausile, kui **positsiooni kvaliteet halveneb** — kehv taevavaade, triiviv
fikseering — ja jätkab, kui see taastub, nii et see ei lõika ajal, mil pole kindel, kus ta on.

Sina valid vallandajad:

- **„halvem kui“ täpsuse** liugur
- **peata ujuva** fikseeringu korral
- **paus, kui Fikseering puudub** (satelliitfikseeringut pole üldse või on ainult tavaline meetritäpsusega GPS). Hinnatakse kahe näidu põhjal: niiduki positsioneerimislipp ja RTK-vastuvõtja enda olek, mida valvur küsib iga paari sekundi tagant — vastuvõtja värske Fikseeritud- või Ujuv-näit loeb fikseeringuks, sest lipp üksi näitab pärast iga laadimisjaamast lahkumist 5–30 sekundit Üksikpunkt-i, samal ajal kui vastuvõtja jääb sentimeetritäpsusega fikseerituks (v1.56.3)

*(v1.55)* **Paus Float-fiksil töötab niiduki tegelike fiksi kvaliteedi numbrite põhjal.** Varasemad versioonid lugesid
Float-fiksi kui "RTK fikseeritud" (niiduk teatab 0 = signaal puudub, 1 = üksikpunkt, 2 = RTK Float,
3 = RTK Fixed), nii et Float-reegel ei saanud kunagi rakenduda ja iga ekraan näitas Float-fiksi rohelisena.
Float-fiks kuvatakse nüüd kõikjal Float-ina, oranžina. Valvur teatab ka, mida ta tegi: paus,
mida niiduk eirab, logitakse kui `rtk_pause_unconfirmed`, ja Float või fiksi puudumine dokijaama
leebusraadiuses logitakse kui `rtk_guard_blocked` koos põhjusega. Kuni valvur on aktiveeritud, jälgitakse
niidukit iga 5 sekundi järel.

Läved saab seada **tsooni või koridori kaupa** — range tee ääres, lõtv lagedal väljal — koos
**armuraadiusega ümber laadimisjaama**, kus kontroll jäetakse vahele (fikseering on tavaliselt kehv
täpselt laadimisjaama juures, ja ilma armuraadiuseta ei saaks niiduk kunagi välja sõita). Vaata
**[RTK ja ühenduse soojuskaardid](RTK-and-Link-Heat-Maps-et)**.

Iga paus ja jätkamine **logitakse koos toonase asukoha ja täpsusega**.

## 📡 RTK ühenduse kaitse

**Eraldi, sõltumatu** kaitse, mis paneb niitmise pausile hetkel, mil **RTK tugijaama ja niiduki
vaheline raadioühendus katkeb**.

See on tõrge, kus niiduk lakkab parandusi vastu võtmast ja **triivib piiridest välja**, ning see on
kehvast satelliidi fikseeringust erinev probleem — mistõttu on tegu eraldi kaitsega.

- See **peatub kohapeal**, ootab ja **jätkab automaatselt**, kui ühendus on stabiilselt tagasi.
- See **ei doki meelega automaatselt**, sest dokkimiseks on ühendust samuti vaja.
- Valikuline: *peata ka siis, kui ühendus on vaid nõrk*, mitte ainult täielikult katkenud.
- **Tsooni ja koridori kaupa:** LoRa surnud kohad järgivad maastikku, ja paljudes neist jälgib niiduk
  hästi oma kaameraga — nii et iga tsooni või koridori saab seada **peatuma tavapäraselt**, **ainult
  täieliku katkestuse korral** (eira seal nõrka ühendust) või **ära siin kunagi peata**. Kus need
  kattuvad, võidab rangeim, ja tsoonipõhine seade saab olla ainult lõtvem kui sinu globaalne.
- **Jäta laadimisjaama lähedal vahele:** garaažis või kuuris asuv laadimisjaam on püsiv surnud koht;
  saad öelda kaitsele, et see jätaks niiduki rahule määratud kaugusel sellest, nii et niiduk ei jää
  ühte kohta lõksu, kust ta peab suutma välja sõita.

Mõlemad seatakse kaardi 📡 **Ühenduse soojuskaart ⚙️** all — vaata
**[RTK ja ühenduse soojuskaardid](RTK-and-Link-Heat-Maps-et)**.

Käita seda koos täpsuse kaitsega, üksi või mitte kumbagi — need teevad koostööd, nii et nad ei tülitse
kunagi omavahel selle üle, millal jätkata. Iga paus ja jätkamine logitakse koos asukoha ja
ühendusnäitudega.

## Aku tühi (#31) → naase laadimisjaama

Tühja aku viga saadab niiduki **laadima ja seejärel automaatselt jätkama**, selle asemel et jätta see
kuhugi hoovi lõksu.

---

## 🏠 Niiduki enda „naase vea korral laadimisjaama“

Sinu niidukil on **oma** seade, mis saadab ta koju hetkel, mil ta mõne veaga kokku puutub. See on sama
seade nagu ametlikus Lymow rakenduses, ja Toolkit näitab ja seab seda nüüd (**Settings → Safety**), nii
et need kaks ei saa kunagi omavahel vastuollu minna.

**See tühistab automaatse jätkamise ja võidab alati.** Niiduk tegutseb sekundite jooksul pärast viga,
samas kui automaatne jätkamine ootab meelega (vaikimisi 15 sekundit), enne kui kustutab ja jätkab. Nii
et sellega sees on tavaline tulemus laadimisjaamas **laadiv niiduk lõpetamata niitmisega**, mitte niiduk,
mis ise uuesti käima sai.

- Jäta see **sisse**, kui eelistad, et hätta sattunud niiduk pargib end ohutult koju.
- Lülita see **välja**, kui tahad, et automaatne jätkamine saaks selle uuesti käima seal, kus see
  peatus.

Kuna need kaks ei saa mõlemad korraga töötada, **lülitab Luba turvaline automaatpaus sisselülitamine
selle niidukil välja** — saadab tõesti selle käsu ja näitab lülitit lukustatult väljas koos põhjusega.
Enne v1.45.0 ütles Toolkit, et oli seda teinud, kuid ei saatnud kunagi midagi, nii et niiduk sõitis
edasi ise koju, samal ajal kui ekraan ütles teisiti.

Kummalgi juhul salvestab Toolkit üleandmise sündmuste logisse.

**Kas ta siis saadab niiduki uuesti välja, on sinu otsus, mitte Toolkiti oma.** Alates v1.46.2 jätkatakse
lõpetamata niitmist pärast laadimist ainult siis, kui **Luba automaatne laadimine ja jätkamine** on sisse
lülitatud (**Settings → Auto-recharge**, salvestatud niidukisse) — ja see läheb välja **sinu** „Jätka, kui
laetud kuni“ tasemel. Kui see seade on väljas, jääb niitmine pargituks, kuni jätkad selle ise.

**Dokkimine on korraldus.** Kui saadad niiduki Dock-nupuga koju, jääb see koju isegi automaatse laadimise
ja jätkamise sisselülitatuna. Ainult **Jätka** või uue niitmise alustamine saadab selle uuesti välja. Enne
v1.46.2 võis Toolkit selle iseenesest uuesti välja tuua, kui see oli laetud — sealhulgas siis, kui olid
selle meelega dokkinud, et vihma eest välja saada.

## 📡 Nõrk RTK signaal (#15)

Nõrk RTK signaal on **seisund, mitte ühekordne sündmus**. Rikke kustutamine ajal, mil signaal on veel
nõrk, tõstab selle lihtsalt uuesti üles, seega alates v1.46.2 **ootab taastumine, kuni fikseering tuleb
tagasi ja jääb tagasi**, enne kui kustutab. Ootamise ajal peetud katsed **ei lähe sinu katsete piiri
arvesse**, nii et niidukit, mis kaotab puu all mõneks minutiks oma fikseeringu, ei kanta pärast kolme
katset maha.

Selle lüliti ja katsete arv asuvad koos teiste RTK juhtelementidega jaotises **Täpsuse soojuskaart**
kaardil — mitte Hoiatuste ja vigade loendis.

## Mida logitakse

Iga turvaline paus, automaatne jätkamine ja uus katse läheb **Sündmuste logisse** jaotises
**[Täpsemad andmed](Advanced-Data-Tab-et)** koos ajatempli, asukoha ja seda vallandanud näitudega.
Turvatoiminguid logitakse **alati**, isegi kui oled üldise vea-/hoiatusvoo välja lülitanud.

**Logi hoitakse kettal.** See jääb üle taaskäivituste, uuenduste ja brauseri sulgemise — nii et „mida
Toolkit kella 3 ajal öösel tegi?“ on küsimus, millele saad järgmisel hommikul tegelikult vastata.

**📋 Kopeeri** selle logi juures on see, mille lisad veateatele.

## Soovituslik algseadistus

| Kaitse | Soovitus |
|---|---|
| Vigade automaatne kustutamine ja jätkamine | **Sees**, **Katsete** arv umbes 5; välista iga viga, mida eelistad kõigepealt ise vaadata |
| Tera takistus | **Sees** |
| RTK täpsuse kaitse | **Sees**, globaalselt lõtv, range teede või languste lähedastel tsoonidel |
| RTK ühenduse kaitse | **Sees**, kui niiduk on kunagi keset niitmist võrgust ära läinud — seejärel tee erandiks konkreetsed surnud kohad, mille oled ühenduse soojuskaardil kinnitanud |
| Aku tühi → laadimisjaam | **Sees** |
| Tõsta lõikepea vabanemiseks | **Sees**, kui niidad kõrget või ebatasast maad — 2 katset, 90 s tagasitulek |

Alusta konservatiivselt, seejärel vaata nädala pärast **Sündmuste logi**. Kui mõni kaitse peatab pidevalt,
pole kaitse probleem — see ütleb sulle midagi tõelist selle koha kohta.

---

## ⚠️ Aita seda paremaks teha

Rikkest taastumine vajab **päris maailma tagasisidet** — vealroode on rohkem, kui üks muru kunagi tekitab.
Kui sinu niiduk viskab koodi ja Toolkit tuleb sellega hästi toime, või tuleb halvasti toime, palun ütle
seda:

- **Mis kood** see oli (Sündmuste logi nimetab selle)
- **Mis juhtus** — kas see taastus, jäi silmusesse või andis alla?
- **Mida sa ootasid**

Postita see [Facebooki grupis](https://www.facebook.com/share/g/1Jc7YfPStf/) või ava
[issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Just nii läheb
taastumisloogika tõesti paremaks.
