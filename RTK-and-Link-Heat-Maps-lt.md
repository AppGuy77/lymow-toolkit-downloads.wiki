🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt) · [🇨🇳 简体中文](RTK-and-Link-Heat-Maps-zh) · [🇵🇱 Polski](RTK-and-Link-Heat-Maps-pl) · [🇭🇷 Hrvatski](RTK-and-Link-Heat-Maps-hr) · [🇸🇮 Slovenščina](RTK-and-Link-Heat-Maps-sl) · [🇳🇴 Norsk bokmål](RTK-and-Link-Heat-Maps-nb) · [🇲🇾 Bahasa Melayu](RTK-and-Link-Heat-Maps-ms) · [🇮🇳 தமிழ்](RTK-and-Link-Heat-Maps-ta)

# RTK ir ryšio žemėlapiai

Du nepriklausomi šilumos sluoksniai žemėlapyje, kiekvienas su savo ⚙️ nustatymais. Rodykite bet kurį,
abu arba nė vieno. Jie yra 🧰 tik Toolkit funkcija, sudaromi iš **kiekvieno jūsų pjovimo** ir **nesukelia
jokio papildomo** debesies naudojimo — duomenys jau ir taip teka.

Jie atsako į du skirtingus klausimus, ir žinoti, kuris yra kuris, sutaupo daug spėliojimų.

## 🛰 Kelios RTK bazės *(v2.7.1)* 🧰

Jei naudojate **daugiau nei vieną RTK bazinę stotį** — antrą tolimai sklypo daliai arba bazę, kurią perkeliate iš vietos į vietą — kiekvienas išsaugotas žemėlapis buvo sudarytas su **viena konkrečia baze**. Vejapjovė neįrašo, su kuria, todėl atkūrus žemėlapį vejapjovė gali likti susieta su netinkama baze: tuomet ji pjautų **pasislinkusi per atstumą tarp dviejų bazių**, praneštų bazių neatitikimo klaidą ir nupieštų šilumos žemėlapius netinkamoje vietoje.

**Nustatymai → Multiple RTK** tai išsprendžia:

- Jis išvardija jūsų **bazes**. Ta, kurią praneša vejapjovė, jau yra sąraše — suteikite jai **pavadinimą**, kurį atpažinsite (serijos numerių laukai pakankamai platūs, kad juos būtų galima perskaityti). Kitas pridėkite nurodydami serijos numerį ir pavadinimą.
- Jis leidžia **priskirti kiekvieną išsaugotą žemėlapį bazei**. Kiekvienas žemėlapis, kurio **atsarginę kopiją padarote per Toolkit**, pažymimas baze, su kuria jis buvo sudarytas, todėl užsipildo pats; senesnius žemėlapius vieną kartą nustatote rankiniu būdu.
- **Atkuriant**, taip pat **kaskart perjungiant žemėlapį kelių žemėlapių pjovimo eigoje**, Toolkit **susieja žemėlapio bazę prieš vejapjovei pradedant pjauti**, todėl jos padėtis ir abu šilumos žemėlapiai sutampa.
- Bazė perjungiama tik **vejapjovei esant savo stotelėje** *(v2.8.0)*: atkūrimas ne stotelėje
  atmetamas su pranešimu, o kelių žemėlapių pjovimas pirmiausia pasiunčia vejapjovę namo — perjungus bazę vejoje
  vejapjovė galėtų atsidurti už savo žemėlapio ribų.
- **Palydovinis vaizdas kiekvienai bazei** *(v2.8.0)*. Kiekviena bazė jūsų žemėlapius ant palydovinės nuotraukos padeda šiek tiek
  kitaip, todėl kiekviena bazė turi **savo vaizdo sulygiavimą kiekvienam vaizdų teikėjui**. Kiekvienoje bazės eilutėje
  nurodoma, ar ji sulygiuota ekrane rodomam teikėjui, o **Sulygiuoti vaizdą** padaro dabartinio vejapjovės žemėlapio atsarginę
  kopiją, įkelia vieną iš tos bazės žemėlapių (vejapjovei esant stotelėje) ir atidaro atrakintą žemėlapį su pranešimo juosta: nuvilkite
  nuotrauką į vietą ir paspauskite **🔒 Užrakinti vaizdą**. Tada pasiūloma pereiti prie kitos bazės arba grąžinti įprastą
  žemėlapį. Perjungus bazę, sulygiavimas persijungia savaime — taip pat ir Parko režime, kur vaizdas seka
  pasirinktos vejapjovės bazę, o visų kitų vejapjovių kontūrai atitinkamai perstumiami. Dar nesulygiuota bazė
  naudoja vietos sulygiavimą; iki v2.8.0 turėtas sulygiavimas išlaikomas bazei, su kuria tuo metu buvo vejapjovė.
- Šiame puslapyje rodomas kiekvienos bazės **visas serijos numeris**; įvykių žurnale rodomi tik paskutiniai 4 jo simboliai.
- Žemėlapis, kuriam **nepriskirta jokia bazė**, palieka bazę, kurią vejapjovė naudoja dabar — vienos bazės kieme niekas nesikeičia, ten šio puslapio apskritai niekada nereikia.

Tai susiję tik su tuo, *kurios* bazės vejapjovė klausosi. Kur ta bazė *pasiekiama*, rodo žemiau esantis **Ryšio** žemėlapis.

## Pirmiausia — du dalykai, kurie gali sugesti

Jūsų vejapjovė nustato savo padėtį naudodama **RTK GPS**: ji gauna palydovų signalus *ir* pataisų
srautą iš jūsų **RTK bazinės stoties**, siunčiamą per **LoRa radijo ryšį**. Abu turi veikti.

| Sluoksnis | Į kokį klausimą atsako | Būdinga blogos vietos priežastis |
|---|---|---|
| 🛰 **Tikslumo žemėlapis** | *Ar vejapjovė čia pakankamai gerai mato dangų?* | Medžiai, pastatai, tvoros, nuo sienų atsispindintis signalas |
| 📡 **Ryšio žemėlapis** | *Ar vejapjovė čia dar girdi bazinę stotį?* | Atstumas, reljefas, siena ar šlaitas tarp bazės ir vejapjovės |

**Vejapjovė, nuklystanti už ribų, dažniausiai turi ryšio, o ne tikslumo problemą.** Kai
radijo ryšys nutrūksta, pataisos nebeateina ir padėtis nuklysta.

## 🛰 Tikslumo žemėlapis

Spalvotas tinklelis, rodantis, kokia gera yra **palydovinė (RTK) pozicija** visame jūsų sklype —
aiški / prastesnė / prasta.

Naudokite jį, kad:

- **Parinktumėte vietą RTK bazei.** Perkelkite ją, nupjaukite, palyginkite. Tai greičiausias būdas rasti
  tikrai geresnę vietą, o ne spėlioti.
- **Rastumėte probleminius kampus** — tą vieną lysvę po medžiais, kur ji visada ima trūkčioti.
- **Nuspręstumėte, kur atlaisvinti ar sugriežtinti ribas** (žemiau).

## 📡 Ryšio žemėlapis

Kaip sveikas yra **bazės ↔ vejapjovės radijo ryšys** kiekvienoje vietoje. Būtent šis suranda
**ryšio negyvąsias zonas** ir tikrąsias jūsų sistemos **veikimo nuotolio bei reljefo ribas**.

Jei tolimas kampas čia nuolat raudonas, joks GPS derinimas nepadės — vejapjovė ten negirdi
savo bazės. Pakelkite bazę aukščiau ar pastatykite ją centriškiau arba susitaikykite, kad tam kampui
reikia kitokio sprendimo.

## Kaip juos skaityti

**Saugoti (dienomis)** *(v2.9.2, Žemėlapis ⚙️)*: Ryšio žemėlapis ir Tikslumo žemėlapis saugo paskutines 1–365 dienas (30, jei
nepakeisite); senesni rodmenys šalinami kas valandą.

- Abu **labiau sveria naujausius praėjimus**, todėl **nuolatinė** negyvoji zona aiškiai išsiskiria,
  o vienkartinis nesklandumas išnyksta. Taip padaryta specialiai — kad viena bloga popietė
  visam laikui neišteptų žemėlapio.
- **Užveskite pelę bet kur**, kad pamatytumėte tikslius tos vietos skaičius.
- **Pasirinkite savo spalvas** kiekvienai juostai iš paletės — jokių šešioliktainių kodų rankinio vedimo.
- Jie piešia tik ten, **kur vejapjovė iš tikrųjų važiavo**. Tušti plotai reiškia, kad dar nėra duomenų,
  o ne gerus duomenis.

## 📡 Automatinis nutrūkimų žurnalas 🧰

Jei jūsų vejapjovė **atsitiktinai praranda RTK ryšį ir dingsta iš tinklo** — o po kelių minučių grįžta,
kartais spėjusi nuklysti už ribų — tai jums tai užfiksuos.

Toolkit **pats įrašo kiekvieną nutrūkimą ir atsistatymą** su:

- **laiko žyma**
- **vieta**, kurioje tai įvyko
- **ryšio reikšmėmis** tuo metu

Taigi retas, atsitiktinis nutrūkimas užfiksuojamas **nesėdint ir nestebint diagnostikos ekrano
laukiant, kada tai įvyks**. Skaitykite jį per **Ryšio žemėlapio ⚙️**.

Tai naudingiausias dalykas, kurį galima pridėti pranešant apie „mano vejapjovė vis dingsta iš tinklo“
problemą.

## 🛰 RTK tikslumo limitai pagal zonas 🧰

Galite nustatyti, **koks tikslus turi būti GPS pozicija, kol Toolkit dar nepristabdo vejapjovės** — ir
nustatyti tai **atskirai kiekvienai zonai ar koridoriui**.

Kodėl tai svarbu: vienas bendras slenkstis verčia rinktis neįmanomą pasirinkimą, jei jūsų sklypas
mišrus. Pakankamai griežtas juostai prie kelio reiškia, kad atviroje pievoje vejapjovė nuolat sustoja;
pakankamai laisvas pievai reiškia jokios realios apsaugos ten, kur ji svarbi.

Taigi:

- **Laisviau** plačiose atvirose vietose, kur trumpas nuklydimas nekenkia.
- **Griežčiau** prie kelio, nuolydžio, tvenkinio ar gėlyno.
- Ten, kur zonos **persidengia**, galioja **griežčiausias** limitas.
- Aplink stotelę yra **spindulys, kuriame patikra praleidžiama**, nes prie pačios stotelės pozicija
  paprastai būna prasta — be šios lengvatinės zonos apsauga neleistų vejapjovei net išvažiuoti.

**Kaip nustatyti:** **pirmiausia** pasirinkite zonas ar koridorius žemėlapyje, tada atidarykite ⚙️, nustatykite
reikšmę ir spauskite **Išsaugoti limitą pasirinktoms**. Išsaugoti įrašai, užvedus ant jų žemėlapyje, rodo
📍 ženkliuką. **Pašalinti pasirinktų perrašymą** grąžina juos prie bendro limito. Kai nieko nepasirinkta,
nustatyta reikšmė *ir yra* bendras limitas.

### Skaičių nustatymas

Limitas ir stotelės spindulys naudoja **▼ ▲ mygtukus su langeliu, į kurį galima įvesti**, o ne slankiklį. Laikykite
mygtuką, kad judėtumėte greitai; žingsnis darosi smulkesnis, kuo skaičius mažesnis, todėl į 0,05 m pataikyti
taip pat lengva kaip į 87 m — o slankiklis, apimantis visą intervalą, to niekada negalėtų, ypač pirštu.

**Limitas siekia iki 100 m; stotelės spindulys — iki 15 m.** 100 m limitas vejai skamba absurdiškai, ir vejai tai tikrai absurdiška. Jis skirtas stotelėms
garaže, klojime ar už namo pasislėpusioms, kur vejapjovė gali rodyti *dešimtis metrų* neapibrėžtumo, kol
išvažiuoja į atvirą vietą. Nustatyti tokį aukštą limitą iš esmės reiškia sakyti „čia nesaugoti“ — o tai
tiksliai teisinga vietoje, kurioje vejapjovė ir taip orientuojasi pagal savo kamerą.

> **Jei kažkur nustatėte laisvą limitą, o ji vis tiek pristabdo**, įsitikinkite, kad naudojate v1.39 ar
> naujesnę versiją. Anksčiau labai prastas rodmuo priversdavo Toolkit iš karto įvertinti didžiąją sklypo dalį
> ir pritaikyti griežčiausią bet kur rastą limitą — todėl laisvas limitas, kurį nustatėte būtent tai
> vietai, niekada negalėdavo įsigalioti. Laimi limitas tai vietai, kurioje vejapjovė iš tikrųjų yra dabar.

## 📡 Pristabdymas pagal zonas dėl ryšio (LoRa) 🧰

Ta pati idėja, pritaikyta **radijo ryšiui** — ir daugumai žmonių šis yra naudingesnis.

LoRa negyvosios vietos priklauso nuo **reljefo**, o ne nuo jūsų vejos. Už pašiūrės, nuo šlaito, už akmeninės
sienos: ryšys ten nutrūksta kaskart, o daugelyje tų vietų vejapjovė puikiai toliau orientuojasi pagal kamerą.
Pjovimo sustabdymas ten nėra sauga, tai tiesiog pertraukimas. Bet už dviejų zonų, prie kelio, nutrūkęs ryšys
iš tikrųjų yra priežastis sustoti.

Todėl kiekviena zona ir koridorius laikosi jūsų bendrosios elgsenos, nebent jiems nustatote vieną iš dviejų perrašymų:

| Elgsena | Kas ten įvyksta |
|---|---|
| *Be perrašymo* (numatytoji) | Naudoja jūsų bendrą ryšio apsaugos nustatymą. **Pašalinti pasirinktų perrašymą** grąžina vietą į šią būseną |
| **Tik visiškai nutrūkus (ignoruoti silpną)** | Tikras nutrūkimas vis tiek pristabdo; vien *silpnas* ryšys **čia** ignoruojamas |
| **Čia niekada nepristabdyti** | Ryšio apsauga toje vietoje visiškai išjungta |

- Pasirinkite zonas / koridorius žemėlapyje, atidarykite 📡 **Ryšio žemėlapio ⚙️**, pasirinkite **Elgsena pasirinktoms**, spauskite
  **Išsaugoti elgseną pasirinktoms**. Išsaugotos vietos, užvedus pelę, rodo 📡 ženkliuką.
- Ten, kur vejapjovė gali būti keliose iš karto, galioja **griežčiausias** pasirinkimas — išimtis niekada
  nenusveria griežtesnio kaimyno.
- Nustatymas pagal zoną visada gali būti tik *laisvesnis* už jūsų bendrą, niekada griežtesnis.
- **Praleisti prie stotelės** veikia ir čia dėl tos pačios priežasties kaip ir tikslumo apsauga: stotelė
  pastate yra nuolatinė negyvoji vieta, ir pristabdymas ten palieka vejapjovę įstrigusią toje vienintelėje
  vietoje, iš kurios ji privalo sugebėti išvažiuoti.

> **Pradėkite siaurai.** Padarykite išimtį tai konkrečiai negyvajai vietai, kurią patvirtinote Ryšio žemėlapyje — o ne
> visai sklypo pusei. Apsauga egzistuoja todėl, kad vejapjovė, praradusi pataisas, gali nuklysti už
> ribų, ir kiekviena išimtis yra vieta, kur to negalima išvengti.

Apsaugos, kurios veikia pagal visa tai — pristabdo ir tęsia pjovimą — yra
**[Saugos apsaugos ir automatinis atkūrimas](Safety-Guards-and-Auto-Recovery-lt)** puslapyje.

## Praktinė darbo eiga

1. **Pjaukite įprastai savaitę ar dvi.** Leiskite abiem šilumos žemėlapiams užsipildyti.
2. **Pirmiausia pažiūrėkite Ryšio žemėlapį.** Bet kokia nuolat bloga vieta yra bazės vietos ar
   reljefo problema — sutvarkykite tai prieš derindami ką nors kita.
3. **Tada pažiūrėkite Tikslumo žemėlapį.** Nuolatinės prastos vietos po medžiais ar prie namo yra
   fizika; planuokite jas apeidami.
4. **Nustatykite tikslumo limitus pagal zonas** — griežtai, kur klaida brangi, laisvai, kur ne.
5. **Padarykite išimtis patvirtintoms LoRa negyvosioms vietoms** — toms, kurias Ryšio žemėlapis kaskart rodo
   raudonai ir kur žinote, kad vejapjovė toliau puikiai važiuoja. Pirmiausia naudokite *Tik visiškai nutrūkus (ignoruoti silpną)*;
   *Čia niekada nepristabdyti* imkitės tik ten, kur net visiškas nutrūkimas nesukelia bėdų.
6. **Įjunkite apsaugas** kiekvieno šilumos žemėlapio ⚙️ lange, kad vejapjovė tikrai pristabdytų, o ne pjautų aklai.
   Kiekviena apsauga veikia savarankiškai — Nustatymuose niekas neturi būti įjungta, o langas gyvai rodo, ką apsauga
   mato ir ką darytų.
7. **Patikrinkite nutrūkimų žurnalą** po kiekvieno „vėl dingo iš tinklo“ atvejo.

## Susiję

- Tiesioginiai skaičiai ir RTK įrašymo funkcija: **[Išplėstiniai duomenys](Advanced-Data-Tab-lt)**
- Kas pristabdo ir tęsia pjovimą: **[Saugos apsaugos](Safety-Guards-and-Auto-Recovery-lt)**


## 🛰 Float ir be pozicijos plotai *(v1.46)*

Dvi papildomos spalvos šalia trijų tikslumo spalvų, įjungiamos kartu su **Rodyti Float / be pozicijos
plotus**. Jos atsako į kitokį klausimą nei tikslumo spalvos: ne *kiek tiksli buvo pozicija*, o
*ar apskritai buvo tinkama pozicija*.

- **Float pozicija** — vejapjovė ten pasiekė tik dalinę poziciją, maždaug 40 cm vietoj centimetrų.
  Paprastai medžiai, siena ar stogas, ribojantys jos dangaus matomumą.
- **Nėra pozicijos** — nėra RTK sprendimo: arba iš palydovų visai nieko, arba tik įprastas GPS,
  metrų tikslumu — pjauti iki ribos toks pat nenaudingas.

**Be pozicijos vietos iki v1.46 niekada nebuvo įrašomos.** Jos neturi tikslumo rodmens, kurį būtų galima
išsaugoti, todėl žemėlapis jas tiesiog atmesdavo — o tai reiškė, kad vienintelis labiausiai vertas dėmesio
dalykas buvo tas, kurio trūko. Dabar jos įrašomos ir **nedaro** įtakos vidutinio bei blogiausio atvejo
tikslumo skaičiams, rodomiems šilumos žemėlapio nustatymuose, nes tikslumo jos niekada nematavo.

Šios dvi spalvos piešiamos **ant** tikslumo spalvų, todėl be pozicijos vieta niekada nepasislepia po jomis.
Jos taip pat veikia savarankiškai: išjunkite tikslumo žemėlapį, palikite šias įjungtas, ir bus rodomi tik Float
bei be pozicijos plotai.
