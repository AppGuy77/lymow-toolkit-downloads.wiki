🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Saugos apsaugos ir automatinis atkūrimas

🧰 **Tik Toolkit.** Tai veikia fone, stebi ir vejapjovės **būseną**, ir jos
**klaidų bei įspėjimų kodus**, ir įsikiša automatiškai — pristabdo pjovimą, kai sąlygos pablogėja,
o pašalina gedimus ir tęsia, kai tai kasdieniai klaidingi pavojaus signalai.

Viską nustatykite **[Nustatymuose](Settings-Tab-lt)**. Kiekviena parinktis turi **?** užvedimo paaiškinimą
paprasta kalba, o kiekvieną dalį galima įjungti ar išjungti atskirai. Turint daugiau nei vieną vejapjovę,
parinktis **Vienodi nustatymai visoms vejapjovėms** skilties Įspėjimai ir klaidos viršuje *(v2.8.1)* visoms vejapjovėms taiko vieną
šių nustatymų rinkinį; ją išjungus, keičiamas vejapjoves pasirenkate iš sąrašo, o kiekvienas išsaugojimas jas įvardija.

> ### ⚠️ Perskaitykite tai, prieš pasikliaudami bet kuo iš to
> - **Tai veikia tik tol, kol Toolkit veikia.** Būtent todėl svarbi visada įjungta foninė
>   paslauga. Toolkit išjungtas = jokių apsaugų.
> - **Tai nepakeičia priežiūros.** Niekas čia nepadaro vejapjovės saugios paliekamos
>   šalia žmonių, gyvūnų ar rankų. Žr. **[Sauga ir atsakomybės apribojimas](Safety-and-Disclaimer-lt)**.
> - **Galutinį sprendimą vis tiek priima pačios vejapjovės programinė aparatinė įranga.** Ji atsisakys judėti, kol tęsiasi tikras
>   pavojus — pavyzdžiui, kai ji pakelta ar pasvirusi — nesvarbu, ko prašo Toolkit. Taip
>   ir turi būti.

---

## Kiekvienas gedimas turi savą paleidimo iš naujo nustatymą

*(v1.46)* Skiltyje **Nustatymai → Įspėjimai ir klaidos** vejapjovės pranešamos klaidos ir įspėjimai
sugrupuoti pagal mašinos dalį, iš kurios jie kyla — **Peiliai ir pjovimas, Pavara ir ratai, Įstrigimas, praslydimas ir
kliūtys, Stotelė, įkrovimas ir akumuliatorius, Navigacija ir maršrutas, RTK ir pozicionavimas, Jutikliai ir kamera, Vidiniai ir
nežinomi sustojimai**, **Kiti gedimai** (visi likę kodai, kuriuos vejapjovė gali pranešti) bei užrakinta grupė **Kritiniai saugai (nepaleidžiami iš naujo)**.
Atverkite kategoriją, kad pamatytumėte, ką reiškia kiekvienas gedimas, ir pasirinkite du dalykus: ar Toolkit paleidžia pjovimą iš naujo
dėl jo, ir **kiek kartų**.

Tai reiškia, kad buferio smūgis gali būti bandomas iš naujo tuziną kartų, o dėl mirusios kameros nebandoma iš naujo visai. Iki
v1.46 vienas jungiklis ir vienas „maks. paleidimų iš naujo bandymų“ laukas apėmė visus gedimus iškart.

**Išjungtas gedimas nėra ignoruojamas.** Vejapjovė vis tiek sustoja, jūs vis tiek esate įspėjami, ir jis
vis tiek patenka į Įvykių žurnalą. Toolkit tiesiog nepaleidžia jo iš naujo už jus — būtent taip
vejapjovė elgiasi be įdiegto Toolkit.

### Numatytai įjungta

Dėl daugumos gedimų pjovimas pagal numatytuosius nustatymus paleidžiamas iš naujo — **išjunkite** tuos,
kuriuos norėtumėte apžiūrėti patys. Šie iš pradžių **išjungti**: **Sustojo, gedimo kodas nepraneštas**, **Kodas, kurio Toolkit
neatpažįsta** *(v2.8.0)*, **Peilių viršsrovis (E#78)**, **Kelis kartus nepavyko inicijuoti (E#85)**, **Peiliai
įstrigo tankioje žolėje (E#89)**, **Peiliai perkaito (E#90)** ir kodai, kuriuos Toolkit pirmą kartą įvardijo v2.8.6 — akumuliatoriaus, atnaujinimo, WiFi,
Bluetooth, žemėlapio, koridoriaus ir jutiklių gedimai skiltyje **Kiti gedimai** — kurie toliau elgiasi kaip neatpažintas
kodas (taigi paleidžiami iš naujo tik tada, jei buvote įjungę **Kodas, kurio Toolkit neatpažįsta**). Kiekviena eilutė
rodo, ar ji įjungta.

**Kodas, kurio Toolkit neatpažįsta** apima bet kurį gedimo kodą, kuriam Toolkit neturi pavadinimo. Niekas negali pasakyti, ar
saugu paleisti iš naujo dėl tokio kodo — paaiškėjo, kad du iš jų reiškia „už žemėlapio ribų“, ir dėl jų vejapjovė vėl ir vėl važiuodavo į
garažo duris — todėl jis paliekamas ramybėje, nebent tą eilutę įjungsite.

### Gedimai, kuriems visada reikia jūsų

**Pakelta, pakėlimas užblokuotas, nesaugus nuokrytis, per didelis pasvirimas, už ribų, už žemėlapio ribų (#86, #87) ir maršruto
planuoklis, praradęs vejapjovės padėtį (#88)** *(paskutiniai trys — nuo v2.8.0)*. Kol vienas iš šių aktyvus,
Toolkit vejapjovei nesiunčia **visiškai nieko** — jis nepašalins klaidos ir nepaleis vejapjovės iš naujo.
Programinė aparatinė įranga sustojo ne šiaip sau, o pakelta vejapjovė, paleista iš naujo, reiškia besisukančius peilius ten, kur yra
rankos. Jie nepateikti kategorijose, nes nėra ko konfigūruoti.

### Kaip veikia paleidimas iš naujo

Toolkit **pašalina klaidą**, palaukia jūsų **Laukti prieš paleidžiant iš naujo** atgalinį skaičiavimą, siunčia **Tęsti** ir
kartoja iki to gedimo savo skaičiaus, tada pasiduoda ir jus įspėja. Įspėjimai įvardija tikrą gedimą —
pvz. *„Camera signal lost (#32)“*.

Paleidimas iš naujo negali priversti tikro gedimo dingti. Jei priežastis vis dar yra, vejapjovė tiesiog vėl sustoja —
būtent tam skirtas bandymų skaičius.

**Vienas incidentas — vienas skaičiavimas** *(v2.8.0)*. Jei tas pats gedimas pasikartoja per 10 minučių nuo paskutinio paleidimo iš naujo,
tęsiamas to paleidimo bandymų skaičiavimas, o ne pradedamas naujas, ir skaičiavimas prasideda iš naujo tik po 30
sekundžių tikro pjovimo. Anksčiau jį atstatydavo bet koks tęsimas, po kurio vejapjovė pavažiuodavo 3 sekundes, todėl ją buvo galima vėl
ir vėl nusiųsti į tą pačią kliūtį.

**Tęsimas yra patvirtinamas, o ne laikomas savaime suprantamu** (v1.45.0). Komandos išsiuntimas ir pranešimas apie sėkmę nėra
tas pats, kas vejapjovės judėjimas — iki v1.45.0 Toolkit darė pirmąjį, ir po pakelto
pjovimo deko iš tikrųjų vėl pajudėdavo tik maždaug viena vejapjovė iš keturių. Dabar jis stebi
pačios vejapjovės būseną ir **siunčia iš naujo, kol vejapjovė iš tikrųjų dirba**, tada įrašo
rezultatą į įvykių žurnalą: **`resume_confirmed`** su prireikusių bandymų skaičiumi arba
**`resume_not_confirmed`** su būsena, kurioje vejapjovė įstrigusi. Jei jūsų vejapjovė nepaleidžia iš naujo,
būtent to antrojo įrašo ieškokite — ir verta jį pridėti, jei apie tai pranešate.

### Kas pasikeitė v1.46

Šie turėjo savus laukelius, o dabar tai nustatymas savo gedimo eilutėje. Jūsų esami pasirinkimai
perkelti.

| Buvo | Dabar |
|---|---|
| Įtraukti peilių įspėjimus į stebėjimą | W#11 / W#12 / W#13 / W#32 eilutės skiltyje **Peiliai ir pjovimas** |
| Automatiškai šalinti buferio užstrigimą (E44) + Maks. E44 šalinimo bandymai | Eilutė **Buferis užstrigo (E#44)** skiltyje Kliūtys ir buferis |
| Maks. paleidimų iš naujo bandymai (viena riba viskam) | Kiekvieno gedimo savas skaičius |
| Išsikrovus akumuliatoriui (#31) grįžti į stotelę | Eilutė **Žemas akumuliatoriaus lygis (E#31)** — ji grįžta krautis, todėl neturi bandymų skaičiaus |

**Variklis perkaito (E#2)** ir **Peiliai perkaito (W#11)** nuo v1.46 laukė jūsų; nuo v1.55.0 jie pagal numatytuosius
nustatymus paleidžiami iš naujo kaip ir kiti įvardyti gedimai — išjunkite jų eilutes, jei norėtumėte juos patikrinti patys.

### RTK gedimų atkūrimas

Programinės aparatinės įrangos pačios RTK ir pozicionavimo **klaidos** dabar yra įprastos eilutės klaidų sąraše skiltyje **RTK ir pozicionavimas**, paleidžiamos iš naujo, nebent jas atmesite — Žemėlapio kortelėje nebėra atskiro jungiklio *(v1.55.0)*. Kas jose ypatinga, nesikeičia: blogas fix yra **būsena, o ne įvykis**, todėl jo išvalymas, kol fix vis dar blogas, tik jį vėl sukelia. Todėl Toolkit prieš kiekvieną bandymą laukia, kol fix grįš ir **išliks**, o sulaikytas bandymas nieko nekainuoja. Tai kitkas nei tikslumo ir ryšio sargai žemiau — jie stebi išmatuotą kokybę ir laukia, kol ji **atsigaus**, neskaičiuodami.

## 🛟 Pakelti deką, kad išsilaisvintų

Sunkioje žolėje įklimpusi vejapjovė paprastai praneša **peilio užstrigimą**; užvažiavusi ant reljefo
praneša **įstrigimą** arba **ratų praslydimą**. Abiem atvejais pjovimo deko pakėlimo paprastai užtenka,
kad ji išvažiuotų.

Kai tai įjungta, atkūrimas tampa toks: **pašalinti klaidą → pakelti deką iki aukščiausio nustatymo → tęsti**.
Tada ji grįžta į įprastą aukštį, kai vejapjovė **švariai** pjovė jūsų nustatytą laiką —
bet koks naujas gedimas iš naujo paleidžia tą laikrodį, todėl dekas niekada nenuleidžiamas tiesiai atgal į lopinėlį,
kuris jį įstrigdė.

| Nustatymas | |
|---|---|
| **Pakelti deką, kad išsilaisvintų** | Įjungta/išjungta — **numatytai išjungta**, nes tai keičia pjovimo aukštį jūsų vejoje |
| **Deko pakėlimo bandymai** | 1–5, numatytoji **2** |
| **Grįžti į įprastą aukštį po** | Švaraus pjovimo sekundžių, numatytoji **90** |

- Naudojama **tik** užstrigimo / įstrigimo / praslydimo gedimams. Buferio, akumuliatoriaus, GPS ar kameros gedimas niekada nepakelia
  deko — aukštesnis dekas nė vieno iš jų neišsprendžia.
- **Ribojama tyčia.** Kai jūsų bandymai išnaudojami, Toolkit sustoja, palieka vejapjovę pristabdytą ir
  jus įspėja. Iš tikrųjų užstrigęs peilis arba vejapjovė, tikrai įstrigusi net esant maksimaliam aukščiui, neturi
  būti bandoma iš naujo be galo.
- Aukštis **visada grąžinamas** — įskaitant atvejus, kai pjovimas baigiasi, jūs atšaukiate arba Toolkit
  paleidžiamas iš naujo gelbėjimo viduryje. Jis niekada nepaliekamas pakeltas.
- Kiekvienas pakėlimas ir grįžimas patenka į **Įvykių žurnalą** su aukščiais ir bandymo numeriu.

## Peilio pasipriešinimas — užstrigimas, įstrigimas, viršsrovis, per aukšta temperatūra

Pagauna vargstantį ar sustojusį peilį **net kai vejapjovė vis dar praneša, kad „Pjauna“**.
Ji pristabdo vejapjovę ir atkuria tais pačiais nustatymais kaip aukščiau.

Būtent ši apsaugo peilio variklį nuo perkaitimo šlapioje, tankioje žolėje.

## Buferis užstrigo (E#44)

Dažniausias **klaidingas pavojaus signalas** šiose mašinose. Jo eilutė yra **Buferis užstrigo (E#44)** skiltyje **Įstrigimas,
praslydimas ir kliūtys → Kliūtys ir buferis**, pagal numatytuosius nustatymus įjungta: Toolkit jį **pašalina ir tęsia**, iki tiek
kartų, kiek nustatyta toje eilutėje (1–100; tuščia reiškia bendrąjį **Bandymai**).

Nuo v1.45.0 jis pirmiausia palaukia **Laukti prieš paleidžiant iš naujo (sek.)**, kaip ir kiekvienas kitas gedimas. Anksčiau
jis pašalindavo iškart, kad ir ką ten būtumėte nustatę, dėl to nustatymas atrodydavo sugedęs.

## Įstrigimas / pasipriešinimas („laisvinasi“)

„Įstrigo – laisvinasi“ yra **pačios vejapjovės manevras**: ji į kažką atsitrenkė, pavažiuoja atgal, pasisuka ir bando dar kartą — paprastai išsilaisvina per kelias sekundes. **Sustabdyti vejapjovę, kai ji susiduria su pasipriešinimu** pirmiausia duoda jai **30 sekundžių** išsilaisvinti pačiai, kaip daro oficiali programėlė, ir pristabdo ją tik tada, jei po to ji vis dar įstrigusi. Kiekviena versija iki v2.2.3 ją pristabdydavo tą pačią akimirką, kai ši būsena atsirasdavo. Peilio užsikirtimo kodas (užstrigęs peilis) vis tiek apdorojamas iš karto. Ar paskui paleisti iš naujo, sprendžia eilutė „Vejapjovė įstrigo – bando išsilaisvinti“ skiltyje Įstrigimas, slydimas ir kliūtys.

Įvykių žurnale įrašoma akimirka, kai tai prasideda: **Vejapjovė susidūrė su pasipriešinimu — leidžiama jai išsilaisvinti pačiai**. Jei tai matote kelis kartus per dieną vienoje vietoje, ten yra kliūtis arba kraštas, už kurio vejapjovė vis užkliūva.

## 🛰 RTK tikslumo apsauga — „Pristabdyti praradus RTK“

Pristabdo pjovimą, kai **RTK prarandamas** — nėra fiksacijos arba tik paprastas GPS — ir tęsia, kai jis atsigauna, kad nepjautų,
kol nėra tikra, kur yra.

*(v2.14.9)* Jos jungiklis **Pristabdyti praradus RTK** (Žemėlapis → RTK tikslumas) yra **tas pats jungiklis kaip „Pristabdyti praradus RTK“
oficialioje Lymow programėlėje**, saugomas vejapjovėje: įjunkite ar išjunkite jį bet kurioje iš jų, ir kita rodys tą patį. Kai jis įjungtas, vejapjovė taip pat
sustoja pati, jei RTK lieka prarastas (pirmiausia ji iki 30 minučių važiuoja pagal kamerą), o Toolkit pristabdo pjovimą,
vos RTK prarandamas, ir tęsia jį, kai RTK vėl geras. Eilutė po jungikliu sako, ką praneša vejapjovė.

Apsauga veikia savarankiškai: Nustatymuose niekas neturi būti įjungta. Galite pridėti paleidiklių *(v2.14.11)*:

- **Pristabdyti ir esant prastam tikslumui** — numatytai išjungta — su riba **Pristabdyti, jei tikslumas prastesnis nei**: pristabdyti, kol
  vejapjovė dar turi RTK, bet jos tikslumo įvertis prastesnis už ribą (net vejapjovė su RTK fiksuota pozicija po medžiais gali rodyti
  ±0,40 m). Jei ribą buvote pakeitę iki v2.14.11, ši parinktis jums liko įjungta. Zonai ar
  koridoriui išsaugota riba ten galioja bet kuriuo atveju.
- **Pristabdyti ir esant Float pozicijai** (vejapjovės Float rodmuo, maždaug 40 cm)
- **Pristabdyti ir nesant pozicijos** (visai nėra palydovinės fiksacijos arba tik paprastas GPS metrų tikslumu). Vertinama pagal du rodmenis: vejapjovės pozicionavimo žymę ir paties RTK imtuvo būseną, kurios apsauga klausia kas kelias sekundes — šviežias imtuvo rodmuo Fiksuota arba Float laikomas fiksacija, nes vien žymė po kiekvieno išvažiavimo iš stotelės 5–30 sekundžių rodo Tik GPS, kol imtuvas lieka Fiksuota centimetrų tikslumu (v2.2.2)

Dvi papildomos taisyklės lieka pilkos, kol neįjungta pati apsauga — parinkties niekada negalima įjungti be jai
reikalingo jungiklio, o palietus pilką parinktį nurodomas tas jungiklis. Langas gyvai rodo, ką apsauga mato ir ką
darytų, kiekviena pauzė patvirtinama pačios vejapjovės būsena Pristabdyta, o pauzė, kurią apsauga sulaikė (stotelės
praleidimo spindulyje, jungiantis prie stotelės) arba negalėjo patvirtinti, įrašoma į įvykių žurnalą.

Slenksčius galima nustatyti **kiekvienai zonai ar koridoriui** — griežtai šalia kelio, laisvai atvirame lauke. Žr.
**[RTK ir ryšio žemėlapiai](RTK-and-Link-Heat-Maps-lt)**.

**Stotelės pašiūrėje ar garaže** *(v2.14.11)*: prie pat stotelės fiksacija paprastai būna prasta, todėl apsauga niekada nepristabdo
žemėlapio **stotelės koridoriuje**, nei išvažiuojant iš stotelės, kol pjovimo metu gaunama pirmoji gera fiksacija — jokio nustatymo
nereikia. **Praleisti prie stotelės** prideda jūsų pačių pasirinktą atstumą (iki 15 m). Stotelės koridoriui išsaugota riba
ten vis tiek galioja.

Kiekvienas pristabdymas ir tęsimas **užregistruojamas su vieta ir to meto tikslumu**.

**Jūs visada laimite** *(v2.8.1)*: kai paspaudžiate **Atšaukti**, **Pristabdyti** arba **Į stotelę**, kol RTK ar ryšio apsauga
laiko savo pačios pauzę, apsauga pasitraukia — vėliau, signalui grįžus, ji vejapjovės darbo nebetęs. Įvykių
žurnale tai nurodoma („Apsaugos automatinio tęsimo atsisakyta“).

**Jūsų tęsimas taip pat laimi** *(v2.14.11)*: pratęskite vejapjovės darbą — iš oficialios programėlės, kito Toolkit ar šio — kol
RTK ar ryšio apsauga laiko pauzę arba ją pristabdytų, ir ta apsauga **pasitraukia**, užuot vėl ją pristabdžiusi. Ji vėl
stebi, kai jos signalas kelias sekundes būna geras arba vejapjovė grįžta į stotelę. Įvykių žurnale rašoma „Apsauga
pasitraukia“ ir „Apsauga vėl stebi“.

**Ką matote ekrane** *(v2.14.11)*: pauzė, kurią išsiuntė apsauga ir kurią vejapjovė priėmė, niekada nerodoma kaip „Nepavyko
išsiųsti komandos“, net jei debesis lėtai ją patvirtina (pavyzdžiui, kai toje pačioje paskyroje atidaryta oficiali programėlė)
— atsakymas yra pačios vejapjovės būsena Pristabdyta. Pasikartojantis įspėjimas rodomas vieną kartą su skaičiumi (×3). Kiekvienas
apsaugos nustatymų pakeitimas įrašomas į įvykių žurnalą su sena ir nauja reikšme.

## 📡 RTK ryšio apsauga

**Atskira, nepriklausoma** apsauga, kuri pristabdo pjovimą vos **radijo ryšiui tarp RTK bazinės
stoties ir vejapjovės nutrūkus**.

Tai gedimo būdas, kai vejapjovė nustoja gauti pataisas ir **nudreifuoja už ribų**,
ir tai kita problema nei prasta palydovinė pozicija — todėl tai atskira apsauga.

- Ji **pristabdo vietoje**, laukia ir **automatiškai tęsia**, kai ryšys stabiliai grįžta.
- Ji sąmoningai **negrįš automatiškai į stotelę**, nes grįžimui į stotelę ryšys taip pat reikalingas.
- Pasirinktinai: *pristabdyti ir tada, kai ryšys tik silpnas*, ne tik visiškai nutrūkęs.
- **Kiekvienai zonai ir kiekvienam koridoriui:** LoRa mirusios zonos priklauso nuo reljefo, ir daugelyje jų vejapjovė
  puikiai orientuojasi savo kamera — todėl kiekviena zona ar koridorius gali laikytis jūsų bendrojo nustatymo (be perrašymo, numatytoji) arba
  būti nustatyti **Tik visiškai nutrūkus (ignoruoti silpną)** arba **Čia niekada nepristabdyti**. Kur jie persidengia, laimi griežčiausias,
  o kiekvienos zonos nustatymas gali būti tik laisvesnis už jūsų bendrąjį.
- **Praleisti prie stotelės:** stotelė garaže ar tvarte yra nuolatinė mirusi zona; galite nurodyti
  apsaugai palikti vejapjovę ramybėje nustatytu atstumu nuo jos (iki 15 m), kad ji nebeliktų įstrigusi vienintelėje
  vietoje, iš kurios ji būtinai turi galėti išvažiuoti.

Abu nustatomi žemėlapio 📡 **Ryšio žemėlapyje ⚙️** — žr.
**[RTK ir ryšio žemėlapiai](RTK-and-Link-Heat-Maps-lt)**.

Naudokite ją kartu su tikslumo apsauga, vieną, arba nė vienos — jos bendradarbiauja, todėl niekada nesivaržo
dėl to, kada tęsti. Kiekvienas pristabdymas ir tęsimas užregistruojamas su vieta ir
ryšio reikšmėmis.

## Žemas akumuliatoriaus lygis (#31) → grįžti į stotelę

Senkančio akumuliatoriaus klaida siunčia vejapjovę **įsikrauti ir tada automatiškai tęsti**, užuot palikusi ją
kažkur kieme.

---

## 🏠 Pačios vejapjovės „grįžti į stotelę įvykus klaidai“

Jūsų vejapjovė turi **savo** nustatymą, kuris siunčia ją namo vos jai įvykus bet kuriai klaidai. Tai tas pats
nustatymas kaip oficialioje Lymow programėlėje, ir Toolkit dabar jį rodo bei nustato (**Nustatymai → Įspėjimai ir klaidos**),
kad juodu niekada negalėtų nesutarti.

**Jis nusveria automatinį tęsimą ir visada laimi.** Vejapjovė sureaguoja per kelias sekundes nuo klaidos, o
automatinis tęsimas sąmoningai laukia (numatytai 15 sekundžių) prieš pašalindamas ir tęsdamas. Todėl jam esant
įjungtam įprastas rezultatas yra vejapjovė, randama **besikraunanti ant stotelės su nebaigtu pjovimu**, o ne
tokia, kuri vėl pati pajudėjo.

- Palikite jį **įjungtą**, jei labiau norite, kad bėdoje atsidūrusi vejapjovė saugiai pastatytų save namuose.
- **Išjunkite** jį, jei norite, kad automatinis tęsimas vėl paleistų ją ten, kur ji sustojo.

Kadangi juodu abu veikti negali, **įjungus „Įjungti saugos automatinį pristabdymą“ tai išjungiama pačioje
vejapjovėje** — iš tikrųjų nusiunčiama, ir perjungiklis rodomas užrakintas išjungtas su priežastimi. Iki v1.45.0
Toolkit sakydavo tai padaręs, bet nieko nesiųsdavo, todėl vejapjovė toliau varydavo save namo, nors
ekranas tvirtino kitaip.

Bet kuriuo atveju Toolkit užregistruoja perdavimą įvykių žurnale.

**Ar ji tada vėl išsiunčiama pjauti, sprendžiate jūs, o ne Toolkit.** Nuo v1.46.2 nebaigtas
pjovimas po įkrovimo tęsiamas tik tada, kai įjungtas **Įkrovimas ir tęsimas**
(**Nustatymai → Įkrovimas ir tęsimas**, saugoma vejapjovėje) — ji išvažiuoja jūsų **„Tęsti įkrovus iki“**
lygiu, o kai įjungta **Netrukdyti**, tik tarp vejapjovės pradžios ir pabaigos laiko, kaip ir pati vejapjovė.
Šiam nustatymui esant išjungtam, pjovimas lieka nejudinamas, kol patys jo netęsiate.

**Grįžimas į stotelę yra nurodymas.** Jei nusiunčiate vejapjovę namo mygtuku Į stotelę, ji lieka namuose net
esant įjungtam nustatymui „Įkrovimas ir tęsimas“ — nuo v2.7.4 ir po Toolkit paleidimo iš naujo ar atnaujinimo, o gedimo
kodas stotelėje niekada nėra „išvalomas ir tęsiamas“ taip, kad ji iš jos išvažiuotų. Tik **Tęsti** arba naujo pjovimo pradėjimas vėl išsiunčia ją
laukan. Kai kitas Toolkit ar programėlė ir toliau naudoja tą pačią Lymow paskyrą, Toolkit pats nieko nepaleidžia iš naujo,
kol tai nesibaigia (apie tai praneša pranešimo juosta). Iki v1.46.2 Toolkit galėdavo pats vėl ją išvaryti, kai ji būdavo įsikrovusi — įskaitant tada,
kai ją sąmoningai buvote pastatę į stotelę, kad ištrauktumėte iš lietaus.

## 📡 Silpnas RTK signalas (E#15)

Silpnas RTK signalas yra **būsena, o ne vienkartinis įvykis**. Gedimo pašalinimas signalui vis dar esant
silpnam tiesiog vėl jį iškelia, todėl nuo v1.46.2 atkūrimas **laukia, kol pozicija grįš ir liks
grįžusi**, prieš šalindamas. Bandymai, sulaikyti belaukiant, **neįskaičiuojami į jūsų bandymų ribą**, todėl
vejapjovė, kelioms minutėms praradusi poziciją po medžiu, nenurašoma po trijų bandymų.

Nuo v1.55.0 jos jungiklis ir bandymų skaičius yra įprasta eilutė **Silpnas RTK signalas (E#15)** skiltyje **RTK ir
pozicionavimas**, **Nustatymai → Įspėjimai ir klaidos**.

## 🚫 Atšaukti ne Toolkit pradėtus pjovimus *(v2.8.1)*

Pagal numatymą išjungta, skiltyje Įspėjimai ir klaidos. Kai įjungta, **naujas** pjovimas, pradėtas rankiniu būdu oficialioje programėlėje,
vejapjovės mygtuku arba kito toje pačioje paskyroje veikiančio Toolkit, nutraukiamas per kelias sekundes, o **Po atšaukimo**
nusprendžia, ką daro vejapjovė: **Siųsti į stotelę** (užduoties atsisakoma, todėl „Įkrovimas ir tęsimas“ negali jos vėl
išvesti laukan) arba **Palikti ten, kur sustojo**. Apie pradžią Toolkit sužino iš pačios Lymow žinutės „pjovimas pradėtas“,
net kai yra atsijungęs, kad taupytų debesies srautą.

Jis **niekada** neatšaukiamas, kai:
- jį pradėjo šis Toolkit (mygtukai, jo paties tvarkaraščiai, parko režimas, kelių žemėlapių pjovimas, Home Assistant per šį Toolkit);
- vejapjovė tęsia darbą po įkrovimo („Įkrovimas ir tęsimas“) arba po pauzės;
- jį pradėjo **oficialioje programėlėje sukurtas tvarkaraštis** — Toolkit nuskaito tuos tvarkaraščius iš vejapjovės, taip pat
  klausosi Lymow žinutės „Suplanuotas pjovimas pradėtas“, prieš ką nors atšaukdamas dar kartą nuskaito tvarkaraščių sąrašą
  ir visiškai nieko neatšaukia, jei negali jo nuskaityti.

Įvykių žurnale nurodoma, kas nutiko („🚫 Pjovimas atšauktas — jį pradėjo ne Toolkit“, tada — ar vejapjovė
tai patvirtino), o pranešimų sąraše yra atskira eilutė **Pjovimas atšauktas**. Palikite tai išjungtą, jei pjovimus pradedate rankiniu būdu
oficialioje programėlėje arba dalijatės paskyra su antru Toolkit ar Home Assistant priedu.

**Automatinis atkūrimas niekada nepaleidžia vejapjovės iš naujo jai stovint stotelėje** *(v2.8.1)*: gedimas, kurį vejapjovė praneša
būdama stotelėje, paliekamas jums, net esant pilnam akumuliatoriui. *(v2.8.6)* **Įkrovimas neaptiktas (#51)** laikomas
buvimu stotelėje — įvykių žurnale nurodoma patikrinti įkrovimo kontaktus — o po gedimo pakeliui namo tęsiamas grįžimas
namo, niekada negrįžtama pjauti; po gedimo pjovimo metu pjovimas vis tiek tęsiamas.

## Kas registruojama

Kiekvienas saugos pristabdymas, automatinis tęsimas ir pakartotinis bandymas patenka į **Įvykių žurnalą** skiltyje
**[Išplėstiniai duomenys](Advanced-Data-Tab-lt)** su data ir laiku, vieta ir rodmenimis, kurie jį
sukėlė — o kiekviena pradžia, pristabdymas ir tęsimas nurodo, kas jį sukėlė. Išjungus **Įrašyti įvykius**, paslepiami tik
vejapjovės klaidų ir įspėjimų kodai; visa kita registruojama **visada**.

**Žurnalas saugomas diske.** Jis išlieka po paleidimo iš naujo, atnaujinimų ir naršyklės uždarymo — todėl „ką
Toolkit darė 3 val. nakties?“ yra klausimas, į kurį kitą rytą iš tikrųjų galite atsakyti.

**⬇️ Atsisiųsti (.txt)** ties tuo žurnalu — tai, ką reikia pridėti prie klaidos pranešimo.

## Siūloma pradinė konfigūracija

| Apsauga | Siūloma |
|---|---|
| Eilutė **Buferis užstrigo (E#44)** | **Įjungta** (numatytoji) — beveik visada tai klaidingas pavojaus signalas |
| Klaidų paleidimai iš naujo | Dabar viskas pagal numatytuosius nustatymus paleidžiama iš naujo — **išjunkite** klaidas, kurias verčiau apžiūrėsite patys, ir laikykite globalius **Bandymus** saikingus (sauja, ne dešimtys) |
| Peilio pasipriešinimas (**Sustabdyti vejapjovę, kai pjaunant atsiranda gedimas** / **…kai ji susiduria su pasipriešinimu**) | **Įjungta** |
| RTK tikslumo apsauga | **Įjungta**, laisvai bendrai, griežtai zonose prie kelių ar nuolydžių |
| RTK ryšio apsauga | **Įjungta**, jei vejapjovė kada nors dingo iš ryšio pjovimo metu — tada atleiskite konkrečias mirusias zonas, kurias patvirtinote Ryšio žemėlapyje |
| Eilutė **Žemas akumuliatoriaus lygis (E#31)** — grįžti į stotelę | **Įjungta** |
| Pakelti deką, kad išsilaisvintų | **Įjungta**, jei pjaunate aukštą ar nelygią žemę — 2 bandymai, 90 s grįžimas |

Pradėkite atsargiai, tada po savaitės pažiūrėkite į **Įvykių žurnalą**. Jei apsauga pristabdo
be perstojo, problema ne apsauga — ji pasako jums kažką tikra apie tą vietą.

---

## ⚠️ Padėkite tai pagerinti

Gedimų atkūrimui reikia **realaus pasaulio atsiliepimų** — klaidų kodų yra daugiau, nei bet kuri
viena veja kada nors sukels. Jei jūsų vejapjovė meta kodą, o Toolkit su juo susitvarko gerai arba
susitvarko blogai, prašome tai pasakyti:

- **Koks kodas** tai buvo (Įvykių žurnalas jį įvardija)
- **Kas nutiko** — ar ji atsigavo, ėjo ratu, ar pasidavė?
- **Ko tikėjotės**

Paskelbkite tai [Facebook grupėje](https://www.facebook.com/share/g/1Jc7YfPStf/) arba atverkite
[problemą](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Būtent taip
atkūrimo logika iš tikrųjų tobulėja.
