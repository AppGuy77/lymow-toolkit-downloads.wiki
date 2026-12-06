🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Način flote

Način flote upravlja **dve ali več kosilnic kot eno**. Zaradi njega obstaja v2. Vse tukaj potrebuje stikalo 🚜 v
glavi, ki se pojavi samo, kadar ima vaš račun Lymow več kot eno kosilnico.

## Stikalo

🚜 v glavi. **Vklopljeno:** vse kosilnice na izbrani lokaciji so prikazane na enem zemljevidu, kontrolniki košnje pa delujejo na
floto. **Izklopljeno:** Toolkit za eno kosilnico natanko kot prej, z izbirnikom kosilnice v glavi. Izbira se
zapomni na strežniku, zato preživi ponovne zagone, druge brskalnike in posodobitve.

## Lokacije

**Nastavitve → Lokacije.** Ustvarite poimenovana mesta (»Doma«, »Najem«) in vsako kosilnico dodelite enemu. Izbirnik
kosilnice v glavi v načinu flote postane **izbirnik lokacije**: zemljevid, kamere, izbirniki flote in vsak izbirnik
kosilnice pokažejo samo kosilnice te lokacije. »Vse lokacije« pokaže vse kosilnice. Kosilnica, ki je niste dodelili, je
prikazana samo pod »Vse lokacije«.

**Nastavitve → Časovni pas → Časovni pasovi lokacij:** vsaka lokacija ima lahko svoj pas. Po njem tečejo načrtovane košnje, nočna
luč in urniki uradne aplikacije kosilnic na tem mestu. Lokacijo pustite na »Časovni pas Toolkita«,
da uporablja zgornji pas; brez kakršnih koli lokacij ta en pas velja za vse kosilnice.

## Zemljevid flote

Območja vseh kosilnic na enem zemljevidu, obris vsake kosilnice v **svoji barvi**, poleg tega njen položaj v živo med košnjo ali
njena postaja, ko miruje. Zemljevid se ob odprtju poveča tako, da zajame lokacijo. Prikazi, ki jih vklopite — pokošena površina,
svežina, toplotna karta natančnosti, toplotna karta povezave — se narišejo za vse kosilnice. Pokošena površina in svežina izhajata iz
lastne zgodovine v oblaku vsake kosilnice, zato vsaka namestitev pokaže enako sliko.

**Barve kosilnic:** pika ob imenu kosilnice v povzetku je izbirnik barve. Barva, ki jo že uporablja druga kosilnica,
je zavrnjena. Barva se shrani na strežniku in uporablja na zemljevidu, v legendi, koledarju in mreži
kamer.

**Oznaka stanja** nad zemljevidom prešteje floto: »1 Košnja · 1 Polnjenje · 0 Začasno ustavljeno«, poleg tega Čakanje, Vračanje na postajo,
Napaka ali Daljinsko, ko je kosilnica v tem stanju.

## Kontrolniki košnje v načinu flote

Plavajoča vrstica ostane. Spremeni se, kam gre ukaz:

- **Začni košnjo:** gumb Začni košnjo je vedno v vrstici, tudi ko druga kosilnica kosi ali je začasno ustavljena, tako da
  lahko kosilnice pošiljate ven eno za drugo. Območja izberite na zemljevidu flote — od katere koli kosilnice — in vsako območje se pošlje
  kosilnici, ki ji pripada. Nič izbranega = izberete, katere kosilnice pokosijo vsa svoja območja. V obeh primerih izbirnik ponudi
  samo kosilnice, ki lahko začnejo takoj — kosilnica, ki že kosi, se vrača na postajo ali hrani
  nedokončano košnjo za nadaljevanje, ni navedena.
- **Kdo kosi kaj** *(v2.15.0)*: ko so izbrana območja na zemljevidu več kosilnic, Začni košnjo odpre **Začni košnjo — kdo
  kosi kaj**: ena vrstica za vsak del trate s kosilnico, ki ga pokosi (njena lastna kosilnica, ko je prosta; zasedene kosilnice
  ni mogoče izbrati), in **Nato**, neobvezni **drugi prehod** z drugo kosilnico na istem terenu — na primer najprej Lymow One,
  nato Lymow One Plus. Drugi prehod se začne v trenutku, ko prva kosilnica sporoči, da je to območje dokončano; počaka,
  dokler je ta kosilnica zasedena ali v svojih urah »ne moti«, in se opusti, z vrstico v dnevniku dogodkov, če se prva
  košnja konča pred koncem območja ali po enem dnevu.
- **Premor, Nadaljuj, Na postajo, Prekliči opravilo, Počisti napako:** odpre se izbirnik, ki navede **samo kosilnice, za katere dejanje
  ta trenutek velja** — kosilnice, ki kosijo, za Premor, začasno ustavljene za Nadaljuj, tiste z napako za Počisti napako. Tapnite za izbiro,
  potrdite. Začasno ustavljena kosilnica vedno dobi gumb **Nadaljuj**, na vsaki strani, tudi ko druga kosilnica kosi.
- Kosilnici, ki se polni z **nedokončano košnjo**, je ponujeno **Nadaljuj**, nikoli Začni košnjo (Začni bi zavrgel
  preostanek košnje). Na postajo je skrit, ko se kosilnica vrača na postajo, polni ali je napolnjena.
- **Večkratna košnja** v načinu flote: izberite območja, nastavite prehode, Začni — vsaka kosilnica izvede svojo večkratno košnjo s svojimi
  območji.

Vsak ukaz, ki ga pošlje flota, se zabeleži v dnevnik dogodkov te kosilnice: »🧹 Počisti napako poslano — sprožil izbirnik flote«.

## Zavihki po kosilnicah

V načinu flote zavihki **Daljinsko**, **Napredni podatki** in **Nastavitve** dobijo na vrhu izbirnik **Kosilnica**, ki navede
kosilnice na izbrani lokaciji. Izberite kosilnico in vse na zavihku se znova naloži zanjo: Daljinsko znova poveže njeno
povezavo in kamero, Napredni podatki znova naložijo vse dnevnike in plošče, Nastavitve znova naložijo svoje razdelke za posamezno kosilnico (Opozorila in
napake, Polnjenje in nadaljevanje, Možnosti košnje, Zemljevidi). Sprememba lokacije v glavi na novo napolni izbirnike in vsak zavihek premakne
na kosilnico na tej lokaciji.

## Koledar

Koledar našteje območja vseh kosilnic. Izberite območja katere koli kosilnice — vsaka kosilnica izvaja svoja — ali načrtujte »vsa
območja« za vse kosilnice na lokaciji. Urnik se shrani za vsako kosilnico posebej (po ena kopija, med seboj povezane), zato
Omogoči / onemogoči, ▶ Zdaj, Preskoči in Izbriši delujejo na kopiji vsake kosilnice. Tudi izbire več zemljevidov so združene po kosilnicah.

## Kamere

- **Izbirnik kamere:** kamera na zemljevidu ima spustni seznam kosilnic — usmerite jo na katero koli kosilnico.
- **Mreža kamer:** 📷 na zemljevidu v načinu flote odpre kamere vseh kosilnic hkrati. Tapnite sliko, da vidite samo
  to kamero na celem zaslonu (drugi prenosi se ustavijo); ⊞ Mreža vrne mrežo in jih znova zažene. Vsaka ploščica ima svojo
  povezavo **Samodejno / WiFi / 4G** (ena nastavitev na kosilnico, skupna z zavihkom Daljinsko in kamero v Pregledu, shranjena na strežniku), rdeč **✕** za opustitev prenosa, stikalo **Pusti vklopljeno** (ta
  kamera ostane v živo, ko je stran v ozadju; druge se ustavijo in znova zaženejo, ko se vrnete), gumb
  luči, oznako telemetrije in lastne gumbe opravil kosilnice.
- **Zdoma** (povezava od zunaj, Nabu Casa) vsaka ploščica takoj uporabi posrednika Toolkita, namesto da bi poskušala
  neposredno povezavo, ki ne more skozi tunel (v2.1.8) — slike prispejo v nekaj sekundah, ne po pol minute.
- **Telefoni:** mreža ima pokončno en stolpec, ležeče pa dva; za ostale podrsajte. Celozaslonski prikaz je
  **samo ležeč**: tapnite ⛶ pokončno in slika je prikazana ležeče, dokler telefona ne obrnete; obrnite ga nazaj
  pokončno in celozaslonski prikaz se konča.
- Prenosi prek 4G porabljajo lastni podatkovni paket kosilnice. Na strani Toolkita ni omejitve — vsaka ploščica odloča sama.

## Shranjevanje in pošiljanje nastavitev košnje

V načinu flote gre **Shrani** brez izbire v **vsa območja vseh kosilnic na zemljevidu**; z izbranimi območji
vpraša **Izbrana območja** ali **Vsa območja**, nastavitve vsakega območja pa gredo kosilnici, ki ji pripada *(v2.10.3)*.
**Nastavitve → Pošlji drugim kosilnicam** pošlje nastavitve košnje, prikazane v Pregledu, v vsa območja kosilnic, ki jih izberete
(na začetku so izbrane vse kosilnice), z enim gumbom, **Pošlji v vsa območja**. Zapis vsake kosilnice se prebere nazaj in
potrdi v njenem dnevniku dogodkov. **Začni košnjo** brez izbire še vedno najprej vpraša, katere kosilnice, tako da lahko pokosite vsa območja
samo ene.

## Opozorila in napake (po kosilnicah)

**Samodejno nadaljevanje po zaustavitvi** zdaj deluje samostojno. Napaka ustavi kosilnico, Toolkit počaka vaš zamik, počisti
napako in pošlje Nadaljuj, največkrat, kolikor določa **Poskusi**. Na seznamu napak napako **izklopite**
(kosilnica nato počaka na vas) ali ji določite lastno število poskusov. **Omogoči samodejni varnostni premor** določa samo,
ali Toolkit sam ustavi kosilnico, ko se med košnjo pojavi napaka ali upor. Vsaka napaka se zabeleži z
imenom, ne glede na stikala, skupaj s tem, kaj je Toolkit naredil glede nje.
