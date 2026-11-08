🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Vaša kosilnica v Home Assistantu

Tu si ime »Home Assistant« delita dve različni stvari in dobro je vedeti, katero želite:

| | Kaj je |
|---|---|
| **[Aplikacija (dodatek)](Install-Home-Assistant-sl)** | Celotna nadzorna plošča Toolkita, ki teče na vašem računalniku s Home Assistantom. |
| **Ta stran** | Objavi vašo kosilnico **v** Home Assistant kot napravo z entitetami, na katerih lahko gradite avtomatizacije. |

Delujeta skupaj, lahko pa uporabljate tudi samo eno od njiju. Ta stran govori o drugi.

---

> **Nimate Home Assistanta?** Enaka obvestila pridejo na vaš telefon brez aplikacije in brez Home Assistanta:
> **[Potisna obvestila](Push-Notifications-sl)**. En kanal naenkrat — vklop enega izklopi drugega.

## Kaj dobite

Napravo s približno **70 entitetami**: baterija, stanje in napake, fiks RTK, natančnost, sateliti in starost popravkov, WiFi ali 4G z jakostjo signala, višina košnje, hitrost rezil in vožnje, površina, čas in napredek seje, skupne vrednosti od začetka, seznam zemljevidov, vdelana programska oprema in serijske številke.

**Fiks RTK** je presoja Toolkita, ne surova zastavica: zastavica položaja kosilnice, ki jo dvigne sveža meritev samega sprejemnika RTK, ko ta javi Fiksno ali Plavajoče — enaka vrednost, po kateri presoja varovalo natančnosti (v2.2.2). Surova zastavica je še vedno na voljo kot **Kakovost položaja**.

Najbolj uporabni sta **Trenutno območje** in **Trenutni kanal**. Kosilnica ne javlja nobenega od njiju — Toolkit ju izračuna iz njenega položaja glede na vaš zemljevid. Kjer se območja prekrivajo, je Trenutno območje tisto, ki se kosi — območje, ki ga je izbrala tekoča košnja in ga še ni končala — ne pa kateri koli mnogokotnik, v katerem se kosilnica slučajno nahaja. Vklop **V kanalu postaje** je čist sprožilec za garažna vrata, veliko boljši od ugibanja samo iz stanja.

Vklop **Dovoli Home Assistantu upravljanje kosilnice** doda entiteto kosilnice (zagon, premor, na postajo), Na postajo (ohrani opravilo), Na postajo in prekliči opravilo, Prekliči opravilo, Počisti napako, Samopreverjanje in stikalo Luči, tako da lahko vaše avtomatizacije in gumbi v obvestilih upravljajo kosilnico. Ob vklopu vas vpraša, ali naj kosilnica ostane ves čas povezana z oblakom ali naj se le odziva na ukaze *(v2.8.6)* — glejte **Ostani ves čas povezan** v **[Nastavitve](Settings-Tab-sl)**. Daljinska vožnja ni entiteta Home Assistanta: to je lasten daljinski pogled Toolkita na nadzorni plošči. **Ponastavitev na tovarniške nastavitve ni nikoli izpostavljena.**

> Od v1.50.2 ni več ločene entitete kamere ali stikala Kamera — kamera v živo je v
> kartici daljinskega upravljanja na nadzorni plošči (lastni zavihek Daljinsko v Toolkitu, vdelan spodaj). Če ste imeli staro
> entiteto kamere, jo posodobitev odstrani namesto vas.

---

## Imena entitet

Entitete kosilnice so poimenovane po kosilnici: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`, `lawn_mower.johnny_5_mower` (presledki postanejo podčrtaji). Nove entitete dobijo ta imena samodejno. Entitete, ki ste jih že imeli, obdržijo stara imena (na primer `sensor.device_3ee0c0ecf1e4_battery`), dokler jih ne preimenujete v **Nastavitve → Home Assistant → Imena entitet**:

| | |
|---|---|
| **Predogled** | Pokaže staro in novo ime vsake entitete, avtomatizacije, skripte, scene in nadzorne plošče, ki bi bile posodobljene, ter vse, kar je treba spremeniti ročno. Ne spremeni ničesar. |
| **Preimenuj zdaj** | Shrani varnostno kopijo, preimenuje entitete (njihova zgodovina se preseli z njimi) in posodobi avtomatizacije, skripte, scene in nadzorne plošče, ki jih uporabljajo. Elementi, shranjeni v datotekah YAML, so navedeni s točno spremembo, ki jo morate narediti ročno. |
| **Prenesi** | Shrani te elemente **takšne, kot so zdaj**, ali **z id-ji po imenu kosilnice**, spodaj pa je seznam vseh starih in novih imen za iskanje in zamenjavo. |
| **Obnovi / Posodobi** | Vrne preneseno (ali urejeno) datoteko v Home Assistant, potem ko varnostno kopira to, kar bo zamenjala. |

Izklop **Omogoči Home Assistant in avtomatizacije** najprej shrani enako varnostno kopijo; vklop poimenuje entitete po kosilnici in posodobi, kar jih uporablja.

## Vklop

**Nastavitve → Home Assistant** ima dva vsebnika, vsak s svojim stikalom. **Obvestila na telefon** so na vrhu in ne potrebujejo ničesar drugega. **Home Assistant in avtomatizacije** je pod njimi: eno stikalo, **Omogoči Home Assistant in avtomatizacije**.

Home Assistant se s takimi napravami pogovarja prek MQTT, zato potrebuje posrednika: dodatek **Mosquitto broker**.

- **V dodatku Home Assistant:** če Mosquitto še ni nameščen, je nad stikalom gumb **Namesti Mosquitto**, ki v novem oknu odpre stran dodatka; stikalo ostane sivo, dokler Mosquitto ne teče, nato pa samo oživi, brez osveževanja. Ko je vklopljeno, dodatek prevzame prijavo za posrednika od Supervisorja v Home Assistantu ter sam doda integracijo MQTT, področje Lawn in nadzorno ploščo. Brez naslova, brez gesla, brez dostopnega žetona. Če se Mosquitto pozneje ustavi, vas nastavitev pozove, da ga zaženete (ali namestite) v Nastavitve → Dodatki → Mosquitto broker — Home Assistant dodatku ne dovoli zaganjati drugih dodatkov *(v2.8.1)*.
- **V sistemih Windows, Docker, Linux ali macOS:** nad stikalom odprite **Naslov in dostopni žeton Home Assistanta (obvezno zunaj dodatka)** in ju najprej vnesite (žeton dobite v svojem profilu Home Assistanta → Varnost → Dolgotrajni dostopni žetoni). Stikalo nato vse nastavi ter prek tega žetona namesti in zažene Mosquitto, kadar vaš Home Assistant podpira dodatke.

**Preden se vklopi**, Toolkit poišče vse, kar bi lahko povzročilo spor, in vas prosi za potrditev: integracijo Lymow-HA (ona in Toolkit si delita eno samo povezavo z oblakom Lymow in druga drugo izrivata), avtomatizacije, ki se že sklicujejo na Lymow, integracijo MQTT, usmerjeno na drug posrednik — in prejšnjo namestitev Toolkita, katere naprave kosilnic, nadzorne plošče in področje Lawn se ponovno uporabijo, njene stare prijave za posrednika pa odstranijo.

**Sam se popravi.** Ob vsakem zagonu, ko je kosilnica na zvezi, Toolkit preveri, ali Home Assistant odgovarja, ali posrednik sprejme shranjeno prijavo in ali so entitete kosilnice prisotne, in če kaj ni v redu, sam znova izvede nastavitev. Edino, česar ne more popraviti, je žeton, ki ga Home Assistant zavrne: plošča to pove in vas prosi za novega. Podatkov vam nikoli ni treba brisati in začenjati znova.

## Nadzorna plošča, ki jo zgradi

Ena nadzorna plošča na kosilnico, poimenovana po kosilnici: vrstica s hitrim pregledom baterije, stanja in napak, pod njo pa lasten **daljinski pogled** Toolkita — kamera v živo in krmilna palica — vdelan iz Toolkita. Nič drugega: daljinska vožnja ne poteka prek entitet Home Assistanta in ni gumbov za vožnjo ter kartic »Kje je« ali »Upravljanje«. Vse entitete so še vedno na strani naprave kosilnice in v Pregledu za vaše avtomatizacije.

V sistemih Windows, Docker, Linux in macOS je nadzorna plošča v stranski vrstici Home Assistanta z ikono robota. V dodatku je vnos v stranski vrstici sam Toolkit, zato do nadzorne plošče pridete iz Pregleda ali prek njenega naslova.

## Obvestila na telefon

**Nastavitve → Home Assistant → Obvestila na telefon** — lasten vsebnik z lastnim stikalom (v1.60.2). **Ne** potrebuje Omogoči Home Assistant in avtomatizacije, posrednika ali kakršne koli nastavitve: potisna obvestila gredo prek samega Home Assistanta na vsak telefon z aplikacijo Home Assistant Companion. V dodatku ni treba nastaviti ničesar; v sistemih Windows, Docker ali Linux uporablja naslov in dostopni žeton Home Assistanta iz spodnjega vsebnika Home Assistant in avtomatizacije.

Sporočila so namenoma kratka — telefon kot naslov prikaže ime kosilnice, besedilo pa pove, kaj počne:

| Košnja | Vračanje na postajo in polnjenje | Težave | Dejanja Toolkita |
|---|---|---|---|
| Košnja se je začela: Sprednja, Zadnja trata | Vračanje na postajo na polnjenje — preostanek opravila | Napaka: Motor rezil je zastal | Urnik Delovni dnevi ni uspel: … |
| Nadaljevanje opravila: Zadnja trata | Vračanje na postajo na polnjenje — opravilo končano | ZASILNA ZAUSTAVITEV | Urnik Delovni dnevi preskočen: … |
| Območje končano: Zadnja trata | Povsem napolnjena | Napaka počiščena | Toolkit posodobljen na 1.60.2 |
| Opravilo končano: 3 območja, 412 m², 58 min (41 %) | Ustavljena na vrtu | Obtičala v Zadnja trata | Posodobitev Toolkita ni uspela |
| Opravilo preklicano / Opravilo končano pri 41 % — nedokončano | | Dvignjena | Potrebuje vas: samodejno nadaljevanje je odnehalo |
| Začasno ustavljeno v Zadnja trata / Premor: nizek RTK | | Brez povezave / Spet na zvezi | PREMOR NI POTRJEN, še vedno Košnja |
| | | Zaklep geo-ograje | Varnostno varovalo Natančnost RTK ni uspelo |
| | | Napaka polnjenja | Varnostna zaustavitev: … |
| | | Sporočilo kosilnice #15 | Prehod 1 od 2 končan / Večkratna košnja ustavljena: … |
| | | | Znova se prijavite v Lymow |
| | | | Košnja preklicana: ni je začel Toolkit |

Vzrok in posledica sta eno samo potisno obvestilo: ko Toolkit začasno ustavi kosilnico zaradi natančnosti RTK ali izgubljene povezave z bazo, vrstica Začasno ustavljeno navede razlog, lastno obvestilo kosilnice Začasno ustavljeno trenutek pozneje pa se ne ponovi; nadaljevanje, ki ga je sprožil Toolkit, je vključeno v vrstico Nadaljevanje opravila (»Nadaljevanje opravila: Zadnja trata, RTK nazaj«). **Nadaljevanje opravila** navede prvo območje opravila, ki ga kosilnica še ni končala — kamor je namenjena, tudi ko odpelje s postaje. **Vsaka vožnja na postajo je eno potisno obvestilo** *(v2.8.5)*, poslano, ko je znan njen izid: »Vračanje na postajo na polnjenje — preostanek opravila« (ali »preostanek opravila, sama ne bo nadaljevala«, ko je Polnjenje in nadaljevanje izklopljeno, ter »(dež)« pri vrnitvi zaradi dežja), »— opravilo končano«, »— opravilo preklicano« ali »— opravilo končano pri 41 %«. Odmor za polnjenje je to obvestilo in nato »Nadaljevanje opravila«; Povsem napolnjena se zanj ne pošlje. Vožnjo domov zaradi napake sporoči lastno obvestilo napake. Vračanje na postajo, Na postaji, Dež in vračanje na postajo zaradi nizke baterije še vedno sprožijo dogodek Home Assistanta, vendar se ne pošljejo na telefon. »Napaka« počaka deset sekund na ime okvare.

**Vsako obvestilo ima svoje stikalo.** **Izberite obvestila…** odpre celoten seznam 31 sporočil — ena vrstica na sporočilo, vsaka s stikalom za vklop/izklop, točnim besedilom, ki ga bo prikazal telefon, in gumbom **Preizkus**, ki to eno sporočilo takoj pošlje na vaše telefone. Vse vklopljeno / Vse izklopljeno za vsako skupino, Privzeto in iskalno polje; število ob gumbu pove, koliko jih je vklopljenih. To je en seznam za ves račun, shranjen v Toolkitu, zato ga vsak brskalnik vidi enako. Sporočilo se pošlje samo, ko so vklopljena Potisna obvestila v aplikacijo Home Assistant, njegova skupina in njegovo lastno stikalo; entiteta dogodka se še vedno sproži ob vsakem dogodku. Sporočila in njihovi gumbi prispejo v jeziku, nastavljenem v Nastavitvah. Gumbi **Premor, Nadaljuj, Na postajo, Ustavi in na postajo, Prekliči opravilo in Počisti napako** so priloženi obvestilu in uporabljajo isto pot ukazov kot gumbi na nadzorni plošči, zato potrebujejo **Dovoli Home Assistantu upravljanje kosilnice**. Vsak dogodek za vsako kosilnico sproži tudi **entiteto dogodka** v Home Assistantu, za vaše lastne avtomatizacije in obvestila prek zvočnikov.

Obvestila niso odvisna od dnevnika dogodkov: pošljejo se tudi, ko je Beleži dogodke izklopljeno.

---

## Izklop

Izklopite **Omogoči Home Assistant in avtomatizacije**. Objavljanje se ustavi, na seznamu pa izberete, kaj odstraniti: naprave kosilnic in njihove entitete ter nadzorne plošče in področje Lawn (oboje privzeto obkljukano). Integracija MQTT, njena prijava in posrednik Mosquitto so ponujeni samo, kadar MQTT v Home Assistantu ne uporablja nič drugega, in so privzeto neobkljukani — tuj most Zigbee ali tuji senzorji nikoli ne odidejo skupaj s Toolkitom. V dodatku sam Mosquitto odstranite v Nastavitve → Dodatki: Home Assistant dodatku ne dovoli odstranjevati drugih dodatkov, zato seznam to pove *(v2.8.1)*. Vaše nastavitve in žeton ostanejo, zato je ponovni vklop en klik. Izklopljeno ostane izklopljeno, tudi v dodatku.

## Težave?

**»Home Assistant že ima integracijo MQTT …«** — Home Assistant dovoli samo eno integracijo MQTT in nobena entiteta vaše kosilnice ni prišla prek obstoječe, zato ta kaže na drug posrednik. Odstranite jo v **Nastavitve → Naprave in storitve → MQTT**, nato izklopite **Omogoči Home Assistant in avtomatizacije** in ga znova vklopite, z neobkljukanimi odstranitvami. Če ste vir podatkov šele vklopili, najprej počakajte nekaj sekund in poskusite znova.

**V Home Assistantu se nič ne prikaže** — preverite, ali je **Omogoči Home Assistant in avtomatizacije** vklopljeno in ali plošča kaže **Vklopljeno.** s številom entitet. Naslov posrednika, uporabniško ime in geslo so običajni krivci.

**Gumbi in stikala manjkajo** — **Dovoli Home Assistantu upravljanje kosilnice** je izklopljeno. Ko je izklopljeno, sploh niso objavljeni, zato v Home Assistantu ni česa najti.

**»Home Assistant je zavrnil žeton«** — žetone je mogoče preklicati in nekaterih obnovitev ne preživijo. Ustvarite novega in ga znova prilepite.

**»Ta Toolkit ne objavlja: posrednik ni potrdil povezave.«** — običajno je bila prijava za posrednika v Home Assistantu izbrisana. Izklopite **Omogoči Home Assistant in avtomatizacije** in ga znova vklopite, z neobkljukanimi odstranitvami: opazi, da prijava ne deluje več, ustvari novo in se znova poveže. Vašega lastnega posrednika se nikoli ne dotakne.

Več na strani **[Odpravljanje težav](Troubleshooting-sl)**.
