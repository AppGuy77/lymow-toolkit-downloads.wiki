🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt) · [🇨🇳 简体中文](Troubleshooting-zh) · [🇵🇱 Polski](Troubleshooting-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Troubleshooting-sl) · [🇳🇴 Norsk bokmål](Troubleshooting-nb) · [🇲🇾 Bahasa Melayu](Troubleshooting-ms) · [🇮🇳 தமிழ்](Troubleshooting-ta)

# Rješavanje problema

Počnite ovdje. Većina problema spada u jednu od ovih skupina.

---

## Karta izgleda pogrešno ili na njoj nema moje kosilice

**Prije v1.49.1**, ako vlastita karta vaše kosilice još nije stigla, Toolkit je mogao iscrtati **sigurnosnu kopiju
koju ste ranije spremili** — ponekad staru i nekoliko mjeseci — a da ništa nije upozoravalo na to. To više ne čini:
sigurnosne kopije koriste se samo za vraćanje. Ako se karta ne može prikazati, Toolkit vam sada kaže zašto
(kosilica spava, ponovno se povezuje, druga aplikacija drži vezu s oblakom vašeg računa ili je prijava istekla),
a kad prikazuje kopiju s vašeg računa Lymow, navodi koliko je ta kopija stara.

**Nedostajuća ikona kosilice** na inače ispravnoj karti bila je zasebna pogreška, također ispravljena u v1.49.1:
kosilica parkirana u ishodišnoj točki svoje karte javljala je svoj položaj na način koji je karta odbacivala. Ako ikone
ni nakon ažuriranja nema, karta će sada reći da nikakav položaj nije javljen — neke kosilice ga javljaju samo tijekom košnje.

## „Refresh Token has expired” / Toolkit izgleda povezano, ali ništa ne radi

Vaša prijava u Lymow je istekla. Oblak tvrtke Lymow svakoj prijavi daje vijek trajanja od otprilike mjesec dana
i ništa ovdje ga ne može produljiti.

**Od v1.49** Toolkit vam to kaže i sam prikazuje zaslon za prijavu, s već upisanom e-poštom i
regijom — prijavite se i gotovo. Kad ste već ondje, označite **Ostani prijavljen** i više vas neće
pitati ([kako je to zaštićeno](First-Run-and-Sign-In-hr)).

**Na v1.48.2 i starijima** nije vam to mogao reći: popis kosilica nije se učitao, gumbi nisu ništa radili,
a rješenje je bilo **Odjava** (gore desno) i ponovna prijava — jedina radnja koja je brisala spremljenu
prijavu.

**Na v2.8.1** kosilica koja je zaspala (zaustavljena, nema se što snimati) mogla je to ponovno sakriti:
zaglavlje je pokazivalo **izvan mreže** ili **spava**, ili **povezivanje nije uspjelo: CloudAuthExpired**, a zaslon za prijavu
nikad se nije pojavio. **Od v2.8.2** zaslon za prijavu pojavljuje se kako god Toolkit to sazna — i preko
veze izvan doma, gdje se prijava putem Googlea i Applea otvara unutar stranice — a uz **Ostani prijavljen**
Toolkit vas sam ponovno prijavljuje, čak i dok radi.

Na kosilici se ništa ne mijenja, a vaša spremljena veza izvan doma i dalje radi, pa se možete prijaviti
s bilo kojeg mjesta.

## 🌐 Nadzorna ploča mi se uopće ne otvara

**1. Radi li uopće?**

| Platforma | Provjera |
|---|---|
| Windows | `Get-Service LymowToolkit` u PowerShellu — ili upotrijebite ikonu **Lymow Tray** |
| Linux | naredba `sudo systemctl status lymow` |
| macOS | je li prozor Terminala s `./lymow` još otvoren? |
| Docker | `docker compose ps` i `docker compose logs --tail 50` |
| Home Assistant | stranica dodatka mora pokazivati **Started** |

**2. Može li ga dosegnuti samo računalo na kojem radi?**

```bash
curl -v http://localhost:8787
```

- **Radi lokalno, ne radi s drugih uređaja** → vatrozid ili pogrešna IP adresa → odjeljak u nastavku.
- **Ne radi ni lokalno** → provjerite zapisnike:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / kartica **Log** dodatka
  - Potražite `Uvicorn running on http://0.0.0.0:8787` — ako tog retka nema, Toolkit se nikad nije
    pokrenuo, a pogreška iznad njega kaže zašto.

**3. Koristite Docker i radi na `localhost`, ali s telefona veza biva odbijena?**
Gotovo sigurno koristite pogrešnu compose datoteku. Linux/NAS/Pi koriste `docker-compose.yml`;
macOS/Windows Docker Desktop koriste `docker-compose.desktop.yml`. Pogledajte
**[Instalacija s Dockerom](Install-Docker-hr)**.

---

## 📱 Radi na računalu, ali ne s mog telefona

1. **Ispravna adresa?** Koristite **LAN IP** adresu računala, a ne `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · System Settings → Wi-Fi → Details (macOS).
2. **Ista Wi-Fi mreža?** Telefoni se rado neprimjetno prebace na mobilnu mrežu ili na mrežu za goste
   koja je odvojena od ostatka LAN-a.
3. **Vatrozid** — uobičajeni krivac:
   - **Linux:** `sudo ufw status verbose`; ako 8787 nije dopušten:
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
   - **Windows:** prihvatite upit Dockera/Windowsa ili u PowerShellu s administratorskim ovlastima:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`
     (Instalacijski program `.msi` dodaje ova pravila umjesto vas — ako ste ih uklonili, ovo ih vraća.
     18788-18799 prenosi sliku WiFi kamere do preglednika na drugim računalima u vašoj mreži.)
   - **macOS:** System Settings → Network → Firewall → dopustite dolazne veze.

---

## 🔑 Problemi s prijavom

**Moja kosilica se ne pojavljuje na popisu.**
U devet od deset slučajeva riječ je o **pogrešnoj regiji**. U zaglavlju upotrijebite **Odjava** → **Odjava s ovog uređaja**, zatim se ponovno prijavite
i odaberite **Istok SAD-a (Ohio) — Amerike**, **Europa (Irska)**, **Azija i Pacifik (Sydney)**, **Azija i Pacifik (Hong Kong)** ili **Azija i Pacifik (Singapur)** — onu u kojoj je stvoren vaš račun
Lymow.

**Prijava putem Googlea ili Applea ne završava.**
- Gledate s **telefona ili drugog računala**? Preglednik za prijavu radi na **računalu na kojem je
  Toolkit**, pa upravitelj lozinki vašeg telefona ne može automatski ispuniti lozinku — upišite je jednom.
- **Apple s telefona ili drugog računala:** upotrijebite e-poštu i lozinku svog Apple računa te
  6-znamenkasti kôd. Appleova opcija **Sign in with iPhone** nudi se samo kad se prijavljujete izravno na
  računalu na kojem je Toolkit.
- Normalno je da se prozor za prijavu **sam zatvori**. Vratite se na karticu Toolkita; obično
  ste već prijavljeni.
- Na **Linux poslužitelju bez zaslona** prijava koristi Chromium na samom računalu. Ako se on nije mogao instalirati,
  upotrijebite **e-poštu/lozinku** — za to ništa od ovoga nije potrebno.
- Pogledajte **[Prvo pokretanje i prijava](First-Run-and-Sign-In-hr)**.

**Zaboravio/la sam lozinku nadzorne ploče.**
Upotrijebite **Zaboravili ste lozinku?** na zaključanom zaslonu. To briše lozinku kako biste mogli postaviti novu, a
radi sigurnosti i odjavljuje Toolkit s vašeg računa Lymow — tako nitko ne može doći do vaše kosilice samo s
novom lozinkom. Nakon toga se ponovno prijavite u Lymow; vaše karte, sigurnosne kopije i postavke ostaju sačuvane.

Dok se ponovno ne prijavite u Lymow, zakazane košnje i sigurnosne zaštite ne rade.

---

## 🔌 „Druga aplikacija koristi ovaj račun” / veza se stalno prekida

**Oblak Lymow dopušta jednu vezu po računu.** Ako su službena aplikacija na telefonu, druga
instalacija Toolkita (recimo NAS *i* dodatak za Home Assistant) ili neka druga integracija prijavljeni
u isto vrijeme, naizmjence izbacuju jedni druge izvan mreže.

Toolkit to prepoznaje i nosi se s time razumno — javlja to u zaglavlju, popušta
umjesto da se bori za vezu i bilježi svaki prekid u **Zapisnik događaja**. Naredbe
poput prekidača svjetla izdrže kratak prekid umjesto da ne uspiju.

**Rješenje:** pokrenite **jednu** instancu Toolkita i zatvorite službenu aplikaciju Lymow kad je
aktivno ne koristite.

Zaglavlje također razlikuje **„ponovno povezivanje s kosilicom…”** od zdrave veze u mirovanju, pa možete
razlikovati stvarni problem od tihog razdoblja.

---

## 🎯 Zona se kosi pogrešnim uzorkom ili postavkama

Prije v1.50.3 pokretanje košnje moglo je neprimjetno izbrisati dio pohranjenih postavki zone na
kosilici (kosilica postavke zone zamjenjuje u cijelosti, a Toolkit je zapisivao samo dio njih) — zona
s prilagođenim kutom tada bi se kosila globalnim uzorkom. v1.50.3 ispravlja zapisivanje, ali zona
koja je već izbrisana ostaje takva dok se ponovno ne zapiše: **otvorite postavke te zone i
jednom pritisnite Spremi**. Zapisnik događaja tada pokazuje „Postavke zone poslane” i „Postavke zone potvrđene na
kosilici” sa svime što će zona stvarno koristiti.

## 📷 Kamera se ne pokreće

1. **Je li kosilica budna?** Kosilica koja spava na stanici ne može napajati kameru. Probudite je i pokušajte
   s kosilicom **izvan stanice**.
2. **Wi-Fi ili 4G.** Besplatni put kamere preko Wi-Fi mreže radi samo kad je **Toolkit u istoj
   mreži kao kosilica**. Ako je instaliran negdje drugdje, kamera uvijek koristi **4G — mobilne podatke**.
   Statusni redak pokazuje koji se put koristi.

2b. **VAŠ USMJERIVAČ MORA DOPUŠTATI MULTICAST.** Ovo je daleko najčešći uzrok problema „Wi-Fi kamera
   se nikad ne poveže, uvijek se vraća na 4G” — i izgleda točno kao pokvarena kamera, u
   Toolkitu **i** u službenoj aplikaciji Lymow. Wi-Fi kamera je **izravna veza između vašeg
   telefona/računala i kosilice**, a njih dvoje pronalaze jedno drugo pomoću **multicasta** (mDNS). Ako vaš usmjerivač
   blokira ili odbacuje multicast između bežičnih uređaja, oni se nikad ne mogu pronaći, pa se slika nikad ne
   pokrene. Provjerite ovo na usmjerivaču (nazivi se razlikuju ovisno o proizvođaču):

   | Postavka | Postavite na |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** (uključi) |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** (uključi) |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable (uključi) |

   Primjer koji radi (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **ISKLJUČIVANJE IGMP Snoopinga kvari Wi-Fi
   kameru** — mora biti UKLJUČEN, zajedno s multicast routingom.

   Provjerite i jesu li kosilica i vaš telefon/računalo u **istoj mreži** — ne u mreži za goste ili IoT
   mreži, koju većina usmjerivača namjerno odvaja od svega ostalog.

   Kad se to dogodi, ništa nije u kvaru ni s vašom kosilicom ni s Toolkitom: **4G i dalje radi** jer
   ide preko oblaka umjesto kroz vašu vlastitu mrežu.

2c. **SLAB Wi-Fi signal je drugi problem.** Ako Toolkit javlja *„WiFi slab (… dBm)”* uz očitanje od **-75 dBm** ili niže, nikakva postavka usmjerivača neće pomoći — vlastiti
   Wi-Fi kosilice preslab je da prenese video s mjesta na kojem stoji. Približite kosilicu, dodajte
   pristupnu točku / pojačivač blizu travnjaka ili za kameru koristite 4G. (Telemetrija i naredbe su
   sićušne i rade preko slabe veze još dugo nakon što video prestane.)
3. **Prisilni odabir.** Kontrola **Veza kamere** (Auto / WiFi / 4G) omogućuje vam izbor. Ako vaša
   kosilica uvijek radi samo na mobilnoj mreži, postavite **4G**. Izbor vrijedi po kosilici i dijele ga
   kartica Daljinski, kamera na Pregledu i mreža, na svakom uređaju s kojeg se prijavljujete.
3b. **Odbijena slika kaže zašto.** Kad Toolkit ne želi prikazati WiFi sliku, status
   navodi razlog — na primjer da kosilica još nije javila vlastitu adresu, a zapis u oblaku za nju pripada drugoj
   kosilici — i sam pokušava ponovno čim kosilica odgovori.
   Općeniti savjet „ista mreža / multicast” pojavljuje se samo kad ništa uopće nije odgovorilo.
3c. **„WiFi kroz Toolkit” je relej** (v2.1.8). Izvan doma, preko Home Assistanta ili Nabu Case, ili kad se
   izravna veza nije uspostavila, Toolkit dohvaća kameru preko vaše kućne mreže i prosljeđuje je vama.
   Ako je odbijen, status prikazuje vlastiti razlog Toolkita —
   na primjer da je podatkovni pogon pun (Toolkit navodi koliko je slobodnog prostora). iPhone koji pokazuje **„Dodirnite za
   pokretanje slike uživo”** znači da je sam telefon blokirao automatsku reprodukciju (način rada sa smanjenom potrošnjom): dodirnite. Windows
   računalo, iPhone ili iPad na običnoj stranici `http://` dekodira relej vlastitim dekoderom Toolkita unutar stranice
   *(v2.9)*, preko iste veze kao i stranica — ne treba otvarati dodatni port.
4. **Jednom sam pokuša ponovno** na 4G, a zatim jasno kaže da se nije mogla pokrenuti, umjesto da se
   vrti unedogled. Prijenos koji se prekine usred rada javlja **„Veza izgubljena · čekanje…”**.
5. **Na macOS-u ili Linuxu, prije v1.44.0, Wi-Fi kamera uopće nije radila.** Komponenta koja joj je
   potrebna (ffmpeg) nije bila instalirana, pa se neprimjetno vraćala na **4G — mobilne podatke**, u svakoj
   sesiji. Ažuriranje to rješava — a od v1.50.2 ffmpeg se uopće ne koristi: Wi-Fi kamera radi na
   puno manjem pomoćnom programu (go2rtc) koji instalacijski program postavlja umjesto vas i javlja ako to ne uspije.
6. **Na macOS-u instalirajte sa `sudo`.** Bez toga Toolkit radi kao obična pozadinska aplikacija,
   a macOS takvima ne dopušta pristup uređajima u vašoj vlastitoj mreži — kamera ne uspijeva s porukom
   **„No route to host”** iako je kosilica dostupna. Pogledajte
   **[Instalacija na macOS](Install-macOS-hr)**.

Od v1.44.0 Toolkit kaže *zašto* kamera nije uspjela, umjesto da uvijek okrivljuje Wi-Fi — nedostajuća
komponenta, nedostupna kosilica i odbijeni prijenos sada se razlikuju.

Pogledajte **[Kartica Daljinski](Remote-Tab-hr)**.

---

## 🌍 QR kôd prikazuje samo moju lokalnu IP adresu

Zaslon za telefon prikazuje `http://192.168.x.x:8787`, a veza izvan doma nikad se ne pojavi.

Veza izvan doma treba mali pomoćni program. Uključen je na Windowsu, Dockeru i Home Assistantu,
a preuzima se kad instalirate na **Linux ili macOS** — pa ako to preuzimanje nije završilo, pristup izvan doma
nikad se nije mogao pokrenuti. Prije **v1.46.3** ništa to nije javljalo, zbog čega je izgledalo kao da je
veza samo spora.

**Ažurirajte na v1.46.3 ili noviju.** Toolkit sam instalira pomoćni program pri pokretanju i svaki put kad
ponovno uključite pristup izvan doma, provjerava radi li prije nego što ga upotrijebi, a zaslon za telefon sada vam kaže
preuzima li se ili zašto se ne može pokrenuti. Ništa ne treba instalirati ručno.

Još dvije stvari vrijedi provjeriti: morate biti **prijavljeni u svoj račun Lymow** da bi se veza
stvorila, a prekidač **Pristup izvan doma** (pokraj gumba QR) mora biti uključen. Sve pojedinosti u
**[Udaljeni pristup i telefon](Remote-Access-and-Phone-hr)**.

---

## 🔁 Oznaka Pristup izvan doma treperi između Pokretanje i Servis ne radi

Oznaka pokraj prekidača **Pristup izvan doma** svakih nekoliko sekundi izmjenjuje ⌛ Pokretanje i ❌ Servis ne radi,
a adresa mower-xxxx se na vašem telefonu ipak otvara.

Prije **v2.7.0** relej je čuvao samo jedan ključ po računu Lymow. S dva Toolkita prijavljena na isti
račun — dodatak za Home Assistant i računalo, ili novo računalo dok staro još radi — svaki je izbacivao
drugoga s releja otprilike svakih 30 sekundi, a vaša je adresa radila preko onoga koji ju je u tom
trenutku držao. Toolkit koji je treperio bio je onaj koji je odbijen.

**Ažurirajte na v2.7.0 ili noviju.** Oba Toolkita sada ostaju registrirana, a oznaka kaže što se stvarno
događa: **Relej je odbio ključ — ponovna registracija** samo se popravi u roku od oko 30 sekundi; **Adresu
koristi drugi Toolkit na ovom računu** znači da drugi Toolkit drži vašu adresu (to može samo jedan u isto
vrijeme, a ovaj ponovno provjerava svakih 30 sekundi); **Relej nedostupan** znači da ovo računalo trenutno ne može doći do
poslužitelja releja. Ako ste namjeravali pokretati samo jedan Toolkit, odjavite se s onoga koji više ne koristite — ili ga
deinstalirajte. Sve pojedinosti u **[Udaljeni pristup i telefon](Remote-Access-and-Phone-hr)**.

---

## 🗓️ Zakazana košnja nije se izvela

Redom po vjerojatnosti:

1. **Toolkit nije radio** — računalo isključeno, u stanju mirovanja, servis zaustavljen, kontejner ne radi.
   Rasporedi se pokreću s *vašeg računala*. To je uzrok broj jedan.
2. **Vremenska zona** — **Postavke → Vremenska zona** (vlastiti odjeljak od v1.45.0); rasporedi se pokreću u
   to lokalno vrijeme, a ne u vremenskoj zoni preglednika ili računala na kojem radi Toolkit.
3. **Kosilica se nije mogla pokrenuti** — na stanici s kvarom, prazna baterija ili kiša uz isključeno
   „Košnja po kiši”.
4. **Povezani zadatak istog dana** još je čekao da prethodna košnja završi.
5. **Natjecanje za vezu** — pogledajte gornji odjeljak.

**Zapisnik događaja** u **[Napredni podaci](Advanced-Data-Tab-hr)** kaže o čemu je riječ.

---

## 🌱 Svježina / Kalendar izgleda pogrešno ili sporo

**Pri prvom otvaranju treba neko vrijeme.** Čita vašu **stvarnu** povijest košnje iz oblaka Lymow,
stranicu po stranicu. Zagrijava se čim se povežete, a nakon toga sprema podatke u predmemoriju. Ako
Toolkit ostavite da radi, ostaje zagrijan.

**Zona koju sam pokosio/la još je crvena.** Svježina priznaje samo zone za koje je **dovršena** košnja stvarno
javila da ih je pokosila — nikad ne nagađa. Prekinuta košnja ili košnja koja nije javila popis zona
ne boji ništa. To je namjerno: preoptimistično zeleno gore je od zastarjelog crvenog.

**Sve je zeleno / sve je crveno.** Provjerite svoje pragove dana u
**[Postavke](Settings-Tab-hr)** i pokušajte uključiti ili isključiti **Napredno** (što uključuje svaku kosilicu na
računu). Ako je i dalje očito pogrešno, vrijedi to
[prijaviti](Reporting-Bugs-and-Security-hr).

---

## 🖌️ Boja pokošenog područja izgleda pogrešno

- **Gotovo ništa nije obojeno, iako napredak pokazuje 50-60 %?** To je bila pogreška, ispravljena u
  **v1.45.1** — [ažurirajte](Updating-hr). Prije toga Toolkit je izvješće kosilice crtao kao tanak
  trag točaka umjesto područja koja ono opisuje, pa su se popunjavale samo uske trake, a
  otvoreni travnjak izgledao je netaknuto.
- **Boja izgleda puno tanja nego prije?** To je namjerno, od **v1.45.2**. Prije se
  crtala otprilike četiri puta preširoko — traka široka oko 1,7 m za kosilicu koja kosi 16 inča (oko 40 cm) — što
  je prekrivalo praznine. Sada se crta u stvarnoj širini košnje kosilice, pa se propuštene trake i preklapanja vide
  pošteno. Samo popunjeno pokošeno područje nije promijenjeno; dolazi izravno od kosilice.
- **Sve je zeleno osim nekoliko mrlja unutar zone?** Te su mrlje točne — kosilica
  javlja dijelove koje je morala preskočiti (prepreke, tlo do kojeg nije mogla doći), a Toolkit ih prikazuje
  umjesto da se pretvara da je zona cijela.
- **Dovršena zona sada pokazuje praznine, a prije je bila potpuno zelena?** To je namjerno, od
  **v1.48.2**. Dovršavanje zone prije je popunjavalo cijeli njezin oblik, čime se bojalo tlo do kojeg
  kosilica zapravo nikad nije došla. Karta sada pokazuje samo ono što je kosilica javila da je pokosila, pa
  dovršena zona može izgledati neujednačeno — a gdje tako izgleda, i travnjak je neujednačen.
- Prikazuje **trenutnu sesiju košnje** i **automatski se briše kad počne nova košnja** —
  iz Toolkita, službene aplikacije ili rasporeda.
- **Gumb 🗑️** trajno je briše do sljedeće košnje; to brisanje ostaje i nakon ponovnih pokretanja.
- Isključivanje prekidača **Pokošeno** samo je **skriva** — bilježenje se nastavlja.
- Bojanje se događa samo ondje gdje kosilica stvarno kosi, pa su kanali plavi, a zabranjena područja
  ostaju prazna. To je ispravno, a ne pogreška.

---

## ⏸️ Kosilica stalno pauzira (ili nikad ne pauzira)

**Stalno pauzira na jednom mjestu.** To vam mjesto govori nešto stvarno — provjerite ga na
**[Toplinska karta veze i Toplinska karta preciznosti](RTK-and-Link-Heat-Maps-hr)**. Ako kosilica ondje po svojoj kameri doista
dobro drži putanju, postavite tu zonu ili kanal na **Samo pri potpunom prekidu (zanemari slab)** ili **Nikad ne pauziraj
ovdje** (zaštita veze) ili joj zadajte blažu granicu preciznosti. Postavite to za *to mjesto*, a ne globalno.

**Pauzira čim košnja počne, čak i uz postavljeno „Preskoči blizu stanice”.** Ispravljeno u v1.41. Dvije
odvojene pogreške: postavka se nikad nije primjenjivala na stanici, a vrijednost zaštite preciznosti nikad se nije
spremala, pa se vraćala na 0 pri svakom ponovnom povezivanju i pokretanju. Ažurirajte, zatim provjerite je li vrijednost
još ondje nakon ponovnog pokretanja.

**Ne želi napustiti stanicu.** Ako je stanica u garaži, staji ili tik uz kuću, i fiks i
radijska veza ondje su slabi. Od v2.14.11 zaštita preciznosti sama preskače kanal do stanice i
izlazak sve do prvog dobrog fiksa; za sve izvan toga ili za zaštitu veze povećajte **Preskoči blizu
stanice** — obje zaštite imaju tu postavku, do 15 m.

**Nastavim je, a ona odmah ponovno pauzira.** Prije v2.14.11 RTK zaštita pauzirala je kosilicu koju ste upravo nastavili dok
je fiks još bio loš — i kad ste je nastavili iz službene aplikacije. Od v2.14.11 Nastavi povlači zaštitu dok signal
ponovno ne bude dobar; ažurirajte.

**Pauzirala je nekoliko sekundi nakon napuštanja stanice uz „Samo GPS” na zaslonu, a službena aplikacija je pokazivala
Fiksno.** Prije v2.2.2 zaštita preciznosti procjenjivala je samo oznaku pozicioniranja kosilice, a ta oznaka
pokazuje Samo GPS 5 do 30 sekundi nakon svakog polaska, dok RTK prijamnik ostaje Fiksno s
preciznošću od centimetra. Od v2.2.2 odluka se donosi na temelju oba očitanja, pa ažurirajte. Ako se to i dalje
događa, otvorite RTK zapisnike: redak s **Kval. fiksa** 1 i **RTK** 2 je taj kratki ispad za koji jamči
prijamnik; redak s **Fiks** 0 ili 1 i **RTK** 0 stvarni je gubitak fiksa na tom mjestu.

**Postavio/la sam blagu granicu, a i dalje pauzira.** U verzijama prije v1.39 vrlo loše očitanje navodilo je
Toolkit da odjednom uzme u obzir većinu posjeda i primijeni najstrožu granicu koju je igdje našao, pa
blaga granica postavljena upravo za to mjesto nikad nije mogla djelovati. Ažurirajte. Provjerite i da ništa što se
*preklapa* s tim mjestom nema strožu postavku — najstroža uvijek pobjeđuje.

**Nikad ne pauzira.** Provjerite je li glavni prekidač zaštite uključen u prozoru ⚙️ i radi li
Toolkit uopće — zaštite rade samo dok on radi.

**Nasumične pauze, obje RTK zaštite isključene, ništa iz službene aplikacije, Nastavi uvijek radi.** To je bilo
pravilo otpora. Kosilica javlja „zaglavljena — izvlačenje” kad god se povuče unatrag i okrene da zaobiđe
nešto, a svaka verzija prije v2.2.3 pauzirala ju je čim se to stanje pojavilo — prekidajući
manevar koji bi kosilica sama dovršila — a uz isključen automatski nastavak ostajala bi Pauzirano bez
koda kvara (dakle bez obavijesti u aplikaciji). Mjesta sa slabim RTK-om to pogoršavaju: kosilica ondje više skreće i
proklizava. Od v2.2.3 pravilo kosilici najprije daje **30 sekundi** da se sama oslobodi, kao što to čini službena
aplikacija. Ažurirajte, zatim otvorite zapisnik događaja: svaki redak **Košnja pauzirana** (🟡) kaže **tko ju je pauzirao**
— Toolkit (i koje pravilo, zaštita ili gumb) ili „NIJE naredio Toolkit”, što znači da se
kosilica sama pauzirala ili je to učinila druga aplikacija. Od v2.8.0 isto kaže i svaki početak (🟢) i nastavak (🟣). Taj je redak prvo što treba pročitati za svaku pauzu koju niste
očekivali.

## 🎮 Daljinsko upravljanje prekinulo je moju košnju

Ispravljeno u v1.41. Napuštanje ručnog upravljanja prije je otkazivalo košnju i odbacivalo njezin napredak. Sada
košnju **pauzira**, pa pritisnete **Nastavi** i ona se nastavlja.

Od v2.2.3 ta se pauza događa samo kad je kosilica stvarno bila pod daljinskim upravljanjem. Radnje zaustavljanja,
povratka na stanicu i otkazivanja iz Home Assistanta također izvode kosilicu iz daljinskog načina za svaki slučaj, a prije v2.2.3 taj
je korak pauzirao kosilicu koja je jednostavno kosila. Zapisnik događaja kaže ili **Daljinsko upravljanje napušteno — košnja pauzirana (nije otkazana), pritisnite Nastavi**
ili **Daljinsko upravljanje napušteno — košnja nije pauzirana**.

**Od v2.8.2** samo napuštanje **kartice Daljinski** izvodi kosilicu iz daljinskog upravljanja — prelazak između
ostalih kartica to više ne čini, pa se kosilica koju netko vozi iz službene aplikacije ne dira. Kosilica koju je
Toolkit stavio pod daljinsko upravljanje i zatim napustio (stranica zatvorena, telefon zaključan, mreža prekinuta)
izvodi se iz njega nakon otprilike minute: **Daljinsko upravljanje napušteno — ništa je nije vozilo niti gledalo njezinu kameru (stranica koja je upravljala više ne postoji)**,
a košnja u tijeku se pauzira, nikad ne otkazuje.

## 🔒 „Update check failed — certificate verify failed”

Ispravljeno u **v1.48.2**. Ako ste na starijoj verziji, morat ćete jednom ažurirati ručno (preuzmite
instalacijski program iz [najnovijeg izdanja](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest));
nakon toga ažuriranja unutar aplikacije rade normalno.

Toolkit se mogao prijaviti, prikazati vašu kosilicu i savršeno raditi, a ipak ne uspijevati provjeriti ni instalirati
ažuriranja zbog pogreške certifikata — a njegova je poruka beskorisno sugerirala da je kriv antivirusni program ili proxy.
Obično nije bio ni jedno ni drugo. Različiti dijelovi Toolkita provjeravali su internetske certifikate
prema različitim popisima, a dio zadužen za ažuriranja koristio je popis koji je na nekim instalacijama prazan.
Sada svaka veza koristi isti provjereni popis, **dodan onome čemu vaše računalo već
vjeruje**, pa ništa što je prije radilo ne prestaje raditi.

Ako vaše radno mjesto ili antivirusni program doista pregledava sigurne veze, njegov certifikat nije
ni na jednom standardnom popisu. Spremite taj certifikat u datoteku i postavite **`LYMOW_CA_BUNDLE`** na njezinu putanju:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` zatim ponovno pokrenite
  servis Lymow.
- **Linux/macOS:** dodajte `LYMOW_CA_BUNDLE=/path/to/root.pem` u okruženje servisa i ponovno ga pokrenite.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` s datotekom unutar vaše montirane mape `./data`.

Ako se datoteka ne može pročitati, Toolkit to javlja umjesto da je tiho zanemari.

---

## ⚙️ Postavka se ne zadržava

- **Postavke karte zahtijevaju kosilicu u mirovanju.** Kut košnje, razmak, redoslijed košnje, krugovi po perimetru i
  slične postavke zapisuju se u kartu, a kosilica pritom ne smije kositi.
- **Provjerite gdje ste spremili.** Ništa odabrano = **sve zone**. Odabrane zone = Spremi pita
  **Odabrane zone** (samo te zone) ili **Sve zone** (svaka zona). Ako se čini da se postavka „vraća”,
  možda gledate drugu zonu od one u koju ste spremili. Pogledajte **[Postavke košnje](Cutting-Settings-Explained-hr)**.
- **Postavke po zoni pohranjene su na kosilici**, pa vrijede bez obzira radi li Toolkit ili
  ne. **Skeniraj konfiguraciju karte (razmak putanja itd.)** (Napredni podaci → Skeniranje polja firmvera) za svaku zonu navodi što pohranjuje kao
  vlastito i čime će kositi.
- Svako zapisivanje u kartu **očitava se natrag i potvrđuje**. Ako nije primijenjeno, Toolkit vam to kaže
  umjesto da tvrdi da je uspjelo.

---

## 🪟 Windows Defender označio je instalacijski program

Stari nepotpisani instalacijski program **`.exe`** mogao je izazvati lažno pozitivan rezultat (često `Trojan:Script/Wacatac.H!ml`), poznatu
hirovitost strojnog učenja koja pogađa nepotpisane instalacijske programe u cijeloj industriji. `.exe` se više ne objavljuje: preuzmite
**`.msi`**, koji Defender ne dira. Pogledajte **[Instalacija na Windows](Install-Windows-hr)**.

---

## Verzija pokazuje 0.0.0

Nešto je pošlo po zlu s instalacijom ili izgradnjom kontejnera. Ponovno instalirajte iz
[najnovijeg izdanja](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest), a ako se
problem nastavi, [prijavite ga](Reporting-Bugs-and-Security-hr).

---

## Još uvijek zapelo?

1. Uzmite svoju **verziju** (zaglavlje) i **Zapisnik događaja** — **⬇️ Preuzmi (.txt)** — iz
   **[Napredni podaci](Advanced-Data-Tab-hr)**.
2. Pitajte u [Facebook grupi](https://www.facebook.com/share/g/1Jc7YfPStf/) ili otvorite
   [prijavu problema](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
3. **Ne lijepite** podatke za prijavu u svoj račun ni sirove podatke karte/GPS-a nigdje javno.
