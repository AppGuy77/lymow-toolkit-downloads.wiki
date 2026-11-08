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
| **Sauga, apsaugos, žemėlapių juostos ir šviežumas** | visas skydelis „Įspėjimai ir klaidos“ (įskaitant ne Toolkit pradėtų pjovimų atšaukimą), plius tikslumo ir ryšio žemėlapių juostų ribos ir šviežumo dienų ribos — neaktyvu (pilka), kol įjungta **Vienodi nustatymai visoms vejapjovėms**, nes visos vejapjovės jau turi tuos pačius nustatymus |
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

*(v1.46)* **Kiekvienas gedimas turi savo jungiklį ir savo perpaleidimų bandymų skaičių**, sugrupuotus pagal
mašinos dalį, iš kurios jis kyla. Atverkite kategoriją, kad pamatytumėte, ką kiekvienas gedimas reiškia, ir pasirinktumėte, ką
Toolkit dėl jo daro. **Išjungtas** gedimas nėra ignoruojamas — vejapjovė vis tiek sustoja ir jūs vis tiek
esate įspėjami; tiesiog ji už jus nebūna perpaleidžiama.

**Kai kuriems gedimams visada reikia jūsų** — pakelta, pasvirusi, nesaugus kritimas, už ribų. Toolkit siunčia
vejapjovei išvis nieko, kol toks gedimas aktyvus.

Tai veikia tik kol Toolkit veikia, todėl svarbi nuolat veikianti paslauga.

Čia taip pat yra **🛟 Pakelti deką, kad išsilaisvintų** — užsikirtus peiliams, įstrigus vejapjovei ar ratams
praslystant ji pakelia deką, tęsia ir po sėkmingo praėjimo grąžina jūsų aukštį, su bandymų riba.

**🏠 Vejapjovė grįžta į stotelę įvykus klaidai** taip pat yra čia. Tai nustatymas **pačioje vejapjovėje** —
tas pats, kurį turi oficiali Lymow programėlė — rodomas ir nustatomas čia, kad abi programėlės visada sutartų. Praktiškai
jis nusveria automatinį tęsimą: vejapjovė patraukia namo per kelias sekundes nuo klaidos, gerokai anksčiau, nei baigiasi
automatinio tęsimo laukimas. Išjunkite jį, jei norite, kad Toolkit sustojusią vejapjovę vėl paleistų vietoje.

**🚫 Atšaukti ne Toolkit pradėtus pjovimus** *(v2.8.1, pagal numatymą išjungta)* per kelias sekundes nutraukia naują pjovimą,
pradėtą rankiniu būdu oficialioje programėlėje, vejapjovės mygtuku arba kito Toolkit, o **Po atšaukimo**
nusiunčia vejapjovę į stotelę arba palieka ją ten, kur ji sustojo. Šio Toolkit pradėtas pjovimas, tęsimas po įkrovimo
ir pjovimas, pradėtas pagal oficialioje programėlėje sukurtą tvarkaraštį, niekada neatšaukiami.

**⚙️ Vienodi nustatymai visoms vejapjovėms** *(v2.8.1)* rodomas šio skydelio viršuje, kai jūsų paskyroje yra daugiau nei viena
vejapjovė. **Įjungta:** vienas „Įspėjimai ir klaidos“ nustatymų rinkinys visoms vejapjovėms — gedimų tvarkymas, automatinis tęsimas,
deko pakėlimas vejapjovei išlaisvinti, ne Toolkit pradėtų pjovimų atšaukimas, pačios vejapjovės grįžimas į stotelę įvykus klaidai,
RTK ir ryšio apsaugos bei tikslumo ir ryšio žemėlapiai (skirtukas „Žemėlapis“ ⚙️), RTK mėginių ir įkrovimo žurnalai, „Įrašyti įvykius“
ir šviežumo dienos — įskaitant vėliau pridėtą vejapjovę. Prieš įjungiant paklausiama, o visos vejapjovės perima ekrane
rodomos vejapjovės nustatymus. **Išjungta:** kiekviena vejapjovė turi savo nustatymus; vejapjovės rodomos sąraše — bakstelėkite
tas, kurias keičiate, ir **Išsaugoti** pritaiko rodomus nustatymus kiekvienai iš jų (skydelis nurodo, kai pasirinktos
vejapjovės nustatytos skirtingai). Kiekvienas išsaugojimas nurodo, kurioms vejapjovėms jis skirtas, ir tai įrašoma kiekvienos
vejapjovės įvykių žurnale. Tai šio Toolkit nustatymai: kitas diegimas (Home Assistant priedas, kitas kompiuteris) turi savus.

👉 Visos detalės, kiekviena parinktis ir tai, ko jis sąmoningai nedarys:
**[Saugos apsaugos ir automatinis atkūrimas](Safety-Guards-and-Auto-Recovery-lt)**

## 💾 Žemėlapiai — atsarginė kopija ir atkūrimas ✅

Padarykite esamo žemėlapio atsarginę kopiją, **pavadinkite** savo kopijas, **atkurkite** išsaugotą žemėlapį ir **nukopijuokite žemėlapį
tarp dviejų vejapjovių**, kurios naudoja tą pačią RTK bazę. Atsarginės kopijos yra debesies atkūrimo taškai, todėl galite
jas atkurti į tą pačią vejapjovę arba į kitą, kuri jums priklauso.

👉 **[Žemėlapiai, zonos ir atsarginės kopijos](Maps-Zones-and-Backups-lt)**

## 💾 Nustatymai — atsarginė kopija ir atkūrimas 🧰 *(v2.14.0)*

Perkelkite Toolkit į kitą kompiuterį ar platformą (Windows, Mac, Linux, Docker arba Home Assistant priedą)
nekonfigūruodami jo iš naujo.

- **Atsisiųsti nustatymus** išsaugo vieną failą su visais jūsų nustatymais — nuostatomis, „Įspėjimai ir klaidos“, tvarkaraščiais,
  zonų pjovimo nustatymais, pjovimo kampo poslinkiu, koridorių nustatymais, vietomis, RTK bazių pavadinimais, palydovinio vaizdo
  sulygiavimu ir jūsų Home Assistant pasirinkimais — plius tuo, ką rodo žemėlapis: nupjautų vietų dažais, šviežumo įrašu ir
  RTK bei ryšio šilumos žemėlapiais. Jūsų prisijungimo duomenų, slaptažodžių ir prieigos raktų jame niekada nėra.
- Naujame Toolkit **prisijunkite tuo pačiu būdu kaip anksčiau** (el. paštu, per Google arba Apple — jūsų nuotolinės prieigos
  adresas seka paskui jūsų paskyrą), tada spauskite **Atkurti iš failo**. Toolkit parodo, ką failas pakeis ir ar jo vejapjovės
  priklauso šiai paskyrai, išsaugo dabartinių nustatymų kopiją, įrašo failo nustatymus ir po to patikrina kiekvieną vertę.
- **Nustatymai prieš atkūrimą** atsisiunčia tą kopiją, todėl atkūrimą galima atšaukti ją atkuriant.
- Kol vejapjovė pjauna arba vyksta kelių praėjimų ar kelių žemėlapių pjovimas, atkūrimas laukia.
- Pirmiausia išjunkite senąjį Toolkit: du Toolkit vienoje paskyroje varžosi dėl nuotolinės prieigos adreso.

## 🛰 Multiple RTK 🧰 *(v2.7.1)*

Skirta kiemui su **daugiau nei viena RTK bazine stotimi**. Pavadinkite kiekvieną bazę ir priskirkite kiekvieną išsaugotą žemėlapį
bazei, su kuria jis buvo sudarytas, kad atkuriant žemėlapį būtų susieta tinkama bazė prieš vejapjovei pradedant pjauti, o jos
padėtis ir šilumos žemėlapiai sutaptų — tai daroma tik vejapjovei esant savo stotelėje *(v2.8.0)*. Kiekviena bazė taip pat turi
savo palydovinio vaizdo sulygiavimą: prie kiekvienos bazės paspauskite **Sulygiuoti vaizdą** po vieną kartą kiekvienam vaizdų teikėjui
*(v2.8.0)*. Kiemui su viena baze to niekada nereikia.

👉 **[RTK ir ryšio žemėlapiai](RTK-and-Link-Heat-Maps-lt)**

## 📷 Kamera — signalo lygiai 🧰

Kai tiesioginė kamera praranda vaizdą, ji pati prisijungia iš naujo, o Auto pats persijungia tarp WiFi ir 4G. Abu valdančius lygius nustatote čia, **kiekvienai vejapjovei**, ir jie saugomi pačiame Toolkit, tad kiekviena naršyklė ir įrenginys, iš kurio prisijungiate, naudoja tuos pačius lygius, o atnaujinimas juos išlaiko. Numatytosios vertės yra būtent tai, ką Toolkit darė iki šių valdiklių.

- **Tik WiFi — prisijungti iš naujo, kai WiFi signalas yra bent** (numatytasis -70 dBm). Sumažinkite jį link -95 dBm, jei jūsų vejapjovė dalyje kiemo dirba su silpnu signalu ir kamera ten niekada negrįžo pati.
- **Prieš kiekvieną 4G bandymą laukti minimalaus 4G signalo** (pagal numatytuosius išjungta: prarastas 4G vaizdas bandomas iš naujo kas 5 sekundes). Įjunkite, kad kiekvienas bandymas lauktų pasirodančio slankiklio 4G lygio.
- **Auto — palikti WiFi dėl 4G pagal**: **Prarasti kadrai** (numatytasis, 5 per sekundę, palyginti su įprastu vaizdo greičiu) arba **WiFi signalas (dBm)**. Kiekvienas pasirinkimas rodo savo slankiklį. Vaizdas žemiau 3 kadrų per sekundę visada yra priežastis persijungti.
- **Auto — grįžti į WiFi, kai WiFi signalas yra bent** (numatytasis -70 dBm). Jis visada lieka bent 5 dBm virš palikimo lygio, kad Auto negalėtų šokinėti pirmyn atgal; Toolkit apie tai praneša, kai vieną iš jų perkelia, kad išlaikytų atstumą.

Tiesioginė eilutė virš slankiklių rodo dabartinį vejapjovės WiFi ir 4G signalą, o veikiant Auto WiFi vaizdui — jo kadrų dažnį ir prarastus kadrus, tad lygį renkatės matydami tikrą skaičių. **Atkurti numatytuosius** grąžina vieną vejapjovę į elgseną iki 2.1.5. dBm yra signalo stipris: arčiau 0 yra stipresnis, -65 dBm stiprus, -95 dBm labai silpnas.

## 🌍 Paskyra ✅

Prisijunkite iš **bet kurio regiono** — JAV, Europos, Sidnėjaus, Honkongo, Singapūro — o antraštėje yra **Atsijungti** mygtukas:
**Atsijungti šiame įrenginyje** — regionui ar paskyrai pakeisti, arba **Atsijungti visuose įrenginiuose**
*(v2.8.0)* — kad iš karto būtų užbaigti visi jūsų Lymow paskyros seansai: oficiali programėlė kiekviename telefone, kiekvienas
Toolkit ir Home Assistant priedas. Tada visur reikės iš naujo prisijungti su jūsų slaptažodžiu. Jei jūsų vejapjovė nepasirodo sąraše,
priežastis beveik visada yra regionas. Žr. **[Pirmasis paleidimas ir prisijungimas](First-Run-and-Sign-In-lt)**.

## 💡 Šviesos 🧰

Skiltis **Šviesos** (iki v2.7.2 vadinta *Naktinės šviesos*) valdo dvi atskiras vejapjovės
šviesas: **žibintą**, su kuriuo ji važiuoja naktį, ir raudonus / žalius **indikatorinius LED** ant jos korpuso.

### 🌙 Važiuoti naktį

Tai pačios vejapjovės žibintų režimas **Headlight Mode** (tas pats nustatymas kaip Lymow programėlėje), nustatomas iš čia.
Toolkit įrašo langą **į vejapjovę**, patikrina, ar vejapjovė jį priėmė, ir toliau vejapjovė
vykdo jį pati — nesvarbu, ar Toolkit atidarytas. *(v2.7)*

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

Pažymėkite **Įtraukti indikatorinius LED**, kad korpuso LED (žemiau) įsijungtų tomis pačiomis
naktinės šviesos valandomis, kol vejapjovė dirba — tai atlieka Toolkit, todėl jis turi būti paleistas.

**Rankinis** žibinto bakstelėjimas perjungia jį iš karto — kameroje arba **[Apžvalgoje](Overview-Tab-lt)**.

### 💡 Indikatoriniai LED *(v2.7.3)*

Vejapjovės raudoni ir žali **korpuso būsenos LED** — tai, ką Lymow programėlė vadina **Vehicle LED**.
Jungiklis juos **įjungia ar išjungia** ir visada rodo būseną, kurią praneša pati vejapjovė, todėl
pakeitimas čia matomas ir oficialioje programėlėje. Išjungta palieka juos tamsius; įjungta juos uždega.
Naudokite **Įtraukti indikatorinius LED** skiltyje *Važiuoti naktį* (aukščiau), jei norite, kad jie degtų
tik jūsų naktinės šviesos valandomis. **Fleet Mode** režimu pasirinkite vejapjovę iš skilties parinkiklio —
kiekvienos vejapjovės LED yra jos pačios.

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

### Vejapjovių laikrodžiai *(v2.14.9)* ✅

Po juostos parinkiklio skiltis **Vejapjovių laikrodžiai** išvardija kiekvieną prijungtą vejapjovę su jos programine įranga ir laiko juosta, kurią ji laiko
savo pačios tvarkaraščiams, naktinėms šviesoms ir „Įkrovimas ir tęsimas“ valandoms. Tai **vienas nustatymas, bendras su oficialia Lymow programėle**:
pasirinkite juostą čia (arba suteikite vejapjovės Vietai jos pačios juostą), ir Toolkit įrašys ją į vejapjovę, tad ją rodys ir programėlė;
nustatykite juostą programėlėje — ją turės vejapjovė, tad Toolkit ją rodys ir naudos. **Nustatyti dabar** iš karto įrašo čia pasirinktą
juostą. Vejapjovės programinė įranga **v2.1.51.2 ir naujesnė** juostą saugo pagal pavadinimą ir pati prisitaiko prie vasaros laiko;
senesnė programinė įranga laiko fiksuotą poslinkį nuo UTC, kurį Toolkit pataiso kiekvieną kartą pasikeitus vasaros laikui. Oficialioje programėlėje
sukurti tvarkaraščiai [Kalendoriuje](Calendar-and-Scheduling-lt) rodomi tuo laiku, kuriuo vejapjovė iš tikrųjų juos vykdo.

**Prisitaikyti prie vasaros laiko** — palikite tai **įjungta**, ir laikrodis juda su sezonais taip,
kaip tai daro jūsų regionas, todėl 20:00 lieka 20:00 ir vasarą, ir žiemą. Išjunkite tai, ir
Toolkit ištisus metus laiko vieną poslinkį nuo UTC: Niujorkas lieka UTC−05:00 net liepą.
Skydelis rodo poslinkį, kuriuo jis dabar veikia, ir įspėja, kai fiksuotas poslinkis valanda nukrypo
nuo jūsų regiono laikrodžių.

## 🔋 Įkrovimas ir tęsimas ✅

Du jungikliai, abu tikri vejapjovės nustatymai — oficiali programėlė irgi mato kiekvieną pakeitimą. Vejapjovė taiko režimo „Netrukdyti“
valandas nepriklausomai nuo to, ar „Automatinis įkrovimas ir tęsimas“ įjungtas, ar išjungtas (oficiali programėlė daro tą patį), todėl kiekvienas jungiklis yra nepriklausomas
*(v2.12.1)*.

- **Automatinis įkrovimas ir tęsimas** (jungiklis) — oficialios programėlės jungiklis „Įkrovimas ir tęsimas“. Įjungta: vejapjovė grįžta į stotelę įsikrauti, kai pasiekiamas jūsų
  grįžimo lygis, ir vėl išvažiuoja baigti pjovimo, kai pasiekia jūsų tęsimo lygį, režimo „Netrukdyti“ valandų ribose.
  Išjungta: ji pjauna, kol akumuliatorius nusenka, ir lieka stotelėje, o Toolkit jos irgi niekada nebesiunčia atgal.
- **Netrukdyti** (jungiklis) — oficialios programėlės režimas „Netrukdyti“. Įjungta: pjovimai gali prasidėti tik tarp **Pradžios laiko** ir
  **Pabaigos laiko** (jūsų vietos laiku; programėlė tas pačias valandas rodo atvirkščiai) — už jų ribų joks pjovimas nepradedamas
  nei iš Toolkit, nei pagal jo tvarkaraščius, nei iš oficialios programėlės, o vejapjovė po įkrovimo vėl išvažiuoja tik jų ribose.
  Valandos gali kirsti vidurnaktį (nuo 06:00 iki 23:00 palieka ramybę 23:00–06:00). Išjungta: pjovimai gali prasidėti bet kurią valandą — Toolkit
  į vejapjovę įrašo tuos pačius Pradžios ir Pabaigos laikus, kuriuos oficiali programėlė įrašo, kai „Netrukdyti“ išjungtas.
- **Grįžti į stotelę, kai** / **Tęsti įkrovus iki** — 5–95% 5% žingsniais; tęsimo lygis visada didesnis už grįžimo lygį.
- **Valandos** *(v2.12.0)* — **Fiksuotas laikas** = Pradžios laikas ir Pabaigos laikas, kaip juos nustatėte. **Saulė ir rasa (automatiškai)** =
  Toolkit kasdien apskaičiuoja valandas pagal vejapjovės padėtį ir įrašo jas į vejapjovę, todėl jos galioja ir
  uždarius Toolkit. **Pradėti pjauti**: nustatytas skaičius **Minutės po saulėtekio** arba **Kai rasa nudžiūvo** pagal
  orų prognozę. **Baigti pjauti**: **Saulėlydžio metu** (atėmus **Minutės iki saulėlydžio**) arba **Kai iškrinta rasa** pagal
  prognozę — sausą vakarą tai gali būti gerokai po sutemų. Pasirinkus prognozę, pirmiausia prašoma sutikti dalytis savo
  vejapjovės **vietove** (jos padėtimi, suapvalinta maždaug iki 11 km, niekada ne tikslia vieta) su nemokama orų tarnyba
  Open-Meteo; prognozės klausiama tik jums sutikus, kas 3 valandas ir kasdien, o **Nebesidalyti** tai nutraukia. Jei
  tą dieną prognozės gauti nepavyksta, valandos nustatomos pagal saulėtekį + jūsų minutes ir saulėlydį, ir būsenos eilutė tai praneša.
  Būsenos eilutė rodo šiandienos valandas, saulėtekį ir saulėlydį, kada rasa nudžiūsta ir iškrinta, ir ar vejapjovė
  jas patvirtino.

Skydelis rodo tai, ką praneša pati vejapjovė. **Išsaugoti** laukia, kol vejapjovė praneš savo dabartinį nustatymą,
išsiunčia visą nustatymą ir tada praneša, ar vejapjovė jį patvirtino. Toolkit laikosi tų pačių valandų, kai
po įkrovimo vėl išsiunčia vejapjovę pjauti. Jei Lymow programėlėje laikai kada nors atrodo pilki, nustatykite juos dar kartą.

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

Tikri vejapjovės nustatymai, kiekvienas rodantis, **į ką jūsų vejapjovė šiuo metu nustatyta**, kad galėtumėte juos
palyginti su oficialia programėle.

| Nustatymas | Ką jis daro |
|---|---|
| **Pjauti lyjant** | Ar vejapjovė pjaus lyjant. Kai tai išjungta ir aptinkamas lietus, vejapjovė grįžta į stotelę ir gaunate pranešimą — o tvarkaraštis, suveikiantis lyjant, pjovimo nepradės. |
| **Stovėjimo stabdys įkrovimo metu** | Stovėjimo stabdys stotelei: **Įjungta** užrakina vejapjovės ratus, kol ji kraunasi, kad ji negalėtų nuriedėti ar būti nustumta nuo įkrovimo kontaktų. **Išjungta** palieka juos laisvus. *(Iki v1.48.1 vadinta „Charging lock“.)* |
| **Grįžimo į stotelę kelias** | Kelias namo. **Tiesus kelias** važiuoja tiesiai atgal per veją; **Palei perimetrą** vietoj to eina aplink zonos kraštą — ilgiau, bet laikosi ribos. *(Nauja v1.48.1.)* |
| **Važiuojant nepaisyti piktžolių ir sodinukų** | Oficialios programėlės jungiklis *(v2.12.0)*: kai įjungtas išmanus kliūčių vengimas, **Įjungta** leidžia vejapjovei pervažiuoti piktžoles ir plonus sodinukus, užuot juos apvažiavus; **Išjungta** laiko juos kliūtimis. Saugomas vejapjovėje; rodomas tik tada, kai kliūčių vengimas yra „Išmanus“. |

Visi trys saugomi **vejapjovėje**, todėl jie galioja ir suplanuotiems pjovimams, ir pjovimams, pradėtiems iš
oficialios programėlės. Kai vieną pakeičiate, Toolkit nuskaito jį atgal iš vejapjovės ir praneša jį
išsaugotą tik tada, kai vejapjovė patvirtina.

> **Pataisyta v1.48.1:** bet kuris iš šių nustatymų, kurio reikšmė yra „nulis“ — **Pjauti lyjant → Išjungta**,
> **Stovėjimo stabdys įkrovimo metu** ir **Palei perimetrą** — buvo praleidžiamas keliaujant į vejapjovę, kuri
> tada laikydavo tai, ką jau turėjo. Jų pasirinkimas atrodydavo veikiantis ir nieko nekeisdavo. Dabar jie pritaikomi
> tinkamai.

Išskleidžiamieji sąrašai neberodo „Select…“ — kiekvienas prasideda nuo jūsų vejapjovės tikro nustatymo. Kol vejapjovė
nepranešė nė vieno, valdiklis laukia, o ne rodo reikšmę, kurios nepatvirtino.

## 📱 Prieiga iš telefono ir pranešimai 🧰

Nemokamas saugus ryšys, leidžiantis pasiekti Toolkit iš bet kur — **nereikia kurti paskyros, konfigūruoti
maršruto parinktuvo ar peradresuoti prievadų** — plius **QR kodas**, kad pridėtumėte jį prie savo telefono pradžios ekrano
kaip programėlę.

Adresas yra **nuolatinis**: jis lieka tas pats po vejapjovės ar Toolkit perkrovimo ir
yra **patikrinama, ar jis iš tikrųjų prisijungia, prieš parodant QR**, todėl niekada neskenuojate negyvos nuorodos.

👉 **[Nuotolinė prieiga ir jūsų telefonas](Remote-Access-and-Phone-lt)** — įskaitant tai, ką tai reiškia
saugumui, ir kaip tai išjungti.

**Tiesioginiai pranešimai** yra toje pačioje skiltyje: pranešimai užrakinimo ekrane be programėlės ir be Home
Assistant, per paties telefono naršyklę, nemokamai. Įjunkite iš telefono: atverkite Toolkit per jo
https išorinę nuorodą, pridėkite jį į pradžios ekraną (Android — vienu palietimu; iPhone — dviem, parodytais puslapyje)
ir spauskite **Įjungti šiam telefonui**. Tos pačios žinutės ir tas pats sąrašas **Kurie pranešimai** kaip ir
Home Assistant kanale; vienu metu vienas kanalas. Visas puslapis: **[Tiesioginiai pranešimai](Push-Notifications-lt)**.

**Pačios Lymow pranešimai** *(v2.8.1)*: žinutės, kurias gauna oficiali programėlė (pjovimas pradėtas, lietus, įkrovimo
gedimai), ateina tuo pačiu kanalu, po vieną kiekvienam įvykiui. Ten rodomas **Pranešimų lygis** yra pačios oficialios
programėlės nustatymas kiekvienai vejapjovei; Toolkit jį laiko ties **Visos** ir jis užrakintas, nes Toolkit pagal šias
žinutes taip pat pabunda ir veikia. Kas pasiekia jūsų telefoną, vis tiek pasirenkama skiltyje **Kurie pranešimai**.

**Visada palaikyti ryšį** *(v2.8.1, skiltyje „Ryšys“)*: jungiklis, pagal numatymą išjungtas. Kai vejapjovė
minutę stovi sustojusi ir nėra ko fiksuoti, Toolkit atsijungia nuo Lymow debesies, kaip tai daro uždaryta oficiali
programėlė, ir vėl prisijungia tą pačią akimirką, kai Lymow praneša, kad vejapjovė pradėjo, tęsė ar sustojo dėl
klaidos, kai atidarote puslapį, siunčiate komandą, prieš Toolkit tvarkaraštį ir kamerai. Įjungta = ryšys palaikomas
visą parą, kaip anksčiau. Žr. **[Išplėstiniai duomenys](Advanced-Data-Tab-lt)** → Debesies srautas.

**Tinklo prioritetas** *(v2.8.6, skiltyje „Ryšys“)*: pačios vejapjovės nustatymas, toks pat kaip oficialios programėlės
Nustatymai → Tinklas → Tinklo prioritetas, kiekvienai vejapjovei atskirai. **Pirmenybė WiFi**: vejapjovė naudoja Wi-Fi, kai jis
pasiekiamas, ir pati persijungia į 4G, jei Wi-Fi ryšys nutrūksta. **Pirmenybė 4G**: ji visada naudoja mobiliuosius duomenis,
kai 4G pasiekiamas — gali būti taikomi mobiliųjų duomenų mokesčiai. Toolkit paklausia prieš perjungdamas ir praneša,
kai vejapjovė tai patvirtina.


## 🌱 Šviežumo ribos 🧰

Po kiek dienų zona tampa oranžinė ir po kiek — raudona. Aprašyta
**[Kalendorius ir tvarkaraščiai](Calendar-and-Scheduling-lt)**.

## 🛰 RTK tikslumas ir ryšio ribos 🧰

Kiek tikslus turi būti GPS fiksavimas, kol Toolkit pristabdo vejapjovę, ir ką daro nutrūkęs radijo ryšys —
abu nustatomi **kiekvienai zonai ar koridoriui**, ne vien bendrai, plius „praleisti prie stotelės“
atstumas kiekvienam. Šie valdikliai yra žemėlapio **Tikslumo žemėlapio (🛰)** ir **Ryšio žemėlapio (📡)**
nustatymuose, kur galite matyti ir pasirinkti zonas.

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

Jis **niekada nieko nediegia, kol vejapjovė dirba** — jei **bet kuri** paskyros vejapjovė pjauna, yra pristabdyta,
grįžta į stotelę ar važiuoja atgal, atnaujinimas laukia, kol visos bus stotelėje arba neveiklios, užuot praleidęs tą dieną
(nuo v2.8.1 tikrinamos visos vejapjovės, ne tik rodoma ekrane).

**v2.8.1 vieną kartą įjungia automatinius atnaujinimus kiekviename diegime** (čia nustatytu laiku, kai visos vejapjovės
neveiklios) ir apie tai praneša; išjunkite juos čia, ir jie liks išjungti. Linux ir macOS sistemose atnaujinimas, prieš
pakeisdamas bet kurį failą, įdiegia naujos versijos paketus.

**Diegti** veikia pagal jūsų **Laiko juostos** skiltį aukščiau, o ne pagal
ją talpinančios mašinos laikrodį — NAS ar serveris labai dažnai nustatytas į UTC. Pataisyta v1.45.0.

**Docker** ir **Home Assistant** sistemose Toolkit negali pats savęs pakeisti, todėl jo paties automatinio diegimo
valdikliai ten paslėpti: Docker atnaujinamas su `docker compose pull` (skirtuke „Atnaujinimai“ yra nuoseklios
**Įjungti automatinius atnaujinimus** instrukcijos su Watchtower, v2.8.1), o Home Assistant sistemoje Toolkit
priedui įjungia paties Home Assistant **Auto update** ir **Watchdog** (v2.8.1) ir čia rodo abu
jungiklius.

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
| Kameros signalo lygiai — pakartotinio prisijungimo lygis, minimalus 4G, kada Auto išeina ir grįžta | Skyrius **Kamera** aukščiau |
| Tvarkaraščiai | **[Kalendorius](Calendar-and-Scheduling-lt)** |
