🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Tõuketeavitused 🔔

Teavitused sinu telefoni lukustuskuval — **Niitmine alustatud**, **Tsoon valmis: Esiaed**, **Naaseb laadimiseks laadimisjaama — töö pooleli**,
**Viga: …** — **ilma paigaldatava rakenduse ja ilma Home Assistantita**. Need lähevad läbi sinu telefoni enda
brauseri, mis on tasuta. *(v2.7.0)*

Toolkit saadab iga sõnumi sinu telefoni sisseehitatud tõuketeenusesse (Androidil haldab seda Google, iPhone'il
Apple, Firefoxil Mozilla), krüpteerituna nii, et seda saab lugeda ainult sinu telefon. Kellegi juures pole kontot
ja vahel pole ühtegi meie kolmanda osapoole teenust.

## Sisselülitamine — telefonist

Ava *telefonis* **Seaded → Telefoni juurdepääs ja teavitused** ja keri jaotiseni **Tõuketeavitused**. Leht
kontrollib nelja asja ja näitab iga kohta ✅ või ❌ koos sellega, mida teha:

1. **Turvaline aadress (https).** Brauserid lubavad tõuketeavitusi ainult https-lehel, seega ava Toolkit tema
   **eemallingilt** (aadress `mower-xxxx.lymowtk.cc` — vaata **[Juurdepääs eemalt ja sinu telefon](Remote-Access-and-Phone-et)**),
   mitte koduaadressilt `http://192.168…`. VPN ei muuda seda: sa jõuad ikka http-le.
2. **Avatud avakuva ikoonilt.** Telefonid peavad Toolkitit käivitama tema ikoonilt.
   - **Android:** puuduta **Paigalda sellesse telefoni** — üks puudutus, telefon küsib paigaldamiseks luba.
   - **iPhone:** Apple'il paigaldusnuppu pole. Puuduta **Näita, kuidas ikooni lisada**, et näha kaht puudutust
     (Jaga ⬆️ → **Lisa avakuvale**), ja ava seejärel Toolkit uuelt ikoonilt. Lüliti vabaneb iseenesest.
3. **See brauser toetab tõuketeavitusi.** iPhone vajab iOS 16.4 või uuemat.
4. **Mitte Home Assistanti sees.** Lisandmoodulist ava selle asemel eemallink.

Leht näitab ainult seda, mis sobib seadmele, milles oled: telefon näeb oma sisselülitamise kaarti ja telefonide
loendit; arvuti näeb **QR telefoni seadistamiseks**, aadressi ja oma kaardi **See arvuti**.

Kui kõik neli on ✅, puuduta **Lülita sisse sellel telefonil**. Telefon küsib korra, kas Toolkit tohib
teavitusi näidata; vasta Luba. See telefon ilmub nüüd jaotises **Teavitusi saavad telefonid** ja kanal lülitub
sisse.

## Mida sa saad ja kus seda valida

**Samad lühikesed sõnumid** nagu Home Assistanti kanalil, samast loendist: **Millised teavitused → Vali…**
avab iga sõnumi oma sisse/välja lülitiga ja nupuga **Testi**. Lehel olev **Saada test** saadab ühe testi igasse
loendis olevasse telefoni ja teatab, mida igaüks vastas.

**Sõnumite komplekt** *(v2.8.5)*: **Niitmine alustatud** (koos tsoonidega, mida niiduk niidab), **Tsoon valmis** (koos
tsooni nimega), **üks sõnum iga laadimisjaama-sõidu kohta**, kui selle tulemus on teada — *Naaseb laadimiseks
laadimisjaama — töö pooleli* (laadimispaus; „ise ei jätka“, kui niiduk ise tagasi välja ei lähe), *— töö valmis*,
*— töö tühistatud* või *— töö lõppes N% juures* —, **Töö jätkub**, vead ja hoiatused, käsitsi sekkumist vajavad
olukorrad ning **Täis laetud**. **Töö valmis** ainult siis, kui töö on tõesti valmis (niiduki enda edenemine jõudis
lõpuni); muidu **Töö lõppes N% juures — lõpetamata**. Lymow' enda sõnumeid samade sündmuste kohta ei korrata.
**Pausil**, **Seisab aias**, **Viga kustutatud**, **Toolkit uuendatud** ja **Mitmekordne niitmine** (läbimine valmis)
lülitati versioonis v2.8.5 ühekordselt välja — lülita ükskõik milline neist jaotises **Millised teavitused** tagasi sisse.

## Lymow' enda sõnumid *(v2.8.1)*

Sõnumid, mida ametlik Lymow rakendus saab — **niitmine alustatud**, **vihm**, **laadimisrikked** ja muu — jõuavad
ka siia, sellel kanalil, mis on sees, pealkirjaks niiduki nimi ja Lymow' enda sõnastuses. Iga sündmus on
**üks** teavitus: kui Lymow saadab millegi kohta sõnumi, ei saadeta sama sündmuse kohta lisaks Toolkiti enda
sõnumit. Eraldi lülitit pole — teavitused on kas sees või väljas.

Selleks hoiab Toolkit sinu niiduki **Teavitustase** väärtusel **Kõik** (Seaded → Telefoni juurdepääs ja
teavitused → **Lymow' enda teavitused**). See on sama seade mis ametlikus rakenduses, nii et mõlemad näitavad alati
sama väärtust, ja see on seal lukus, sest Toolkit kasutab neid sõnumeid ka selleks, et ärgata ja tegutseda (vaata
**[Täpsemad andmed](Advanced-Data-Tab-et)** → Pilveliiklus). Mis sinu telefonini jõuab, valid endiselt jaotises **Millised
teavitused**.

## Reeglid

- **Korraga üks kanal.** Selle sisselülitamine lülitab **Home Assistanti telefoniteavitused** välja ja nende
  sisselülitamine lülitab selle välja. Leht ütleb, kumb on aktiivne.
- **Iga loendis olev telefon saab iga sõnumi**, kuni vajutad selle juures **Eemalda**. Mõte on selles, et
  majapidamises on kaks-kolm telefoni.
- **Telefon, mis kustutab oma brauseri andmed või ikooni**, kukub loendist ise välja esimesel korral, kui sõnum
  temani ei jõua, ja loend ütleb, miks. Lülita see sellest telefonist uuesti sisse.
- **Ka arvutid.** Arvuti Chrome, Edge või Firefox saab neid vastu võtta ilma paigaldussammuta: vajuta
  selles arvutis **Lülita selle arvuti jaoks sisse**. Alates versioonist **v2.8.1** pole lauaarvuti brauserite
  jaoks eraldi lülitit. Brauser, mis tõuketeavitusi blokeerib (näiteks Brave), ütleb seda ja mida muuta, selle
  asemel et vaikselt tõrkuda.
- **Aadress telefonidele.** Eemallink või **Minu enda https-aadress**, kui käitad Toolkiti ees oma https-i
  (pöördpuhverserver päris sertifikaadiga). Tavalisest http-aadressist keeldutakse — telefon keelduks sellest
  samuti.

## Tõrkeotsing

- **Nupp jääb halliks.** Loe selle kohal olevat ❌ rida: see nimetab selle ühe asja, mis tuleb korda teha.
- **„Teavitused on selle saidi jaoks brauseri seadetes blokeeritud — luba need ja proovi uuesti“.** Sa vastasid korra Ära luba. Luba need telefoni brauseri
  seadetes Toolkiti aadressi jaoks ja tule siis tagasi.
- **Telefon ei saa enam sõnumeid.** Vaata tema rida: sõnum, mida ei õnnestunud kohale toimetada, näitab seal
  põhjust. Kui tõuketeenus lükkas telefoni tellimuse tagasi (Apple ütleb
  *VapidPkHashMismatch*), uuendab telefon selle ise järgmisel korral, kui avad Toolkiti tema
  ikoonilt *(v2.8.1)*. Kui rida on kadunud, loobus telefon oma tellimusest — lülita see sellest
  telefonist uuesti sisse.
- **iPhone ei näita midagi.** Veendu, et avasid Toolkiti avakuva ikoonilt ja et ikoon lisati https-eemallingilt
  (http-koduaadressilt lisatud ikoon ei saa tõuketeavitusi vastu võtta).
