🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Jūsų vejapjovė Home Assistant sistemoje

Pavadinimą „Home Assistant“ čia dalijasi du skirtingi dalykai, todėl verta žinoti, kurio norite:

| | Kas tai yra |
|---|---|
| **[Programa (priedas)](Install-Home-Assistant-lt)** | Visas Toolkit valdymo skydelis, veikiantis jūsų Home Assistant įrenginyje. |
| **Šis puslapis** | Paskelbia jūsų vejapjovę **į** Home Assistant kaip įrenginį su elementais, kuriuos galite automatizuoti. |

Jie veikia kartu, ir kiekvieną galite naudoti atskirai. Šis puslapis skirtas antrajam.

---

> **Neturite Home Assistant?** Tie patys pranešimai pasiekia jūsų telefoną be programėlės ir be Home Assistant:
> **[Tiesioginiai pranešimai](Push-Notifications-lt)**. Vienu metu vienas kanalas — įjungus vieną, kitas išjungiamas.

## Ką gaunate

Įrenginys su maždaug **70 elementų**: akumuliatorius, būsena ir klaidos, RTK pozicija, tikslumas, palydovai ir korekcijos amžius, WiFi arba 4G su signalo stiprumu, pjovimo aukštis, peilių ir važiavimo greitis, sesijos plotas, laikas ir eiga, bendros viso naudojimo sumos, žemėlapių sąrašas, programinės aparatinės įrangos ir serijos numeriai.

**RTK fix** yra Toolkit sprendimas, o ne neapdorota žymė: vejapjovės pozicionavimo žymė, pakelta paties RTK imtuvo šviežiu rodmeniu, kai jis sako Fiksuota arba Float — ta pati reikšmė, kurią vertina tikslumo apsauga (v2.2.2). Neapdorota žymė tebėra pasiekiama kaip **Position quality**.

Du naudingiausi yra **Dabartinė zona** ir **Dabartinis koridorius**. Vejapjovė nė vieno iš jų nepraneša — Toolkit juos apskaičiuoja pagal jos padėtį jūsų žemėlapyje. Ten, kur zonos persidengia, Dabartinė zona yra ta, kuri šiuo metu pjaunama — zona, kurią vykstantis pjovimas pasirinko ir dar nebaigė — o ne bet kuris daugiakampis, kuriame vejapjovė atsitiktinai yra. Įsijungiantis **Stotelės koridoriuje** yra puikus garažo vartų paleidiklis, kur kas geresnis nei spėjimas vien iš būsenos.

Įjungus **Leisti Home Assistant valdyti vejapjovę** pridedama: vejapjovės elementas (paleisti, pristabdyti, į stotelę), Į stotelę (išlaikyti užduotį), Į stotelę ir atšaukti užduotį, Atšaukti užduotį, Pašalinti klaidą, Savitikra ir Šviesų jungiklis, kad jūsų automatizacijos ir pranešimų mygtukai galėtų valdyti vejapjovę. Įjungiant klausiama, ar vejapjovė turėtų nuolat palaikyti ryšį su debesimi, ar tik reaguoti į komandas *(v2.8.6)* — žr. **Visada palaikyti ryšį** skirtuke **[Nustatymai](Settings-Tab-lt)**. Nuotolinis vairavimas nėra Home Assistant elementas: tai paties Toolkit nuotolinio valdymo rodinys valdymo skydelyje. **Gamyklinių nustatymų atkūrimas niekada neteikiamas.**

> Nuo v1.50.2 nebėra atskiro kameros elemento ar kameros jungiklio — tiesioginė kamera yra
> valdymo skydelio nuotolinio valdymo kortelėje (paties Toolkit Nuotolinio valdymo kortelė, įterpta žemiau). Jei turėjote seną
> kameros elementą, atnaujinimas jį už jus pašalina.

---

## Objektų pavadinimai

Vejapjovės objektai pavadinami pagal vejapjovę: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (tarpai virsta pabraukimo brūkšniais). Nauji objektai tokius pavadinimus gauna patys. Jau turėti
objektai išlaiko senus pavadinimus (pvz., `sensor.device_3ee0c0ecf1e4_battery`), kol jų nepervadinsite skiltyje
**Nustatymai → Home Assistant → Objektų pavadinimai**:

| | |
|---|---|
| **Peržiūra** | Rodo kiekvieno objekto seną ir naują pavadinimą, automatizacijas, scenarijus, scenas ir valdymo skydelius, kurie būtų atnaujinti, ir viską, ką reikia pakeisti rankiniu būdu. Nieko nekeičia. |
| **Pervadinti dabar** | Išsaugo atsarginę kopiją, pervadina objektus (jų istorija perkeliama kartu) ir atnaujina juos naudojančias automatizacijas, scenarijus, scenas ir valdymo skydelius. YAML failuose laikomi elementai išvardijami su tiksliu pakeitimu, kurį reikia atlikti rankiniu būdu. |
| **Atsisiųsti** | Išsaugo tuos elementus **tokius, kokie yra dabar** arba **su ID pagal vejapjovės pavadinimą**, o po jais pateikiamas kiekvieno seno ir naujo pavadinimo sąrašas paieškai ir pakeitimui. |
| **Atkurti / atnaujinti** | Grąžina atsisiųstą (arba redaguotą) failą į Home Assistant, prieš tai sukūrus atsarginę kopiją to, ką jis pakeičia. |

Išjungus **Įjungti Home Assistant ir automatizacijas**, pirmiausia išsaugoma ta pati atsarginė kopija; įjungus objektai pavadinami
pagal vejapjovę ir atnaujinama tai, kas juos naudoja.

## Įjungimas

**Nustatymai → Home Assistant** turi du konteinerius, kiekvieną su savo jungikliu. **Telefono pranešimai** yra viršuje ir
nieko daugiau nereikalauja. **Home Assistant ir automatizacijos** yra po juo: vienas jungiklis, **Įjungti Home Assistant ir automatizacijas**.

Home Assistant su tokiais įrenginiais bendrauja per MQTT, todėl jai reikia brokerio: priedo **Mosquitto broker**.

- **Home Assistant priede:** jei Mosquitto dar neįdiegtas, virš jungiklio yra mygtukas **Įdiegti Mosquitto**, kuris
  atveria priedo puslapį naujame lange; jungiklis lieka pilkas, kol Mosquitto nepaleistas, o tada pats atgyja be
  perkrovimo. Įjungus, priedas pats paima brokerio prisijungimą iš Home Assistant Supervisor,
  prideda MQTT integraciją, sritį „Lawn“ ir valdymo skydelį. Jokio adreso, jokio slaptažodžio, jokio prieigos rakto.
  Jei vėliau Mosquitto sustoja, sąranka nurodo jį paleisti (arba įdiegti) per Settings → Add-ons → Mosquitto broker — Home
  Assistant neleidžia priedui paleisti kitų priedų *(v2.8.1)*.
- **Windows, Docker, Linux ar macOS:** atverkite **Home Assistant adresas ir prieigos raktas (būtina ne priedo aplinkoje)** virš jungiklio ir pirmiausia įveskite
  juos (raktas gaunamas jūsų Home Assistant profilyje → Security → Long-lived access tokens). Tada jungiklis
  viską nustato pats, o jei jūsų Home Assistant turi priedus, per tą raktą įdiegia ir paleidžia Mosquitto.

**Prieš įsijungdamas** Toolkit ieško visko, kas galėtų kirstis, ir prašo jūsų patvirtinti: Lymow-HA
integracija (ji ir Toolkit dalijasi vienu Lymow debesies ryšiu ir išmeta vienas kitą), automatizacijos,
jau nurodančios Lymow, MQTT integracija, nukreipta į kitą brokerį — ir ankstesnis Toolkit diegimas, kurio vejapjovių
įrenginiai, valdymo skydeliai ir sritis „Lawn“ panaudojami vietoje, o seni brokerio prisijungimai pašalinami.

**Jis pasitaiso pats.** Kiekvieno paleidimo metu, kai tik vejapjovė prisijungia, Toolkit patikrina, ar Home Assistant atsako, ar
brokeris priima išsaugotą prisijungimą ir ar yra vejapjovės elementai, o jei kas nors ne taip, pats iš naujo atlieka
sąranką. Vienintelis dalykas, kurio jis negali pataisyti, — raktas, kurį Home Assistant atmeta: skydelis tai pasako ir prašo
naujo. Jums niekada nereikia valyti duomenų ir pradėti iš naujo.

## Kokį valdymo skydelį jis sukuria

Po vieną valdymo skydelį kiekvienai vejapjovei, pavadintą pagal vejapjovę: apžvalgos eilutė su akumuliatoriumi, būsena ir klaidomis, o po ja
paties Toolkit **nuotolinio valdymo rodinys** — tiesioginė kamera ir vairalazdė — įterptas iš Toolkit. Nieko daugiau: nuotolinis
vairavimas per Home Assistant elementus nevyksta, nėra nei važiavimo mygtukų, nei kortelių „Kur ji yra“ ir
„Valdikliai“. Kiekvienas elementas tebėra vejapjovės įrenginio puslapyje ir Apžvalgoje jūsų automatizacijoms.

Windows, Docker, Linux ir macOS sistemose valdymo skydelis yra Home Assistant šoninėje juostoje su roboto piktograma. Priede
šoninės juostos įrašas yra pats Toolkit, todėl valdymo skydelis pasiekiamas iš Apžvalgos arba per jo adresą.

## Telefono pranešimai

**Nustatymai → Home Assistant → Telefono pranešimai** — savas konteineris su savu jungikliu (v1.60.2). Jam
**nereikia** nei „Įjungti Home Assistant ir automatizacijas“, nei brokerio, nei jokios sąrankos: pranešimai eina per patį Home Assistant į
kiekvieną telefoną su Home Assistant Companion programėle. Priede nieko nustatyti iš viso nereikia; Windows,
Docker ar Linux sistemose naudojamas Home Assistant adresas ir prieigos raktas iš žemiau esančio konteinerio „Home Assistant ir automatizacijos“.

Žinutės sąmoningai trumpos — telefonas kaip pavadinimą rodo vejapjovės vardą, o tekste sakoma, ką ji daro:

| Pjovimas | Stotelė ir įkrovimas | Problemos | Toolkit veiksmai |
|---|---|---|---|
| Pjovimas pradėtas: Priekinė, Galinė veja | Grįžta į stotelę įsikrauti — užduotis dar nebaigta | Klaida: Užstrigo peilių variklis | Tvarkaraštis Darbo dienos nepavyko: … |
| Tęsiama užduotis: Galinė veja | Grįžta į stotelę įsikrauti — užduotis baigta | AVARINIS SUSTABDYMAS | Tvarkaraštis Darbo dienos praleistas: … |
| Zona baigta: Galinė veja | Visiškai įkrauta | Klaida pašalinta | Toolkit atnaujintas į 1.60.2 |
| Užduotis baigta: 3 zonos, 412 m², 58 min (41%) | Sustojo kieme | Įstrigo zonoje Galinė veja | Toolkit atnaujinimas nepavyko |
| Užduotis atšaukta / Užduotis pasibaigė ties 41 % — nebaigta | | Pakelta | Reikia jūsų: automatinis tęsimas pasidavė |
| Pristabdyta zonoje Galinė veja / Pristabdyta: žemas RTK | | Neprisijungusi / Vėl prisijungusi | PAUZĖ NEPATVIRTINTA, vis dar pjauna |
| | | Geografinės tvoros užraktas | Saugos apsauga: RTK tikslumas nepavyko |
| | | Įkrovimo sutrikimas | Saugos sustabdymas: … |
| | | Vejapjovės pranešimas #15 | Praėjimas 1 iš 2 baigtas / Kelių praėjimų pjovimas sustabdytas: … |
| | | | Vėl prisijunkite prie Lymow |
| | | | Pjovimas atšauktas: jį pradėjo ne Toolkit |

Priežastis ir pasekmė — vienas pranešimas: kai Toolkit pristabdo vejapjovę dėl RTK tikslumo ar dingusio bazės ryšio, eilutė
„Pristabdyta“ nurodo priežastį, o pačios vejapjovės „Pristabdyta“ po akimirkos nekartojama; Toolkit atliktas tęsimas
keliauja eilutėje „Tęsiama užduotis“ („Tęsiama užduotis: Galinė veja, RTK atsistatė“). **Tęsiama užduotis** įvardija pirmą užduoties zoną,
kurios vejapjovė dar nebaigė — kur ji keliauja, net kai išvažiuoja iš stotelės. **Kiekviena kelionė į stotelę — vienas
pranešimas** *(v2.8.5)*, siunčiamas, kai paaiškėja jos baigtis: „Grįžta į stotelę įsikrauti — užduotis dar nebaigta“ (arba „užduotis dar nebaigta,
savaime nebus tęsiama“, kai „Įkrovimas ir tęsimas“ išjungtas, ir „(lietus)“, kai grįžtama dėl lietaus), „— užduotis baigta“, „— užduotis
atšaukta“ arba „— užduotis pasibaigė ties 41 %“. Įkrovimo pertrauka — tas pranešimas, o po jo „Tęsiama užduotis“; „Visiškai įkrauta“ jai
nesiunčiamas. Kelionę namo dėl klaidos praneša pačios klaidos pranešimas. Grįžimas į stotelę, „Stotelėje“, lietus ir grįžimas dėl
išsikrovusio akumuliatoriaus vis dar sukelia Home Assistant įvykį, bet į telefoną nesiunčiami. „Klaida“ dešimt sekundžių laukia gedimo pavadinimo.

**Kiekvienas pranešimas turi savo jungiklį.** **Pasirinkti pranešimus…** atveria visą 31 žinutės sąrašą — po eilutę
kiekvienai žinutei, kiekviena su savo įjungimo jungikliu, tiksliu tekstu, kurį parodys telefonas, ir mygtuku **Bandyti**, kuris tą vieną
žinutę tuoj pat išsiunčia į jūsų telefonus. Kiekvienai grupei „Visus įjungti“ / „Visus išjungti“, „Numatytieji“ ir paieškos laukelis; skaičius šalia mygtuko rodo,
kiek jų įjungta. Tai vienas sąrašas visai paskyrai, saugomas Toolkit, todėl kiekvienoje naršyklėje matomas tas pats. Žinutė
siunčiama tik tada, kai įjungta „Tiesioginiai pranešimai į Home Assistant programėlę“, įjungta jos grupė ir įjungtas jos pačios jungiklis; įvykio esybė vis tiek suveikia
kiekvienam įvykiui. Žinutės ir jų mygtukai atkeliauja Nustatymuose pasirinkta kalba. Mygtukai **Pristabdyti, Tęsti, Į stotelę, Sustabdyti ir
į stotelę, Atšaukti užduotį ir Pašalinti klaidą** yra pranešime ir naudoja tą patį komandų kelią kaip skydelio mygtukai, todėl
jiems reikia **Leisti Home Assistant valdyti vejapjovę**. Kiekvienas įvykis taip pat sukelia Home Assistant **įvykio esybę** kiekvienai
vejapjovei jūsų automatizacijoms ir garsiakalbių pranešimams.

Pranešimai nepriklauso nuo įvykių žurnalo: jie siunčiami net išjungus „Įrašyti įvykius“.

---

## Išjungimas

Išjunkite **Įjungti Home Assistant ir automatizacijas**. Skelbimas sustoja, o sąrašas leidžia pasirinkti, ką pašalinti:
vejapjovių įrenginius ir jų elementus bei valdymo skydelius ir sritį „Lawn“ (abu pagal numatymą pažymėti). MQTT integracija,
jos prisijungimas ir Mosquitto brokeris siūlomi tik tada, kai niekas kitas Home Assistant sistemoje MQTT nenaudoja, ir pagal numatymą
nepažymėti — kieno nors kito Zigbee tiltas ar jutikliai niekada neišeina kartu su Toolkit. Priede patį Mosquitto reikia
pašalinti per Settings → Add-ons: Home Assistant neleidžia priedui šalinti kitų priedų, todėl sąraše tai nurodyta
*(v2.8.1)*. Jūsų nustatymai ir raktas išsaugomi, todėl
vėl įjungti — vienas spustelėjimas. Išjungta lieka išjungta, priede taip pat.

## Problemos?

**„Home Assistant already has an MQTT integration…“** — Home Assistant leidžia tik vieną MQTT integraciją, ir nė vienas jūsų vejapjovės elementas neatkeliavo per tą, kurią ji turi, todėl ji nukreipta į kitą brokerį. Pašalinkite ją per **Settings → Devices & Services → MQTT**, tada išjunkite ir vėl įjunkite **Įjungti Home Assistant ir automatizacijas**, nepažymėję šalinimo parinkčių. Jei ką tik įjungėte srautą, pirmiausia palaukite kelias sekundes ir bandykite dar kartą.

**Home Assistant nieko nerodo** — patikrinkite, ar **Įjungti Home Assistant ir automatizacijas** įjungta ir ar skydelyje rašoma **Įjungta.** su elementų skaičiumi. Dažniausiai kalti brokerio adresas, naudotojo vardas ir slaptažodis.

**Trūksta mygtukų ir jungiklių** — **Leisti Home Assistant valdyti vejapjovę** išjungta. Kai išjungta, jie iš viso neskelbiami, todėl Home Assistant sistemoje nėra ko rasti.

**„Home Assistant rejected the token“** — prieigos raktai gali būti atšaukti ir kai kurių atkūrimų neišlieka. Sukurkite naują ir įklijuokite jį dar kartą.

**„Šis Toolkit neskelbia: brokeris nepatvirtino ryšio.“** — paprastai brokerio prisijungimas buvo ištrintas Home Assistant sistemoje. Išjunkite ir vėl įjunkite **Įjungti Home Assistant ir automatizacijas**, nepažymėję šalinimo parinkčių: jis pastebi, kad prisijungimas nebeveikia, sukuria naują ir vėl prisijungia. Jūsų pačių brokeris niekada neliečiamas.

Daugiau **[Trikčių šalinimas](Troubleshooting-lt)**.
