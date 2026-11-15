🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt) · [🇨🇳 简体中文](FAQ-zh) · [🇵🇱 Polski](FAQ-pl) · [🇭🇷 Hrvatski](FAQ-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](FAQ-nb) · [🇲🇾 Bahasa Melayu](FAQ-ms) · [🇮🇳 தமிழ்](FAQ-ta)

# Pogosta vprašanja

## Osnove

**Kaj je to?**
Brezplačna spremljevalna nadzorna plošča za Lymow One. Zaženete jo na svojem računalniku; prijavi se
z vašim računom Lymow in upravlja vašo pravo kosilnico — poleg tega doda načrtovalnik, koledar zgodovine
košenj, zemljevid svežine, toplotne karte RTK in radijske povezave ter samodejna varnostna varovala.

**Ali ga je izdelal Lymow?**
Ne. To je neodvisen skupnostni projekt — **ni povezan z Lymow, Lymow ga ne odobrava in ne podpira**.
Podpore Lymow ne sprašujte o njem.

**Ali kaj stane?**
Ne. Je brezplačen in odprtokoden (GNU AGPL v3).

**Ali nadomešča uradno aplikacijo?**
Ne — dopolnjuje jo. Nekatere stvari, na primer posodobitve vdelane programske opreme, se še vedno izvajajo v uradni aplikaciji. Urejanje
zemljevida deluje v obeh: od v2.11.0 **[zavihek Daljinsko](Remote-Tab-sl)** v Toolkitu preimenuje, briše, združuje in deli
območja, z **✏️ Uredi zemljevid** pa z vožnjo kosilnice ustvarja območja, prepovedana območja in kanale.

**Ali to razveljavi mojo garancijo?**
S kosilnico komunicira na enak način kot uradna aplikacija, z vašim lastnim računom. Vendar ste
sami odgovorni za upoštevanje garancijskih pogojev in lokalnih zakonov. Glejte
**[Varnost in izjava o omejitvi odgovornosti](Safety-and-Disclaimer-sl)**.

---

### Ali lahko Toolkit uporabljam v svojem jeziku?

Da. Nastavitve → **Jezik** ponuja 24 jezikov, enak izbirnik pa ima tudi zaslon za prijavo.
Izbira se shrani na strežniku, zato ji sledi vsaka naprava, ki odpre Toolkit. Strani wikija,
ki obstajajo v vašem jeziku, so povezane z gumbom 📚 v vašem jeziku; strani, ki še niso prevedene,
se odprejo v angleščini. Glejte [Nastavitve](Settings-Tab-sl#-jezik-).

## Delovanje

**Ali mora moj računalnik ostati vklopljen?**
**Da, za vse, kar je samodejno.** Načrtovanje, varnostna varovala, toplotne karte in beleženje
zgodovine tečejo z vašega računalnika. **Zavihka brskalnika ni treba imeti odprtega** — program
pa mora teči.

**Na kateri napravi ga je najbolje poganjati?**
Na nečem, kar je vedno vklopljeno in tiho: Raspberry Pi, NAS ali Home Assistant. Tudi namizni
računalnik deluje brez težav, če ga ne pošiljate v stanje spanja.

**Ali mora biti v istem omrežju kot kosilnica?**
**Ne** — vse teče prek oblaka. **Edina** izjema je brezplačna pot kamere prek Wi-Fi. Če ga
namestite drugje, kamera vedno uporablja **4G/mobilne podatke**. Glejte
**[Zavihek Daljinsko](Remote-Tab-sl)**.

**Ali ga lahko poganjam na dveh računalnikih hkrati?**
Pravzaprav ne — oblak Lymow dovoli **eno povezavo na račun**, zato se dve namestitvi (ali ena
namestitev in uradna aplikacija) izmenično izrivata iz povezave. Izberite eno.

**Ali deluje z več kosilnicami?**
Da. Kosilnico izberite v glavi. Zemljevid vsake kosilnice je strogo ločen, tako da ukaz
nikoli ne more doseči napačne.

**Katere regije so podprte?**
ZDA vzhod (Ohio) — Amerike, Evropa (Irska), Azija in Pacifik (Sydney), Azija in Pacifik (Hongkong) in Azija in Pacifik (Singapur) — izberite tisto, ki ji pripada vaš račun Lymow.

---

## Varnost in upravljanje

**Ali lahko kosi, ko me ni doma?**
Da — prav za to je načrtovanje. Vendar preberite
**[Varnost in izjava o omejitvi odgovornosti](Safety-and-Disclaimer-sl)**: robot z vrtečimi se rezili brez nadzora je
vaša odločitev in vaša odgovornost.

**Kaj se zgodi, če mi med košnjo izpade internet?**
Kosilnica kosi naprej — je avtonomna. Ustavi se *nadzor* Toolkita: varovala je ne morejo
začasno ustaviti in vi je ne vidite. Ko se povezava vrne, se Toolkit znova poveže in
prevzame zgodovino.

**Ali se bodo rezila vrtela, če kamera med daljinskim upravljanjem izpade?**
Ne. Ročno vrtenje rezil v zavihku Daljinsko je dovoljeno samo, **dokler prihaja slika kamere
v živo**, kar uveljavlja Toolkit sam. Če izgubite video, se rezila ustavijo. Na običajno
avtonomno košnjo to ne vpliva.

**Ali lahko ustavi kosilnico, če se GPS poslabša?**
Da — to je **varovalo natančnosti RTK**, z ločenim **varovalom povezave** za primer, ko se
prekine radijska povezava z bazno postajo. Glejte
**[Varnostna varovala](Safety-Guards-and-Auto-Recovery-sl)**.

---

## Funkcije

**Zakaj je hitrost rezil prikazana kot Eko/Standardno/Moč/Turbo namesto v rpm?**
Ker kosilnica dejansko sprejema prav to — štiri stopnje. Starejše različice so ponujale število
vrtljajev, ki ga je kosilnica omejila na največjo vrednost, kar je pomenilo, da je rezilo **ves čas
teklo na Turbo**. Prikaz imen je pošten. *Izmerjeni* vrtljaji so v diagnostiki
**[Napredni podatki](Advanced-Data-Tab-sl)**.

**Ali lahko med košnjo spremenim hitrost košnje?**
Da, od v2.13: med potekom košnje **Nastavitve kosilnice** prikažejo ploščo **Samo ta košnja** — višino reza,
hitrost košnje in hitrost rezil za trenutno košnjo, ne da bi se dotaknili shranjenih nastavitev območij. Če uveljavite, medtem ko
kosilnica kosi, se ta ustavi, izvede spremembo in nadaljuje; plošča pove, ali jo je kosilnica sprejela.

**Zakaj piše »natančnost« in ne »točnost«?**
Ker sta to različni stvari, število, ki ga sporoča kosilnica, pa je prva. **Natančnost**
pove, kako zanesljivo kosilnica verjame, da pozna svoj položaj — podatek ±0,02 m. **Točnost** pove,
kako blizu je ta položaj mestu, kjer naprava v resnici je. Lahko ste izjemno natančni in
popolnoma v zmoti: samozavestna določitev položaja, ki je tri čevlje (približno 0,9 m) mimo, je natančna
in netočna. Toolkit vidi le kosilničino lastno oceno natančnosti, zato jo tako tudi imenuje.

**Ali lahko varovala v različnih delih vrta nastavim različno?**
Da — obe, po območjih in po kanalih. Meje natančnosti so lahko na odprtem bolj ohlapne, ob cesti
pa strožje; varovalu povezave lahko naročite, naj prezre šibke povezave ali naj sploh ne ustavi
košnje, na potrjeni mrtvi točki LoRa, kjer kosilnica s pomočjo kamere dobro sledi poti. Kjer se območja
prekrivajo, zmaga najstrožja nastavitev. Glejte **[Toplotne karte RTK in povezave](RTK-and-Link-Heat-Maps-sl)**.

**Moja polnilna postaja je v garaži in kosilnica noče oditi. Kaj naj nastavim?**
Od v2.14.11 jo varovalo natančnosti že samo pusti pri miru na kanalu do postaje in med vožnjo od postaje
do prvega dobrega fiksa. Če se še vedno ustavlja, povečajte **Preskoči blizu postaje** — na voljo je za varovalo natančnosti
in za varovalo povezave, do 15 m. Znotraj tega polmera varovala mirujejo, kar je pravilno: Lymow za lastno parkiranje na postaji
in odhod z nje uporablja kamero, ne satelitske določitve položaja.

**Okno z nastavitvami sem odprl(a) samo za ogled, zdaj pa so se moje nastavitve spremenile.**
Uporabite **Prekliči** namesto Končano — vsako okno z nastavitvami ga ima in vse vrne natanko
tako, kot ste našli, vključno z barvami zemljevida in stikali prekrivnih plasti. (Ta okna spremembe
uveljavljajo sproti, da se predogled zemljevida posodablja med vlečenjem, zato Prekliči sploh obstaja.)

**Zakaj območje v Svežini ostane rdeče, čeprav sem ga pokosil(a)?**
Svežina upošteva samo območja, za katera je **dokončana** košnja dejansko sporočila, da jih je pokosila.
Nikoli ne ugiba. Prekinjena košnja ne šteje.

**Zakaj je satelitska slika zamaknjena glede na moja območja?**
Satelitski posnetki so na splošno zamaknjeni za nekaj čevljev (okoli meter). Z **🔓 Odkleni posnetke**
povlecite *sliko* na mesto — **vaša območja se nikoli ne premaknejo**. Poravnava je ena nastavitev na
lokacijo in ponudnika posnetkov, skupna vsem kosilnicam tam, vsem brskalnikom in mini zemljevidom kamere.
Z dvema ali več baznima postajama RTK dobi vsaka svojo: **Nastavitve → Več RTK → Poravnaj posnetke** *(v2.8.0)*.

**Ali lahko v enem zagonu pokosim območja z dveh različnih zemljevidov?**
Da — **Uporabi več zemljevidov**. Oba zemljevida morata imeti isto polnilno postajo in isto bazno
postajo RTK. Uradna aplikacija tega sploh ne zmore.

**Ali lahko območje preimenujem brez Bluetootha?**
Da, prek oblaka, Toolkit pa zemljevid prebere nazaj in potrdi, da je bilo uveljavljeno. Novo ime
se prikaže tudi v uradni aplikaciji. Od v2.11.0 **[zavihek Daljinsko](Remote-Tab-sl)** območja tudi briše, združuje in deli,
**✏️ Uredi zemljevid** pa ustvarja nova območja, prepovedana območja in kanale ter na novo riše meje z vožnjo
kosilnice ob sliki v živo — vse brez Bluetootha.

**Ali podpira košnjo samo oboda ali samo notranjosti?**
Vrstni red košnje ponuja **Najprej notranjost**, **Najprej obod** in **Samo notranjost**. Glejte
**[Nastavitve košnje](Cutting-Settings-Explained-sl)**.

**Ali lahko izvozim svoje podatke?**
Da — dnevniki RTK se izvozijo v CSV/TXT, Dnevnik dogodkov ima **📋 Kopiraj** in **⬇️ Prenesi (.txt)**, **Nastavitve → Varnostno
kopiranje in obnovitev → Prenesi nastavitve** pa v eno datoteko shrani vse nastavitve ter pokošeno barvo, zapis svežine in toplotne zemljevide.
Varnostne kopije zemljevida so obnovitvene točke, shranjene v vašem računu Lymow (**Nastavitve → Zemljevidi**).

---

### Zakaj moja kamera Wi-Fi vedno preklopi na 4G?

Skoraj vedno zaradi **nastavitev multicasta v vašem usmerjevalniku**. Slika Wi-Fi gre neposredno
med vašim telefonom/računalnikom in kosilnico, napravi pa se najdeta s pomočjo multicasta — če ga
usmerjevalnik blokira, se nikoli ne srečata in kamera preklopi na 4G (ki gre namesto tega prek oblaka).

Vklopite **obe** nastavitvi: **usmerjanje multicasta** (običajno LAN → IPTV) in **IGMP Snooping**
(običajno Wireless → Professional). Izklop IGMP Snooping pokvari kamero Wi-Fi.

Da je to vzrok, ugotovite, ko **odpove tudi kamera Wi-Fi v uradni aplikaciji Lymow** — potrebuje
isto. Podrobnosti in preverjen primer: **[Odpravljanje težav](Troubleshooting-sl)**.

Od v2.1.8 Toolkit najprej poskusi z lastnim posrednikom (»WiFi prek Toolkita«: Toolkit pridobi sliko kamere
prek vašega domačega omrežja in vam jo posreduje naprej), zato usmerjevalnik, ki blokira multicast, običajno
še vedno dobi sliko prek WiFi — 4G je le zadnja možnost.

## Zasebnost in varnost

**Kam gredo moji podatki za prijavo?**
V oblak Lymow, enako kot pri uradni aplikaciji. Shranjeni so na **vašem** računalniku. Nihče
drug jih ne prejme.

**Ali se moji podatki kam pošiljajo?**
Nobene analitike tretjih oseb, nobene telemetrije projektu. Vaš zemljevid, zgodovina in nastavitve
ostanejo v podatkovni mapi Toolkita na vašem računalniku.

**Ali je oddaljena povezava varna?**
Vašo nadzorno ploščo izpostavi internetu, zaščiti pa jo geslo nadzorne plošče. Uporabite močno,
edinstveno geslo ali pa ostanite pri dostopu prek LAN/VPN. Privzeto je vklopljena; izklopite **Dostop od zunaj** (v vrstici na vrhu
nadzorne plošče) in povezava se zapre, ne le skrije. Glejte
**[Oddaljeni dostop](Remote-Access-and-Phone-sl)**.

**Zakaj je Windows Defender označil .exe?**
Lažno pozitiven zadetek pri nepodpisanem namestitvenem programu. `.exe` ni več objavljen — **`.msi`** je namestitveni program za Windows,
in Defender ga pusti pri miru. Podrobnosti v **[Namestitev na Windows](Install-Windows-sl)**.

---

## Posodobitve in podpora

**Kako posodobim?**
Znova prenesite [najnovejšo izdajo](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)
in jo namestite čez obstoječo. Vaši podatki se ohranijo. Glejte **[Posodabljanje](Updating-sl)**.

**Kako izvem, kaj se je spremenilo?**
**[Zgodovina izdaj](Release-History)** — napisana v preprostem jeziku.

**Kje dobim pomoč?**
[Skupina na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) za vprašanja,
[prijave težav](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose) za napake in
[zasebno varnostno obvestilo](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)
za varnostne težave. Glejte **[Prijava napak in varnostnih težav](Reporting-Bugs-and-Security-sl)**.

**Ali lahko prispevam ali predlagam funkcijo?**
Da — odprite
[predlog funkcije](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
Povratne informacije iz prakse o **obnovitvi po napakah** so še posebej dragocene: katera koda napake
in kaj se je zgodilo.
