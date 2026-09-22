🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt)

# Pushaviseringar 🔔

Aviseringar på telefonens låsskärm — **Jobb startat**, **Främre gräsmattan klar**, **Dockad, laddar**,
**Fel: …** — med **ingen app att installera och inget Home Assistant**. De går via telefonens egen
webbläsare, vilket är gratis. *(v2.7.0)*

Toolkit skickar varje meddelande till pushtjänsten som är inbyggd i din telefon (driven av Google för Android,
Apple för iPhone, Mozilla för Firefox), krypterat så att bara din telefon kan läsa det. Det finns inget
konto hos någon och ingen tredjepartstjänst från oss emellan.

## Slå på det — från telefonen

Öppna **Inställningar → Telefonåtkomst & aviseringar** *på telefonen* och bläddra till **Pushaviseringar**. Sidan kontrollerar fyra saker och visar ✅ eller
❌ med vad du ska göra för var och en:

1. **En säker adress (https).** Webbläsare tillåter push bara på en https-sida, så öppna Toolkit från
   dess **bortalänk** (adressen `mower-xxxx.lymowtk.cc` — se **[Fjärråtkomst och din telefon](Remote-Access-and-Phone-sv)**),
   inte hemadressen `http://192.168…`. Ett VPN ändrar inte på det: du hamnar ändå på http.
2. **Installerad på hemskärmen.** Telefoner måste köra Toolkit från dess ikon.
   - **Android:** tryck på **Installera på den här telefonen** — ett tryck, telefonen frågar om den ska installera.
   - **iPhone:** Apple har ingen installationsknapp. Tryck på **Visa mig hur jag lägger till ikonen** för de två trycken
     (Dela ⬆️ → **Lägg till på hemskärmen**) och öppna sedan Toolkit från den nya ikonen. Brytaren
     låses upp av sig själv.
3. **En webbläsare som stöder push.** iPhone behöver iOS 16.4 eller nyare.
4. **Inte inne i Home Assistant.** Från tillägget öppnar du bortalänken i stället.

Sidan visar bara det som passar enheten du är på: en telefon ser sitt eget påslagningskort och
listan över telefoner; en dator ser **QR-koden för att lägga till en telefon**, adressen, datorbrytaren och —
bara medan datorwebbläsare är tillåtna — sitt eget kort **Den här datorn**.

När alla fyra är ✅ trycker du på **Slå på för den här telefonen**. Telefonen frågar en gång om Toolkit får
visa aviseringar; svara Tillåt. Den telefonen finns nu under **Telefoner som får aviseringar**, och
kanalen slås på.

## Vad du får, och var du väljer det

**Samma 31 korta meddelanden** som Home Assistant-kanalen, från samma lista: **Vilka
aviseringar → Välj…** öppnar varje meddelande med en egen på/av-brytare och en **Testa**-knapp. **Skicka
test** på sidan skickar ett test till varje telefon i listan och rapporterar vad var och en svarade.

## Reglerna

- **En kanal åt gången.** Slår du på det här slås **Home Assistant-telefonaviseringarna** av,
  och slår du på dem slås det här av. Sidan säger vilken som är aktiv.
- **Varje telefon i listan får varje meddelande** tills du trycker på **Ta bort** på den. Två eller tre
  telefoner i ett hushåll är tanken.
- **En telefon som rensar sina webbläsardata eller tar bort ikonen** tas bort från listan av sig själv
  första gången ett meddelande inte når den, och listan säger varför. Slå på det igen från den telefonen.
- **Tillåt webbläsare på datorn** låter en dators Chrome, Edge eller Firefox ta emot dem också,
  utan något installationssteg. Av som standard; datorer som redan finns i listan hoppas över
  medan det är av. Från **v2.7.1** börjar reglaget gälla i samma stund du slår på det — slå på det,
  sedan **Slå på för den här datorn** — och en webbläsare som blockerar push (Brave, till exempel)
  säger det och vad du ska ändra i stället för att misslyckas i tysthet.
- **Adress för telefoner.** Bortalänken, eller **Min egen https-adress** om du kör egen https
  framför Toolkit (en omvänd proxy med ett riktigt certifikat). En ren http-adress avvisas —
  telefonen skulle också avvisa den.

## Felsökning

- **Knappen förblir grå.** Läs ❌-raden ovanför den: den namnger det enda som behöver åtgärdas.
- **”Aviseringar är blockerade för den här webbplatsen”.** Du svarade Tillåt inte en gång. Tillåt dem i
  telefonens webbläsarinställningar för Toolkits adress och kom sedan tillbaka.
- **En telefon slutade få meddelanden.** Titta på dess rad: ett meddelande som inte kunde levereras visar
  orsaken där. Om raden är borta släppte telefonen sin prenumeration — slå på det igen från
  den telefonen.
- **iPhone visar ingenting.** Se till att du öppnade Toolkit från ikonen på hemskärmen, och att
  ikonen lades till från https-bortalänken (en ikon som lagts till från http-hemadressen kan inte ta emot
  push).
