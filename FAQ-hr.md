🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt) · [🇨🇳 简体中文](FAQ-zh) · [🇵🇱 Polski](FAQ-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](FAQ-sl) · [🇳🇴 Norsk bokmål](FAQ-nb) · [🇲🇾 Bahasa Melayu](FAQ-ms) · [🇮🇳 தமிழ்](FAQ-ta)

# Česta pitanja

## Osnove

**Što je ovo?**
Besplatna popratna nadzorna ploča za Lymow One. Pokrećete je na vlastitom računalu; prijavljuje se
vašim Lymow računom i upravlja vašom stvarnom kosilicom — a uz to dodaje planer, kalendar povijesti
košnje, kartu svježine, RTK i toplinske karte radio veze te automatske sigurnosne zaštite.

**Izrađuje li ga Lymow?**
Ne. To je neovisan projekt zajednice — **nije povezan s Lymowom, Lymow ga ne odobrava niti
podržava**. Ne pitajte Lymow podršku o njemu.

**Košta li išta?**
Ne. Besplatan je i otvorenog koda (GNU AGPL v3).

**Zamjenjuje li službenu aplikaciju?**
Ne — nadopunjuje je. Neke se stvari, poput ažuriranja firmvera, i dalje rade u službenoj aplikaciji. Uređivanje
karte radi u obje: od v2.11.0 **[kartica Daljinski](Remote-Tab-hr)** Toolkita preimenuje, briše, spaja i dijeli
zone te pomoću **✏️ Uredi kartu** stvara zone, zabranjena područja i kanale vožnjom kosilice.

**Hoću li izgubiti jamstvo?**
Komunicira s vašom kosilicom na isti način kao službena aplikacija, putem vašeg vlastitog računa. No vi ste
odgovorni za poštivanje uvjeta jamstva i lokalnih zakona. Pogledajte
**[Sigurnost i odricanje od odgovornosti](Safety-and-Disclaimer-hr)**.

---

### Mogu li koristiti Toolkit na svojem jeziku?

Da. Postavke → **Jezik** nudi 24 jezika, a zaslon za prijavu ima isti izbornik.
Izbor se sprema na poslužitelju, pa ga slijedi svaki uređaj koji otvori Toolkit. Wiki stranice
koje postoje na vašem jeziku povezane su s gumba 📚 na vašem jeziku; stranice koje još nisu prevedene
otvaraju se na engleskom. Pogledajte [Postavke](Settings-Tab-hr#-jezik-).

## Pokretanje

**Mora li moje računalo ostati uključeno?**
**Da, za sve što je automatsko.** Raspored, sigurnosne zaštite, toplinske karte i bilježenje
povijesti rade s vašeg računala. **Kartica preglednika ne mora biti otvorena** — ali
program mora biti pokrenut.

**Na kojem je stroju najbolje pokretati ga?**
Na nečemu što je stalno uključeno i tiho: Raspberry Pi, NAS ili Home Assistant. Stolno računalo
sasvim je u redu ako ga ne uspavljujete.

**Mora li biti na istoj mreži kao kosilica?**
**Ne** — sve ide preko oblaka. **Jedina** iznimka je besplatni put kamere preko Wi-Fi mreže.
Instalirate li ga negdje drugdje, kamera uvijek koristi **4G/mobilne podatke**. Pogledajte
**[Kartica Daljinski](Remote-Tab-hr)**.

**Mogu li ga pokretati na dva računala istodobno?**
Ne baš — Lymow oblak dopušta **jednu vezu po računu**, pa će se dvije instance (ili jedna
instanca i službena aplikacija) naizmjence izbacivati s mreže. Odaberite jednu.

**Radi li s više kosilica?**
Da. Odaberite kosilicu u zaglavlju. Karta svake kosilice strogo je odvojena, pa naredba nikad
ne može pogoditi pogrešnu.

**Koje su regije podržane?**
Istok SAD-a (Ohio) — Amerike, Europa (Irska), Azija i Pacifik (Sydney), Azija i Pacifik (Hong Kong) i Azija i Pacifik (Singapur) — odaberite onu kojoj pripada vaš Lymow račun.

---

## Sigurnost i upravljanje

**Može li kositi dok nisam kod kuće?**
Da — za to služi raspored. No pročitajte
**[Sigurnost i odricanje od odgovornosti](Safety-and-Disclaimer-hr)**: robot s nožima koji radi bez nadzora
vaša je odluka i vaša odgovornost.

**Što se događa ako mi internet nestane usred košnje?**
Kosilica nastavlja kositi — ona je autonomna. Ono što prestaje jest *nadzor* Toolkita: zaštite
je ne mogu pauzirati, a vi je ne vidite. Kad se veza vrati, Toolkit se ponovno povezuje i
preuzima povijest.

**Hoće li se noževi vrtjeti ako kamera prekine tijekom daljinskog upravljanja?**
Ne. Ručna vrtnja noževa na kartici Daljinski dopuštena je samo **dok stiže slika uživo s kamere**,
a to provodi sam Toolkit. Izgubite li video, noževi se zaustavljaju. Na uobičajenu
autonomnu košnju to ne utječe.

**Može li zaustaviti kosilicu ako GPS postane loš?**
Da — to je **zaštita RTK preciznosti**, uz zasebnu **zaštitu veze** za slučaj kad radio
veza s baznom stanicom padne. Pogledajte
**[Sigurnosne zaštite](Safety-Guards-and-Auto-Recovery-hr)**.

---

## Značajke

**Zašto je brzina noževa prikazana kao Eko/Standardno/Snažno/Turbo umjesto u okretajima (rpm)?**
Zato što kosilica stvarno prihvaća upravo to — četiri razine. Ranije verzije nudile su broj okretaja
koji je kosilica ograničavala na najveći, što znači da je nož cijelo vrijeme radio na **Turbo**.
Prikaz naziva je pošten. *Izmjereni* okretaji nalaze se u dijagnostici
**[Napredni podaci](Advanced-Data-Tab-hr)**.

**Mogu li promijeniti brzinu košnje tijekom košnje?**
Da, od v2.13: dok košnja traje, **Postavke kosilice** prikazuju ploču **Samo ova košnja** — visinu košnje,
brzinu košnje i brzinu noževa za trenutnu košnju, bez diranja vaših spremljenih postavki zona. Primijenite li dok
kosilica kosi, ona se pauzira, provede promjenu i nastavi; ploča kaže je li kosilica promjenu prihvatila.

**Zašto piše „preciznost”, a ne „točnost”?**
Zato što su to različite stvari, a broj koji kosilica javlja je ono prvo. **Preciznost**
je koliko čvrsto kosilica vjeruje da zna svoj položaj — vrijednost ±0,02 m. **Točnost** je koliko
je taj položaj zaista blizu mjestu gdje se stroj stvarno nalazi. Možete biti iznimno precizni i
potpuno u krivu: siguran fiks koji odstupa tri stope (oko 0,9 m) precizan je, ali netočan. Toolkit
vidi samo kosiličinu vlastitu procjenu preciznosti, pa je tako i naziva.

**Mogu li zaštite postaviti različito u različitim dijelovima dvorišta?**
Da — obje, po zoni i po kanalu. Ograničenja preciznosti mogu biti blaža na otvorenom, a
stroža uz cestu; zaštiti veze može se reći da zanemaruje slabe veze ili da uopće ne pauzira u
potvrđenoj LoRa mrtvoj zoni u kojoj kosilica dobro prati put pomoću kamere. Gdje se zone preklapaju,
pobjeđuje najstroža postavka. Pogledajte **[RTK i toplinske karte veze](RTK-and-Link-Heat-Maps-hr)**.

**Moja je stanica u garaži i kosilica ne želi izaći. Što da postavim?**
Od v2.14.11 zaštita preciznosti već je sama ostavlja na miru na kanalu do stanice i pri izlasku sa stanice
sve do prvog dobrog fiksa. Ako se i dalje zaustavlja, povećajte **Preskoči blizu stanice** — dostupno i za zaštitu preciznosti
i za zaštitu veze, do 15 m. Unutar tog polumjera zaštite miruju, što je ispravno: Lymowovo vlastito pristajanje i
odlazak koriste kameru, a ne satelitski fiks.

**Otvorio sam prozor postavki samo da pogledam, a sad su mi se postavke promijenile.**
Upotrijebite **Odustani** umjesto Gotovo — svaki prozor postavki ima taj gumb, i on vraća sve točno
onako kako ste zatekli, uključujući boje karte i prekidače slojeva. (Ti prozori primjenjuju promjene odmah
kako bi se pregled karte ažurirao dok povlačite, zbog čega Odustani i postoji.)

**Zašto zona ostaje crvena u Svježini iako sam je pokosio?**
Svježina priznaje samo zone za koje je **dovršena** košnja stvarno javila da su pokošene. Nikad
ne nagađa. Prekinuta košnja se ne računa.

**Zašto je satelitska snimka pomaknuta u odnosu na moje zone?**
Satelitske snimke obično odstupaju nekoliko stopa. Upotrijebite **🔓 Otključaj snimke** da *fotografiju* povučete
na mjesto — **vaše se zone nikad ne pomiču**. Poravnanje je jedna postavka po lokaciji i pružatelju
snimaka, zajednička svim kosilicama na tom mjestu, svim preglednicima i mini-kartama kamere. S dvije ili više RTK
baza svaka baza dobiva vlastito: **Postavke → Više RTK baza → Poravnaj snimke** *(v2.8.0)*.

**Mogu li u jednoj košnji kositi zone s dvije različite karte?**
Da — **Koristi više karata**. Obje karte moraju dijeliti istu stanicu i RTK bazu. Službena aplikacija
to uopće ne može.

**Mogu li preimenovati zonu bez Bluetootha?**
Da, preko oblaka, a Toolkit ponovno očitava kartu kako bi potvrdio da je promjena primijenjena. Novi naziv
vidi se i u službenoj aplikaciji. Od v2.11.0 **[kartica Daljinski](Remote-Tab-hr)** također briše, spaja i dijeli
zone, a **✏️ Uredi kartu** stvara nove zone, zabranjena područja i kanale te ponovno iscrtava granice vožnjom
kosilice uz sliku uživo — sve bez Bluetootha.

**Podržava li košnju samo perimetra ili samo unutrašnjosti?**
Redoslijed košnje nudi **Prvo unutrašnjost**, **Prvo perimetar** i **Samo unutrašnjost**. Pogledajte
**[Objašnjenje postavki košnje](Cutting-Settings-Explained-hr)**.

**Mogu li izvesti svoje podatke?**
Da — RTK zapisnici izvoze se u CSV/TXT, Zapisnik događaja ima **📋 Kopiraj** i **⬇️ Preuzmi (.txt)**, a **Postavke → Sigurnosna
kopija i vraćanje → Preuzmi postavke** sprema sve postavke te iscrtanu pokošenu površinu, zapis svježine i toplinske karte u jednu
datoteku. Sigurnosne kopije karte točke su vraćanja koje se čuvaju na vašem Lymow računu (**Postavke → Karte**).

---

### Zašto se moja Wi-Fi kamera uvijek prebacuje na 4G?

Gotovo uvijek zbog **multicast postavki vašeg usmjerivača**. Wi-Fi slika ide izravno s vašeg
telefona/računala do kosilice, a njih dvoje pronalaze se putem multicasta — pa ako ga usmjerivač blokira,
nikad se ne pronađu i kamera se vraća na 4G (koji umjesto toga ide preko oblaka).

Uključite **obje** ove postavke: **multicast routing** (obično LAN → IPTV) i **IGMP Snooping**
(obično Wireless → Professional). Isključivanje IGMP Snoopinga kvari Wi-Fi kameru.

Da je to uzrok, prepoznat ćete kad **ni Wi-Fi kamera službene Lymow aplikacije ne radi** — ona
treba istu stvar. Pojedinosti i provjereno ispravan primjer: **[Rješavanje problema](Troubleshooting-hr)**.

Od v2.1.8 Toolkit najprije pokušava vlastiti relej („WiFi kroz Toolkit”: Toolkit dohvaća kameru
preko vaše kućne mreže i prosljeđuje je vama), pa usmjerivač koji blokira multicast obično ipak dobije
WiFi sliku — 4G je tek posljednje rješenje.

## Privatnost i sigurnost

**Kamo idu moji podaci za prijavu?**
U Lymow oblak, isto kao kod službene aplikacije. Spremljeni su na **vašem** stroju. Nitko
drugi ih ne prima.

**Šalju li se moji podaci ikamo?**
Nema analitike trećih strana ni telemetrije prema projektu. Vaša karta, povijest i postavke ostaju u
mapi s podacima Toolkita na vašem računalu.

**Je li udaljena veza sigurna?**
Izlaže vašu nadzornu ploču internetu, zaštićenu lozinkom nadzorne ploče. Koristite jaku,
jedinstvenu lozinku ili ostanite na pristupu preko LAN-a/VPN-a. Zadano je uključena; isključite **Pristup izvan doma** (na traci pri vrhu
nadzorne ploče) i veza se gasi, a ne samo skriva. Pogledajte
**[Udaljeni pristup](Remote-Access-and-Phone-hr)**.

**Zašto je Windows Defender označio .exe?**
Lažno pozitivan rezultat za nepotpisani instalacijski program. `.exe` se više ne objavljuje — **`.msi`** je instalacijski program za Windows,
a Defender ga ne dira. Pojedinosti u **[Instalacija na Windows](Install-Windows-hr)**.

---

## Ažuriranja i podrška

**Kako ažurirati?**
Ponovno preuzmite [najnovije izdanje](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)
i instalirajte preko postojećeg. Vaši se podaci zadržavaju. Pogledajte **[Ažuriranje](Updating-hr)**.

**Kako znati što se promijenilo?**
**[Povijest izdanja](Release-History)** — napisano jednostavnim jezikom.

**Gdje mogu dobiti pomoć?**
[Facebook grupa](https://www.facebook.com/share/g/1Jc7YfPStf/) za pitanja,
[prijave problema](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose) za pogreške i
[privatno sigurnosno upozorenje](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)
za sigurnosne probleme. Pogledajte **[Prijava pogrešaka i sigurnost](Reporting-Bugs-and-Security-hr)**.

**Mogu li doprinijeti ili zatražiti značajku?**
Da — otvorite
[zahtjev za značajkom](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
Povratne informacije iz stvarne upotrebe o **oporavku od kvarova** posebno su vrijedne: koji kod pogreške i što
se dogodilo.
