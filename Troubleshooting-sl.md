🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt) · [🇨🇳 简体中文](Troubleshooting-zh) · [🇵🇱 Polski](Troubleshooting-pl) · [🇭🇷 Hrvatski](Troubleshooting-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Troubleshooting-nb) · [🇲🇾 Bahasa Melayu](Troubleshooting-ms) · [🇮🇳 தமிழ்](Troubleshooting-ta)

# Odpravljanje težav

Začnite tukaj. Večina težav spada v eno od teh skupin.

---

## Zemljevid je videti napačen ali na njem ni moje kosilnice

**Pred v1.49.1** je Toolkit, če zemljevid vaše kosilnice še ni prispel, lahko narisal **varnostno kopijo,
ki ste jo shranili prej** — včasih staro več mesecev — ne da bi jo kakor koli označil. Tega ne počne več:
varnostne kopije se uporabljajo samo za obnovitev. Če zemljevida ni mogoče prikazati, vam Toolkit zdaj pove, zakaj
(spanje, ponovno povezovanje, druga aplikacija drži povezavo vašega računa z oblakom ali potekla prijava),
in ko prikaže kopijo iz vašega računa Lymow, pove, kako stara je ta kopija.

**Manjkajoča ikona kosilnice** na sicer pravilnem zemljevidu je bila ločena napaka, prav tako odpravljena v v1.49.1:
kosilnica, parkirana v izhodišču svojega zemljevida, je svoj položaj sporočala na način, ki ga je zemljevid zavrgel. Če ikone
po posodobitvi še vedno ni, zemljevid zdaj napiše, da položaj ni bil sporočen — nekatere
kosilnice ga sporočajo samo med košnjo.

## »Refresh Token has expired« / Toolkit je videti povezan, a nič ne deluje

Vaša prijava v Lymow je potekla. Oblak Lymow vsaki prijavi določi življenjsko dobo približno enega meseca in
tukaj je ni mogoče podaljšati.

**Od v1.49** Toolkit to pove in sam prikaže zaslon za prijavo, z že izpolnjenim e-poštnim naslovom in
regijo — prijavite se in končano. Ko ste tam, odkljukajte **Ostani prijavljen** in ne bo več
spraševal ([kako je to zaščiteno](First-Run-and-Sign-In-sl)).

**Na v1.48.2 in starejših** vam tega ni mogel sporočiti: seznam kosilnic se ni naložil, gumbi niso naredili ničesar,
rešitev pa je bila **Odjava** (zgoraj desno) in ponovna prijava — edino dejanje, ki je počistilo shranjeno
prijavo.

**Na v2.8.1** jo je kosilnica, ki je zaspala (ustavljena, ni česa zajeti), lahko znova skrila: v glavi je pisalo
**brez povezave** ali **spi** ali **povezava ni uspela: CloudAuthExpired**, zaslon za prijavo pa se ni nikoli pojavil.
**Od v2.8.2** se zaslon za prijavo pojavi ne glede na to, kako Toolkit to izve — tudi prek
povezave od zunaj, kjer se prijava z Googlom in Applom odpre znotraj strani — z vklopljenim **Ostani prijavljen** pa vas
Toolkit znova prijavi sam, tudi med delovanjem.

Na kosilnico to ne vpliva in vaša shranjena povezava od zunaj deluje naprej, tako da se lahko prijavite
od koder koli.

## 🌐 Nadzorne plošče sploh ne morem odpreti

**1. Ali sploh teče?**

| Platforma | Preverjanje |
|---|---|
| Windows | `Get-Service LymowToolkit` v PowerShellu — ali uporabite ikono **Lymow Tray** |
| Linux | `sudo systemctl status lymow` v terminalu |
| macOS | je okno Terminala z `./lymow` še odprto? |
| Docker | `docker compose ps` in `docker compose logs --tail 50` |
| Home Assistant | na strani dodatka mora pisati **Started** (Zagnano) |

**2. Ali ga doseže sam gostiteljski računalnik?**

```bash
curl -v http://localhost:8787
```

- **Lokalno deluje, z drugih naprav ne** → požarni zid ali napačen IP → razdelek spodaj.
- **Tudi lokalno ne deluje** → preverite dnevnike:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / zavihek **Log** (Dnevnik) dodatka
  - Poiščite `Uvicorn running on http://0.0.0.0:8787` — če te vrstice ni, se Toolkit nikoli
    ni zagnal, napaka nad njo pa pove, zakaj.

**3. Uporabljate Docker in deluje na `localhost`, s telefona pa je povezava zavrnjena?**
Skoraj zagotovo uporabljate napačno datoteko compose. Linux/NAS/Pi uporabljajo `docker-compose.yml`;
macOS/Windows Docker Desktop uporabljata `docker-compose.desktop.yml`. Glejte
**[Namestitev z Dockerjem](Install-Docker-sl)**.

---

## 📱 Deluje na računalniku, s telefona pa ne

1. **Pravi naslov?** Uporabite **LAN IP** računalnika, ne `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Sistemske nastavitve → Wi-Fi → Podrobnosti (macOS).
2. **Isto omrežje Wi-Fi?** Telefoni radi neopazno preklopijo na mobilne podatke ali na omrežje za goste, ki je
   ločeno od preostalega LAN-a.
3. **Požarni zid** — običajni krivec:
   - **Linux:** `sudo ufw status verbose`; če 8787 ni dovoljen:
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
   - **Windows:** sprejmite poziv Dockerja/Windows ali v PowerShellu s skrbniškimi pravicami zaženite:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`
     (Namestitveni program `.msi` ta pravila doda namesto vas — če ste jih odstranili, jih s tem vrnete.
     18788-18799 prenaša sliko kamere Wi-Fi do brskalnikov na drugih računalnikih v vašem omrežju.)
   - **macOS:** Sistemske nastavitve → Omrežje → Požarni zid → dovolite dohodne povezave.

---

## 🔑 Težave s prijavo

**Moje kosilnice ni na seznamu.**
V devetih primerih od desetih je kriva **napačna regija**. V glavi uporabite **Odjava** → **Odjava iz te naprave**, nato se znova prijavite
in izberite **ZDA vzhod (Ohio) — Amerike**, **Evropa (Irska)**, **Azija in Pacifik (Sydney)**, **Azija in Pacifik (Hongkong)** ali **Azija in Pacifik (Singapur)** — tisto, v kateri je bil ustvarjen vaš račun Lymow.

**Prijava z Googlom ali Applom se ne dokonča.**
- Gledate s **telefona ali drugega računalnika**? Brskalnik za prijavo teče na **računalniku
  s Toolkitom**, zato upravitelj gesel na vašem telefonu ne more samodejno izpolniti gesla — enkrat ga vtipkajte.
- **Apple s telefona ali drugega računalnika:** uporabite e-poštni naslov in geslo svojega računa Apple ter
  6-mestno kodo. Applova možnost **Prijava z iPhonom** se ponudi samo, ko se prijavljate neposredno
  na računalniku s Toolkitom.
- Da se okno za prijavo **zapre samo**, je normalno. Vrnite se na zavihek Toolkita; običajno
  ste že prijavljeni.
- Na **Linux strežniku brez zaslona** prijava uporablja Chromium na samem strežniku. Če ga ni bilo mogoče namestiti,
  raje uporabite **e-pošto/geslo** — ne potrebuje ničesar od tega.
- Glejte **[Prvi zagon in prijava](First-Run-and-Sign-In-sl)**.

**Pozabljeno geslo nadzorne plošče.**
Na zaklenjenem zaslonu uporabite **Ste pozabili geslo?**. Geslo se počisti, da lahko nastavite novo, zaradi
varnosti pa se Toolkit odjavi tudi iz vašega računa Lymow — tako nihče ne more do vaše kosilnice samo
z novim geslom. Nato se znova prijavite v Lymow; vaši zemljevidi, varnostne kopije in nastavitve ostanejo.

Dokler se znova ne prijavite v Lymow, so načrtovane košnje in varovala ustavljeni.

---

## 🔌 »Ta račun uporablja druga aplikacija« / povezava se kar naprej prekinja

**Oblak Lymow dovoli eno povezavo na račun.** Če so hkrati prijavljeni uradna aplikacija za telefon, druga
namestitev Toolkita (recimo NAS *in* dodatek za Home Assistant) ali druga integracija, se
izmenično mečejo s povezave.

Toolkit to zazna in obvlada mirno — to pove v glavi, popusti, namesto da bi se boril
za povezavo, in vsak izpad zabeleži v **Dnevnik dogodkov**. Ukazi, kot je preklop luči, prestanejo kratek
izpad, namesto da bi spodleteli.

**Rešitev:** poganjajte **en** primerek Toolkita in zaprite uradno aplikacijo Lymow, ko je
dejavno ne uporabljate.

Glava tudi loči **»ponovno povezovanje s kosilnico…«** od zdrave povezave v mirovanju, tako da lahko
ločite resnično težavo od tihe povezave.

---

## 🎯 Območje se kosi z napačnim vzorcem ali nastavitvami

Pred v1.50.3 je zagon košnje lahko neopazno izbrisal del shranjenih nastavitev območja na
kosilnici (kosilnica nastavitve območja zamenja v celoti, Toolkit pa je zapisal le del njih) —
območje s kotom po meri je zato kosilo z globalnim vzorcem. v1.50.3 popravi zapisovanje, a območje,
ki je bilo že izbrisano, ostane izbrisano, dokler ga ne zapišete znova: **odprite nastavitve tega območja in
enkrat pritisnite Shrani**. Dnevnik dogodkov nato pokaže »Nastavitve območja poslane« in »Nastavitve območja potrjene na
kosilnici« z vsem, kar bo območje dejansko uporabljalo.

## 📷 Kamera se ne zažene

1. **Je kosilnica budna?** Kosilnica, ki spi na postaji, ne more napajati kamere. Zbudite jo in poskusite
   s kosilnico **zunaj postaje**.
2. **Wi-Fi ali 4G.** Brezplačna pot kamere prek Wi-Fi deluje samo, ko je **Toolkit v istem
   omrežju kot kosilnica**. Če je nameščen drugje, kamera vedno uporablja **4G — mobilne podatke**.
   Vrstica stanja pove, katero pot uporabljate.

2b. **VAŠ USMERJEVALNIK MORA DOVOLJEVATI MULTICAST.** To je daleč najpogostejši vzrok za »kamera Wi-Fi
   se nikoli ne poveže, vedno preklopi na 4G« — in je videti natanko kot pokvarjena kamera, v
   Toolkitu **in** v uradni aplikaciji Lymow. Kamera Wi-Fi je **neposredna povezava med vašim
   telefonom/računalnikom in kosilnico**, ki se najdeta prek **multicasta** (mDNS). Če vaš usmerjevalnik
   multicast med brezžičnimi napravami blokira ali obrezuje, se nikoli ne srečata in slika se nikoli
   ne zažene. Na usmerjevalniku preverite naslednje (imena se razlikujejo glede na znamko):

   | Nastavitev | Nastavite na |
   |---|---|
   | **Enable multicast routing** (usmerjanje multicasta; LAN → IPTV) | **Enable** (vklopljeno) |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** (vklopljeno) |
   | Default IGMP version (privzeta različica IGMP) | IGMP v3 |
   | Enable Fast Leave | Enable (vklopljeno) |

   Delujoč primer (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Izklop IGMP Snooping pokvari kamero
   Wi-Fi** — biti mora VKLOPLJEN, skupaj z usmerjanjem multicasta.

   Prepričajte se tudi, da sta kosilnica in vaš telefon/računalnik v **istem omrežju** — ne v omrežju za goste ali
   omrežju IoT, ki ga večina usmerjevalnikov namerno loči od vsega drugega.

   Ko se to zgodi, z vašo kosilnico ali Toolkitom ni nič narobe: **4G deluje naprej**, ker
   gre prek oblaka in ne prek vašega lastnega omrežja.

2c. **ŠIBEK signal Wi-Fi je druga težava.** Če Toolkit napiše *»WiFi šibek (… dBm)«* z odčitkom **-75 dBm** ali manj, vam nobena nastavitev usmerjevalnika ne bo pomagala — lastni
   Wi-Fi kosilnice je prešibak, da bi tam, kjer stoji, prenašal video. Približajte kosilnico, dodajte
   dostopno točko / ojačevalnik blizu trate ali za kamero uporabite 4G. (Telemetrija in ukazi so
   majhni in prestanejo šibko povezavo še dolgo potem, ko se video ustavi.)
3. **Vsiljena izbira.** Kontrolnik **Povezava kamere** (Samodejno / WiFi / 4G) vam omogoča izbiro. Če vaša
   kosilnica vedno deluje samo prek mobilnega omrežja, nastavite **4G**. Izbira velja za posamezno kosilnico in je skupna
   zavihku Daljinsko, kameri na Pregledu in mreži, na vsaki napravi, s katere se prijavite.
3b. **Zavrnjena slika pove, zakaj.** Ko Toolkit slike prek WiFi ne prikaže, stanje
   navede razlog — na primer, da kosilnica še ni sporočila svojega naslova, zapis v oblaku pa
   pripada drugi kosilnici — in sam poskusi znova, ko se kosilnica odzove.
   Splošni nasvet »isto omrežje / multicast« se pojavi samo, ko se ni odzvalo nič.
3c. **»WiFi prek Toolkita« je posrednik** (v2.1.8). Zunaj doma, prek Home Assistanta ali Nabu Casa ali ko se
   neposredna povezava ni vzpostavila, Toolkit kamero pridobi prek vašega domačega omrežja in vam jo posreduje.
   Če je zavrnjen, stanje prikaže razlog samega Toolkita —
   na primer poln podatkovni disk (Toolkit navede svoj prosti prostor). iPhone, ki prikazuje **»Tapnite
   za zagon slike v živo«**, pomeni, da je telefon sam blokiral samodejno predvajanje (način za varčevanje z energijo): tapnite. Računalnik
   z Windows, iPhone ali iPad na navadni strani `http://` posredovano sliko dekodira z lastnim dekoderjem Toolkita znotraj strani
   *(v2.9)*, prek iste povezave kot stran — dodatnih vrat ni treba odpirati.
4. **Sam enkrat poskusi znova** prek 4G, nato jasno pove, da se ni mogel zagnati, namesto da bi se
   vrtel v nedogled. Prenos, ki se prekine sredi predvajanja, napiše **»Povezava izgubljena · čakanje…«**.
5. **Na macOS ali Linuxu pred v1.44.0 kamera Wi-Fi sploh ni nikoli delovala.** Komponenta, ki jo
   potrebuje (ffmpeg), ni bila nameščena, zato je neopazno preklopila na **4G — mobilne podatke**, v vsaki
   seji. Posodobitev to odpravi — od v1.50.2 pa se ffmpeg sploh ne uporablja več: kamera Wi-Fi teče na
   veliko manjšem pomočniku (go2rtc), ki ga namesti namestitveni program in vam pove, če tega ne more.
6. **Na macOS namestite s `sudo`.** Brez tega Toolkit teče kot navadna aplikacija v ozadju,
   macOS pa takim aplikacijam prepreči dostop do naprav v vašem lastnem omrežju — kamera odpove z
   **»No route to host«**, čeprav je kosilnica dosegljiva. Glejte
   **[Namestitev na macOS](Install-macOS-sl)**.

Od v1.44.0 Toolkit pove, *zakaj* kamera ni delovala, namesto da bi vedno krivil Wi-Fi — manjkajoča
komponenta, nedosegljiva kosilnica in zavrnjen prenos se zdaj izpišejo različno.

Glejte **[Zavihek Daljinsko](Remote-Tab-sl)**.

---

## 🌍 Koda QR prikazuje samo moj lokalni naslov IP

Telefonski zaslon prikazuje `http://192.168.x.x:8787`, povezava za dostop od zunaj pa se nikoli ne pojavi.

Povezava od zunaj potrebuje majhen pomožni program. Na Windows, v Dockerju in Home Assistantu je že vključen,
pri namestitvi na **Linux ali macOS** pa se prenese — če se ta prenos ni dokončal, se dostop
od zunaj nikoli ni mogel zagnati. Pred **v1.46.3** tega ni nič povedalo, zato je bilo videti, kot da je
povezava le počasna.

**Posodobite na v1.46.3 ali novejšo.** Toolkit pomočnika namesti sam ob zagonu in vsakič, ko
dostop od zunaj znova vklopite, pred uporabo preveri, ali deluje, telefonski zaslon pa zdaj pove,
ali se prenaša ali zakaj se ne more zagnati. Ročno ni treba nameščati ničesar.

Preverite še dve stvari: za ustvarjanje povezave morate biti **prijavljeni v svoj račun Lymow**,
stikalo **Dostop od zunaj** (zraven gumba QR) pa mora biti vklopljeno. Vse podrobnosti v
**[Oddaljeni dostop in telefon](Remote-Access-and-Phone-sl)**.

---

## 🔁 Oznaka Dostop od zunaj utripa med Zagon in Storitev ne teče

Oznaka ob stikalu **Dostop od zunaj** se vsakih nekaj sekund izmenjuje med ⌛ Zagon in ❌ Storitev ne teče,
naslov mower-xxxx pa se na vašem telefonu še vedno odpre.

Pred **v2.7.0** je posrednik hranil le en ključ na račun Lymow. Če sta bila v isti račun prijavljena dva
Toolkita — dodatek za Home Assistant in računalnik ali nov računalnik, medtem ko stari še teče — je vsak drugega
približno vsakih 30 sekund vrgel s posrednika, vaš naslov pa je deloval prek tistega, ki ga je v tistem
trenutku držal. Toolkit, ki je utripal, je bil tisti, ki je bil zavrnjen.

**Posodobite na v2.7.0 ali novejšo.** Oba Toolkita zdaj ostaneta registrirana, oznaka pa pove, kaj se dejansko
dogaja: **Posrednik je zavrnil ključ — ponovna registracija** se popravi sam v približno 30 sekundah; **Naslov
uporablja drug Toolkit na tem računu** pomeni, da vaš naslov drži drugi Toolkit (hkrati ga lahko le
eden, ta pa znova preveri vsakih 30 sekund); **Posrednik nedosegljiv** pomeni, da ta računalnik trenutno ne doseže
strežnika posrednika. Če ste želeli poganjati samo en Toolkit, se odjavite iz tistega — ali ga odstranite —, ki ga ne
uporabljate več. Vse podrobnosti v **[Oddaljeni dostop in telefon](Remote-Access-and-Phone-sl)**.

---

## 🗓️ Načrtovana košnja se ni izvedla

Po verjetnosti:

1. **Toolkit ni tekel** — računalnik izklopljen, v spanju, storitev ustavljena, vsebnik ne teče.
   Urniki se sprožijo z *vašega računalnika*. To je vzrok številka ena.
2. **Časovni pas** — **Nastavitve → Časovni pas** (svoj razdelek od v1.45.0); urniki se sprožijo ob
   tem lokalnem času, ne po časovnem pasu brskalnika ali računalnika, na katerem teče Toolkit.
3. **Kosilnica se ni mogla zagnati** — na postaji z napako, prazna baterija ali dež, ko je »Košnja v dežju«
   izklopljena.
4. **Povezano opravilo istega dne** je še čakalo, da se prejšnja košnja konča.
5. **Spor za povezavo** — glejte razdelek zgoraj.

**Dnevnik dogodkov** v **[Napredni podatki](Advanced-Data-Tab-sl)** pove, kateri vzrok je bil.

---

## 🌱 Svežina / Koledar je videti napačen ali počasen

**Ob prvem odprtju traja nekaj časa.** Bere vašo **pravo** zgodovino košenj iz oblaka Lymow,
stran za stranjo. Ogreje se takoj, ko se povežete, in nato hrani predpomnilnik. Če pustite
Toolkit teči, ostane ogret.

**Območje, ki sem ga pokosil, je še vedno rdeče.** Svežina upošteva samo območja, za katera je **dokončana** košnja dejansko
sporočila, da jih je pokosila — nikoli ne ugiba. Prekinjena košnja ali košnja, ki ni sporočila seznama območij,
ne obarva ničesar. To je namerno: preveč optimistična zelena je slabša od zastarele rdeče.

**Vse je zeleno / vse je rdeče.** Preverite pragove v dneh v
**[Nastavitve](Settings-Tab-sl)** in poskusite preklopiti **Napredno** (ki vključi vse kosilnice v
računu). Če je še vedno očitno narobe, je to vredno
[prijaviti](Reporting-Bugs-and-Security-sl).

---

## 🖌️ Barvanje pokošene površine je videti napačno

- **Skoraj nič ni pobarvano, čeprav napredek kaže 50-60 %?** To je bila napaka, odpravljena v
  **v1.45.1** — [posodobite](Updating-sl). Pred tem je Toolkit poročilo kosilnice risal kot tanko
  sled točk namesto površin, ki jih opisuje, zato so se zapolnili le ozki pasovi, odprta
  trata pa je bila videti nedotaknjena.
- **Barvanje je videti veliko tanjše kot prej?** To je namerno, od **v1.45.2**. Prej je bilo
  narisano približno štirikrat preširoko — pas, širok približno 1,7 m, za kosilnico, ki kosi 16 palcev (41 cm) — kar
  je prekrilo vrzeli. Zdaj je narisano v dejanski širini košnje kosilnice, zato se izpuščeni pasovi in prekrivanja pokažejo
  pošteno. Sama zapolnjena pokošena površina je nespremenjena; prihaja neposredno s kosilnice.
- **Povsod zeleno, razen nekaj zaplat znotraj območja?** Te zaplate so pravilne — kosilnica
  sporoča dele, ki jih je morala izpustiti (ovire, tla, do katerih ni mogla priti), Toolkit pa jih
  prikaže, namesto da bi se pretvarjal, da je območje v celoti pokošeno.
- **Dokončano območje zdaj kaže vrzeli, kjer je bilo prej v celoti zeleno?** To je namerno, od
  **v1.48.2**. Dokončanje območja je prej zapolnilo njegovo celotno obliko, s čimer so bila pobarvana tla, do katerih
  kosilnica dejansko nikoli ni prišla. Zemljevid zdaj prikaže samo tisto, za kar je kosilnica sporočila, da je pokosila, zato je
  dokončano območje lahko videti lisasto — in kjer je, je lisasta tudi trata.
- Prikazuje **trenutno sejo košnje** in se **samodejno izbriše, ko se začne nova košnja** —
  iz Toolkita, uradne aplikacije ali urnika.
- **Gumb 🗑️** jo trajno izbriše do naslednje košnje; izbris ostane tudi po ponovnem zagonu.
- Izklop stikala **Pokošeno** jo samo **skrije** — beleženje se nadaljuje.
- Barva se nanaša samo tam, kjer kosilnica dejansko kosi, zato so kanali modri, prepovedana območja
  pa ostanejo prazna. To je pravilno, ne napaka.

---

## ⏸️ Kosilnica se kar naprej ustavlja (ali se nikoli ne ustavi)

**Na enem mestu se nenehno ustavlja.** To mesto vam sporoča nekaj resničnega — preverite ga na
**[Toplotna karta povezave in Toplotna karta natančnosti](RTK-and-Link-Heat-Maps-sl)**. Če kosilnica tam na svoji kameri
res dobro sledi poti, nastavite to območje ali kanal na **Samo ob popolnem izpadu (prezri šibko)** ali **Tukaj nikoli ne
ustavi** (varovalo povezave) ali mu določite ohlapnejšo mejo natančnosti. Nastavite to za *tisto mesto*, ne globalno.

**Ustavi se v trenutku, ko se košnja začne, čeprav je nastavljeno »Preskoči blizu postaje«.** Odpravljeno v v1.41. Dve
ločeni napaki: nastavitev se na postaji nikoli ni uporabila, vrednost varovala natančnosti pa se nikoli ni
shranila, zato se je ob vsaki ponovni povezavi in ponovnem zagonu ponastavila na 0. Posodobite, nato preverite, ali je vrednost
po ponovnem zagonu še vedno nastavljena.

**Noče zapustiti postaje.** Če je postaja v garaži, skednju ali tesno ob hiši, sta
fiks in radijska povezava prav tam slaba. Od v2.14.11 varovalo natančnosti samo od sebe preskoči kanal do postaje in
vožnjo od postaje do prvega dobrega fiksa; za vse, kar je dlje od tega, ali za varovalo povezave povečajte **Preskoči blizu
postaje** — obe varovali ga imata, do 15 m.

**Nadaljujem košnjo, pa se takoj spet ustavi.** Pred v2.14.11 je varovalo RTK znova ustavilo kosilnico, ki ste jo pravkar nadaljevali,
medtem ko je bil fiks še slab — tudi iz uradne aplikacije. Od v2.14.11 ukaz Nadaljuj varovalo umakne, dokler signal
spet ni dober; posodobite.

**Ustavila se je nekaj sekund po odhodu s postaje, na zaslonu je pisalo »Samo GPS«, uradna aplikacija pa je kazala
Fiksno.** Pred v2.2.2 je varovalo natančnosti presojalo samo zastavico položaja kosilnice, ta zastavica pa
5 do 30 sekund po vsakem odhodu kaže Samo GPS, medtem ko sprejemnik RTK ostaja Fiksno s
centimetrsko natančnostjo. Od v2.2.2 sodba temelji na obeh odčitkih, zato posodobite. Če se
še vedno dogaja, odprite dnevnike RTK: vrstica s **Kak. fiksa** 1 in **RTK** 2 je tisti kratkotrajni preskok, za katerega jamči
sprejemnik; vrstica s **Fiks** 0 ali 1 in **RTK** 0 je resnična izguba fiksa na tistem mestu.

**Nastavil sem ohlapno mejo, pa se še vedno ustavlja.** V različicah pred v1.39 je zelo slab odčitek povzročil, da je
Toolkit hkrati upošteval večino posesti in uporabil najstrožjo mejo, ki jo je kjer koli našel, zato
ohlapna meja, nastavljena prav za tisto mesto, nikoli ni mogla začeti veljati. Posodobite. Preverite tudi, da nič, kar se *prekriva*
s tistim mestom, nima strožje nastavitve — najstrožja vedno zmaga.

**Nikoli se ne ustavi.** Preverite, ali je glavno stikalo varovala v oknu ⚙️ vklopljeno in ali Toolkit
dejansko teče — varovala delujejo samo, dokler teče.

**Naključni premori, obe varovali RTK izklopljeni, nič iz uradne aplikacije, Nadaljuj vedno deluje.** To je bilo
pravilo upora. Kosilnica sporoči »Obtičala — reševanje« vsakič, ko zapelje vzvratno in se obrne, da bi se izognila
nečemu, in vsaka različica pred v2.2.3 jo je ustavila v trenutku, ko se je to stanje pojavilo — s tem je prekinila
manever, ki bi ga kosilnica dokončala sama — in z izklopljenim samodejnim nadaljevanjem je nato obstala v stanju Začasno ustavljeno brez
kode napake (torej brez obvestila v aplikaciji). Mesta s slabim RTK to poslabšajo: kosilnica tam bolj zanaša in
zdrsava. Od v2.2.3 pravilo kosilnici najprej da **30 sekund**, da se reši sama, tako kot to počne uradna
aplikacija. Posodobite, nato odprite dnevnik dogodkov: vsaka vrstica **Košnja začasno ustavljena** (🟡) pove, **kdo jo je ustavil**
— Toolkit (in katero pravilo, varovalo ali gumb) ali »NI ukazal Toolkit«, kar pomeni, da se je
kosilnica ustavila sama ali jo je ustavila druga aplikacija. Od v2.8.0 isto pove vsak zagon (🟢) in vsako nadaljevanje (🟣). To vrstico preberite najprej pri vsakem premoru, ki ga
niste pričakovali.

## 🎮 Daljinsko upravljanje je končalo mojo košnjo

Odpravljeno v v1.41. Izhod iz ročnega upravljanja je prej preklical košnjo in zavrgel njen napredek. Zdaj
košnjo **začasno ustavi**, tako da pritisnete **Nadaljuj** in se nadaljuje.

Od v2.2.3 se ta premor zgodi samo, ko je bila kosilnica res v daljinskem upravljanju. Dejanja Home Assistanta
ustavi, na postajo in prekliči kosilnico za vsak primer tudi vzamejo iz daljinskega načina, in pred v2.2.3 je ta
korak ustavil kosilnico, ki je preprosto kosila. Dnevnik dogodkov napiše bodisi **Izhod iz daljinskega upravljanja — košnja začasno ustavljena (ne preklicana), pritisnite Nadaljuj**
bodisi **Izhod iz daljinskega upravljanja — košnja ni bila začasno ustavljena**.

**Od v2.8.2** kosilnico iz daljinskega upravljanja vzame samo izhod z **zavihka Daljinsko** — premikanje med
drugimi zavihki tega ne počne več, zato kosilnica, ki jo nekdo vozi iz uradne aplikacije, ostane pri miru. Kosilnica, ki jo je
Toolkit dal v daljinsko upravljanje in jo nato pustil (stran se je zaprla, telefon se je zaklenil, omrežje je izpadlo),
se iz njega vzame po približno minuti: **Izhod iz daljinskega upravljanja — nihče je ni vozil ali gledal njene kamere (stran, ki jo je upravljala, je izginila)**,
tekoča košnja pa se začasno ustavi, nikoli prekliče.

## 🔒 »Preverjanje posodobitev ni uspelo — certificate verify failed«

Odpravljeno v **v1.48.2**. Če uporabljate starejšo različico, boste morali enkrat posodobiti ročno (prenesite
namestitveni program iz [najnovejše izdaje](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest));
nato posodobitve v aplikaciji delujejo normalno.

Toolkit se je lahko prijavil, prikazal vašo kosilnico in brezhibno deloval, a vseeno ni mogel preveriti ali namestiti
posodobitev zaradi napake certifikata — njegovo lastno sporočilo pa je neuporabno namigovalo, da sta kriva protivirusni program ali posredniški strežnik.
Običajno ni bil kriv ne eden ne drugi. Različni deli Toolkita so internetne certifikate preverjali
na različnih seznamih, del za posodobitve pa je uporabljal seznam, ki je na nekaterih namestitvah prazen.
Vsaka povezava zdaj uporablja isti preverjeni seznam, **dodan k vsemu, čemur vaš računalnik že
zaupa**, zato nič, kar je delovalo prej, ne preneha delovati.

Če vaše delovno mesto ali protivirusni program res pregleduje varne povezave, njegovega certifikata ni na
nobenem standardnem seznamu. Shranite ta certifikat v datoteko in **`LYMOW_CA_BUNDLE`** nastavite na njeno pot:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"`, nato znova zaženite
  storitev Lymow.
- **Linux/macOS:** v okolje storitve dodajte `LYMOW_CA_BUNDLE=/path/to/root.pem` in jo znova zaženite.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem`, z datoteko znotraj vaše vpete mape `./data`.

Če datoteke ni mogoče prebrati, Toolkit to pove, namesto da bi jo tiho prezrl.

---

## ⚙️ Nastavitev se ne ohrani

- **Nastavitve zemljevida zahtevajo kosilnico v mirovanju.** Kot košnje, razmik, vrstni red košnje, krogi po obodu in
  podobne se zapišejo v zemljevid, kosilnica pa ne sme kositi.
- **Preverite, kam ste shranili.** Nič izbranega = **vsa območja**. Izbrana območja = Shrani vpraša
  **Izbrana območja** (samo ta območja) ali **Vsa območja** (vsako območje). Če se zdi, da se nastavitev »vrne nazaj«,
  morda gledate drugo območje od tistega, v katero ste shranili. Glejte **[Nastavitve košnje](Cutting-Settings-Explained-sl)**.
- **Nastavitve posameznih območij so shranjene na kosilnici**, zato veljajo ne glede na to, ali Toolkit
  teče. **Preglej konfiguracijo zemljevida (razmik poti itd.)** (Napredni podatki → Pregled polj firmwara) za vsako območje navede, kaj hrani
  samo in s čim bo kosilo.
- Vsak zapis v zemljevid se **prebere nazaj in potrdi**. Če se ni uveljavil, vam Toolkit to pove,
  namesto da bi trdil, da je uspelo.

---

## 🪟 Windows Defender je označil namestitveni program

Stari nepodpisani namestitveni program **`.exe`** je lahko sprožil lažno opozorilo (pogosto `Trojan:Script/Wacatac.H!ml`), znano
posebnost strojnega učenja, ki prizadene nepodpisane namestitvene programe v vsej panogi. `.exe` ni več objavljen: prenesite
**`.msi`**, ki ga Defender pusti pri miru. Glejte **[Namestitev na Windows](Install-Windows-sl)**.

---

## Različica kaže 0.0.0

Pri namestitvi ali gradnji vsebnika je šlo nekaj narobe. Znova namestite iz
[najnovejše izdaje](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest) in če
težava ostane, jo [prijavite](Reporting-Bugs-and-Security-sl).

---

## Še vedno ne gre?

1. Zabeležite svojo **različico** (glava) in **Dnevnik dogodkov** — **⬇️ Prenesi (.txt)** — iz
   **[Napredni podatki](Advanced-Data-Tab-sl)**.
2. Vprašajte v [skupini na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) ali odprite
   [prijavo težave](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
3. **Ne lepite** prijavnih podatkov svojega računa ali surovih podatkov zemljevida/GPS nikamor javno.
