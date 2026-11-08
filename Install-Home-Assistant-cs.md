🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt) · [🇨🇳 简体中文](Install-Home-Assistant-zh) · [🇵🇱 Polski](Install-Home-Assistant-pl) · [🇭🇷 Hrvatski](Install-Home-Assistant-hr) · [🇸🇮 Slovenščina](Install-Home-Assistant-sl) · [🇳🇴 Norsk bokmål](Install-Home-Assistant-nb) · [🇲🇾 Bahasa Melayu](Install-Home-Assistant-ms) · [🇮🇳 தமிழ்](Install-Home-Assistant-ta)

# Instalace aplikace pro Home Assistant (doplněk)

Kompletní panel Toolkitu běžící jako aplikace v Home Assistantu. Je to pro něj skvělé místo:
Home Assistant běží nepřetržitě, takže plánování, bezpečnostní pojistky a záznam historie
fungují nonstop.

> **Potřebujete Home Assistant OS nebo Supervised.** Aplikace (doplňky) neexistují v **HA Container**
> ani **HA Core** — tam použijte místo toho balíček **[Docker](Install-Docker-cs)**. Jde o stejnou
> aplikaci.

> ### 📛 „Add-ons“ (doplňky) se nyní jmenují „Apps“ (aplikace)
> Home Assistant **2026.2** (únor 2026) přejmenoval **Add-ons** na **Apps** všude v
> rozhraní. Na jejich fungování se nic nezměnilo — jen popisky. Tato stránka používá nové
> názvy, staré uvádí v závorkách. Pokud je váš Home Assistant starší než 2026.2, hledejte
> **Add-ons** a **Add-on Store** všude tam, kde níže vidíte **Apps** a **App Store**.


> **Přecházíte z beta doplňku v2?** Beta repozitář se uzavírá. Přidejte oficiální repozitář uvedený níže, nainstalujte
> z něj **Lymow Toolkit** a pak beta doplněk zastavte a odinstalujte. Je to samostatný doplněk s vlastními daty, takže
> se v tom oficiálním jednou přihlaste — provozujte vždy jen jeden z těch dvou (oba používají hostitelskou síť).

## 1. Přidejte repozitář

1. V Home Assistantu přejděte do **Settings → Apps** a poté vyberte **Install app**.
   *(Před 2026.2: **Settings → Add-ons → Add-on Store**.)*
2. Otevřete nabídku **⋮** (vpravo nahoře) → **Repositories**.
3. Vložte tuto adresu URL a klikněte na **Add**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-downloads
   ```

**Zkratka:** [**otevřít obchod s aplikacemi na vašem vlastním Home Assistantu**](https://my.home-assistant.io/redirect/supervisor_store/)
— tento odkaz si adresu vaší instance zjistí sám, takže nemusíte nic psát. Funguje
i tehdy, když Home Assistant něco přesune jinam, což je přesně to, co se stalo ve
2026.2. Poté pokračujte krokem 2 výše.

## 2. Nainstalujte

Najděte v seznamu obchodu **Lymow Toolkit** — pokud se nezobrazí hned, obnovte stránku —
a klikněte na **Install**.

Aplikace se **stahuje hotová pro váš počítač** (od v2.1.7 se už nesestavuje na zařízení), takže první
instalace trvá při dobrém připojení minutu či dvě. Home Assistant při každé aktualizaci odstraní obraz
předchozí verze. Podporované architektury: `amd64`, `aarch64`, `armv7`.

## 3. Spusťte a otevřete

Klikněte na **Start**, poté na **Open Web UI** a přihlaste se svým účtem Lymow.

**„Přihlásit se přes Google“** a **„Přihlásit se přes Apple“** zde fungují bez dalšího nastavování — otevřou prohlížeč přímo na zařízení
uvnitř panelu (aplikace k tomu obsahuje Chromium), přihlásíte se v něm ke Googlu nebo Applu
a dokončí se to samo. Žádné kopírování a vkládání. U Applu použijte e-mail a heslo ke svému účtu Apple
a šestimístný kód. Poté viz **[První spuštění a přihlášení](First-Run-and-Sign-In-cs)**.

> **Na málo výkonném systému s Home Assistantem** (starší Raspberry Pi, malý virtuální stroj) může být přihlášení přes Google nebo Apple
> **pomalé nebo obtížné** — na zařízení běží skutečný prohlížeč a omezená paměť nebo pomalý disk
> mu mohou dělat potíže. Počítač, Mac nebo rychlejší stroj to zvládne snadno. Pokud se přihlášení přes Google
> na malém zařízení nezobrazí, **přihlaste se místo toho e-mailem a heslem** — to žádný
> prohlížeč nepotřebuje.

> **První nastavení po aktualizaci na v1.50.0** (vydání, které přidalo panel v postranní liště): pokud
> panel nebo entity vaší sekačky vypadají hned po aktualizaci špatně, otevřete **Nastavení → Home
> Assistant → Home Assistant a automatizace**, vypněte **Zapnout Home Assistant a automatizace** se zaškrtnutými položkami **zařízení sekaček a jejich entity** a **nástěnky a oblast Lawn**, pak ho znovu zapněte — a **v případě potřeby to
> několikrát zopakujte**, dokud se vše nezobrazí správně. Jde o jednorázové usazení po změně ingressu,
> ne o závadu vaší sekačky.

## Poznámky, které stojí za to znát

- **Dvě cesty dovnitř, obě funkční.** Od **v1.50.0** se Toolkit zobrazuje v postranní liště Home Assistantu
  (ingress): klikněte na něj a otevře se uvnitř HA s vaším přihlášením do Home Assistantu — žádný port, žádné druhé
  heslo, a funguje i přes vzdálený přístup Nabu Casa. Přímá adresa níže funguje dál
  přesně jako dřív a pro jednu věc ji stále potřebujete: pro QR odkaz pro telefon (telefon, který jej skenuje,
  není uvnitř Home Assistantu). Stará samostatná entita kamery je od v1.50.2 zrušena — živá
  kamera je v panelu Toolkitu a aktualizace starou entitu odstraní za vás.

- **Port 8787.** Aplikace běží ve vlastní síti hostitele Home Assistantu, takže cokoli ve vaší
  síti LAN se dostane přímo na `http://<home-assistant-ip>:8787` — právě díky tomu přístup z telefonu
  funguje hned po instalaci. Pokud port 8787 už používá jiná aplikace, Toolkit vezme další volný port a ponechá si ho a jeho
  odkazy ukazují ten skutečný *(v2.9)*. Panel Home Assistantu dostává vlastní port od Supervisoru. Obraz WiFi kamery
  pro prohlížeč na běžné stránce `http://` jde stejnou sítí přes porty **18788-18799** (UDP + TCP);
  v Home Assistant OS není co otevírat.
- **Nechte ji spuštěnou.** *Start on boot* je ve výchozím nastavení zapnuto. Plánovaná sekání a automatické
  obnovení po poruše běží z aplikace, takže pokud je zastavená, neprobíhají.
- **Vaše data zůstávají.** Přihlášení, nastavení a zálohy map jsou uloženy v trvalé datové složce
  aplikace a přežijí každou aktualizaci i opětovné sestavení.
- **Chcete i entity?** Tato aplikace je panel Toolkitu. Toolkit umí vaši sekačku *také* publikovat
  do Home Assistantu jako zařízení s přibližně 70 entitami a tlačítky a sestavit
  vám pro ni dashboard — viz **[Vaše sekačka v Home Assistantu](Home-Assistant-Entities-cs)**. Funguje to
  bez ohledu na to, zda Toolkit běží jako tato aplikace, nebo na jakémkoli jiném stroji.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** je další cesta k
  entitám; všechny tyto možnosti fungují vedle sebe, s jednou výhradou uvedenou níže.

> ### ⚠️ Jedno připojení na účet Lymow
> Cloud Lymow povoluje **jedno připojení na účet**. Pokud je současně přihlášena oficiální mobilní aplikace, druhá
> instalace Toolkitu (třeba NAS *a* tato aplikace) nebo jiná integrace
> zároveň, střídavě se navzájem odpojují. Toolkit to rozpozná a v záhlaví to jasně
> oznámí („tento účet používá jiná aplikace“), místo aby o spojení
> bojoval — řešením je ale provozovat **jeden** Toolkit a oficiální aplikaci zavřít, když ji
> nepoužíváte. Viz **[Řešení problémů](Troubleshooting-cs)**.

## Automatické aktualizace

Když vyjde nová verze, Home Assistant zobrazí na stránce doplňku tlačítko **Update** a
Toolkit zobrazí ⚠️ ve svém záhlaví.

Chcete-li aktualizovat bez jakéhokoli klikání, zapněte na stránce doplňku **Auto update**. **Watchdog**
vedle něj doplněk restartuje, pokud by se někdy zastavil — u sledované sekačky se vyplatí ho mít zapnutý.
**Verze v2.8.1 obojí jednou zapne** za vás (Home Assistant změnu potvrdí) a karta Aktualizace
v Toolkitu zobrazuje oba přepínače, takže je můžete zase vypnout.

Aktualizace doplňků patří Supervisoru, který už umí provádět je bezpečně, takže Toolkit
se zde sám neaktualizuje.

## Aktualizace

Když vyjde nová verze Toolkitu, Home Assistant zobrazí na stránce aplikace tlačítko **Update**.
Klikněte na něj — vaše přihlášení, nastavení a zálohy zůstanou zachovány.

## Odinstalace

Stránka aplikace → **Uninstall**. Tím se odstraní aplikace i její data. Chcete-li přestat sledovat i
repozitář: **⋮ → Repositories** → odeberte adresu URL.

## Potíže?

- **Toolkit se v obchodě nezobrazuje** → obnovte stránku a poté znovu načtěte prohlížeč. Ověřte,
  že adresa URL repozitáře byla přidána přesně tak, jak je uvedeno výše.
- **Instalace nebo aktualizace selže při stahování** → obvyklou příčinou je pomalé nebo přerušené
  připojení. Zkuste to znovu a skutečnou chybu najdete v logu aplikace.
- **Kontrola aktualizací nic neukáže a vlastní stránky Home Assistantu Úložiště nebo Logy se neotevřou**
  → disk Home Assistantu je nejspíš plný: pod 2 GB volného místa Home Assistant odmítá aktualizace doplňků.
  Otevřete Toolkit a podívejte se na **Rozšířená data → Počítač s Toolkitem**, kde je vidět volné místo na
  tomto disku. Verze před v2.1.7 nechávaly po každé aktualizaci jeden obraz; jednorázově je uvolníte z konzole
  Home Assistantu (`login`, poté `docker image prune -a -f`) a pak Home Assistant restartujte.
- **Web UI se neotevře** → ujistěte se, že je aplikace **Started**, a poté zkontrolujte její kartu **Log**.

Více v **[Řešení problémů](Troubleshooting-cs)**.
