🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Tiesioginiai pranešimai 🔔

Pranešimai jūsų telefono užrakinimo ekrane — **Pjovimas pradėtas**, **Zona baigta: Priekinė veja**, **Grįžta į stotelę įsikrauti — užduotis dar nebaigta**,
**Klaida: …** — **be jokios diegiamos programėlės ir be Home Assistant**. Jie eina per paties telefono
naršyklę, o tai nemokama. *(v2.7.0)*

Toolkit kiekvieną žinutę siunčia į jūsų telefone įtaisytą tiesioginių pranešimų tarnybą (Android — Google, iPhone —
Apple, Firefox — Mozilla), užšifruotą taip, kad perskaityti ją gali tik jūsų telefonas. Jokios paskyros pas ką nors
ir jokios mūsų trečiosios šalies paslaugos tarp jų nėra.

## Įjungimas — iš telefono

*Telefone* atverkite **Nustatymai → Prieiga iš telefono ir pranešimai** ir slinkite iki **Tiesioginiai pranešimai**. Puslapis patikrina keturis dalykus ir prie kiekvieno rodo ✅ arba
❌ su tuo, ką daryti:

1. **Saugus adresas (https).** Naršyklės leidžia tiesioginius pranešimus tik https puslapyje, todėl atverkite Toolkit per
   jo **išorinę nuorodą** (adresą `mower-xxxx.lymowtk.cc` — žr. **[Nuotolinė prieiga ir jūsų telefonas](Remote-Access-and-Phone-lt)**),
   o ne per namų adresą `http://192.168…`. VPN to nekeičia: vis tiek atsidursite http puslapyje.
2. **Atidaryta iš pradžios ekrano piktogramos.** Telefonai turi paleisti Toolkit iš jo piktogramos.
   - **Android:** palieskite **Įdiegti šiame telefone** — vienas palietimas, telefonas pasiūlo įdiegti.
   - **iPhone:** Apple diegimo mygtuko neturi. Palieskite **Parodyti, kaip pridėti piktogramą** — du palietimai
     (Bendrinti ⬆️ → **Pridėti į pradžios ekraną**), tada atverkite Toolkit per naują piktogramą. Jungiklis
     atsirakina pats.
3. **Ši naršyklė palaiko tiesioginius pranešimus.** iPhone reikia iOS 16.4 ar naujesnės.
4. **Ne Home Assistant viduje.** Iš priedo verčiau atverkite išorinę nuorodą.

Puslapis rodo tik tai, kas tinka įrenginiui, kuriuo naudojatės: telefonas mato savo įjungimo kortelę ir
telefonų sąrašą; kompiuteris mato **QR kodą telefonui nustatyti**, adresą ir savo kortelę **Šis kompiuteris**.

Kai visi keturi ✅, palieskite **Įjungti šiam telefonui**. Telefonas vieną kartą paklaus, ar Toolkit gali
rodyti pranešimus; atsakykite „Leisti“. Tas telefonas dabar rodomas skiltyje **Telefonai, gaunantys pranešimus**, o
kanalas įsijungia.

## Ką gaunate ir kur tai pasirinkti

**Tos pačios trumpos žinutės** kaip ir Home Assistant kanale, iš to paties sąrašo: **Kurie
pranešimai → Pasirinkti…** atveria kiekvieną žinutę su savu įjungimo / išjungimo jungikliu ir mygtuku **Bandyti**. **Siųsti
testą** puslapyje išsiunčia po vieną bandomąją žinutę į kiekvieną sąrašo telefoną ir praneša, ką kiekvienas atsakė.

**Rinkinys** *(v2.8.5)*: **Pjovimas pradėtas** (su zonomis, kurias ji pjauna), **Zona baigta** (su zonos pavadinimu),
**viena žinutė kiekvienai kelionei į stotelę**, kai paaiškėja jos baigtis — *Grįžta į stotelę įsikrauti — užduotis nebaigta* (įkrovimo
pertrauka; „savaime nebus tęsiama“, kai ji pati nebegrįš dirbti), *— užduotis baigta*, *— užduotis atšaukta* arba
*— užduotis pasibaigė ties N %* — **Tęsiama užduotis**, klaidos ir įspėjimai, reikalingi rankiniai veiksmai ir **Visiškai įkrauta**.
**Užduotis baigta** — tik tada, kai užduotis tikrai baigta (pačios vejapjovės progresas pasiekė pabaigą); kitu atveju **Užduotis
pasibaigė ties N % — nebaigta**. Pačios Lymow žinutės apie tuos pačius įvykius nekartojamos. **Pristabdyta**, **Sustojo
kieme**, **Klaida pašalinta**, **Toolkit atnaujintas** ir **Kelių praėjimų pjovimas** v2.8.5 versijoje buvo vieną kartą išjungti — bet kurį
iš jų galite vėl įjungti skiltyje **Kurie pranešimai**.

## Pačios Lymow žinutės *(v2.8.1)*

Žinutės, kurias gauna oficiali Lymow programėlė — **pjovimas pradėtas**, **lietus**, **įkrovimo gedimai** ir kitos — taip pat
atkeliauja čia, tuo kanalu, kuris įjungtas, su vejapjovės pavadinimu antraštėje ir pačios Lymow žodžiais. Kiekvienas įvykis yra
**vienas** pranešimas: kai Lymow atsiunčia žinutę apie kokį nors įvykį, paties Toolkit žinutė apie tą patį įvykį
nebesiunčiama. Atskiro jungiklio nėra — pranešimai arba įjungti, arba išjungti.

Tam Toolkit jūsų vejapjovės **Pranešimų lygis** nuolat laiko nustatytą ties **Visos** (Nustatymai → Prieiga iš telefono ir
pranešimai → **Pačios Lymow pranešimai**). Tai tas pats nustatymas kaip oficialioje programėlėje, todėl abiejose visada rodoma
ta pati reikšmė, o ten jis užrakintas, nes Toolkit šias žinutes naudoja ir tam, kad pabustų ir imtųsi veiksmų (žr.
**[Išplėstiniai duomenys](Advanced-Data-Tab-lt)** → Debesies srautas). Kas pasiekia jūsų telefoną, vis tiek pasirenkama skiltyje **Kurie
pranešimai**.

## Taisyklės

- **Vienu metu vienas kanalas.** Įjungus šį, išjungiami **Home Assistant telefono pranešimai**,
  o įjungus juos, išjungiamas šis. Puslapis pasako, kuris aktyvus.
- **Kiekvienas sąrašo telefonas gauna kiekvieną žinutę**, kol prie jo nepaspausite **Pašalinti**. Sumanymas toks:
  du ar trys namų ūkio telefonai.
- **Telefonas, išvalęs naršyklės duomenis ar ištrynęs piktogramą**, iš sąrašo pašalinamas pats, kai pirmą
  kartą žinutė jo nepasiekia, o sąrašas pasako kodėl. Vėl įjunkite iš to telefono.
- **Ir kompiuteriai.** Kompiuterio Chrome, Edge ar Firefox gali juos gauti be jokio diegimo žingsnio: tame
  kompiuteryje paspauskite **Įjungti šiam kompiuteriui**. Nuo **v2.8.1** atskiro jungiklio kompiuterių
  naršyklėms nebėra. Naršyklė, kuri blokuoja tiesioginius pranešimus (pavyzdžiui, Brave), tai pasako ir nurodo, ką pakeisti,
  užuot tyliai nesuveikusi.
- **Adresas telefonams.** Išorinė nuoroda arba **Mano paties https adresas**, jei prieš Toolkit naudojate savo https
  (atvirkštinį tarpinį serverį su tikru sertifikatu). Paprastas http adresas atmetamas —
  telefonas jį irgi atmestų.

## Trikčių šalinimas

- **Mygtukas lieka pilkas.** Perskaitykite ❌ eilutę virš jo: ji įvardija tą vieną dalyką, kurį reikia sutvarkyti.
- **„Pranešimai šiai svetainei užblokuoti naršyklės nustatymuose — leiskite juos, tada bandykite dar kartą“.** Kartą atsakėte „Neleisti“. Leiskite juos telefono naršyklės
  nustatymuose Toolkit adresui ir grįžkite.
- **Telefonas nustojo gauti žinutes.** Pažiūrėkite į jo eilutę: nepristatyta žinutė ten rodo
  priežastį. Jei tiesioginių pranešimų tarnyba atmetė telefono prenumeratą (Apple nurodo
  *VapidPkHashMismatch*), telefonas ją atnaujina pats, kai kitą kartą atveriate Toolkit per jo
  piktogramą *(v2.8.1)*. Jei eilutės nebėra, telefonas atsisakė prenumeratos — vėl įjunkite iš
  to telefono.
- **iPhone nieko nerodo.** Įsitikinkite, kad Toolkit atvėrėte per pradžios ekrano piktogramą ir kad
  piktograma buvo pridėta per https išorinę nuorodą (piktograma, pridėta per http namų adresą, tiesioginių
  pranešimų gauti negali).
