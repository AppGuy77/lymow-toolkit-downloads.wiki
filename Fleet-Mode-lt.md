🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Parko režimas

Parko režimas valdo **dvi ar daugiau vejapjovių kaip vieną**. Tai priežastis, kodėl v2 egzistuoja. Viskam čia reikia 🚜 jungiklio
antraštėje, kuris rodomas tik tada, kai jūsų Lymow paskyroje yra daugiau nei viena vejapjovė.

## Jungiklis

🚜 antraštėje. **Įjungta:** kiekviena pasirinktos vietos vejapjovė rodoma viename žemėlapyje, o pjovimo valdikliai veikia
visą parką. **Išjungta:** vienos vejapjovės Toolkit tiksliai kaip anksčiau, su vejapjovės parinkikliu antraštėje. Pasirinkimas
įsimenamas serveryje, todėl išlieka po paleidimų iš naujo, kitose naršyklėse ir po atnaujinimų.

## Vietos

**Nustatymai → Vietos.** Sukurkite pavadintas vietas („Namai“, „Nuoma“) ir priskirkite kiekvieną vejapjovę vienai iš jų. Antraštės vejapjovės
parinkiklis Parko režimu tampa **vietos parinkikliu**: žemėlapis, kameros, parko parinkikliai ir kiekvienas vejapjovės
selektorius rodo tik tos vietos vejapjoves. „Visos vietos“ rodo kiekvieną vejapjovę. Nepriskirta vejapjovė
rodoma tik prie „Visos vietos“.

**Nustatymai → Laiko juosta → Vietų laiko juostos:** kiekviena vieta gali turėti savo juostą. Suplanuoti pjovimai, naktinė
šviesa ir tos vietos vejapjovių oficialios programėlės tvarkaraščiai veikia pagal ją. Palikite vietai „Toolkit laiko juosta“,
kad būtų naudojama aukščiau nurodyta juosta; jei vietų visai nėra, ta viena juosta galioja kiekvienai vejapjovei.

## Parko žemėlapis

Kiekvienos vejapjovės zonos viename žemėlapyje, kiekvienos vejapjovės kontūras **savo spalva**, plius jos tiesioginė padėtis pjaunant arba
jos stotelė, kai ji nedirba. Atidarius žemėlapį, jis priartinamas, kad tilptų vieta. Jūsų įjungti sluoksniai – nupjautas plotas,
šviežumas, tikslumo žemėlapis, ryšio žemėlapis – piešiami kiekvienai vejapjovei. Nupjautas plotas ir šviežumas gaunami iš kiekvienos vejapjovės
debesies istorijos, todėl kiekvienas įdiegimas rodo tą patį vaizdą.

**Vejapjovių spalvos:** taškas šalia vejapjovės pavadinimo suvestinėje yra spalvų parinkiklis. Spalva, kurią jau naudoja kita
vejapjovė, atmetama. Spalva išsaugoma serveryje ir naudojama žemėlapyje, legendoje, kalendoriuje ir kamerų
tinklelyje.

**Būsenos ženkliukas** virš žemėlapio skaičiuoja parką: „1 Pjauna · 1 Kraunasi · 0 Pristabdyta“, plius Laukia, Grįžta į stotelę,
Gedimas arba Nuotolinis valdymas, kai kuri nors vejapjovė yra tokios būsenos.

## Pjovimo valdikliai Parko režimu

Plaukiojanti juosta lieka. Keičiasi tai, kur nukeliauja komanda:

- **Pradėti pjovimą:** mygtukas Pradėti pjovimą visada yra juostoje, net kai kita vejapjovė yra išvažiavusi arba pristabdyta, todėl vejapjoves galite išsiųsti po vieną. Pasirinkite zonas parko žemėlapyje — iš bet kurios vejapjovės — ir kiekviena zona siunčiama ją turinčiai vejapjovei. Nieko nepasirinkus = jūs pasirenkate, kurios vejapjovės pjauna visas savo zonas. Bet kuriuo atveju parinkiklis siūlo tik vejapjoves, kurios gali pradėti dabar — ta, kuri jau pjauna, važiuoja į stotelę arba turi nebaigtą pjovimą, kurį reikia tęsti, nerodoma.
- **Kas ką pjauna** *(v2.15.0)*: kai pasirinktos zonos yra daugiau nei vienos vejapjovės žemėlapyje, Pradėti pjovimą atveria
  **Pradėti pjovimą — kas ką pjauna**: po eilutę kiekvienai vejos daliai su ją pjaunančia vejapjove (jos pačios vejapjovė, kai
  ji laisva; užimtos vejapjovės pasirinkti negalima) ir **Paskui** — neprivalomas **antras praėjimas** kita vejapjove tame
  pačiame plote, pavyzdžiui, pirmiausia Lymow One, paskui Lymow One Plus. Antras praėjimas prasideda tą akimirką, kai pirmoji
  vejapjovė praneša, kad ta zona baigta; jis laukia, kol ta vejapjovė užimta arba vyksta jos režimo „Netrukdyti“ valandos, ir
  atšaukiamas, įrašant eilutę įvykių žurnale, jei pirmasis pjovimas baigiasi nepabaigus zonos arba praėjus parai.
- **Pristabdyti, Tęsti, Į stotelę, Atšaukti užduotį, Pašalinti gedimą:** atsidaro parinkiklis, kuriame **tik tos vejapjovės, kurioms veiksmas
  šiuo metu tinka** – pjaunančios vejapjovės veiksmui „Pristabdyti“, pristabdytos – veiksmui „Tęsti“, su gedimu – veiksmui „Pašalinti gedimą“. Bakstelėkite, kad pasirinktumėte,
  patvirtinkite. Pristabdyta vejapjovė visada gauna mygtuką **Tęsti**, kiekviename puslapyje, net kai kita vejapjovė pjauna.
- Vejapjovei, kuri kraunasi su **neužbaigtu pjovimu**, siūloma **Tęsti**, niekada Pradėti pjovimą (Pradėti išmestų
  likusią pjovimo dalį). Mygtukas „Į stotelę“ paslepiamas, kol vejapjovė grįžta į stotelę, kraunasi ar yra įkrauta.
- **Kelių praėjimų pjovimas** Parko režimu: pasirinkite zonas, nustatykite praėjimus, Pradėti – kiekviena vejapjovė vykdo savo kelių praėjimų pjovimą su savo
  zonomis.

Kiekviena parko išsiųsta komanda registruojama tos vejapjovės įvykių žurnale: „🧹 Gedimo pašalinimas išsiųstas — per Parko parinkiklį“.

## Atskirų vejapjovių skirtukai

Parko režimu **Nuotolinis valdymas**, **Išplėstiniai duomenys** ir **Nustatymai** viršuje gauna **Vejapjovė** selektorių, kuriame išvardytos
pasirinktos vietos vejapjovės. Pasirinkite vejapjovę ir viskas skirtuke perkraunama jai: Nuotolinis valdymas iš naujo prijungia savo
lizdą ir kamerą, Išplėstiniai duomenys perkrauna kiekvieną žurnalą ir skydelį, Nustatymai perkrauna savo atskiros vejapjovės skiltis (Įspėjimai ir
klaidos, Įkrovimas ir tęsimas, Pjovimo parinktys, Žemėlapiai). Pakeitus antraštės vietą, selektoriai sudaromi iš naujo ir kiekvienas skirtukas perkeliamas
prie tos vietos vejapjovės.

## Kalendorius

Kalendoriuje išvardytos kiekvienos vejapjovės zonos. Pasirinkite zonas iš bet kurios vejapjovės – kiekviena vykdo savąsias – arba suplanuokite „visas
zonas“ kiekvienai vietos vejapjovei. Tvarkaraštis saugomas kiekvienai vejapjovei (po vieną kopiją, susietas kartu), todėl
Įjungti / išjungti, ▶ Dabar, Praleisti ir Ištrinti veikia kiekvienos vejapjovės kopiją. Kelių žemėlapių pasirinkimai taip pat grupuojami pagal vejapjovę.

## Kameros

- **Kameros selektorius:** žemėlapio kamera turi vejapjovių išskleidžiamąjį sąrašą – nukreipkite ją į bet kurią vejapjovę.
- **Kamerų tinklelis:** 📷 žemėlapyje Parko režimu atidaro visų vejapjovių kameras vienu metu. Bakstelėkite vaizdą, kad matytumėte tik
  tą kamerą per visą ekraną (kiti srautai sustoja); ⊞ Tinklelis grąžina tinklelį ir paleidžia juos iš naujo. Kiekviena plytelė turi savo
  **Auto / WiFi / 4G** ryšį (vienas nustatymas kiekvienai vejapjovei, bendras su Nuotolinio valdymo skirtuku ir Apžvalgos kamera, išsaugotas serveryje), raudoną **✕** srautui atmesti, **Palikti įjungtą** jungiklį (ta
  kamera lieka aktyvi, kai puslapis fone; kitos sustoja ir paleidžiamos iš naujo, kai grįžtate), šviesos
  mygtuką, telemetrijos ženkliuką ir pačios vejapjovės užduočių mygtukus.
- **Būnant ne namuose** (išorinė nuoroda, Nabu Casa) kiekviena plytelė iškart naudoja Toolkit relę, užuot bandžiusi
  tiesioginį ryšį, kuris negali kirsti tunelio (v2.1.8) — vaizdai atkeliauja per kelias sekundes, o ne po pusės minutės.
- **Telefonai:** tinklelis yra vienas stulpelis vertikaliai ir du stulpeliai horizontaliai; braukite, kad matytumėte likusius. Visas ekranas yra
  **tik horizontalus**: bakstelėkite ⛶ laikydami vertikaliai ir vaizdas rodomas pasuktas, kol pasuksite telefoną; pasukus atgal
  vertikaliai, viso ekrano režimas baigiasi.
- 4G srautai naudoja pačios vejapjovės duomenų planą. Toolkit pusėje apribojimo nėra – kiekviena plytelė sprendžia pati.

## Pjovimo nustatymų išsaugojimas ir siuntimas

Parko režimu **Išsaugoti**, kai nieko nepasirinkta, taikoma **visoms kiekvienos žemėlapyje esančios vejapjovės zonoms**; pasirinkus zonas
klausiama **Pasirinktos zonos** arba **Visos zonos**, o kiekvienos zonos nustatymai siunčiami ją valdančiai vejapjovei *(v2.10.3)*.
**Nustatymai → Siųsti kitoms vejapjovėms** vienu mygtuku **Siųsti visoms zonoms** nusiunčia Apžvalgoje rodomus pjovimo nustatymus visoms jūsų pasirinktų vejapjovių zonoms
(iš pradžių pasirinktos visos vejapjovės). Kiekvienos vejapjovės įrašymas perskaitomas atgal ir
patvirtinamas jos įvykių žurnale. **Pradėti pjovimą**, kai nieko nepasirinkta, vis tiek pirmiausia klausia, kurios vejapjovės, todėl galite nupjauti visas zonas
tik vienos vejapjovės.

## Įspėjimai ir klaidos (kiekvienai vejapjovei)

**Automatinis tęsimas po sustojimo** dabar veikia savarankiškai. Klaida sustabdo vejapjovę, Toolkit laukia jūsų nustatytą delsą, pašalina
klaidą ir siunčia Tęsti, iki **Bandymai** kartų. Klaidų sąraše galite **išjungti klaidą**
(tada vejapjovė laukia jūsų) arba suteikti jai savo bandymų skaičių. **Įjungti saugos automatinį pristabdymą** valdo tik
tai, ar Toolkit pats sustabdo vejapjovę, kai pjaunant atsiranda klaida ar pasipriešinimas. Kiekviena klaida registruojama
pavadinimu, kad ir kaip būtų nustatyti jungikliai, kartu su tuo, ką Toolkit dėl jos padarė.
