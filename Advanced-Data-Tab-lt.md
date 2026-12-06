🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Išplėstinių duomenų skirtukas

Visa, kas išplėstinio, vienoje vietoje, sutraukiamuose skyriuose. Nieko iš to nereikia
kasdieniam pjovimui — bet čia žiūrite, kai kažkas nutinka ne taip, ir būtent tai padeda
parengti gerą pranešimą apie klaidą.

## Pjovimo istorija ir bendros sumos 🧰

Jūsų užbaigti pjovimai ir bendros sumos: nupjautas plotas, sugaištas laikas, užbaigti pjovimai.

**Atsisiųskite tai.** Pjovimo istorijos skiltyje yra **eksportavimo diapazonas** — Šiandien, Šią savaitę, Paskutinės 30 dienų, Visos arba pasirinktinis nuo/iki — su **📋 Copy · ⬇ CSV · ⬇ TXT**. Failas suskirstytas į tris dalis: jūsų **bendra statistika**, **kiekvienas pjovimas** diapazone (data, zonos, plotas, %, laikas ir sunaudotas akumuliatorius) ir **suskirstymas pagal zonas**. Zonų nustatymai yra jūsų **dabartiniai** žemėlapio nustatymai, nes vejapjovė išsaugo, kurias zonas nupjovė kiekvienas pjovimas, ir jo plotą/laiką/%, bet ne nustatymus, kuriuos naudojo tuo metu. Didelis **Visos** eksportas nuskaito visą debesies istoriją, todėl tai gali užtrukti — mygtukai rodo įkėlimo ikoną ir lieka neaktyvūs, kol failas paruoštas, todėl pakanka vieno paspaudimo.

## Tiesioginė diagnostika 🧰

- **Variklio ir peilių būsena** — važiavimo ir peilių problemos, kurias praneša vejapjovė, aiškia kalba:
  perkaitimas, užsikimšimas / pasipriešinimas, viršsrovis, įstrigimas, pakėlimas / pasvirimas. Čia
  taip pat rodoma variklio temperatūra ir suvartojama srovė; didelė srovė reiškia, kad variklis su
  kažkuo kovoja.
- **Toolkit kompiuteris** — laisva vieta diske, kuriame yra Toolkit duomenys, tiesiogiai. Kai lieka mažiau nei
  2 GB, tampa raudona: Home Assistant sistemoje tai riba, žemiau kurios priedų atnaujinimai nebesiūlomi, o duomenų
  bazė gali sugesti. Šis skydelis atsidaro net tada, kai paties Home Assistant puslapis Saugykla neatsidaro.
  Jis taip pat nurodo, kai diskas yra **tik skaitymui** (Linux tai padaro po disko klaidos — diskas gali gesti):
  tada nieko negalima išsaugoti, o vejapjovės komandos vis tiek išsiunčiamos, bet praneša, kad atsarginė kopija nebuvo išsaugota.
- **RTK / GPS** — fiksacijos kokybė (Nėra pozicijos / Float / RTK fiksuota) kaip Toolkit sprendimas pagal vejapjovės pozicionavimo žymę ir paties RTK imtuvo šviežią rodmenį (pastaba nurodo, kuris nusprendė, kai jie nesutampa), horizontalus tikslumas metrais, sekami palydovai pagal juostas, signalo ir triukšmo santykis bei bazės korekcijos duomenų amžius (mažesnis — šviežesnis ir geresnis).
- **Tinklas / mobilusis ryšys** — kokiu ryšiu naudojasi vejapjovė, WiFi pavadinimas ir signalas,
  LTE signalas, SIM būsena.
- **Viskas (visi dekoduoti laukai)** — kiekviena vejapjovės siunčiama vertė, neapdorota. Naudinga, kai kas nors paprašo
  patikrinti ką nors konkretaus.

Užveskite pelę ant **?** šalia bet kurios vertės ir aiškia kalba pamatysite, ką ji reiškia.

## 🔋 Akumuliatorius ir įkrovimas *(v1.46, perdaryta v1.49)*

Akumuliatorius atlieka tris skirtingus dalykus, o iki v1.49 šis žurnalas matė tik vieną iš jų. Jis
žinojo, ar vejapjovė kraunasi, todėl **visa kita buvo įrašoma kaip stovėjimas ant stotelės** — įskaitant
užbaigtus pjovimus. Važiavimas, per dvi valandas suvartojęs 63 % akumuliatoriaus, atrodydavo kaip *„Ant
stotelės, nesikrauna — 99 % → 36 %“*, ir taip kartu būdavo iškreipiamas stovinčios vejapjovės išsikrovimo
rodiklis.

Pjovimas, įkrovimas ir stovėjimas ant stotelės dabar yra trys atskiri dalykai.

**Pjovimas** — viena kelionė nuo stotelės, nuo išvažiavimo iki grįžimo, įskaitant kelionę namo ir bet
kokį nuotolinį važiavimą. Rodoma, kiek ta kelionė kainavo: suvartotas akumuliatorius per valandą ir **kiek
vejos už tai nupjauta**, jūsų pačių vienetais. Į tą paskutinį skaičių verta atkreipti dėmesį per sezoną —
krentantis nupjautos vejos kiekis, tenkantis akumuliatoriaus procentui, yra tai, kaip atbukę peiliai, tanki
žolė ar senstantis akumuliatorius pasireiškia dar prieš netikėtai jus nustebindami.

**Įkrovimas** — vienas papildymas, nuo procento, ties kuriuo vejapjovė grįžo į stotelę, iki pilno, vienoje
eilutėje. Ant stotelės stovinti Lymow nesikrauna iki pilno ir nesustoja: ji nukrenta keliais procentais,
pati pasipildo ir kartoja tai, dažnai dešimtis kartų per dieną. Tikras papildymas išsidėsto per daug tokių
ciklų, todėl jie vėl sudedami į vieną — įskaitant tarpus, nes tas laikas yra dalis to, kiek jis truko.
Nedidelis jau pilno akumuliatoriaus papildymas įkrovimu nelaikomas.

**Ant stotelės** — lėtas išsikrovimas stovint, matuojamas tik iš laiko, tikrai praleisto stovint.

Po jais visa prisijungimo ir atsijungimo istorija saugoma lygiai taip, kaip anksčiau, nes būtent tai daro
įkrovimo gedimą suprantamą: bet koks gedimas, kurį vejapjovė pranešė tuo momentu, rodomas jo eilutėje, ir
tai paverčia *„vėl klaida 51“* į *„klaida 51 po to, kai jis buvo kraunamas keturiasdešimt minučių“*.

Atsidaro su aiškia kalba parašyta paskutinės dienos santrauka, pavyzdžiui:

> Pjovimas per 2 važiavimus sunaudojo maždaug 27 % akumuliatoriaus per valandą. Įkrovimas užtruko maždaug
> 1,2 val. ir grąžino 63 %. Stovėdama ant stotelės ji praranda maždaug 3 % per valandą. Kraunantis du kartus
> buvo pranešta apie gedimą: Įkrovimas neaptiktas.

Eilutės, įrašytos **iki v1.49**, paliekamos tokios, kokios yra, ir neįskaičiuojamos nė į vieną rodiklį —
jos negali pasakyti, kuris iš dviejų tai buvo, o spėjimas grąžintų pjovimą atgal į stotelės skaičių.
**Įrašyti įkrovimą** išjungus ir vėl įjungus pradedamas švarus žurnalas.

Viena eilutė vienam įkrovimo būsenos **pokyčiui**, o ne vienam nuskaitymui, kad savaitę stovėjusi vejapjovė
neprikimštų failo. Įrašymas pagal numatymą įjungtas: jis skaito duomenis, kuriuos vejapjovė jau siunčia,
todėl nesukuria papildomo debesies naudojimo. Yra jungiklis naujoms eilutėms sustabdyti ir 🗑 istorijai
išvalyti.

## ☁️ Debesies srautas 🧰 *(v2.8.1)*

Kiek Toolkit bendrauja su šia vejapjove per Lymow debesį:

- **Per paskutinę valandą išsiųstos žinutės.**
- **Režimas** — ką Toolkit daro šiuo metu, viena eilute:
  - **Miega** — atsijungta, nieko nesiunčiama, kaip ir uždarius oficialią programėlę; pažadina kita Lymow žinutė.
  - **Sustojusi** — nėra ko fiksuoti, nieko nesiunčiama; per minutę užmiega.
  - **Kraunasi** — akumuliatorius nuskaitomas kas 5 minutes dėl jūsų pranešimo *Visiškai įkrauta*.
  - **Pjauna** — viena žinutė kas 30 sekundžių (vejapjovė pati praneša savo padėtį ir būseną); įjungus tikslumo ir
    ryšio žemėlapį — kiekvienas vejapjovės RTK imtuvo rodmuo; įjungus tik apsaugą — viena žinutė kas 15 sekundžių.
  - **Šis puslapis atidarytas** — būsena kas 3 sekundes, o kol pjauna, ir nupjauto ploto žymėjimas kas 3 sekundes.
  - **Neatsako** — vejapjovė neatsako (išjungta, nėra signalo): viena žinutė per minutę, po 5 minučių užmiega,
    nebent kas nors žiūri.
- **Paskutinis vejapjovės atsakymas** ir **Ryšys** — prijungta ar miega, ir kodėl ryšys palaikomas („netrukus
  prasideda Toolkit tvarkaraštis“, „apsauga laukia, kol galės tęsti pjovimą“, …).

Kai vejapjovė sustojusi ir nėra ko fiksuoti, Toolkit po minutės atsijungia ir vėl prisijungia tą pačią akimirką, kai
Lymow praneša, kad vejapjovė pradėjo, tęsė ar sustojo dėl klaidos, kai atidarote puslapį ar siunčiate komandą,
prieš Toolkit tvarkaraštį ir kamerai. **Visada palaikyti ryšį** (Nustatymai → Ryšys)
palaiko ryšį, kaip anksčiau. Miego būsena Home Assistant sistemai nereiškia „neprisijungusi“ — ji išlaiko paskutines reikšmes.

## Įvykių žurnalas 🧰

**Saugoti (dienomis)** *(v2.9.2)*: Įvykių žurnalas, Telemetrijos istorija, Akumuliatorius ir įkrovimas bei RTK žurnalas turi po
laukelį **Saugoti** šalia savo jungiklio. Kiekvienas saugo paskutines 1–365 dienas (30, jei nepakeisite); senesni įrašai
šalinami kas valandą.

Datomis pažymėta istorija visko, kas buvo svarbu. Parko režimu **Rodyti** pasirenka **Šio skirtuko vejapjovė** arba **Visos vejapjovės** — visų
vejapjovių įvykiai viename sąraše pagal laiką, kiekviena eilutė prasideda vejapjovės pavadinimu *(v2.15.0)*; atsisiųstas žurnalas
pavadinamas pagal vejapjovę, kurios įvykius jis apima.

- Kiekvienas **vejapjovės veiklos pasikeitimas** — pradėta, tęsiama, pristabdyta, grįžta namo, stotelėje,
  kraunasi, visiškai įkrauta, laukia, nuotolinis valdymas, atnaujinama — ir **kas jį sukėlė**: ta
  Toolkit dalis, kuri išsiuntė komandą (kuris mygtukas, taisyklė ar apsauga), arba **ne pagal Toolkit komandą**, kai
  tai padarė oficiali programėlė, kitas Toolkit toje pačioje paskyroje arba pati vejapjovė. Pradžia pagal
  pačios vejapjovės tvarkaraštį taip ir įvardijama, kai vejapjovė apie tai praneša. *(v2.8.0)*
- Pradžios, tęsimo ir pabaigos eilutės **įvardija zonas** — „2 iš 5 zonų“, „visos 5 zonos“ arba „zonos dar
  nepraneštos“, o kai vejapjovė jas praneša, jas įvardija atskira eilutė — be to, spalvoti žymekliai padeda jas lengvai rasti:
  🟢 pradėtas, 🟡 pristabdytas, 🟣 tęsiamas.
- Kiekvienas **saugos pristabdymas, automatinis tęsimas ir pakartojimas** — su vieta ir rodmenimis,
  kurie tai sukėlė.
- Kiekviena **klaida ir įspėjimas, kurį praneša vejapjovė, išversti į aiškią kalbą** — „Peilių
  viršsrovis“, „Vejapjovė įstrigo“, „Silpnas RTK signalas“ ir taip toliau.
- **Ryšio įvykiai** — ryšio nutrūkimai, prisijungimai iš naujo ir paskyros konfliktai („Kita programėlė naudoja šios Lymow paskyros ryšį“).
- **RTK bazės pakeitimai** su paskutiniais 4 kiekvieno serijos numerio simboliais ir nurodymu, kas bazę perjungė.
- *(v2.8.1)* **📤 Išsiųsta vejapjovei** — kiekviena Toolkit siunčiama komanda ir kas ją išsiuntė, kad „ne pagal Toolkit
  komandą“ būtų galima patikrinti pagal šį sąrašą. Kiekvienas vejapjovės veiklos pasikeitimas dabar įrašomas
  iškart, kai įvyksta (ne tik tie, kuriuos pagavo reguliarus patikrinimas), vejapjovės valdymas iš skirtuko „Nuotolinis
  valdymas“ priskiriamas Toolkit, pjovimas, kurį pradėjo pačios vejapjovės tvarkaraštis, kaskart taip ir įvardijamas, o
  pradžiai, apie kurią vejapjovė praneša šiek tiek vėliau, įrašoma papildoma eilutė.
- *(v2.8.1)* **Pačios Lymow žinutės** (📲 „Pjovimas prasidėjo…“), eilutės **Įspėjimai ir klaidos: išsaugota** ir **Atšaukti
  ne Toolkit pradėtus pjovimus: įjungta / išjungta**, taip pat eilutės **😴 Atsijungta nuo debesies, kol jo prireiks / ⏰ Vėl prisijungta prie debesies** su priežastimi.

Kiekvienoje eilutėje yra ne tik laikas, bet ir **data**.

**Jis saugomas diske**, todėl išlieka po paleidimo iš naujo, atnaujinimo ar tiesiog uždarius naršyklę —
žurnale, kurį skaitote ryte, vis dar yra praėjusi naktis.

**Įrašyti įvykius** įjungia arba išjungia vejapjovės klaidų ir įspėjimų kodus; **visa kita visada
įrašoma** — pradžios, sustojimai, grįžimai į stotelę, paties Toolkit komandos ir saugos veiksmai. v2.8.0 šį nustatymą vieną kartą
įjungė visiems.
Trumpalaikiai kodai, kurie svyruoja paleidžiant (pvz., „Location service init timeout“), įrašomi
retai, kad neužtvindytų sąrašo.

**📋 Kopijuoti** paima tai, kas matoma ekrane; **⬇️ Atsisiųsti (.txt)** išsaugo visą įrašytą žurnalą kaip tekstinį failą —
tai naudingiausias dalykas, kurį galima pridėti prie [pranešimo apie klaidą](Reporting-Bugs-and-Security-lt).

## RTK žurnalai 🧰

Skirti LoRa radijo ar GPS navigacijos problemoms surasti.

- Tiesioginis **bitų per sekundę** ir **tikslumo** rodmuo antraštėje.
- Pasirinktinis **rašytuvas**, kuris kartu įrašo GPS ir LoRa duomenis, **po vieną eilutę kiekvienam
  širdies plakimui (heartbeat)**. Jis toliau rašo, **kai naršyklė neatidaryta**.
- Nuo **v1.48.2**, kol įrašymas įjungtas, Toolkit klausia vejapjovės **maždaug kas 2 sekundes** vietoj
  įprastų 30, kai niekas nežiūri — taip greitai, kaip vejapjovė atsako. Tai svarbu: anksčiau žurnalas
  rodė, kaip dažnai klausia *Toolkit*, o ne kaip dažnai praneša *jūsų vejapjovė*, todėl greitai pranešanti
  vejapjovė atrodydavo identiškai lėtai pranešančiai. **Kol įjungta, ji sunaudoja pastebimai daugiau
  duomenų — išjunkite ją, kai baigsite fiksuoti.**
- Rūšiuokite, filtruokite pagal GNSS ar LoRa, **📋 kopijuokite** arba **eksportuokite į CSV ar TXT** —
  atsisiuntimas atitiks tą kortelę, kurioje esate.
- Kiekviena eilutė prasideda **Vejapjovė** — kuri mašina ją sukūrė, kad kelių mašinų žurnalai išliktų
  atpažįstami — po to eina **Būsena**: ką ta vejapjovė tuo momentu darė (Pjauna, Pristabdyta, Grįžta į
  stotelę, Kraunasi, Nuotolinis valdymas ir taip toliau). Būsena yra kontekstas, kurio reikia likusiai
  eilutės daliai. Silpna pozicija, kai vejapjovė stovi ant stotelės po palėpės kraštu, yra normalu; tie
  patys skaičiai **pjaunant** yra gedimas, kurio ieškote. Abu stulpeliai taip pat yra CSV ir TXT
  atsisiuntimuose, o būsena užrašyta žodžiais.
- Tada mėginio laikas ir rodmenys: fiksacijos kokybė kaip pačios vejapjovės žymė (**Poz. kokybė**) ir kaip Toolkit sprendimas (**Pozicija** — žymė, pakelta šviežiu RTK imtuvo rodmeniu; reikšmė, kurią vertina tikslumo apsauga) greta, tikslumas, korekcijų amžius, LoRa pralaidumas kiekvienam kanalui, bazės būsena ir klaidų dažnis, **iš viso palydovų ir skaičius pagal juostas (L1/L2/L5)**, **signalo ir triukšmo santykis pagal juostas**, **radijo trukdžiai (CW)** ir **imtuvo stiprinimas (PAG)** kiekvienam kanalui bei pozicija.
- Žurnalai, kuriuos įrašėte **iki v1.41.1**, taip pat rodo abu stulpelius — būsena visada buvo įrašoma, tik
  nebuvo rodoma. Nieko nereikia įrašyti iš naujo.

> Nesate tikri, ką reiškia stulpelis? **📖 žodynėlis** (šalia versijos antraštėje) apibrėžia kiekvieną
> iš jų, iššifruoja kiekvieną santrumpą ir paaiškina visus 113 vejapjovės klaidų bei įspėjimų kodų.

Jei jūsų vejapjovė atsitiktinai praranda RTK ryšį ir klaidžioja, įjunkite rašytuvą ir leiskite jam veikti —
paskui eksportuokite langą aplink incidentą. Taip pat žiūrėkite automatinį **nutrūkimų žurnalą**
**[RTK ir ryšio žemėlapiuose](RTK-and-Link-Heat-Maps-lt)**, kuris fiksuoja nutrūkimus pats, jums nestebint.

## Telemetrijos istorija ir laukų skaitytuvai 🧰

Slenkanti vejapjovės duomenų istorija ir tyrimo įrankiai, kurie tikrina tiesioginius duomenis ieškodami
naujų ar nežinomų laukų — taip Toolkit ir toliau plečiasi, keičiantis vejapjovės programinei aparatinei
įrangai. **📋 Kopijuoti** paima visą skaitymo išvestį.

Tai tik skaitymo (stebėjimo) įrankiai. Juos saugu paleisti ir jie nieko nekeičia vejapjovėje.

## Ką siųsti su pranešimu apie klaidą

1. Jūsų **versiją** (rodoma antraštėje).
2. **Įvykių žurnalą** — **⬇️ Atsisiųsti (.txt)** — apimantį laiką, kai kažkas nutiko ne taip.
3. Ko tikėjotės ir kas įvyko, bei laiką, kada tai nutiko.
4. Jei tai susiję su RTK / ryšiu: **RTK žurnalo eksportą**.

> ⚠️ **Prieš įklijuodami bet kur viešai:** šiuose eksportuose gali būti jūsų **GPS koordinačių**,
> kurios yra jūsų valdos vieta. Neįklijuokite neapdorotų žemėlapio ar pozicijos duomenų į viešą
> pranešimą. Žiūrėkite **[Pranešimas apie klaidas ir saugumo problemas](Reporting-Bugs-and-Security-lt)**.
