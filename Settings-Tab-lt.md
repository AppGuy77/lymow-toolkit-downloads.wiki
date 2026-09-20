🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Nustatymų skirtukas

Viskas, ką konfigūruojate. Kiekvienas valdiklis čia šalia turi **?** užvedimo pagalbą, paprasta kalba
paaiškinančią, ką jis tiksliai daro — jei reikšmę galima keisti, ji turi pagalbą.

> **Nustatymai pritaikomi jums juos darant**, todėl žemėlapio peržiūra atsinaujina, kai tempiate. Tai reiškia, kad jums
> nereikia ieškoti išsaugojimo mygtuko — bet tai taip pat reiškia, kad langą atidarius vien pažiūrėti
> kai kas pasikeistų. Todėl kiekvienas nustatymų langas turi **Atšaukti** mygtuką, kuris viską grąžina tiksliai
> taip, kaip radote, įskaitant žemėlapio spalvas ir sluoksnių jungiklius. **Atlikta** išsaugo tai, ką pakeitėte.

Nuo **v1.44.0** Nustatymai suskirstyti į **skiltis kairėje**, o ne į vieną ilgą slinktį —
spustelėkite skiltį, kad iškart į ją pereitumėte. Telefone skiltys tampa žetonų eilute
viršuje. Toolkit įsimena, kurioje buvote paskutinį kartą.

## 🚜 Kopijuoti nustatymus į kitas vejapjoves 🧰

Nukopijuoja šios vejapjovės Toolkit nustatymus į **vieną kitą vejapjovę arba į visas iškart** — kai
kelios mašinos veikia tame pačiame žemėlapyje, todėl vieną sukonfigūruojate ir nukopijuojate, o ne kartojate darbą.

Pažymėkite, kas perkeliama:

| | |
|---|---|
| **Zonų ir pjovimo nustatymai** | zonų tikslumo ribos, ryšio apsaugos režimai ir pjovimo nustatymai (aukštis, pjovimo greitis, peiliai, raštas, tarpai, perimetras), plius jūsų bendrieji pjovimo nustatymai |
| **Sauga, apsaugos, žemėlapio juostos ir šviežumas** | visas Saugos skydelis, plius žemėlapio juostų ribos ir šviežumo dienų ribos |
| **Važiavimo koridoriais nustatymai** | kliūčių režimas, koridoriaus deko aukštis, ratų pakėlimas |
| **Palydovinio vaizdo sulygiavimas** | vaizdo poslinkis, kurį nutempėte į vietą |

**Peržiūrėti, kas bus kopijuojama** parodo planą prieš patvirtinant. Į jokią vejapjovę nieko nesiunčiama — vejapjovė,
kuri nėra prijungta, pasiima nustatymus kitą kartą prisijungusi. Stotelė, nuotolinis ryšys, prisijungimas,
pjovimo istorija ir pjovimo pėdsakas niekada nekopijuojami, kaip ir įrašytas žemėlapio karštis ar nupjautų vietų dažai: tai
yra tai, ką kiekviena mašina iš tikrųjų išmatavo.

Zonų nustatymai suderinami pagal zoną, todėl vejapjovės turi būti tame pačiame žemėlapyje.

## 🩹 Įspėjimai ir klaidos 🧰

Svarbiausia funkcija ir priežastis, dėl kurios daug žmonių įdiegia Toolkit. Ji fone stebi vejapjovės būseną
*ir* jos klaidų kodus bei automatiškai įsikiša — šalindama gedimus, pristabdydama
esant blogam GPS, tęsdama, kai viskas atsigauna. Ji niekada nekeičia to, ką vejapjovė *aptinka*; ji nusprendžia,
kas vyks toliau.

*(v1.55)* Dvi **nepriklausomos** sistemos, kiekviena su savo jungikliu:

- **Saugos automatinė pauzė** — sustabdo vejapjovę, kai važiuojant atsiranda gedimas ar pasipriešinimas.
  Jos jungiklis valdo tik šias dvi taisykles.
- **Automatiškai išvalyti gedimus ir tęsti** — išvalo klaidą, laukia, tęsia, patvirtina, kad vejapjovė veikia,
  ir kartoja iki **Bandymų** skaičiaus kartų. **Kiekvienas gedimas, apie kurį vejapjovė gali pranešti, paleidžiamas iš naujo, nebent
  jį išskirsite** gedimų sąraše, kuriame rodomi visi jie, sugrupuoti pagal mašinos dalį, iš kurios
  jie kyla. Eilutė gali turėti savo bandymų skaičių vietoj bendro. **Išjungtas** gedimas
  nėra ignoruojamas — vejapjovė vis tiek sustoja ir jūs vis tiek įspėjami; jis tik nėra
  paleidžiamas iš naujo už jus.

Vienos sistemos išjungimas niekada neišjungia kitos. Nustatymas, kuriam reikia kito jungiklio, yra pilkas,
kol tas jungiklis įjungtas — visada tame pačiame ekrane — ir įrankių rinkinys kitaip atsisako jį
įjungti.

**Kai kuriems gedimams visada reikia jūsų** — pakelta, pasvirusi, nesaugus kritimas, už ribų. Jie išvardyti
skiltyje **Saugai kritiniai**, užrakinti: įrankių rinkinys vejapjovei nesiunčia visiškai nieko, kol vienas iš jų aktyvus.

Tai veikia tik kol Toolkit veikia, todėl svarbi nuolat veikianti paslauga.

Čia taip pat yra **🛟 Pakelti deką, kad išsilaisvintų** — užsikirtus peiliams, įstrigus vejapjovei ar ratams
praslystant ji pakelia deką, tęsia ir po sėkmingo praėjimo grąžina jūsų aukštį, su bandymų riba.

**🏠 Vejapjovė grįžta į stotelę įvykus klaidai** taip pat yra čia. Tai nustatymas **pačioje vejapjovėje** —
tas pats, kurį turi oficiali Lymow programėlė — rodomas ir nustatomas čia, kad abi programėlės visada sutartų. Praktiškai
jis nusveria automatinį tęsimą: vejapjovė patraukia namo per kelias sekundes nuo klaidos, gerokai anksčiau, nei baigiasi
automatinio tęsimo laukimas. Išjunkite jį, jei norite, kad Toolkit sustojusią vejapjovę vėl paleistų vietoje.

👉 Visos detalės, kiekviena parinktis ir tai, ko jis sąmoningai nedarys:
**[Saugos apsaugos ir automatinis atkūrimas](Safety-Guards-and-Auto-Recovery-lt)**

## 💾 Žemėlapiai — atsarginė kopija ir atkūrimas ✅

Padarykite esamo žemėlapio atsarginę kopiją, **pavadinkite** savo kopijas, **atkurkite** išsaugotą žemėlapį ir **nukopijuokite žemėlapį
tarp dviejų vejapjovių**, kurios naudoja tą pačią RTK bazę. **Atsisiųsti visus jūsų žemėlapius į šį kompiuterį** išsaugo
juos į jūsų naršyklės atsisiuntimų aplanką kaip `.zip` (tik staliniuose kompiuteriuose).

👉 **[Žemėlapiai, zonos ir atsarginės kopijos](Maps-Zones-and-Backups-lt)**

## 🌍 Paskyra ✅

Prisijunkite iš **bet kurio regiono** — JAV, Europos, Sidnėjaus, Honkongo — o antraštėje yra **Atsijungti** mygtukas
regionui ar paskyrai pakeisti. Jei jūsų vejapjovė nepasirodo sąraše,
priežastis beveik visada yra regionas. Žr. **[Pirmasis paleidimas ir prisijungimas](First-Run-and-Sign-In-lt)**.

## 📶 Kamera — signalo lygiai 🧰

*(v1.56)* Kada tiesioginė kamera prisijungia iš naujo ir kada **Auto** persijungia tarp Wi-Fi ir
4G, iki šiol buvo fiksuoti skaičiai Toolkit viduje. Dabar juos nustatote patys, **kiekvienai
vejapjovei**, ir jie išsaugomi pačiame Toolkit — tad kiekviena naršyklė ir telefonas, iš kurio
prisijungiate, naudoja tuos pačius lygius, o atnaujinimas juos išlaiko. Numatytosios reikšmės yra
būtent tai, ką Toolkit darė iki šių valdiklių, tad niekas nesikeičia, kol nepajudinsite slankiklio.

| Valdiklis | Numatytoji | Ką jis daro |
|---|---|---|
| **Tik Wi-Fi — prisijungti iš naujo, kai Wi-Fi signalas bent** | -70 dBm | Praradus vaizdą tik Wi-Fi režimu, Toolkit laukia, kol vejapjovė jūsų tinkle du kartus iš eilės atsakys tokiu ar geresniu signalu, ir tada prisijungia iš naujo pati. Sumažinkite jį (link -95 dBm), jei jūsų vejapjovė dalyje kiemo dirba su silpnu signalu ir kamera ten niekada negrįžo. |
| **Prieš kiekvieną 4G bandymą laukti minimalaus 4G signalo** | Išjungta | Išjungta: prarastas 4G vaizdas bandomas iš naujo kas 5 sekundes, koks bebūtų signalas. Įjungta: kiekvienas bandymas pirmiausia laukia, kol vejapjovės 4G signalas pasieks tada pasirodantį slankiklį (numatytasis -90 dBm). Vejapjovė, kuri nepraneša 4G reikšmės, vis tiek bando laiku. |
| **Auto — palikti Wi-Fi dėl 4G pagal** | Prarasti kadrai, 5 per sekundę | Kas priverčia Auto atsisakyti Wi-Fi vaizdo. **Prarasti kadrai** vertina patį vaizdą: dvi sekundės iš eilės, per kurias prarandama daugiau kadrų nei slankiklio skaičius, palyginti su įprastu dažniu (vaizdas eina maždaug 10 kadrų per sekundę, tad 5 yra pusė), perjungia į 4G. **Wi-Fi signalas (dBm)** vertina vejapjovės praneštą signalą: trys rodmenys iš eilės slankiklio lygyje ar žemiau perjungia, o signalas, kuris jau toks žemas atidarant kamerą, iškart pereina į 4G. Vaizdas žemiau 3 kadrų per sekundę visada yra priežastis persijungti. |
| **Auto — grįžti į Wi-Fi, kai Wi-Fi signalas bent** | -70 dBm | Kol Auto veikia per 4G, jis tikrina kas 8 sekundes; du patikrinimai iš eilės su tokiu ar geresniu signalu grąžina vaizdą į Wi-Fi ir nustoja naudoti mobiliuosius duomenis. Visada laikomas bent 5 dBm virš palikimo lygio, kad Auto negalėtų šokinėti pirmyn atgal — pajudinkite vieną slankiklį ir kitas seka, o Toolkit apie tai praneša. |

**Šiuo metu** rodo dabartinius vejapjovės Wi-Fi ir 4G rodmenis (o kol veikia Auto Wi-Fi vaizdas —
ir jo kadrų dažnį bei prarastus kadrus), tad lygį nustatote matydami tikrą skaičių. **Atkurti
numatytuosius** grąžina tą vejapjovę į aukščiau nurodytus skaičius.

dBm yra signalo stiprumas ir jis neigiamas: **arčiau 0 — stipresnis** — -65 dBm stiprus, -95 dBm
labai silpnas. Pati tiesioginė kamera ir pasirinkimas Auto / Wi-Fi / 4G yra
**[Nuotolinio valdymo skirtuke](Remote-Tab-lt)**.

## 🌙 Važiuoti naktį su šviesomis 🧰

Tai pačios vejapjovės žibintų režimas **Headlight Mode** (tas pats nustatymas kaip Lymow programėlėje), nustatomas iš čia.
Toolkit įrašo langą **į vejapjovę**, patikrina, ar vejapjovė jį priėmė, ir toliau vejapjovė
vykdo jį pati — nesvarbu, ar Toolkit atidarytas. *(v1.60)*

Pasirinkite **Režimą**:

- **Fiksuotas laikas** — jūsų nustatyti Nuo ir Iki.
- **Nuo saulėlydžio iki saulėtekio** — kasdien apskaičiuojama pagal pačios vejapjovės padėtį (jos žemėlapio pradžios
  tašką arba paskutinę GPS poziciją), nes vejapjovė neturi dienos šviesos jutiklio. **Atsarga** prideda tamsos minučių
  abiejose pusėse: langas atsidaro tiek minučių prieš saulėlydį ir užsidaro tiek minučių po
  saulėtekio (20–30 apima prieblandą ir aušrą). Skydelyje rodomi šiandien apskaičiuoti saulėlydis, saulėtekis ir langas.

Bet kuriuo atveju šviesos įsijungia **tik kol vejapjovė iš tikrųjų pjauna arba važiuoja** lango
metu — niekada, kol ji laukia, kraunasi ar stovi stotelėje. **Grįžimas į stotelę laikomas
važiavimu**: vejapjovė pati įsijungia šviesą visai kelionei namo, nes būtent tada jai reikia matyti
stotelės QR kodą, o atvykus šviesa išsijungia.

Vejapjovė savo langą laiko pagal UTC laiką; Toolkit įrašymo dieną perskaičiuoja jį iš jūsų Toolkit **laiko juostos**
(kitas skyrius) ir perrašo, kai jį pakeičia vasaros laikas. Eilutė
**Saugoma vejapjovėje** po tvarkaraščiu rodo, ką vejapjovė iš tikrųjų laiko, jūsų laiku, ir
nurodo, kai įrašymas nebuvo patvirtintas. Išjungus tvarkaraštį išvalomas tik Toolkit
įrašytas langas; Lymow programėlėje jūsų nustatytas langas paliekamas.

**Rankinis** šviesos mygtuko paspaudimas perjungia ją iš karto — kameroje arba **[Apžvalgoje](Overview-Tab-lt)**.

## 🕐 Laiko juosta 🧰

**Nustatykite tai anksti — ji veikia kur kas daugiau, nei atrodo.** Viena juosta valdo kiekvieną laiką,
kurį Toolkit jums *rodo*, ir kiekvieną laiką, kada jis *veikia*:

- žurnalo ir įvykių laiko žymes
- **[pjovimo kalendorių](Calendar-and-Scheduling-lt)** — įskaitant tai, į kurią dieną patenka kiekvienas pjovimas
- laikus, kada suveikia jūsų **tvarkaraščiai**
- naktinės šviesos Nuo/Iki langą aukščiau
- laiką, kada įsidiegia automatiniai **[atnaujinimai](Updating-lt)**

Nustatykite ją į juostą, kurioje yra jūsų **vejapjovė**. Tai ne visada yra telefono ar kompiuterio,
kuriuo jūs žiūrite Toolkit, juosta, ir tai ne mašinos, kurioje jis veikia, juosta —
NAS ar serveris labai dažnai nustatytas į UTC.

**Prisitaikyti prie vasaros laiko** — palikite tai **įjungta**, ir laikrodis juda su sezonais taip,
kaip tai daro jūsų regionas, todėl 20:00 lieka 20:00 ir vasarą, ir žiemą. Išjunkite tai, ir
Toolkit ištisus metus laiko vieną poslinkį nuo UTC: Niujorkas lieka UTC−05:00 net liepą.
Skydelis rodo poslinkį, kuriuo jis dabar veikia, ir įspėja, kai fiksuotas poslinkis valanda nukrypo
nuo jūsų regiono laikrodžių.

## 🔋 Automatinis įkrovimas ✅

Grįžta į stotelę esant žemam akumuliatoriaus lygiui, tada tęsia pjovimą įkrovus. Tai tikras vejapjovės nustatymas, todėl
oficiali programėlė jį irgi mato.

## 🌐 Kalba 🧰

**Rodyti Toolkit** viena iš 17 kalbų: anglų (JAV), anglų (JK), olandų, vokiečių, prancūzų,
ispanų, danų, suomių, švedų, čekų, slovakų, vengrų, estų, latvių, lietuvių, italų
ir portugalų. Kiekvienas skirtukas, pagalbos užvedimas, pranešimas ir wiki nuorodos jį seka, o datos ir laikai
rašomi taip, kaip juos rašo jūsų kalba.

Pasirinkimas **išsaugomas serveryje**, todėl jis yra standartas visam diegimui — kiekviena
naršyklė, telefonas ir Home Assistant skydelis, atidarantis Toolkit, rodo tą pačią kalbą. Ją
taip pat galite pasirinkti prisijungimo ekrane, dar neprisijungę. Ją pakeitus puslapis įkeliamas iš naujo.

Vertimus peržiūri bendruomenės savininkai. Jei frazė skamba negerai, naudokite **Pasiūlyti
geresnę formuluotę** Kalbos skydelyje — jis atidaro iš anksto užpildytą ataskaitą su aptariamu tekstu.

## 📏 Vienetai ✅

**Imperinė ar Metrinė** viskam, kas rodoma — tikslumas jarduose ar metruose, plotas, pjovimo
aukštis ir t. t.

## ⚙️ Pjovimo parinktys ✅

Trys tikri vejapjovės nustatymai, kiekvienas rodantis, **į ką jūsų vejapjovė šiuo metu nustatyta**, kad galėtumėte juos
palyginti su oficialia programėle.

| Nustatymas | Ką jis daro |
|---|---|
| **Pjauti lyjant** | Ar vejapjovė pjaus lyjant. Kai tai išjungta ir aptinkamas lietus, vejapjovė grįžta į stotelę ir gaunate pranešimą — o tvarkaraštis, suveikiantis lyjant, pjovimo nepradės. |
| **Stovėjimo stabdys įkrovimo metu** | Stovėjimo stabdys stotelei: **Įjungta** užrakina vejapjovės ratus, kol ji kraunasi, kad ji negalėtų nuriedėti ar būti nustumta nuo įkrovimo kontaktų. **Išjungta** palieka juos laisvus. *(Iki v1.48.1 vadinta „Charging lock“.)* |
| **Grįžimo į stotelę kelias** | Kelias namo. **Tiesus kelias** važiuoja tiesiai atgal per veją; **Palei perimetrą** vietoj to eina aplink zonos kraštą — ilgiau, bet laikosi ribos. *(Nauja v1.48.1.)* |

Visi trys saugomi **vejapjovėje**, todėl jie galioja ir suplanuotiems pjovimams, ir pjovimams, pradėtiems iš
oficialios programėlės. Kai vieną pakeičiate, Toolkit nuskaito jį atgal iš vejapjovės ir praneša jį
išsaugotą tik tada, kai vejapjovė patvirtina.

> **Pataisyta v1.48.1:** bet kuris iš šių nustatymų, kurio reikšmė yra „nulis“ — **Pjauti lyjant → Išjungta**,
> **Stovėjimo stabdys įkrovimo metu** ir **Palei perimetrą** — buvo praleidžiamas keliaujant į vejapjovę, kuri
> tada laikydavo tai, ką jau turėjo. Jų pasirinkimas atrodydavo veikiantis ir nieko nekeisdavo. Dabar jie pritaikomi
> tinkamai.

Išskleidžiamieji sąrašai neberodo „Select…“ — kiekvienas prasideda nuo jūsų vejapjovės tikro nustatymo. Kol vejapjovė
nepranešė nė vieno, valdiklis laukia, o ne rodo reikšmę, kurios nepatvirtino.

## 📱 Telefonas ir nuotolinė prieiga 🧰

Nemokamas saugus ryšys, leidžiantis pasiekti Toolkit iš bet kur — **nereikia kurti paskyros, konfigūruoti
maršruto parinktuvo ar peradresuoti prievadų** — plius **QR kodas**, kad pridėtumėte jį prie savo telefono pradžios ekrano
kaip programėlę.

Adresas yra **nuolatinis**: jis lieka tas pats po vejapjovės ar Toolkit perkrovimo ir
yra **patikrinama, ar jis iš tikrųjų prisijungia, prieš parodant QR**, todėl niekada neskenuojate negyvos nuorodos.

👉 **[Nuotolinė prieiga ir jūsų telefonas](Remote-Access-and-Phone-lt)** — įskaitant tai, ką tai reiškia
saugumui, ir kaip tai išjungti.

## 🌱 Šviežumo ribos 🧰

Po kiek dienų zona tampa oranžinė ir po kiek — raudona. Aprašyta
**[Kalendorius ir tvarkaraščiai](Calendar-and-Scheduling-lt)**.

## 🛰 RTK tikslumas ir ryšio ribos 🧰

Koks tikslus turi būti GPS fiksavimas, kol įrankių rinkinys sustabdys vejapjovę, ir ką daro nutrūkęs radijo
ryšys — abu galima nustatyti **kiekvienai zonai ar kanalui**, ne tik globaliai, plius kiekvienam „praleisti prie doko“
atstumą. Šie valdikliai yra žemėlapio **Tikslumo žemėlapio (🛰)** ir **Ryšio žemėlapio (📡)**
nustatymuose, kur galite matyti ir pasirinkti zonas. *(v1.55)* Kiekviena apsauga veikia su savo jungikliu — jai
nebereikia įjungto Įspėjimų ir klaidų pagrindinio jungiklio.

👉 **[RTK ir ryšio žemėlapiai](RTK-and-Link-Heat-Maps-lt)**

## 🔑 Valdymo skydelio slaptažodis

Slaptažodis, saugantis patį tinklalapį — atskiras nuo jūsų Lymow paskyros. Būtent jis
neleidžia niekam kitam jūsų tinkle (ar internete, jei įjungėte nuotolinį ryšį)
valdyti jūsų vejapjovės. Pasirinkite stiprų.

## 🔔 Atnaujinimai ✅

Nauja **v1.44.0**. Praneša, kai išleidžiama nauja versija, ir Windows, macOS bei Linux gali
ją už jus įdiegti.

| Valdiklis | Ką jis daro |
|---|---|
| **Tikrinti, ar yra atnaujinimų** | Pažiūrėti dabar pat, o ne laukti kito suplanuoto patikrinimo |
| **Kaip dažnai** | Valandomis, dienomis, kas savaitę, kas mėnesį — arba niekada |
| **Diegti atnaujinimus automatiškai** | Pagal numatymą išjungta. Diegia jūsų žemiau nustatytu laiku |
| **Diegti** | Paros laikas automatiniam diegimui — pasirinkite tokį, kai vejapjovė paprastai stovi stotelėje |
| **Grąžinama versija** | Grįžti prie ankstesnės versijos (tik v1.44.0 ir naujesnės) |

Jis **niekada nesidiegia, kol vejapjovė dirba** — jei ji pjauna, pristabdyta, grįžta į stotelę ar
važiuoja atgal, atnaujinimas laukia, kol ji stovės stotelėje ar bus neveikli, o ne praleidžia dieną.

**Diegti** veikia pagal jūsų **Laiko juostos** skiltį aukščiau, o ne pagal
ją talpinančios mašinos laikrodį — NAS ar serveris labai dažnai nustatytas į UTC. Pataisyta v1.45.0.

Su **Docker** ir **Home Assistant** Toolkit negali pakeisti savęs paties, todėl automatinio diegimo
valdikliai ten paslėpti, o ne rodomi nieko nedarantys: Docker atnaujinamas su
`docker compose pull`, o programėlė (priedas) atnaujinama iš savo puslapio Home Assistant.

Siūlomi tik tikri leidimai; testinės versijos niekada nereklamuojamos. Tikrinimas paklausia GitHub viešo
leidimų puslapio, kokia yra naujausia versija — nieko apie jus ar jūsų vejapjovę nesiunčiama, ir galite
tai visiškai išjungti.

Docker ir Home Assistant rodo pranešimą, bet atnaujinami savaip — žr.
**[Atnaujinimas](Updating-lt)**.

## Nerandate nustatymo?

Kai kurie dalykai yra ten, kur juos naudojate, o ne Nustatymuose:

| Ko ieškote | Tai čia |
|---|---|
| Pjovimo aukštis, greitis, raštas, kampas, tarpai, pjovimo tvarka | **Pjovimo nustatymai** žemėlapyje — **[Pjovimo nustatymai](Cutting-Settings-Explained-lt)** |
| Zonos peilių greitis, zonos RTK ribos | Žemėlapio sluoksnių nustatymai — **[RTK žemėlapiai](RTK-and-Link-Heat-Maps-lt)** |
| Nupjautų vietų dažų spalva ir išvalymas | Sluoksnių eilutė žemėlapyje — **[Apžvalga](Overview-Tab-lt)** |
| Kameros Wi-Fi/4G pasirinkimas | **[Nuotolinio valdymo skirtukas](Remote-Tab-lt)** |
| Tvarkaraščiai | **[Kalendorius](Calendar-and-Scheduling-lt)** |
