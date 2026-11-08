🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt) · [🇨🇳 简体中文](Reporting-Bugs-and-Security-zh) · [🇵🇱 Polski](Reporting-Bugs-and-Security-pl) · [🇭🇷 Hrvatski](Reporting-Bugs-and-Security-hr) · [🇸🇮 Slovenščina](Reporting-Bugs-and-Security-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Reporting-Bugs-and-Security-ms) · [🇮🇳 தமிழ்](Reporting-Bugs-and-Security-ta)

# Melde feil og sikkerhetsproblemer

## 🐞 Funnet en feil, eller ønsker du en funksjon?

**[Opprett en issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose)** —
det finnes et skjema som leder deg gjennom det.

### Dette gjør at en rapport faktisk kan rettes

1. **Versjonen din** — vises i toppfeltet på dashbordet.
2. **Plattformen din** — Windows `.msi`, macOS, Linux, Docker eller Home Assistant-tillegget.
3. **Hva du forventet** mot **hva som skjedde**, og omtrent når.
4. **Hendelsesloggen.** Gå til **[Avanserte data](Advanced-Data-Tab-nb)** → Hendelseslogg → **⬇️ Last ned (.txt)**,
   slik at den dekker tidspunktet da det gikk galt. Dette er det klart nyttigste du kan legge ved.
5. For problemer med RTK, forbindelsen eller «den gikk frakoblet»: en **RTK-loggeksport** (CSV eller TXT) og
   **bruddloggen** fra ⚙️ i Varmekart for forbindelsen — se
   **[RTK- og forbindelsesvarmekart](RTK-and-Link-Heat-Maps-nb)**.

### ⚠️ Før du limer inn noe offentlig

> **Ta aldri med:**
> - **e-postadressen eller passordet til Lymow-kontoen din**
> - **rå kart- eller GPS-data** — kartet ditt er **grensen rundt eiendommen din**, og koordinater
>   avslører nøyaktig hvor du bor
> - skjermbilder som viser adressen din, gaten din eller omgivelser som kan kjennes igjen
>
> Skjemaet for issues har en personvernavkrysning som påminnelse. Gjør kartskjermbilder uskarpe eller beskjær dem, og
> beskriv steder relativt («det bortre hjørnet bak boden») i stedet for med koordinater.

Hvis en vedlikeholder trenger data på koordinatnivå for å finne ut av noe, ber de om det
privat.

---

## 🔒 Funnet et sikkerhetshull?

**Rapporter det privat. Aldri i en offentlig issue.**

👉 **[Rapporter et sikkerhetshull](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)**

Det åpner et **privat sikkerhetsvarsel** som bare vedlikeholderen kan se. De fullstendige vilkårene står i
repositoryets
**[sikkerhetspolicy](https://github.com/AppGuy77/lymow-toolkit-downloads/blob/main/SECURITY.md)**,
som dekker:

- **Støttede versjoner** — den nyeste versjonen
- **Bekreftelse innen 7 dager** som mål
- **Koordinert offentliggjøring** — tid til å rette før detaljene blir offentlige
- **Trygg havn** for forskning i god tro
- **Omfang** — hva som teller og hva som ikke gjør det
- **Veiledning for drift** — hvordan du kjører Toolkit trygt

**Ikke publiser fungerende utnyttelser offentlig.** Denne programvaren styrer en maskin med kniver i
folks hager; en offentlig utnyttelse setter virkelige brukere i fare før en rettelse kan nå dem.

---

## 💬 Har du bare et spørsmål?

**[Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/)** er det rette stedet —
rundt 5 400 Lymow-eiere, og noen har som regel allerede støtt på problemet ditt. Sjekk
**[Feilsøking](Troubleshooting-nb)** og **[FAQ](FAQ-nb)** først; de dekker det meste.

---

## 🙏 Tilbakemeldinger vi særlig ønsker oss

**Gjenoppretting etter feil trenger data fra virkeligheten.** Det finnes langt flere feilkoder der ute enn noen
enkelt plen gir. Hvis klipperen din gir en kode og Toolkit håndterer den — bra eller dårlig —
så si fra om:

- **hvilken kode** (Hendelsesloggen navngir den på vanlig norsk)
- **hva Toolkit gjorde** — gjenopprettet, gikk i sløyfe, ga opp?
- **hva du forventet**

Den tilbakemeldingen er det som gjør **[sikkerhetsvaktene](Safety-Guards-and-Auto-Recovery-nb)** bedre for
alle.

---

## Dette kan prosjektet ikke hjelpe med

- **Maskinvarefeil, garanti og reparasjoner** → kontakt Lymow. Dette er et uavhengig fellesskapsprosjekt
  og har ingen tilknytning til dem.
- **Kartproblemer i den offisielle Lymow-appen** → kontakt Lymow. Kartendringer gjort fra Toolkits
  **[Fjernstyring-fane](Remote-Tab-nb)** (gi nytt navn til, slette, slå sammen og dele soner, og ✏️ Rediger kart, v2.11.0) er
  Toolkits egne — meld fra om problemer med dem her.
- **Feil i fastvaren** → Toolkit melder det klipperen sier; den kan ikke endre hvordan fastvaren
  oppfører seg.
