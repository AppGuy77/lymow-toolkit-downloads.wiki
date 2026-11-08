🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt) · [🇨🇳 简体中文](Remote-Access-and-Phone-zh) · [🇵🇱 Polski](Remote-Access-and-Phone-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Remote-Access-and-Phone-sl) · [🇳🇴 Norsk bokmål](Remote-Access-and-Phone-nb) · [🇲🇾 Bahasa Melayu](Remote-Access-and-Phone-ms) · [🇮🇳 தமிழ்](Remote-Access-and-Phone-ta)

# Udaljeni pristup i vaš telefon

Dvije različite stvari koje se često miješaju:

1. **Na vlastitoj Wi-Fi mreži** — Toolkitu pristupate na `http://<computer-IP>:8787`. Radi odmah,
   ništa ne napušta vašu mrežu.
2. **Izvan doma** — besplatna sigurna veza koja radi s bilo kojeg mjesta, **bez stvaranja računa,
   bez podešavanja usmjerivača i bez prosljeđivanja priključaka**.

## Na kućnoj Wi-Fi mreži

Pronađite adresu računala na kojem radi Toolkit:

| OS | Kako |
|---|---|
| Windows | `ipconfig` u PowerShellu → **IPv4 Address** |
| macOS | izbornik Apple → Postavke sustava (System Settings) → Wi-Fi → Detalji (Details) |
| Linux | `hostname -I` ili `ip addr` |
| Home Assistant | IP adresa vašeg Home Assistant stroja |

Zatim na telefonu (ista Wi-Fi mreža): `http://<that-IP>:8787`.

Ako se ne može povezati, gotovo je uvijek kriv **vatrozid** na računalu domaćinu — pogledajte
**[Rješavanje problema](Troubleshooting-hr)**.

## Izvan doma — trajna veza

U **[Postavke](Settings-Tab-hr)** → Pristup s telefona i obavijesti Toolkit vam daje vezu koja
radi s bilo kojeg mjesta preko interneta.

- **Trajna.** Adresa **ostaje ista** nakon ponovnog pokretanja kosilice ili Toolkita. (U
  starijim verzijama adresa se mijenjala pri svakom ponovnom pokretanju, zbog čega su spremljeni QR kodovi prestajali
  raditi. To je ispravljeno.)
- **Provjerena prije prikaza.** Toolkit provjerava povezuje li se veza stvarno prije nego što
  prikaže QR kod — tako nikad ne skenirate mrtvu vezu.
- **Bez računa, bez promjena na usmjerivaču.** Vaše računalo se spaja *prema van*; nijedan priključak nije proslijeđen.
- **I dalje iza lozinke nadzorne ploče.** Veza ne uklanja autentifikaciju.

## Isključivanje pristupa izvan doma

Neki ljudi radije žele da je Toolkit dostupan **samo** iz njihove vlastite mreže — na primjer ako
već koristite VPN za pristup kući. Za to postoji prekidač, odmah pokraj gumba **QR** u
traci na vrhu nadzorne ploče, s oznakom **Pristup izvan doma**. Prema zadanim postavkama je **uključen**.

**Što „isključeno” zapravo radi.** Ne skriva samo vezu — **gasi tunel za pristup
izvan doma**. Adresa `mower-xxxx.lymowtk.cc` prestaje raditi za sve, uključujući vas, i ništa
vaše nije dostupno s interneta. QR kod za telefon tada daje vašu kućnu adresu
(`http://your-ip:8787`) i ništa drugo.

**VPN i dalje radi.** S isključenim prekidačem Toolkitu i dalje možete pristupiti preko VPN-a jer VPN
stavlja vaš telefon u vašu kućnu mrežu — kućna adresa jednostavno radi, bez dodatnog podešavanja.

**Ne možete ga isključiti dok ste izvan doma.** Ako nadzornu ploču gledate *preko* veze izvan
doma, prekidač je zasivljen, pa ne možete slučajno prekinuti vlastitu vezu. Učinite to od
kuće ili preko VPN-a.

**Ponovno uključivanje radi s bilo kojeg mjesta** — veza izvan doma sama se vraća u roku od nekoliko sekundi.

**Što znači oznaka pokraj prekidača.** ✅ veza izvan doma radi. ⌛ **Pokretanje** — povezuje se. Crveni
❌ dolazi s kratkim razlogom: **Relej je odbio ključ — ponovna registracija** sam se ispravlja u roku od otprilike 30
sekundi. **Adresu koristi drugi Toolkit na ovom računu** znači da se drugi Toolkit prijavljen u isti
Lymow račun — na primjer dodatak za Home Assistant i računalo — javio na vašoj adresi; samo jedan je
može držati u jednom trenutku, a ovaj ponovno provjerava svakih 30 sekundi i preuzima je kad drugi nestane. **Preuzimanje
adrese natrag od stare kopije ovog Toolkita** znači da je tunel koji je ostavila prethodna verzija na
ovom računalu još držao adresu i da je nova verzija ponovno preuzima, što traje nekoliko sekundi. **Relej
je odbio ovu adresu — ponovna registracija** znači da iza adrese nema nikoga i da relej još
ne poznaje ključ ovog Toolkita za nju; ponovno se registrira sam. **Relej nedostupan** znači da ovo računalo trenutno ne može
doći do poslužitelja releja. **Servis ne radi** znači da je
pristup izvan doma isključen ili da njegov pomoćni program ne radi na ovom računalu.

**Pamti se.** Postavka preživljava ponovna pokretanja Toolkita, računala i ažuriranja. Ako je isključite, ostaje
isključena dok je ponovno ne uključite.

## Dodajte ga na početni zaslon telefona

1. Otvorite Toolkit na telefonu — skenirajte **QR kod** u Postavkama ili upišite adresu.
2. Upotrijebite **Dodaj na početni zaslon** u pregledniku:
   - **iPhone/iPad (Safari):** gumb Dijeli → *Dodaj na početni zaslon*
   - **Android (Chrome):** izbornik ⋮ → *Dodaj na početni zaslon* / *Instaliraj aplikaciju*
3. Sada se ponaša kao ikona aplikacije — preko cijelog zaslona, bez okvira preglednika.

Skenirajte QR kod jednom i spremite ga. Nastavit će raditi.

## 🔒 Sigurnost — pročitajte ovaj dio

Veza izvan doma čini vašu nadzornu ploču dostupnom **s interneta**. I dalje je
zaštićena lozinkom nadzorne ploče, ali ta je lozinka sada jedino što stoji između
interneta i stroja s noževima.

- **Koristite jaku, jedinstvenu lozinku nadzorne ploče.** Ne onu koju koristite bilo gdje drugdje.
- **Samo LAN ili VPN je sigurnije.** Ako vam pristup izvan doma zapravo nikad ne treba, nemojte
  uključivati udaljenu vezu. Ako vam odgovara VPN prema kućnoj mreži, to je
  najsigurnija mogućnost od svih.
- **Isključite je kad vam ne treba.** Upotrijebite prekidač **Pristup izvan doma** pokraj gumba
  QR (pogledajte [gore](#isključivanje-pristupa-izvan-doma)) — isključivanje potpuno gasi tunel,
  a preko VPN-a i dalje možete pristupiti.
- **Pogrešne lozinke su ograničene.** Pet neuspjelih prijava zaključava taj uređaj na 15
  minuta. Zaključavanje je po uređaju, pa netko tko pogađa lozinku na vašoj vezi izvan doma ne može zaključati *vas*.
- **Svatko s vezom i vašom lozinkom može upravljati vašom kosilicom.** Postupajte u skladu s time.

Nema zajedničkog računa ni usluge treće strane koja drži vaše Lymow podatke za prijavu — veza
samo tunelira do *vašeg* Toolkita — ali izloženost je stvarna, pa neka lozinka bude dobra.

### Što će vaš vatrozid vidjeti

Pristup izvan doma je **jedna odlazna SSH veza** s računala na kojem radi Toolkit prema
**`relay.lymowtk.cc`, priključak 2222** — obrnuti tunel koji ostaje otvoren dok je prekidač uključen. Na vašoj
strani ništa ne čeka dolazne veze i na usmjerivaču se ne otvara nijedan priključak. Sigurnosni
proizvodi poput Firewalle mogu je prikazati kao trajnu SSH klijentsku vezu; to je Toolkit.
Naziv koji vatrozid ispiše pokraj nje vlastita je adresa poslužitelja releja.

Toolkit **provjerava identitet releja** pri svakom povezivanju. Prikvačuje SSH ključ domaćina releja —
koji objavljuje broker Toolkita i koji se isporučuje i unutar Toolkita — i odbija se povezati ako se
ključ ikad razlikuje, pa se ništa ne može umetnuti između vašeg Toolkita i releja. Otisak releja,
ako ga želite sami provjeriti:

```
SHA256:PSTo1ssm3beH/0Q4asoFhqU9pafA2Na16D3YlzUsDTg  (ED25519)
ssh-keyscan -p 2222 -t ed25519 relay.lymowtk.cc | ssh-keygen -lf -
```

Nepodudaranje se prikazuje kao ❌ **Identitet releja se ne podudara — povezivanje se odbija** pokraj prekidača Pristup izvan doma.
Toolkit svake minute ponovno provjerava objavljeni ključ i sam se ponovno povezuje kad se opet podudaraju.

### Isključivanje

Udaljenu vezu isključite u **[Postavke](Settings-Tab-hr)**. Na Linuxu i macOS-u također možete potpuno preskočiti
instalaciju pomoćnog programa tijekom instalacije:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

Na pristup preko LAN-a to ni u jednom slučaju ne utječe.

## Treba li mi ovo za raspored?

**Ne.** Rasporedi se pokreću s računala na kojem radi Toolkit, bez obzira vidite li
nadzornu ploču. Udaljeni pristup služi isključivo *vama* da je gledate i pritišćete gumbe s drugih mjesta.

## Rješavanje problema

**QR kod ili veza se ne pojavljuje.**
Pojavljuje se kad se prijavite u svoj Lymow račun, i to tek nakon što Toolkit
provjeri da se veza povezuje. Dajte mu trenutak nakon pokretanja.

Ako zaslon telefona i dalje prikazuje samo vašu **adresu kućne WiFi mreže** (`http://192.168.x.x:8787`),
pročitajte što piše ispod nje — od **v1.46.3** kaže vam preuzima li se pomoćni program za pristup izvan doma
još uvijek ili zašto se pristup izvan doma ne može pokrenuti.

Taj je pomoćni program uključen na Windowsu, Dockeru i Home Assistantu, a na **Linuxu i
macOS-u** se preuzima. Ako to preuzimanje nije završilo kad ste instalirali, pristup izvan doma nikad se nije mogao pokrenuti —
u verzijama prije v1.46.3 bez ikakve poruke. **Ažurirajte na v1.46.3 ili noviju**: Toolkit
sam instalira pomoćni program pri pokretanju i svaki put kad ponovno uključite pristup izvan doma. Ništa ne treba
instalirati ručno.

Za izravnu provjeru, na računalu s Toolkitom:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` znači da je pomoćni program u redu i da je problem negdje drugdje; `missing`, `broken` ili `failed` znači da je problem
u samom pomoćnom programu. Instalacijski program također zapisuje što je napravio u `vendor/cloudflared/install.log`
unutar mape Toolkita.

**Radilo je, a sad ne radi.**
Provjerite radi li Toolkit još i ima li stroj internet. Ako vam je internetska veza
pala, veza se sama ponovno uspostavlja kad se internet vrati.

**Radije je uopće ne bih koristio.**
Pogledajte „Isključivanje” iznad — pristup preko LAN-a i dalje dobro radi.

Više u **[Rješavanje problema](Troubleshooting-hr)**.
