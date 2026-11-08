🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt) · [🇨🇳 简体中文](Remote-Access-and-Phone-zh) · [🇵🇱 Polski](Remote-Access-and-Phone-pl) · [🇭🇷 Hrvatski](Remote-Access-and-Phone-hr) · [🇸🇮 Slovenščina](Remote-Access-and-Phone-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Remote-Access-and-Phone-ms) · [🇮🇳 தமிழ்](Remote-Access-and-Phone-ta)

# Fjerntilgang og telefonen din

To forskjellige ting som ofte blandes sammen:

1. **På ditt eget Wi-Fi** — nå Toolkit på `http://<computer-IP>:8787`. Fungerer rett ut
   av esken, ingenting forlater nettverket ditt.
2. **Borte fra hjemmet** — en gratis, sikker lenke som fungerer fra hvor som helst, med **ingen konto å
   opprette, intet ruteroppsett og ingen portvideresending**.

## På Wi-Fi hjemme

Finn adressen til datamaskinen som kjører Toolkit:

| OS | Slik gjør du |
|---|---|
| Windows | `ipconfig` i PowerShell → **IPv4-adresse** (IPv4 Address) |
| macOS | Apple-menyen → Systeminnstillinger → Wi-Fi → Detaljer |
| Linux | `hostname -I` eller `ip addr` |
| Home Assistant | IP-adressen til Home Assistant-maskinen din |

Deretter på telefonen (samme Wi-Fi): `http://<that-IP>:8787`.

Hvis den ikke vil koble til, er det nesten alltid **brannmuren** på vertsmaskinen — se
**[Feilsøking](Troubleshooting-nb)**.

## Borte fra hjemmet — den permanente lenken

I **[Innstillinger](Settings-Tab-nb)** → Telefontilgang og varsler gir Toolkit deg en lenke som
fungerer fra hvor som helst over internett.

- **Permanent.** Adressen **forblir den samme** etter at klipperen eller Toolkit starter på nytt. (I
  eldre versjoner endret adressen seg ved hver omstart, og det var derfor lagrede QR-koder sluttet å
  virke. Det er fikset.)
- **Kontrollert før den vises.** Toolkit sjekker at lenken faktisk kobler til før
  QR-koden vises — så du skanner aldri en død lenke.
- **Ingen konto, ingen endringer i ruteren.** Datamaskinen din ringer *ut*; ingenting blir portvideresendt.
- **Fortsatt bak dashbordpassordet ditt.** Lenken fjerner ikke autentiseringen.

## Slå av tilgang utenfra

Noen vil heller at Toolkit **bare** skal kunne nås fra deres eget nettverk — for eksempel hvis
du allerede bruker en VPN for å komme hjem. Det finnes en bryter for det, rett ved siden av **QR**-knappen i
linjen øverst på dashbordet, merket **Tilgang utenfra**. Den er **på** som standard.

**Hva «av» faktisk gjør.** Den skjuler ikke bare lenken — den **stenger tunnelen
utenfra**. Adressen `mower-xxxx.lymowtk.cc` slutter å virke for alle, også deg, og ingenting
av ditt kan nås fra internett. Telefon-QR-en gir da hjemmeadressen din
(`http://your-ip:8787`) og ingenting annet.

**En VPN fungerer fortsatt.** Med bryteren av kan du fortsatt nå Toolkit over en VPN, fordi en VPN
setter telefonen din på hjemmenettverket — hjemmeadressen fungerer bare, uten ekstra oppsett.

**Du kan ikke slå den av mens du er borte.** Hvis du ser på dashbordet *gjennom* lenken
utenfra, er bryteren nedtonet, så du ikke ved et uhell kutter din egen forbindelse. Gjør det hjemmefra
eller over VPN-en din.

**Å slå den på igjen fungerer fra hvor som helst** — lenken utenfra kommer tilbake av seg selv i løpet av noen sekunder.

**Hva merket ved siden av bryteren betyr.** ✅ lenken utenfra er oppe. ⌛ **Starter** — den kobler til. Et rødt
❌ kommer med en kort årsak: **Nøkkelen ble avvist av reléet — registrerer på nytt** retter seg selv i løpet av omtrent 30
sekunder. **Adressen brukes av en annen Toolkit på denne kontoen** betyr at en annen Toolkit som er logget inn på samme
Lymow-konto — for eksempel et Home Assistant-tillegg og en PC — svarte på adressen din; bare én kan holde
den om gangen, og denne sjekker igjen hvert 30. sekund og tar over når den andre forsvinner. **Tar
adressen tilbake fra en gammel kopi av denne Toolkit** betyr at en tunnel som den forrige versjonen etterlot på
denne datamaskinen, fortsatt holdt adressen, og at den nye versjonen tar den tilbake, noe som tar noen sekunder. **Reléet
avviste denne adressen — registrerer på nytt** betyr at ingen står bak adressen og at reléet ennå ikke
kjenner nøkkelen til denne Toolkit for den; den registrerer seg på nytt av seg selv. **Reléet er utilgjengelig** betyr at denne datamaskinen ikke kan
nå reléserveren akkurat nå. **Tjenesten kjører ikke** betyr at
tilgang utenfra er av, eller at hjelpeprogrammet ikke kjører på denne datamaskinen.

**Den huskes.** Innstillingen overlever omstarter, ny oppstart av maskinen og oppdateringer. Slår du den av, forblir den
av til du slår den på igjen.

## Legg den til på telefonens startskjerm

1. Åpne Toolkit på telefonen — skann **QR-koden** i Innstillinger, eller skriv inn adressen.
2. Bruk nettleserens **Legg til på Hjem-skjermen**:
   - **iPhone/iPad (Safari):** Del-knappen → *Legg til på Hjem-skjerm*
   - **Android (Chrome):** ⋮-menyen → *Legg til på startsiden* / *Installer app*
3. Den oppfører seg nå som et appikon — fullskjerm, uten nettleserens verktøylinjer.

Skann QR-koden én gang og lagre den. Den vil fortsette å virke.

## 🔒 Sikkerhet — les denne delen

Lenken utenfra gjør dashbordet ditt tilgjengelig **fra internett**. Det er fortsatt
beskyttet av dashbordpassordet ditt, men det passordet er nå det eneste som står mellom
internett og en maskin med kniver.

- **Bruk et sterkt, unikt dashbordpassord.** Ikke et du bruker noe annet sted.
- **Bare LAN eller en VPN er tryggere.** Hvis du aldri faktisk trenger tilgang borte fra hjemmet, ikke slå
  på fjernlenken. Hvis du er komfortabel med en VPN inn til hjemmenettverket ditt, er det det
  aller tryggeste valget.
- **Slå den av når du ikke trenger den.** Bruk bryteren **Tilgang utenfra** ved siden av QR-
  knappen (se [ovenfor](#slå-av-tilgang-utenfra)) — av stenger tunnelen
  helt, og en VPN slipper deg fortsatt inn.
- **Feil passord er begrenset.** Fem mislykkede innlogginger sperrer den enheten i 15
  minutter. Det gjelder per enhet, så noen som gjetter på lenken din utenfra, kan ikke sperre *deg* ute.
- **Alle som har lenken og passordet ditt, kan kjøre klipperen din.** Behandle det deretter.

Det finnes ingen delt konto og ingen tredjepartstjeneste som har Lymow-påloggingsopplysningene dine — lenken
tunneler bare til *din* Toolkit — men eksponeringen er reell, så sørg for at passordet holder mål.

### Hva brannmuren din vil se

Tilgang utenfra er **én utgående SSH-tilkobling** fra datamaskinen som kjører Toolkit, til
**`relay.lymowtk.cc`, port 2222** — en omvendt tunnel som holdes åpen mens bryteren er på. Ingenting
lytter etter innkommende tilkoblinger hos deg, og ingen port åpnes på ruteren din. Sikkerhetsprodukter
som Firewalla kan vise den som en vedvarende SSH-klienttilkobling; det er Toolkit.
Navnet en brannmur skriver ved siden av, er reléserverens egen adresse.

Toolkit **kontrollerer reléets identitet** ved hver tilkobling. Den fester reléets SSH-vertsnøkkel —
publisert av Toolkits megler og også levert med Toolkit — og nekter å koble til hvis
nøkkelen noen gang er annerledes, så ingenting kan stille seg mellom din Toolkit og reléet. Reléets fingeravtrykk,
hvis du vil sjekke det selv:

```
SHA256:PSTo1ssm3beH/0Q4asoFhqU9pafA2Na16D3YlzUsDTg  (ED25519)
ssh-keyscan -p 2222 -t ed25519 relay.lymowtk.cc | ssh-keygen -lf -
```

Et avvik vises som ❌ **Reléets identitet stemmer ikke — nekter å koble til** ved siden av bryteren Tilgang utenfra.
Toolkit sjekker den publiserte nøkkelen på nytt hvert minutt og kobler til igjen av seg selv når de stemmer overens igjen.

### Slå den av

Slå av fjernlenken i **[Innstillinger](Settings-Tab-nb)**. På Linux og macOS kan du også la være å
installere hjelpeprogrammet i det hele tatt under installasjonen:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

Tilgang via LAN påvirkes ikke i noe tilfelle.

## Trenger jeg dette for planlegging?

**Nei.** Planer kjøres fra datamaskinen som kjører Toolkit, enten du kan se
dashbordet eller ikke. Fjerntilgang er utelukkende for at *du* skal kunne se på det og trykke på knapper fra et annet sted.

## Feilsøking

**QR-koden eller lenken vises ikke.**
Den dukker opp når du er logget inn på Lymow-kontoen din, og først etter at Toolkit har
kontrollert at lenken kobler til. Gi den et øyeblikk etter oppstart.

Hvis telefonskjermen fortsatt bare viser **hjemme-WiFi-adressen** din (`http://192.168.x.x:8787`),
les det som står under — fra **v1.46.3** forteller den om hjelpeprogrammet for tilgang utenfra fortsatt
lastes ned, eller hvorfor tilgang utenfra ikke kan starte.

Det hjelpeprogrammet følger med på Windows, Docker og Home Assistant, og lastes ned på **Linux og
macOS**. Hvis den nedlastingen ikke ble fullført da du installerte, kunne tilgang utenfra aldri starte —
i versjoner før v1.46.3 uten noen melding i det hele tatt. **Oppdater til v1.46.3 eller nyere**: Toolkit
installerer hjelpeprogrammet selv ved oppstart og hver gang du slår tilgang utenfra på igjen. Ingenting å
installere for hånd.

For å sjekke direkte, på Toolkit-maskinen:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` betyr at hjelpeprogrammet er i orden og at problemet ligger et annet sted; `missing`, `broken` eller `failed` er
selve hjelpeprogrammet. Installasjonsprogrammet skriver også hva det gjorde, til `vendor/cloudflared/install.log`
i Toolkit-mappen din.

**Det virket, nå gjør det ikke det.**
Sjekk at Toolkit fortsatt kjører og at maskinen har internett. Hvis internettforbindelsen
falt ut, gjenoppretter lenken seg selv når den er tilbake.

**Jeg vil helst ikke bruke den i det hele tatt.**
Se «Slå den av» ovenfor — tilgang via LAN fungerer fortsatt fint.

Mer i **[Feilsøking](Troubleshooting-nb)**.
