🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt) · [🇨🇳 简体中文](Reporting-Bugs-and-Security-zh) · [🇵🇱 Polski](Reporting-Bugs-and-Security-pl) · [🇭🇷 Hrvatski](Reporting-Bugs-and-Security-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Reporting-Bugs-and-Security-nb) · [🇲🇾 Bahasa Melayu](Reporting-Bugs-and-Security-ms) · [🇮🇳 தமிழ்](Reporting-Bugs-and-Security-ta)

# Prijava napak in varnostnih težav

## 🐞 Ste našli napako ali si želite novo funkcijo?

**[Odprite zahtevek (issue)](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose)** —
obrazec vas vodi skozi postopek.

### Kaj naredi poročilo res popravljivo

1. **Vaša različica** — prikazana v glavi nadzorne plošče.
2. **Vaša platforma** — Windows `.msi`, macOS, Linux, Docker ali dodatek Home Assistant.
3. **Kaj ste pričakovali** in **kaj se je zgodilo** ter približno kdaj.
4. **Dnevnik dogodkov.** Pojdite v **[Napredni podatki](Advanced-Data-Tab-sl)** → Dnevnik dogodkov → **⬇️ Prenesi (.txt)**,
   tako da zajema čas, ko je šlo kaj narobe. To je daleč najkoristnejša stvar, ki jo lahko priložite.
5. Pri težavah z RTK, povezavo ali »kosilnica je šla brez povezave«: **izvoz dnevnika RTK** (CSV ali TXT) in
   **dnevnik izpadov** iz ⚙️ pri Toplotni karti povezave — glejte
   **[Toplotne karte RTK in povezave](RTK-and-Link-Heat-Maps-sl)**.

### ⚠️ Preden kar koli prilepite javno

> **Nikoli ne vključite:**
> - **e-poštnega naslova ali gesla** svojega računa Lymow
> - **surovih podatkov zemljevida ali GPS** — vaš zemljevid je **meja vaše posesti**, koordinate pa
>   natančno izdajo, kje živite
> - posnetkov zaslona, na katerih so vidni vaš naslov, vaša ulica ali prepoznavna okolica
>
> Obrazec za zahtevek ima kot opomnik potrditveno polje o zasebnosti. Posnetke zaslona z zemljevidom zameglite ali obrežite in
> lokacije opišite relativno (»skrajni kot za lopo«), ne s koordinatami.

Če vzdrževalec za diagnozo potrebuje podatke na ravni koordinat, jih bo zaprosil
zasebno.

---

## 🔒 Ste našli varnostno ranljivost?

**Prijavite jo zasebno. Nikoli v javnem zahtevku.**

👉 **[Prijavite ranljivost](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)**

S tem odprete **zasebno varnostno obvestilo**, ki ga vidi samo vzdrževalec. Celotni pogoji so v
**[varnostnem pravilniku](https://github.com/AppGuy77/lymow-toolkit-downloads/blob/main/SECURITY.md)**
repozitorija, ki zajema:

- **Podprte različice** — najnovejša izdaja
- **Ciljni rok za potrditev prejema: 7 dni**
- **Usklajeno razkritje** — čas za popravek, preden podrobnosti postanejo javne
- **Varni pristan** za raziskave v dobri veri
- **Obseg** — kaj šteje in kaj ne
- **Navodila za upravljavce** — kako varno uporabljati Toolkit

**Prosimo, ne objavljajte delujočih izkoriščanj (exploitov) javno.** Ta programska oprema upravlja stroj z rezili na
dvoriščih ljudi; javno izkoriščanje ogrozi prave uporabnike, preden jih popravek lahko doseže.

---

## 💬 Imate samo vprašanje?

**[Skupina na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/)** je pravo mesto —
okoli 5.400 lastnikov kosilnic Lymow, in nekdo je na vašo težavo običajno že naletel. Najprej preverite
**[Odpravljanje težav](Troubleshooting-sl)** in **[Pogosta vprašanja](FAQ-sl)**; pokrivata večino.

---

## 🙏 Povratne informacije, ki so posebej dobrodošle

**Obnova po napakah potrebuje podatke iz resničnega sveta.** V praksi je veliko več kod napak, kot jih
ustvari katera koli posamezna trata. Če vaša kosilnica sporoči kodo in jo Toolkit obravnava — dobro ali slabo —
nam prosimo sporočite:

- **katero kodo** (Dnevnik dogodkov jo poimenuje v preprostem jeziku)
- **kaj je Toolkit naredil** — se je obnovil, se zaciklal, obupal?
- **kaj ste pričakovali**

Prav te povratne informacije izboljšujejo **[varovala](Safety-Guards-and-Auto-Recovery-sl)** za
vse.

---

## Pri čem ta projekt ne more pomagati

- **Okvare strojne opreme, garancija in popravila** → obrnite se na Lymow. To je neodvisen projekt
  skupnosti in z njimi nima nobene povezave.
- **Težave z zemljevidi v uradni aplikaciji Lymow** → obrnite se na Lymow. Urejanja zemljevida, narejena na **[zavihku Daljinsko](Remote-Tab-sl)** v Toolkitu
  (preimenovanje, brisanje, združevanje in deljenje območij ter ✏️ Uredi zemljevid, v2.11.0), so lastna funkcija
  Toolkita — težave z njimi prijavite tukaj.
- **Napake vdelane programske opreme** → Toolkit poroča, kar sporoči kosilnica; delovanja vdelane programske opreme
  ne more spremeniti.
