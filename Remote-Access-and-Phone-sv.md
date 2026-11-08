🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt) · [🇨🇳 简体中文](Remote-Access-and-Phone-zh) · [🇵🇱 Polski](Remote-Access-and-Phone-pl) · [🇭🇷 Hrvatski](Remote-Access-and-Phone-hr) · [🇸🇮 Slovenščina](Remote-Access-and-Phone-sl) · [🇳🇴 Norsk bokmål](Remote-Access-and-Phone-nb) · [🇲🇾 Bahasa Melayu](Remote-Access-and-Phone-ms) · [🇮🇳 தமிழ்](Remote-Access-and-Phone-ta)

# Fjärråtkomst och din telefon

Två olika saker, ofta förväxlade:

1. **På ditt eget Wi-Fi** — nå Toolkit på `http://<dator-IP>:8787`. Fungerar direkt ur
   lådan, inget lämnar ditt nätverk.
2. **Borta hemifrån** — en gratis säker länk som fungerar var som helst, **utan konto att
   skapa, utan routerinställningar och utan portvidarebefordran**.

## På ditt hem-Wi-Fi

Hitta adressen till datorn som kör Toolkit:

| OS | Hur |
|---|---|
| Windows | `ipconfig` i PowerShell → **IPv4 Address** |
| macOS | Apple-menyn → Systeminställningar → Wi-Fi → Detaljer |
| Linux | `hostname -I` eller `ip addr` |
| Home Assistant | IP-adressen till din Home Assistant-maskin |

Sedan på din telefon (samma Wi-Fi): `http://<den-IP>:8787`.

Om den inte vill ansluta är det nästan alltid **brandväggen** på värddatorn — se
**[Felsökning](Troubleshooting-sv)**.

## Borta hemifrån — den permanenta länken

I **[Inställningar](Settings-Tab-sv)** → Telefonåtkomst & aviseringar ger Toolkit dig en länk som
fungerar var som helst över internet.

- **Permanent.** Adressen **förblir densamma** efter att klipparen eller Toolkit startats om. (I
  äldre versioner ändrades adressen vid varje omstart, vilket var det som fick sparade QR-koder att sluta
  fungera. Det är åtgärdat.)
- **Verifierad innan den visas.** Toolkit kontrollerar att länken faktiskt ansluter innan
  QR-koden visas — så du skannar aldrig en död länk.
- **Inget konto, inga routerändringar.** Din dator ringer *ut*; inget portvidarebefordras.
- **Fortfarande bakom ditt instrumentpanelslösenord.** Länken tar inte bort autentiseringen.

## Stänga av åtkomst borta hemifrån

Vissa vill hellre att Toolkit bara ska gå att nå **enbart** från deras eget nätverk — till exempel om
du redan använder ett VPN för att komma hem. Det finns en brytare för det, precis bredvid **QR**-knappen i
fältet överst på instrumentpanelen, märkt **Bortaåtkomst**. Den är **på** som standard.

**Vad "av" faktiskt gör.** Den döljer inte bara länken — den **stänger ner bortatunneln
helt**. Adressen `mower-xxxx.lymowtk.cc` slutar fungera för alla, även dig, och inget av
ditt går att nå från internet. Telefon-QR:en ger då din hemadress
(`http://your-ip:8787`) och inget annat.

**Ett VPN fungerar fortfarande.** Med brytaren av kan du fortfarande nå Toolkit över ett VPN, eftersom ett VPN
sätter din telefon på ditt hemnätverk — hemadressen fungerar helt enkelt, utan någon extra inställning.

**Du kan inte stänga av den medan du är borta.** Om du tittar på instrumentpanelen *genom* borta-
länken är brytaren nedtonad, så du kan inte råka kapa din egen anslutning. Gör det hemifrån,
eller över ditt VPN.

**Att slå på den igen fungerar var som helst** — bortalänken kommer tillbaka av sig själv inom några sekunder.

**Vad markeringen bredvid brytaren betyder.** ✅ bortalänken är uppe. ⌛ **Startar** — den ansluter. Ett rött ❌ kommer med en kort orsak: **Nyckeln avvisad av reläet — registrerar om** läker sig självt inom ungefär 30 sekunder. **Adressen används av ett annat Toolkit på det här kontot** betyder att ett andra Toolkit inloggat på samma Lymow-konto — till exempel ett Home Assistant-tillägg och en pc — redan håller din adress; bara ett kan åt gången, och det här kontrollerar igen var 30:e sekund och tar över när det andra försvinner. **Tar tillbaka adressen från en gammal kopia av det här Toolkitet** betyder att en tunnel som den förra versionen lämnade kvar på den här datorn fortfarande höll adressen och att den nya versionen tar tillbaka den, vilket tar några sekunder. **Reläet avvisade den här adressen — registrerar igen** betyder att ingen finns bakom adressen och att reläet ännu inte känner till det här Toolkitets nyckel för den; det registrerar sig igen av sig självt. **Reläet kan inte nås** betyder att den här datorn inte når reläservern just nu. **Tjänsten körs inte** betyder att bortaåtkomsten är av, eller att dess hjälpprogram inte körs på den här datorn.

**Den kommer ihåg.** Inställningen överlever omstarter, uppstarter och uppdateringar. Om du stänger av den, förblir den
av tills du slår på den igen.

## Lägg till den på telefonens hemskärm

1. Öppna Toolkit på din telefon — skanna **QR-koden** i Inställningar, eller skriv adressen.
2. Använd webbläsarens **Lägg till på hemskärmen**:
   - **iPhone/iPad (Safari):** Dela-knappen → *Add to Home Screen*
   - **Android (Chrome):** ⋮-menyn → *Add to Home screen* / *Install app*
3. Den beter sig nu som en appikon — helskärm, inga webbläsarkontroller.

Skanna QR-koden en gång och spara den. Den fortsätter att fungera.

## 🔒 Säkerhet — läs den här delen

Bortalänken gör din instrumentpanel nåbar **från internet**. Den är fortfarande
skyddad av ditt instrumentpanelslösenord, men det lösenordet är nu det enda som står mellan
internet och en maskin med knivar.

- **Använd ett starkt, unikt instrumentpanelslösenord.** Inte ett du använder någon annanstans.
- **Endast LAN eller ett VPN är säkrare.** Om du aldrig faktiskt behöver åtkomst borta hemifrån, slå inte
  på fjärrlänken. Om du är bekväm med ett VPN in i ditt hemnätverk är det det
  allra säkraste alternativet.
- **Stäng av den när du inte behöver den.** Använd brytaren **Bortaåtkomst** bredvid QR-
  knappen (se [ovan](#stänga-av-åtkomst-borta-hemifrån)) — av stänger ner tunneln
  helt, och ett VPN släpper ändå in dig.
- **Fel lösenord är hastighetsbegränsade.** Fem misslyckade inloggningar låser ute den enheten i 15
  minuter. Det gäller per enhet, så någon som gissar på din bortalänk kan inte låsa ute *dig*.
- **Vem som helst med länken och ditt lösenord kan köra din klippare.** Behandla den därefter.

Det finns inget delat konto och ingen tredjepartstjänst som håller dina Lymow-uppgifter — 
länken tunnlar bara till *ditt* Toolkit — men exponeringen är verklig, så låt lösenordet räknas.

### Vad din brandvägg kommer att se

Bortaåtkomst är **en enda utgående SSH-anslutning** från datorn som kör Toolkit till
**`relay.lymowtk.cc`, port 2222** — en omvänd tunnel som hålls öppen medan brytaren är på. Inget
lyssnar efter inkommande anslutningar på din sida, och ingen port öppnas i din router. Säkerhetsprodukter
som Firewalla kan lista den som en ihållande SSH-klientanslutning; det är Toolkit.
Namnet en brandvägg skriver ut bredvid den är reläserverns egen adress.

Toolkit **verifierar reläets identitet** vid varje anslutning. Det låser fast reläets SSH-värdnyckel —
publicerad av Toolkits broker och även medskickad inuti Toolkit — och vägrar ansluta om
nyckeln någonsin skiljer sig, så inget kan ställa sig mellan ditt Toolkit och reläet. Reläets fingeravtryck,
om du vill kontrollera det själv:

```
SHA256:PSTo1ssm3beH/0Q4asoFhqU9pafA2Na16D3YlzUsDTg  (ED25519)
ssh-keyscan -p 2222 -t ed25519 relay.lymowtk.cc | ssh-keygen -lf -
```

En avvikelse visas som ❌ **Reläets identitet stämmer inte — anslutning nekad** bredvid brytaren Bortaåtkomst.
Toolkit kontrollerar den publicerade nyckeln på nytt varje minut och återansluter av sig självt så snart de stämmer igen.

### Stänga av den

Stäng av fjärrlänken i **[Inställningar](Settings-Tab-sv)**. På Linux och macOS kan du också hoppa över
att installera hjälpprogrammet helt vid installationstillfället:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

LAN-åtkomst påverkas inte i något fall.

## Behöver jag det här för schemaläggning?

**Nej.** Scheman utlöses från datorn som kör Toolkit oavsett om du kan se
instrumentpanelen eller inte. Fjärråtkomst är enbart till för att *du* ska kunna titta på den och trycka på knappar någon annanstans ifrån.

## Felsökning

**QR-koden eller länken dyker inte upp.**
Den kommer fram när du är inloggad på ditt Lymow-konto, och först efter att Toolkit har
verifierat att länken ansluter. Ge det en stund efter uppstart.

Om telefonskärmen fortsätter att bara visa din **hem-WiFi-adress** (`http://192.168.x.x:8787`),
läs vad som står under den — från **v1.46.3** talar den om för dig om bortaåtkomst-hjälpprogrammet
fortfarande laddas ner eller varför bortaåtkomst inte kan starta.

Det hjälpprogrammet ingår på Windows, Docker och Home Assistant, och laddas ner på **Linux och
macOS**. Om den nedladdningen inte blev klar när du installerade kunde bortaåtkomst aldrig starta —
på versioner före v1.46.3 utan något meddelande alls. **Uppdatera till v1.46.3 eller nyare**: Toolkit
installerar hjälpprogrammet självt vid uppstart och varje gång du slår på bortaåtkomst igen. Inget att
installera för hand.

För att kontrollera direkt, på Toolkit-datorn:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` betyder att hjälpprogrammet är i sin ordning och att problemet ligger någon annanstans; `missing`, `broken` eller `failed` är
hjälpprogrammet självt. Installationsprogrammet skriver också vad det gjorde till `vendor/cloudflared/install.log`
inuti din Toolkit-mapp.

**Det fungerade, nu gör det inte det.**
Kontrollera att Toolkit fortfarande körs och att maskinen har internet. Om din internetanslutning
bröts återupprättas länken av sig själv när den är tillbaka.

**Jag vill hellre inte använda den alls.**
Se "Stänga av den" ovan — LAN-åtkomst fungerar fortfarande utmärkt.

Mer i **[Felsökning](Troubleshooting-sv)**.
