🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt) · [🇨🇳 简体中文](Remote-Access-and-Phone-zh) · [🇵🇱 Polski](Remote-Access-and-Phone-pl) · [🇭🇷 Hrvatski](Remote-Access-and-Phone-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Remote-Access-and-Phone-nb) · [🇲🇾 Bahasa Melayu](Remote-Access-and-Phone-ms) · [🇮🇳 தமிழ்](Remote-Access-and-Phone-ta)

# Oddaljeni dostop in vaš telefon

Dve različni stvari, ki ju ljudje pogosto zamenjujejo:

1. **V vašem lastnem omrežju Wi-Fi** — Toolkit dosežete na `http://<computer-IP>:8787`. Deluje
   takoj, nič ne zapusti vašega omrežja.
2. **Zdoma** — brezplačna varna povezava, ki deluje od koder koli, **brez ustvarjanja
   računa, brez nastavljanja usmerjevalnika in brez posredovanja vrat**.

## V domačem omrežju Wi-Fi

Poiščite naslov računalnika, na katerem teče Toolkit:

| OS | Kako |
|---|---|
| Windows | `ipconfig` v PowerShellu → **IPv4 Address** (Naslov IPv4) |
| macOS | meni Apple → Sistemske nastavitve → Wi-Fi → Podrobnosti |
| Linux | `hostname -I` ali `ip addr` |
| Home Assistant | IP vašega računalnika s Home Assistantom |

Nato na telefonu (v istem omrežju Wi-Fi): `http://<that-IP>:8787`.

Če se ne poveže, je skoraj vedno kriv **požarni zid** na gostitelju — glejte
**[Odpravljanje težav](Troubleshooting-sl)**.

## Zdoma — trajna povezava

V razdelku **[Nastavitve](Settings-Tab-sl)** → Dostop s telefona in obvestila vam Toolkit da povezavo,
ki deluje od koder koli prek interneta.

- **Trajna.** Naslov **ostane enak** po ponovnem zagonu kosilnice ali Toolkita. (V
  starejših različicah se je naslov spremenil ob vsakem ponovnem zagonu, zato so shranjene kode QR
  prenehale delovati. To je odpravljeno.)
- **Preverjena, preden je prikazana.** Toolkit preveri, ali se povezava dejansko poveže, preden
  prikaže kodo QR — tako nikoli ne skenirate mrtve povezave.
- **Brez računa, brez sprememb usmerjevalnika.** Vaš računalnik se povezuje *navzven*; nobena vrata niso posredovana.
- **Še vedno za geslom nadzorne plošče.** Povezava ne odpravi preverjanja pristnosti.

## Izklop dostopa od zunaj

Nekateri bi raje, da je Toolkit dosegljiv **samo** iz njihovega lastnega omrežja — na primer, če
domov že dostopate prek VPN. Za to obstaja stikalo, tik ob gumbu **QR** v vrstici na vrhu
nadzorne plošče, z oznako **Dostop od zunaj**. Privzeto je **vklopljeno**.

**Kaj »izklopljeno« dejansko naredi.** Povezave ne le skrije — tunel za dostop od zunaj
**zaustavi**. Naslov `mower-xxxx.lymowtk.cc` preneha delovati za vse, tudi za vas, in nič vašega
ni dosegljivo z interneta. Koda QR za telefon nato poda vaš domači naslov
(`http://your-ip:8787`) in nič drugega.

**VPN še vedno deluje.** Ko je stikalo izklopljeno, lahko Toolkit še vedno dosežete prek VPN, ker VPN
postavi vaš telefon v domače omrežje — domači naslov preprosto deluje, brez dodatnih nastavitev.

**Ko ste zdoma, ga ne morete izklopiti.** Če nadzorno ploščo gledate *prek* povezave od
zunaj, je stikalo zatemnjeno, tako da si ne morete po nesreči prekiniti lastne povezave. To storite
od doma ali prek VPN.

**Ponovni vklop deluje od koder koli** — povezava od zunaj se sama vrne v nekaj sekundah.

**Kaj pomeni oznaka ob stikalu.** ✅ povezava od zunaj deluje. ⌛ **Zagon** — povezuje se. Rdeči
❌ pride s kratkim razlogom: **Posrednik je zavrnil ključ — ponovna registracija** se popravi sam v približno 30
sekundah. **Naslov uporablja drug Toolkit na tem računu** pomeni, da je drug Toolkit, prijavljen v isti
račun Lymow — na primer dodatek za Home Assistant in računalnik — odgovoril na vašem naslovu; naslov lahko hkrati drži
samo eden, ta pa vsakih 30 sekund znova preveri in ga prevzame, ko drugi izgine. **Prevzemanje
naslova od stare kopije tega Toolkita** pomeni, da je tunel, ki ga je na tem računalniku pustila prejšnja različica,
še držal naslov in ga nova različica znova prevzema, kar traja nekaj sekund. **Posrednik
je zavrnil ta naslov — ponovna registracija** pomeni, da za naslovom ni nikogar in posrednik še ne
pozna ključa tega Toolkita zanj; ponovno se registrira sam. **Posrednik nedosegljiv** pomeni, da ta računalnik
trenutno ne more doseči strežnika posrednika. **Storitev ne teče** pomeni, da je
dostop od zunaj izklopljen ali da njegov pomočnik na tem računalniku ne teče.

**Nastavitev se zapomni.** Preživi ponovne zagone Toolkita in računalnika ter posodobitve. Če jo izklopite,
ostane izklopljena, dokler je znova ne vklopite.

## Dodajte ga na začetni zaslon telefona

1. Odprite Toolkit na telefonu — skenirajte **kodo QR** v Nastavitvah ali vtipkajte naslov.
2. Uporabite možnost brskalnika **Dodaj na začetni zaslon**:
   - **iPhone/iPad (Safari):** gumb Deli → *Dodaj na začetni zaslon*
   - **Android (Chrome):** meni ⋮ → *Dodaj na začetni zaslon* / *Namesti aplikacijo*
3. Zdaj se obnaša kot ikona aplikacije — na celotnem zaslonu, brez vmesnika brskalnika.

Kodo QR skenirajte enkrat in povezavo shranite. Delovala bo naprej.

## 🔒 Varnost — preberite ta del

Povezava od zunaj naredi vašo nadzorno ploščo dosegljivo **z interneta**. Še vedno jo
ščiti geslo nadzorne plošče, vendar je to geslo zdaj edino, kar stoji med
internetom in napravo z rezili.

- **Uporabite močno, edinstveno geslo nadzorne plošče.** Ne takšnega, ki ga uporabljate še kje drugje.
- **Samo LAN ali VPN je varneje.** Če dostopa od zunaj v resnici nikoli ne potrebujete, oddaljene
  povezave ne vklapljajte. Če vam ustreza VPN v domače omrežje, je to najvarnejša
  možnost od vseh.
- **Izklopite jo, ko je ne potrebujete.** Uporabite stikalo **Dostop od zunaj** ob gumbu
  QR (glejte [zgoraj](#izklop-dostopa-od-zunaj)) — izklop tunel popolnoma zaustavi,
  prek VPN pa še vedno pridete noter.
- **Napačna gesla so omejena.** Pet neuspelih prijav to napravo zaklene za 15
  minut. Zaklep velja za vsako napravo posebej, zato nekdo, ki ugiba na vaši povezavi od zunaj, ne more zakleniti *vas*.
- **Kdor koli ima povezavo in vaše geslo, lahko upravlja vašo kosilnico.** Ravnajte temu primerno.

Ni skupnega računa in nobena storitev tretje osebe ne hrani vaših podatkov za prijavo v Lymow —
povezava le tunelira do *vašega* Toolkita — vendar je izpostavljenost resnična, zato naj bo geslo dobro.

### Kaj bo videl vaš požarni zid

Dostop od zunaj je **ena odhodna povezava SSH** z računalnika, na katerem teče Toolkit, do
**`relay.lymowtk.cc`, vrata 2222** — obratni tunel, ki ostane odprt, dokler je stikalo vklopljeno. Na
vaši strani nič ne posluša dohodnih povezav in na usmerjevalniku niso odprta nobena vrata. Varnostni
izdelki, kot je Firewalla, jo lahko navedejo kot trajno povezavo odjemalca SSH; to je Toolkit.
Ime, ki ga požarni zid izpiše ob njej, je lastni naslov strežnika posrednika.

Toolkit ob vsaki povezavi **preveri identiteto posrednika**. Pripne gostiteljski ključ SSH posrednika —
objavlja ga strežnik broker Toolkita, priložen pa je tudi v samem Toolkitu — in zavrne povezavo, če
se ključ kdaj razlikuje, tako da se nič ne more postaviti med vaš Toolkit in posrednik. Prstni odtis
posrednika, če ga želite preveriti sami:

```
SHA256:PSTo1ssm3beH/0Q4asoFhqU9pafA2Na16D3YlzUsDTg  (ED25519)
ssh-keyscan -p 2222 -t ed25519 relay.lymowtk.cc | ssh-keygen -lf -
```

Neujemanje se prikaže kot ❌ **Neujemanje identitete posrednika — povezava zavrnjena** ob stikalu Dostop od zunaj.
Toolkit vsako minuto znova preveri objavljeni ključ in se sam znova poveže, ko se spet ujemata.

### Izklop

Oddaljeno povezavo izklopite v razdelku **[Nastavitve](Settings-Tab-sl)**. V sistemih Linux in macOS lahko
namestitev pomočnika ob namestitvi tudi povsem preskočite:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

Na dostop prek LAN to v nobenem primeru ne vpliva.

## Ali to potrebujem za načrtovanje?

**Ne.** Urniki se sprožijo z računalnika, na katerem teče Toolkit, ne glede na to, ali
nadzorno ploščo vidite ali ne. Oddaljeni dostop je zgolj za to, da jo *vi* gledate in pritiskate gumbe od drugod.

## Odpravljanje težav

**Koda QR ali povezava se ne prikaže.**
Prikaže se, ko ste prijavljeni v svoj račun Lymow, in šele potem, ko je Toolkit
preveril, da se povezava poveže. Po zagonu počakajte trenutek.

Če zaslon za telefon še naprej prikazuje samo vaš **naslov za domači WiFi** (`http://192.168.x.x:8787`),
preberite, kar piše pod njim — od **v1.46.3** vam pove, ali se pomočnik za dostop od zunaj
še prenaša ali zakaj se dostop od zunaj ne more zagnati.

Ta pomočnik je priložen v sistemih Windows, Docker in Home Assistant, v sistemih **Linux in
macOS** pa se prenese. Če se ta prenos ob namestitvi ni dokončal, se dostop od zunaj nikoli ni mogel zagnati —
v različicah pred v1.46.3 sploh brez sporočila. **Posodobite na v1.46.3 ali novejšo**: Toolkit
pomočnika namesti sam ob zagonu in vsakič, ko dostop od zunaj znova vklopite. Ničesar ni treba
nameščati ročno.

Za neposredno preverjanje na računalniku s Toolkitom:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` pomeni, da je pomočnik v redu in je težava drugje; `missing`, `broken` ali `failed` pomeni težavo
s samim pomočnikom. Namestitveni program to, kar je naredil, zapiše tudi v `vendor/cloudflared/install.log`
v mapi vašega Toolkita.

**Delovalo je, zdaj pa ne deluje več.**
Preverite, ali Toolkit še teče in ali ima računalnik internet. Če je internetna povezava
izpadla, se povezava sama znova vzpostavi, ko se internet vrne.

**Raje je sploh ne bi uporabljal(a).**
Glejte »Izklop« zgoraj — dostop prek LAN še vedno deluje brez težav.

Več v razdelku **[Odpravljanje težav](Troubleshooting-sl)**.
