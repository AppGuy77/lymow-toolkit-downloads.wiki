🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Pushaviseringar 🔔

Aviseringar på telefonens låsskärm — **Klippningen har startat**, **Zon klar: Främre gräsmattan**, **Återgår till laddstationen för att ladda — uppdrag kvar**,
**Fel: …** — med **ingen app att installera och inget Home Assistant**. De går via telefonens egen
webbläsare, vilket är gratis. *(v2.7.0)*

Toolkit skickar varje meddelande till pushtjänsten som är inbyggd i din telefon (driven av Google för Android,
Apple för iPhone, Mozilla för Firefox), krypterat så att bara din telefon kan läsa det. Det finns inget
konto hos någon och ingen tredjepartstjänst från oss emellan.

## Slå på det — från telefonen

Öppna **Inställningar → Telefonåtkomst & aviseringar** *på telefonen* och bläddra till **Pushaviseringar**. Sidan kontrollerar fyra saker och visar ✅ eller
❌ med vad du ska göra för var och en:

1. **Säker adress (https).** Webbläsare tillåter push bara på en https-sida, så öppna Toolkit från
   dess **bortalänk** (adressen `mower-xxxx.lymowtk.cc` — se **[Fjärråtkomst och din telefon](Remote-Access-and-Phone-sv)**),
   inte hemadressen `http://192.168…`. Ett VPN ändrar inte på det: du hamnar ändå på http.
2. **Öppnad från hemskärmsikonen.** Telefoner måste köra Toolkit från dess ikon.
   - **Android:** tryck på **Installera på den här telefonen** — ett tryck, telefonen frågar om den ska installera.
   - **iPhone:** Apple har ingen installationsknapp. Tryck på **Visa mig hur jag lägger till ikonen** för de två trycken
     (Dela ⬆️ → **Lägg till på hemskärmen**) och öppna sedan Toolkit från den nya ikonen. Brytaren
     låses upp av sig själv.
3. **Den här webbläsaren stöder push.** iPhone behöver iOS 16.4 eller nyare.
4. **Inte inne i Home Assistant.** Från tillägget öppnar du bortalänken i stället.

Sidan visar bara det som passar enheten du är på: en telefon ser sitt eget påslagningskort och
listan över telefoner; en dator ser **QR-koden för att lägga till en telefon**, adressen och sitt eget kort
**Den här datorn**.

När alla fyra är ✅ trycker du på **Slå på för den här telefonen**. Telefonen frågar en gång om Toolkit får
visa aviseringar; svara Tillåt. Den telefonen finns nu under **Telefoner som får aviseringar**, och
kanalen slås på.

## Vad du får, och var du väljer det

**Samma korta meddelanden** som Home Assistant-kanalen, från samma lista: **Vilka
aviseringar → Välj…** öppnar varje meddelande med en egen på/av-brytare och en **Testa**-knapp. **Skicka
test** på sidan skickar ett test till varje telefon i listan och rapporterar vad var och en svarade.

**Uppsättningen** *(v2.8.5)*: **Klippningen har startat** (med zonerna den klipper), **Zon klar** (med zonens namn),
**ett meddelande per tur till laddstationen** när utfallet är känt — *Återgår till laddstationen för att ladda — uppdrag kvar* (en
laddpaus; ”återupptas inte av sig självt” när den inte åker ut igen av sig själv), *— uppdraget klart*, *— uppdraget avbrutet* eller
*— uppdraget slutade vid N %* — **Återupptar jobbet**, fel och varningar, manuell åtgärd krävs, och **Fulladdad**.
**Jobb klart** bara när uppdraget verkligen är klart (klipparens egna framsteg nådde slutet); annars
**Uppdraget slutade vid N % — ej slutfört**. Lymows egna meddelanden om samma händelser upprepas inte. **Pausad**,
**Stannade på gräsmattan**, **Fel kvitterat**, **Toolkit uppdaterat** och **Flera omgångar** (omgång klar) slogs av en gång
i v2.8.5 — slå på någon av dem igen under **Vilka aviseringar**.

## Lymows egna meddelanden *(v2.8.1)*

Meddelandena som den officiella Lymow-appen får — **klippning startad**, **regn**, **laddningsfel** och resten — kommer
också hit, på den kanal som är på, med klipparens namn som rubrik och med Lymows egna ord. Varje händelse blir
**en** avisering: när Lymow skickar ett meddelande om något skickas inte Toolkits eget meddelande om samma händelse
dessutom. Det finns ingen separat brytare — aviseringar är på eller av.

För det här håller Toolkit **Aviseringsnivå** för din klippare på **Alla** (Inställningar → Telefonåtkomst &
aviseringar → **Lymows egna aviseringar**). Det är samma inställning som i den officiella appen, så båda visar alltid
samma värde, och den är låst där eftersom Toolkit också använder de här meddelandena för att vakna och agera (se
**[Avancerade data](Advanced-Data-Tab-sv)** → Molntrafik). Vad som når din telefon väljer du fortfarande under **Vilka
aviseringar**.

## Reglerna

- **En kanal åt gången.** Slår du på det här slås **Home Assistant-telefonaviseringarna** av,
  och slår du på dem slås det här av. Sidan säger vilken som är aktiv.
- **Varje telefon i listan får varje meddelande** tills du trycker på **Ta bort** på den. Två eller tre
  telefoner i ett hushåll är tanken.
- **En telefon som rensar sina webbläsardata eller tar bort ikonen** tas bort från listan av sig själv
  första gången ett meddelande inte når den, och listan säger varför. Slå på det igen från den telefonen.
- **Datorer också.** En dators Chrome, Edge eller Firefox kan ta emot dem utan något installationssteg: tryck på
  **Slå på för den här datorn** på den datorn. Sedan **v2.8.1** finns det ingen separat brytare för
  datorwebbläsare. En webbläsare som blockerar push (Brave, till exempel) säger det och vad du ska ändra i stället
  för att misslyckas i tysthet.
- **Adress för telefoner.** Bortalänken, eller **Min egen https-adress** om du kör egen https
  framför Toolkit (en omvänd proxy med ett riktigt certifikat). En ren http-adress avvisas —
  telefonen skulle också avvisa den.

## Felsökning

- **Knappen förblir grå.** Läs ❌-raden ovanför den: den namnger det enda som behöver åtgärdas.
- **”Aviseringar är blockerade för den här webbplatsen i webbläsarens inställningar — tillåt dem och försök igen”.** Du svarade Tillåt inte en gång. Tillåt dem i
  telefonens webbläsarinställningar för Toolkits adress och kom sedan tillbaka.
- **En telefon slutade få meddelanden.** Titta på dess rad: ett meddelande som inte kunde levereras visar
  orsaken där. Om pushtjänsten avvisade telefonens prenumeration (Apple säger
  *VapidPkHashMismatch*), förnyar telefonen den av sig själv nästa gång du öppnar Toolkit från dess
  ikon *(v2.8.1)*. Om raden är borta släppte telefonen sin prenumeration — slå på det igen från den
  telefonen.
- **iPhone visar ingenting.** Se till att du öppnade Toolkit från ikonen på hemskärmen, och att
  ikonen lades till från https-bortalänken (en ikon som lagts till från http-hemadressen kan inte ta emot
  push).
