🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Potisna obvestila 🔔

Obvestila na zaklenjenem zaslonu telefona — **Košnja se je začela**, **Območje končano: Sprednja trata**, **Vračanje na postajo na polnjenje — preostanek opravila**,
**Napaka: …** — **brez nameščanja aplikacije in brez Home Assistanta**. Gredo prek lastnega brskalnika
vašega telefona, kar je brezplačno. *(v2.7.0)*

Toolkit vsako sporočilo pošlje storitvi potisnih obvestil, vgrajeni v vaš telefon (za Android jo upravlja Google,
za iPhone Apple, za Firefox Mozilla), šifrirano tako, da ga lahko prebere samo vaš telefon. Pri nikomer ni
računa in vmes ni nobene naše storitve tretje osebe.

## Vklop — s telefona

Odprite **Nastavitve → Dostop s telefona in obvestila** *na telefonu* in se pomaknite do **Potisna obvestila**. Stran preveri štiri stvari in za vsako pokaže ✅ ali
❌ s tem, kaj storiti:

1. **Varen naslov (https).** Brskalniki dovolijo potisna obvestila samo na strani https, zato Toolkit odprite prek
   njegove **povezave od zunaj** (naslov `mower-xxxx.lymowtk.cc` — glejte **[Oddaljeni dostop in vaš telefon](Remote-Access-and-Phone-sl)**),
   ne prek domačega naslova `http://192.168…`. VPN tega ne spremeni: še vedno pristanete na http.
2. **Odprt iz ikone na začetnem zaslonu.** Telefoni morajo Toolkit zagnati iz njegove ikone.
   - **Android:** tapnite **Namesti na ta telefon** — en tap, telefon vpraša za namestitev.
   - **iPhone:** Apple nima gumba za namestitev. Tapnite **Pokaži mi, kako dodam ikono** za dva tapa
     (Deli ⬆️ → **Dodaj na začetni zaslon**), nato Toolkit odprite z nove ikone. Stikalo se
     odklene samo.
3. **Ta brskalnik podpira potisna obvestila.** iPhone potrebuje iOS 16.4 ali novejši.
4. **Ne znotraj Home Assistanta.** Iz dodatka namesto tega odprite povezavo od zunaj.

Stran pokaže samo tisto, kar ustreza napravi, na kateri ste: telefon vidi svojo kartico za vklop in
seznam telefonov; računalnik vidi **QR za nastavitev telefona**, naslov in svojo kartico **Ta računalnik**.

Ko so vse štiri ✅, tapnite **Vklopi za ta telefon**. Telefon enkrat vpraša, ali sme Toolkit
prikazovati obvestila; odgovorite Dovoli. Ta telefon se zdaj pojavi pod **Telefoni, ki prejemajo obvestila**, in
kanal se vklopi.

## Kaj dobite in kje to izberete

**Enaka kratka sporočila** kot kanal Home Assistant, z istega seznama: **Katera
obvestila → Izberite…** odpre vsa sporočila, vsako s svojim stikalom za vklop/izklop in gumbom **Preizkus**. **Pošlji
preizkus** na strani pošlje en preizkus vsakemu telefonu na seznamu in sporoči, kaj je odgovoril vsak.

**Nabor** *(v2.8.5)*: **Košnja se je začela** (z območji, ki jih kosi), **Območje končano** (z imenom območja),
**eno sporočilo na pot do postaje**, ko je znan njen izid — *Vračanje na postajo na polnjenje — preostanek opravila* (premor
za polnjenje; »sama ne bo nadaljevala«, ko sama ne bo šla znova ven), *— opravilo končano*, *— opravilo preklicano* ali
*— opravilo končano pri N %* — **Nadaljevanje opravila**, napake in opozorila, potrebno ročno ukrepanje in **Povsem napolnjena**.
**Opravilo končano** samo, ko je opravilo res končano (lastni napredek kosilnice je dosegel konec); sicer **Opravilo
končano pri N % — nedokončano**. Lymowova lastna sporočila za iste dogodke se ne ponavljajo. **Začasno ustavljeno**, **Ustavljena na
vrtu**, **Napaka počiščena**, **Toolkit posodobljen** in **Večkratna košnja** so bili v v2.8.5 enkrat izklopljeni — katero koli znova
vklopite v **Katera obvestila**.

## Lymowova lastna sporočila *(v2.8.1)*

Sporočila, ki jih dobi uradna aplikacija Lymow — **košnja se je začela**, **dež**, **napake polnjenja** in druga — prav tako
prispejo sem, po kanalu, ki je vklopljen, z imenom kosilnice v naslovu in z Lymowovimi besedami. Vsak dogodek je
**eno** obvestilo: ko Lymow pošlje sporočilo o nečem, se lastno sporočilo Toolkita za isti dogodek
ne pošlje še dodatno. Ločenega stikala ni — obvestila so vklopljena ali izklopljena.

Zato Toolkit **raven obvestil** vaše kosilnice drži na **Vse** (Nastavitve → Dostop s telefona in
obvestila → **Lastna obvestila Lymowa**). To je ista nastavitev kot v uradni aplikaciji, zato obe vedno kažeta
enako vrednost, in tam je zaklenjena, ker Toolkit ta sporočila uporablja tudi za to, da se zbudi in ukrepa (glejte
**[Napredni podatki](Advanced-Data-Tab-sl)** → Promet v oblaku). Kaj pride do vašega telefona, še vedno izberete v **Katera
obvestila**.

## Pravila

- **En kanal naenkrat.** Vklop tega izklopi **obvestila Home Assistanta na telefon**,
  njihov vklop pa izklopi tega. Stran pove, kateri je aktiven.
- **Vsak telefon na seznamu dobi vsako sporočilo**, dokler pri njem ne pritisnete **Odstrani**. Dva ali trije
  telefoni v gospodinjstvu so mišljeni tako.
- **Telefon, ki počisti podatke brskalnika ali izbriše ikono**, se s seznama odstrani sam, ko
  ga sporočilo prvič ne more doseči, seznam pa pove, zakaj. Znova ga vklopite s tega telefona.
- **Tudi računalniki.** Chrome, Edge ali Firefox na osebnem računalniku jih lahko prejema brez koraka namestitve: na tem računalniku pritisnite
  **Vklopi za ta računalnik**. Od **v2.8.1** za namizne brskalnike ni ločenega stikala.
  Brskalnik, ki blokira potisna obvestila (npr. Brave), to pove skupaj s tem, kaj spremeniti, namesto da bi
  tiho odpovedal.
- **Naslov za telefone.** Povezava od zunaj ali **Moj lastni naslov https**, če pred Toolkitom uporabljate svoj https
  (obratni posrednik s pravim certifikatom). Navaden naslov http je zavrnjen —
  telefon bi ga zavrnil tudi sam.

## Odpravljanje težav

- **Gumb ostane siv.** Preberite vrstico ❌ nad njim: navede edino stvar, ki jo je treba popraviti.
- **»Obvestila za to spletno mesto so v nastavitvah brskalnika blokirana — dovolite jih, nato poskusite znova«.** Nekoč ste odgovorili Ne dovoli. Dovolite jih v
  nastavitvah brskalnika na telefonu za naslov Toolkita, nato se vrnite.
- **Telefon ne prejema več sporočil.** Poglejte njegovo vrstico: sporočilo, ki ga ni bilo mogoče dostaviti, tam pokaže
  razlog. Če je storitev potisnih obvestil zavrnila naročnino telefona (Apple pravi
  *VapidPkHashMismatch*), jo telefon obnovi sam, ko naslednjič odprete Toolkit z njegove
  ikone *(v2.8.1)*. Če vrstice ni več, je telefon opustil svojo naročnino — znova ga vklopite s tega
  telefona.
- **iPhone ne pokaže ničesar.** Prepričajte se, da ste Toolkit odprli z ikone na začetnem zaslonu in da je bila
  ikona dodana prek povezave od zunaj https (ikona, dodana prek domačega naslova http, ne more prejemati
  potisnih obvestil).
