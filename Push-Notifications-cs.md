🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Push oznámení 🔔

Oznámení na zamykací obrazovce vašeho telefonu — **Sekání spuštěno**, **Zóna dokončena: Přední trávník**, **Vrací se do stanice k nabití — zbývá část úlohy**,
**Chyba: …** — **bez instalace aplikace a bez Home Assistantu**. Jdou přes vlastní prohlížeč vašeho
telefonu, což je zdarma. *(v2.7.0)*

Toolkit posílá každou zprávu do push služby zabudované ve vašem telefonu (provozuje ji Google pro Android,
Apple pro iPhone, Mozilla pro Firefox), zašifrovanou tak, aby ji mohl přečíst jen váš telefon. Není k tomu
žádný účet u nikoho a mezi tím nestojí žádná naše služba třetí strany.

## Zapnutí — z telefonu

Otevřete **Nastavení → Přístup z telefonu a oznámení** *na telefonu* a přejděte na **Push oznámení**. Stránka zkontroluje čtyři věci a u každé ukáže ✅ nebo
❌ s tím, co udělat:

1. **Zabezpečená adresa (https).** Prohlížeče povolují push jen na stránce https, takže otevřete Toolkit z
   jeho **vzdáleného odkazu** (adresa `mower-xxxx.lymowtk.cc` — viz **[Vzdálený přístup a váš telefon](Remote-Access-and-Phone-cs)**),
   ne z domácí adresy `http://192.168…`. VPN na tom nic nemění: stále vás přivede na http.
2. **Otevřeno z ikony na ploše.** Telefony musí Toolkit spouštět z jeho ikony.
   - **Android:** klepněte na **Nainstalovat na tento telefon** — jedno klepnutí, telefon nabídne instalaci.
   - **iPhone:** Apple žádné tlačítko instalace nemá. Klepněte na **Ukázat, jak přidat ikonu** pro ta dvě klepnutí
     (Sdílet ⬆️ → **Přidat na plochu**) a pak otevřete Toolkit z nové ikony. Přepínač
     se sám odemkne.
3. **Tento prohlížeč podporuje push.** iPhone potřebuje iOS 16.4 nebo novější.
4. **Ne uvnitř Home Assistantu.** Z doplňku místo toho otevřete vzdálený odkaz.

Stránka ukazuje jen to, co patří k zařízení, na kterém jste: telefon vidí svou vlastní kartu pro zapnutí a
seznam telefonů; počítač vidí **QR kód pro nastavení telefonu**, adresu a vlastní kartu **Tento počítač**.

Když jsou všechny čtyři ✅, klepněte na **Zapnout pro tento telefon**. Telefon se jednou zeptá, zda smí Toolkit
zobrazovat oznámení; odpovězte Povolit. Tento telefon se nyní objeví v **Telefony, které dostávají oznámení** a
kanál se zapne.

## Co dostanete a kde si to vybrat

**Stejné krátké zprávy** jako u kanálu Home Assistant, ze stejného seznamu: **Která
oznámení → Vybrat…** otevře každou zprávu s vlastním přepínačem a tlačítkem **Test**. **Poslat
test** na stránce pošle jeden test na každý telefon v seznamu a oznámí, co který odpověděl.

**Sada zpráv** *(v2.8.5)*: **Sekání spuštěno** (se zónami, které seká), **Zóna dokončena** (s názvem zóny),
**jedna zpráva za každou cestu do stanice**, jakmile je znám její výsledek — *Vrací se do stanice k nabití — zbývá část
úlohy* (přestávka na dobití; „sama nebude pokračovat“, když sama znovu nevyjede), *— úloha dokončena*, *— úloha zrušena*
nebo *— úloha ukončena na N %* — **Pokračování úlohy**, chyby a varování, nutný ruční zásah a **Plně nabito**.
**Úloha dokončena** jen tehdy, když je úloha opravdu dokončená (vlastní postup sekačky dosáhl konce); jinak **Úloha
ukončena na N % — nedokončeno**. Vlastní zprávy Lymow ke stejným událostem se neopakují. **Pozastaveno**, **Zastaveno
na zahradě**, **Chyba vymazána**, **Toolkit aktualizován** a **Vícenásobné sekání** byly ve v2.8.5 jednorázově
vypnuty — kterékoli z nich znovu zapnete v **Která oznámení**.

## Vlastní zprávy Lymow *(v2.8.1)*

Zprávy, které dostává oficiální aplikace Lymow — **sekání spuštěno**, **déšť**, **poruchy nabíjení** a další —
přicházejí i sem, na ten kanál, který je zapnutý, s názvem sekačky v nadpisu a vlastními slovy Lymow. Každá událost je
**jedno** oznámení: když Lymow o něčem pošle zprávu, vlastní zpráva Toolkitu ke stejné události se už neposílá.
Samostatný přepínač neexistuje — oznámení jsou buď zapnutá, nebo vypnutá.

Proto Toolkit drží **Úroveň oznámení** vaší sekačky na **Vše** (Nastavení → Přístup z telefonu a
oznámení → **Vlastní oznámení Lymow**). Je to stejné nastavení jako v oficiální aplikaci, takže obě vždy ukazují
stejnou hodnotu, a je tam uzamčené, protože Toolkit tyto zprávy používá také k tomu, aby se probudil a jednal (viz
**[Pokročilá data](Advanced-Data-Tab-cs)** → Cloudový provoz). Co dorazí do vašeho telefonu, se stále vybírá
v **Která oznámení**.

## Pravidla

- **Vždy jen jeden kanál.** Zapnutím tohoto se vypnou **oznámení Home Assistantu do telefonu**
  a jejich zapnutím se vypne toto. Stránka říká, který z nich je aktivní.
- **Každý telefon v seznamu dostává každou zprávu**, dokud u něj nestisknete **Odebrat**. Myšleno je to
  pro dva tři telefony v domácnosti.
- **Telefon, který smaže data prohlížeče nebo odstraní ikonu**, ze seznamu sám vypadne, jakmile ho
  zpráva poprvé nemůže zastihnout, a seznam řekne proč. Zapněte to znovu z toho telefonu.
- **I počítače.** Chrome, Edge nebo Firefox na počítači je mohou přijímat bez instalace: na tom počítači
  stiskněte **Zapnout pro tento počítač**. Od verze **v2.8.1** neexistuje samostatný přepínač pro
  prohlížeče na počítači. Prohlížeč, který push blokuje (například Brave), to řekne a uvede, co změnit, místo aby
  potichu selhal.
- **Adresa pro telefony.** Vzdálený odkaz, nebo **Vlastní adresa https**, pokud před Toolkitem provozujete
  vlastní https (reverzní proxy se skutečným certifikátem). Obyčejná adresa http je odmítnuta —
  telefon by ji odmítl také.

## Řešení potíží

- **Tlačítko zůstává šedé.** Přečtěte si řádek ❌ nad ním: uvádí tu jedinou věc, kterou je třeba napravit.
- **„Oznámení jsou pro tento web v nastavení prohlížeče blokována — povolte je a zkuste to znovu“.** Jednou jste odpověděli Nepovolit. Povolte je v
  nastavení prohlížeče v telefonu pro adresu Toolkitu a pak se vraťte.
- **Telefon přestal dostávat zprávy.** Podívejte se na jeho řádek: zpráva, kterou se nepodařilo doručit, tam
  ukazuje důvod. Pokud push služba odběr telefonu odmítla (Apple hlásí
  *VapidPkHashMismatch*), telefon si ho sám obnoví, až příště otevřete Toolkit z jeho
  ikony *(v2.8.1)*. Pokud řádek zmizel, telefon zrušil svůj odběr — zapněte to znovu z toho
  telefonu.
- **iPhone nic neukazuje.** Ujistěte se, že jste Toolkit otevřeli z ikony na ploše a že
  ikona byla přidána ze vzdáleného odkazu https (ikona přidaná z domácí adresy http push přijímat
  nemůže).
