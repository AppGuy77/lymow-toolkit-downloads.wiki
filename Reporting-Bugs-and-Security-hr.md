🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt) · [🇨🇳 简体中文](Reporting-Bugs-and-Security-zh) · [🇵🇱 Polski](Reporting-Bugs-and-Security-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Reporting-Bugs-and-Security-sl) · [🇳🇴 Norsk bokmål](Reporting-Bugs-and-Security-nb) · [🇲🇾 Bahasa Melayu](Reporting-Bugs-and-Security-ms) · [🇮🇳 தமிழ்](Reporting-Bugs-and-Security-ta)

# Prijava pogrešaka i sigurnosnih problema

## 🐞 Pronašli ste pogrešku ili želite novu značajku?

**[Otvorite prijavu (issue)](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose)** —
postoji obrazac koji vas vodi kroz postupak.

### Što prijavu čini stvarno rješivom

1. **Vaša inačica** — prikazana u zaglavlju nadzorne ploče.
2. **Vaša platforma** — Windows `.msi`, macOS, Linux, Docker ili dodatak za Home Assistant.
3. **Što ste očekivali** nasuprot **onome što se dogodilo** i otprilike kada.
4. **Zapisnik događaja.** Idite na **[Napredni podaci](Advanced-Data-Tab-hr)** → Zapisnik događaja → **⬇️ Preuzmi (.txt)**,
   tako da obuhvaća vrijeme kad je nešto pošlo po zlu. To je daleko najkorisnije što možete priložiti.
5. Za probleme s RTK-om, vezom ili „otišla je izvan mreže“: **izvoz RTK zapisnika** (CSV ili TXT) i
   **zapisnik prekida** iz ⚙️ toplinske karte veze — pogledajte
   **[RTK i toplinske karte veze](RTK-and-Link-Heat-Maps-hr)**.

### ⚠️ Prije nego što išta javno zalijepite

> **Nikad ne uključujte:**
> - **e-poštu ili lozinku svog Lymow računa**
> - **neobrađene podatke karte ili GPS-a** — vaša karta je **granica vašeg posjeda**, a koordinate
>   točno otkrivaju gdje živite
> - snimke zaslona na kojima se vidi vaša adresa, ulica ili prepoznatljivo okruženje
>
> Obrazac za prijavu ima potvrdni okvir za privatnost kao podsjetnik. Zamutite ili obrežite snimke zaslona karte i
> lokacije opisujte relativno („krajnji kut iza šupe“), a ne koordinatama.

Ako održavatelju za dijagnozu zatrebaju podaci na razini koordinata, zatražit će ih
privatno.

---

## 🔒 Pronašli ste sigurnosnu ranjivost?

**Prijavite je privatno. Nikad u javnoj prijavi (issue).**

👉 **[Prijavite ranjivost](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)**

Time se otvara **privatno sigurnosno upozorenje (security advisory)** vidljivo samo održavatelju. Potpuni uvjeti nalaze se u
**[Sigurnosnoj politici](https://github.com/AppGuy77/lymow-toolkit-downloads/blob/main/SECURITY.md)**
repozitorija, koja obuhvaća:

- **Podržane inačice** — najnovije izdanje
- **Potvrda primitka u roku od 7 dana** kao cilj
- **Koordinirano otkrivanje** — vrijeme za popravak prije nego što pojedinosti postanu javne
- **Sigurna luka (safe harbor)** za istraživanje u dobroj vjeri
- **Opseg** — što se računa, a što ne
- **Smjernice za operatere** — kako sigurno pokretati Toolkit

**Molimo vas da funkcionalne exploite ne objavljujete javno.** Ovaj softver upravlja strojem s noževima u
dvorištima ljudi; javni exploit dovodi stvarne korisnike u opasnost prije nego što popravak stigne do njih.

---

## 💬 Imate samo pitanje?

**[Facebook grupa](https://www.facebook.com/share/g/1Jc7YfPStf/)** pravo je mjesto —
oko 5.400 vlasnika Lymowa, a netko je obično već naišao na vaš problem. Najprije pogledajte
**[Rješavanje problema](Troubleshooting-hr)** i **[Česta pitanja](FAQ-hr)**; ondje je pokrivena većina toga.

---

## 🙏 Povratne informacije koje su posebno dobrodošle

**Oporavak od kvarova treba podatke iz stvarnog svijeta.** U praksi postoji daleko više kodova pogrešaka nego što
ih ijedan travnjak proizvede. Ako vaša kosilica javi kod, a Toolkit ga obradi — dobro ili loše —
javite nam:

- **koji kod** (Zapisnik događaja navodi ga razumljivim jezikom)
- **što je Toolkit učinio** — oporavio se, vrtio se u krug, odustao?
- **što ste očekivali**

Upravo takve povratne informacije poboljšavaju **[sigurnosne zaštite](Safety-Guards-and-Auto-Recovery-hr)** za
sve.

---

## U čemu ovaj projekt ne može pomoći

- **Kvarovi hardvera, jamstvo i popravci** → obratite se tvrtki Lymow. Ovo je neovisan projekt zajednice
  i nema nikakve veze s njom.
- **Problemi s mapiranjem u službenoj aplikaciji Lymow** → obratite se tvrtki Lymow. Uređivanja karte napravljena s
  **[kartice Daljinski](Remote-Tab-hr)** Toolkita (preimenovanje, brisanje, spajanje i dijeljenje zona te ✏️ Uredi kartu, v2.11.0) vlastita su
  funkcija Toolkita — probleme s njima prijavite ovdje.
- **Pogreške u firmveru** → Toolkit izvješćuje ono što kosilica kaže; ne može promijeniti ponašanje
  firmvera.
