🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt)

# Tiesioginiai pranešimai 🔔

Pranešimai jūsų telefono užrakinimo ekrane — **Užduotis pradėta**, **Priekinė veja baigta**, **Stotelėje, kraunasi**,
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
2. **Įdiegta pradžios ekrane.** Telefonai turi paleisti Toolkit iš jo piktogramos.
   - **Android:** palieskite **Įdiegti šiame telefone** — vienas palietimas, telefonas pasiūlo įdiegti.
   - **iPhone:** Apple diegimo mygtuko neturi. Palieskite **Parodyti, kaip pridėti piktogramą** — du palietimai
     (Bendrinti ⬆️ → **Pridėti į pradžios ekraną**), tada atverkite Toolkit per naują piktogramą. Jungiklis
     atsirakina pats.
3. **Naršyklė, palaikanti tiesioginius pranešimus.** iPhone reikia iOS 16.4 ar naujesnės.
4. **Ne Home Assistant viduje.** Iš priedo verčiau atverkite išorinę nuorodą.

Puslapis rodo tik tai, kas tinka įrenginiui, kuriuo naudojatės: telefonas mato savo įjungimo kortelę ir telefonų
sąrašą; kompiuteris mato **QR kodą telefonui nustatyti**, adresą, kompiuterių jungiklį ir —
tik kol leidžiamos kompiuterių naršyklės — savo kortelę **Šis kompiuteris**.

Kai visi keturi ✅, palieskite **Įjungti šiam telefonui**. Telefonas vieną kartą paklaus, ar Toolkit gali
rodyti pranešimus; atsakykite „Leisti“. Tas telefonas dabar rodomas skiltyje **Telefonai, gaunantys pranešimus**, o
kanalas įsijungia.

## Ką gaunate ir kur tai pasirinkti

**Tos pačios trumpos žinutės — visos 31** kaip ir Home Assistant kanale, iš to paties sąrašo: **Kurie
pranešimai → Pasirinkti…** atveria kiekvieną žinutę su savu įjungimo jungikliu ir mygtuku **Bandyti**. **Siųsti testą** puslapyje išsiunčia po vieną bandomąją žinutę į kiekvieną sąrašo telefoną ir praneša, ką kiekvienas atsakė.

## Taisyklės

- **Vienu metu vienas kanalas.** Įjungus šį, išjungiami **Home Assistant telefono pranešimai**,
  o įjungus juos, išjungiamas šis. Puslapis pasako, kuris aktyvus.
- **Kiekvienas sąrašo telefonas gauna kiekvieną žinutę**, kol prie jo nepaspausite **Pašalinti**. Sumanymas toks:
  du ar trys namų ūkio telefonai.
- **Telefonas, išvalęs naršyklės duomenis ar ištrynęs piktogramą**, iš sąrašo pašalinamas pats, kai pirmą
  kartą žinutė jo nepasiekia, o sąrašas pasako kodėl. Vėl įjunkite iš to telefono.
- **Leisti kompiuterių naršykles** leidžia juos gauti ir kompiuterio Chrome, Edge ar Firefox, be jokio diegimo žingsnio. Pagal numatymą išjungta; kol išjungta, sąraše jau esantys kompiuteriai praleidžiami. Nuo **v2.7.1** jungiklis įsigalioja vos jį įjungus — įjunkite jį, tada spauskite **Įjungti šiam kompiuteriui** — o naršyklė, kuri blokuoja tiesioginius pranešimus (pavyzdžiui, Brave), tai pasako ir nurodo, ką pakeisti, užuot tyliai neveikusi.
- **Adresas telefonams.** Išorinė nuoroda arba **Mano paties https adresas**, jei prieš Toolkit naudojate savo https
  (atvirkštinį tarpinį serverį su tikru sertifikatu). Paprastas http adresas atmetamas —
  telefonas jį irgi atmestų.

## Trikčių šalinimas

- **Mygtukas lieka pilkas.** Perskaitykite ❌ eilutę virš jo: ji įvardija tą vieną dalyką, kurį reikia sutvarkyti.
- **„Šiai svetainei pranešimai užblokuoti“.** Kartą atsakėte „Neleisti“. Leiskite juos telefono naršyklės
  nustatymuose Toolkit adresui ir grįžkite.
- **Telefonas nustojo gauti žinutes.** Pažiūrėkite į jo eilutę: nepristatyta žinutė ten rodo
  priežastį. Jei eilutės nebėra, telefonas atsisakė prenumeratos — vėl įjunkite iš
  to telefono.
- **iPhone nieko nerodo.** Įsitikinkite, kad Toolkit atvėrėte per pradžios ekrano piktogramą ir kad
  piktograma buvo pridėta per https išorinę nuorodą (piktograma, pridėta per http namų adresą, tiesioginių
  pranešimų gauti negali).
