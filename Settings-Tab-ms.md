🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt) · [🇨🇳 简体中文](Settings-Tab-zh) · [🇵🇱 Polski](Settings-Tab-pl) · [🇭🇷 Hrvatski](Settings-Tab-hr) · [🇸🇮 Slovenščina](Settings-Tab-sl) · [🇳🇴 Norsk bokmål](Settings-Tab-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Settings-Tab-ta)

# ⚙️ Tab Tetapan

Segala yang anda konfigurasikan. Setiap kawalan di sini mempunyai bantuan **?** di sebelahnya yang menerangkan, dalam
bahasa yang mudah, apa sebenarnya fungsinya — jika sesuatu nilai boleh diubah, ia mempunyai bantuan.

> **Tetapan berkuat kuasa sebaik sahaja anda membuatnya**, jadi pratonton peta dikemas kini semasa anda menyeret. Ini bermakna anda
> tidak perlu mencari butang Simpan — tetapi ini juga bermakna membuka tetingkap hanya untuk melihat akan mengubah
> sesuatu. Oleh itu, setiap tetingkap tetapan mempunyai butang **Batal** yang mengembalikan semuanya tepat
> seperti yang anda temui, termasuk warna peta dan suis tindanan. **Selesai** mengekalkan apa yang anda ubah.

Mulai **v1.44.0**, Tetapan dibahagikan kepada **bahagian di sebelah kiri** dan bukan lagi satu halaman tatal yang panjang —
klik sesuatu bahagian untuk terus ke situ. Pada telefon, bahagian-bahagian itu menjadi sebaris cip di bahagian
atas. Toolkit mengingati bahagian yang terakhir anda buka.

## 🚜 Salin tetapan ke pemotong rumput lain 🧰

Menyalin tetapan Toolkit pemotong rumput ini ke **satu pemotong rumput lain atau kesemuanya sekali gus** — untuk menjalankan
beberapa mesin pada peta yang sama, supaya anda menyediakan satu dan menyalinnya dan bukan mengulangi kerja yang sama.

Tandakan apa yang dipindahkan:

| | |
|---|---|
| **Tetapan zon & potongan** | had ketepatan setiap zon, mod pelindung pautan dan tetapan potongan (ketinggian, kelajuan memotong, bilah, corak, jarak, perimeter), serta tetapan potongan global anda |
| **Keselamatan, pelindung, jalur haba & kesegaran** | keseluruhan panel Amaran & ralat (termasuk membatalkan potongan yang tidak dimulakan oleh Toolkit), serta ambang jalur peta haba dan ambang hari kesegaran — dikelabukan semasa **Tetapan sama untuk semua pemotong rumput** dihidupkan, kerana setiap pemotong rumput sudah mempunyai tetapan yang sama |
| **Tetapan perjalanan saluran** | mod halangan, ketinggian dek saluran, angkatan roda |
| **Penjajaran imej satelit** | ofset imejan yang anda seret ke tempatnya |

**Semak apa yang akan disalin** menunjukkan rancangan sebelum anda mengesahkannya. Tiada apa-apa dihantar ke mana-mana pemotong rumput — pemotong rumput
yang tidak bersambung akan menerima tetapan itu apabila ia bersambung kali seterusnya. Dok, pautan jauh, log masuk,
sejarah potongan dan liputan tidak pernah disalin, begitu juga haba yang direkodkan atau cat kawasan dipotong: semua itu adalah
apa yang sebenarnya diukur oleh setiap mesin.

Tetapan zon dipadankan mengikut zon, jadi pemotong rumput perlu berada pada peta yang sama.

## 🩹 Amaran & ralat 🧰

Yang paling penting, dan sebab ramai orang memasang Toolkit. Ia memantau status pemotong rumput
*dan* kod ralatnya di latar belakang dan bertindak secara automatik — menghapus kerosakan, menjeda
apabila GPS lemah, menyambung semula apabila keadaan pulih. Ia tidak pernah mengubah apa yang *dikesan* oleh pemotong rumput; ia menentukan
apa yang berlaku seterusnya.

*(v1.46)* **Setiap kerosakan mempunyai suisnya sendiri dan bilangan cubaan mula semulanya sendiri**, dikumpulkan mengikut
bahagian mesin asalnya. Buka sesuatu kategori untuk melihat maksud setiap kerosakan dan pilih apa yang
dilakukan oleh Toolkit terhadapnya. Kerosakan yang **dimatikan** tidak diabaikan — pemotong rumput tetap berhenti dan anda tetap
dimaklumkan; cuma ia tidak dimulakan semula untuk anda.

**Sesetengah kerosakan sentiasa memerlukan anda** — terangkat, condong, jatuhan tidak selamat, di luar sempadan. Toolkit tidak menghantar
apa-apa langsung kepada pemotong rumput selagi salah satunya aktif.

Ia hanya berfungsi semasa Toolkit berjalan, sebab itulah perkhidmatan yang sentiasa hidup itu penting.

Di sinilah juga letaknya **🛟 Naikkan dek untuk melepaskan diri** — apabila bilah tersekat, pemotong rumput tersangkut atau roda
tergelincir, ia menaikkan dek, menyambung semula dan kembali ke ketinggian anda selepas larian yang lancar, dengan had bilangan cubaan.

**🏠 Pemotong rumput kembali ke dok apabila berlaku ralat** juga ada di sini. Yang itu ialah tetapan **pada pemotong rumput itu sendiri** —
tetapan yang sama seperti dalam aplikasi rasmi Lymow — ditunjukkan dan ditetapkan di sini supaya kedua-dua aplikasi sentiasa sepadan. Dalam praktiknya ia mengatasi
sambung automatik: pemotong rumput pulang dalam beberapa saat selepas ralat, jauh sebelum masa menunggu sambung automatik tamat.
Matikannya jika anda lebih suka Toolkit menghidupkan semula pemotong rumput yang berhenti di tempat ia berada.

**🚫 Batalkan potongan yang tidak dimulakan Toolkit** *(v2.8.1, mati secara lalai)* menamatkan potongan baharu yang dimulakan secara manual
daripada aplikasi rasmi, dengan butang pemotong rumput atau oleh Toolkit lain — dalam beberapa saat — dan **Selepas membatalkan**
menghantar pemotong rumput ke dok atau membiarkannya di tempat ia berhenti. Potongan yang dimulakan oleh Toolkit ini, sambungan selepas pengecasan,
dan potongan yang dimulakan oleh jadual yang dibuat dalam aplikasi rasmi tidak pernah dibatalkan.

**⚙️ Tetapan sama untuk semua pemotong rumput** *(v2.8.1)* terletak di bahagian atas panel ini apabila akaun anda mempunyai lebih daripada satu
pemotong rumput. **Hidup:** satu set Amaran & ralat untuk setiap pemotong rumput — pengendalian kerosakan, sambung automatik, penyelamatan dek, membatalkan
potongan yang tidak dimulakan oleh Toolkit, fungsi kembali-ke-dok-apabila-ralat pemotong rumput itu sendiri, pelindung RTK dan pautan serta peta haba
(tab Peta ⚙️), log sampel RTK dan log pengecasan, Rekod peristiwa dan hari Kesegaran — termasuk pemotong rumput yang ditambah kemudian.
Menghidupkannya akan bertanya dahulu, dan setiap pemotong rumput mengambil tetapan pemotong rumput yang dipaparkan pada skrin. **Mati:** setiap pemotong rumput
mempunyai tetapannya sendiri; pemotong rumput dipaparkan sebagai senarai — ketik yang anda ubah, dan **Simpan** menggunakan apa yang dipaparkan pada
setiap satunya (panel memberitahu apabila pemotong rumput yang dipilih ditetapkan secara berbeza). Setiap simpanan menamakan pemotong rumput yang terlibat,
dan log peristiwa setiap pemotong rumput merekodkannya. Ini ialah tetapan Toolkit ini: pemasangan lain (tambahan Home
Assistant, komputer lain) menyimpan tetapannya sendiri.

👉 Butiran penuh, setiap pilihan, dan apa yang sengaja tidak akan dilakukannya:
**[Pelindung Keselamatan dan Pemulihan Automatik](Safety-Guards-and-Auto-Recovery-ms)**

## 💾 Peta — sandar & pulihkan ✅

Sandarkan peta semasa anda, **namakan** sandaran anda, **pulihkan** peta yang disimpan, dan **salin peta
antara dua pemotong rumput** yang berkongsi pangkalan RTK yang sama (tunjukkan sandaran pemotong rumput yang lain dan pulihkan satu daripadanya). Sandaran ialah titik pemulihan awan, jadi anda boleh
memulihkannya ke pemotong rumput yang sama atau pemotong rumput lain milik anda.

👉 **[Peta, Zon dan Sandaran](Maps-Zones-and-Backups-ms)**

## 💾 Tetapan — sandar & pulihkan 🧰 *(v2.14.0)*

Pindahkan Toolkit ke komputer atau platform lain (Windows, Mac, Linux, Docker atau tambahan Home Assistant) tanpa
menyediakannya semula.

- **Muat turun tetapan** menyimpan satu fail dengan setiap tetapan yang anda buat — keutamaan, Amaran & ralat, jadual,
  tetapan potongan setiap zon, ofset sudut potongan, tetapan saluran, lokasi, nama pangkalan RTK, penjajaran
  imejan satelit dan pilihan Home Assistant anda — serta apa yang ditunjukkan oleh peta: cat kawasan dipotong, rekod kesegaran dan
  peta haba RTK dan pautan. Log masuk, kata laluan dan token anda tidak pernah ada di dalamnya.
- Pada Toolkit baharu, **log masuk dengan kaedah yang sama seperti sebelumnya** (e-mel, Google atau Apple — alamat luar anda mengikut
  akaun anda), kemudian **Pulihkan daripada fail**. Toolkit menunjukkan apa yang akan diubah oleh fail itu dan sama ada pemotong rumputnya berada pada
  akaun ini, menyimpan salinan tetapan semasa anda, menulis tetapan daripada fail itu dan menyemak setiap nilai selepas itu.
- **Tetapan dari sebelum pemulihan** memuat turun salinan itu, jadi pemulihan boleh dibatalkan dengan memulihkannya.
- Pemulihan menunggu semasa pemotong rumput sedang memotong atau larian berbilang pusingan atau berbilang peta sedang berjalan.
- Matikan Toolkit lama dahulu: dua Toolkit pada satu akaun akan berebut alamat luar.

## 🛰 Berbilang RTK 🧰 *(v2.7.1)*

Untuk halaman dengan **lebih daripada satu stesen pangkalan RTK**. Namakan setiap pangkalan dan tetapkan setiap peta yang disimpan kepada
pangkalan tempat ia diukur, supaya memulihkan peta akan mengikat pangkalan yang betul sebelum pemotong rumput memotong, dan
kedudukan serta peta habanya sejajar — hanya semasa pemotong rumput berada di doknya *(v2.8.0)*. Setiap pangkalan juga mendapat
penjajaran imejan satelitnya sendiri: tekan **Jajarkan imejan** pada setiap pangkalan sekali bagi setiap penyedia imejan
*(v2.8.0)*. Halaman dengan satu pangkalan sahaja tidak pernah memerlukan ini.

👉 **[Peta Haba RTK dan Pautan](RTK-and-Link-Heat-Maps-ms)**

## 📷 Kamera — tahap isyarat 🧰

Apabila kamera langsung kehilangan gambarnya, ia menyambung semula dengan sendirinya, dan Auto bertukar antara Wi-Fi dan 4G
dengan sendirinya. Tahap yang mengawal kedua-duanya boleh anda tetapkan di sini, **bagi setiap pemotong rumput**, dan ia disimpan pada
Toolkit itu sendiri, jadi setiap pelayar dan peranti yang anda gunakan untuk log masuk menggunakan tahap yang sama dan kemas kini mengekalkannya.
Nilai lalai adalah sama seperti apa yang dilakukan oleh Toolkit sebelum kawalan ini wujud.

- **WiFi sahaja — sambung semula apabila isyarat WiFi sekurang-kurangnya** (lalai -70 dBm). Rendahkan ke arah
  -95 dBm jika pemotong rumput anda bekerja dengan isyarat lemah di sebahagian halaman dan kamera tidak pernah kembali dengan
  sendirinya di situ.
- **Tunggu isyarat 4G minimum sebelum setiap cubaan semula 4G** (mati secara lalai: gambar 4G yang hilang dicuba semula
  setiap 5 saat). Hidupkannya supaya setiap cubaan semula menunggu tahap 4G pada peluncur yang muncul.
- **Auto — tinggalkan WiFi untuk 4G pada**: **Bingkai tercicir** (lalai, 5 sesaat berbanding kadar biasa gambar itu
  sendiri) atau **Isyarat WiFi (dBm)**. Setiap pilihan menunjukkan peluncurnya sendiri. Gambar di bawah 3 bingkai
  sesaat sentiasa menjadi sebab untuk bertukar.
- **Auto — kembali ke WiFi apabila isyarat WiFi sekurang-kurangnya** (lalai -70 dBm). Ia sentiasa kekal sekurang-kurangnya
  5 dBm di atas tahap tinggalkan, jadi Auto tidak boleh bertukar ke sana ke mari; Toolkit memberitahu apabila ia
  mengalihkan salah satunya untuk mengekalkan jarak itu.

Satu baris langsung di atas peluncur menunjukkan isyarat Wi-Fi dan 4G semasa pemotong rumput dan, semasa gambar Wi-Fi Auto
berjalan, kadar bingkai dan bingkai tercicirnya, jadi anda memilih tahap dengan nombor sebenar di hadapan
anda. **Pulihkan lalai** mengembalikan satu pemotong rumput kepada kelakuan sebelum 2.1.5. dBm ialah kekuatan isyarat: lebih hampir
kepada 0 lebih kuat, -65 dBm kuat, -95 dBm sangat lemah.

## 🌍 Akaun ✅

Log masuk dari **mana-mana rantau** — **AS Timur (Ohio) — Amerika**, **Eropah (Ireland)**, **Asia Pasifik (Sydney)**, **Asia Pasifik (Hong Kong)**, **Asia Pasifik (Singapura)** — dan terdapat butang **Log keluar**
di pengepala: **Log keluar dari peranti ini** untuk menukar rantau atau akaun, atau **Log keluar dari semua peranti**
*(v2.8.0)* untuk menamatkan setiap sesi pada akaun Lymow anda sekali gus — aplikasi rasmi pada setiap telefon, setiap
Toolkit dan tambahan Home Assistant. Semua orang kemudian perlu log masuk semula dengan kata laluan anda. Jika pemotong rumput anda tidak muncul dalam senarai,
hampir selalu rantau ialah puncanya. Lihat **[Larian Pertama dan Log Masuk](First-Run-and-Sign-In-ms)**.

## 💡 Lampu 🧰

Bahagian **Lampu** (dipanggil *Lampu malam* sebelum v2.7.2) mengawal dua lampu berasingan pada
pemotong rumput: **lampu depan** yang digunakannya untuk memandu pada waktu malam, dan **LED penunjuk** merah/hijau pada badannya.

### 🌙 Pandu pada waktu malam dengan lampu

Ini ialah **Mod Lampu Depan** pemotong rumput itu sendiri (tetapan yang sama seperti dalam aplikasi Lymow), ditetapkan dari sini.
Toolkit menulis tetingkap masa itu **ke pemotong rumput**, menyemak bahawa pemotong rumput menerimanya, dan pemotong rumput kemudian
menjalankannya sendiri — sama ada Toolkit dibuka atau tidak. *(v2.7)*

Pilih **Mod**:

- **Masa tetap** — Dari dan Hingga yang anda tetapkan.
- **Matahari terbenam hingga terbit** — dikira setiap hari daripada kedudukan pemotong rumput itu sendiri (asalan petanya atau
  kunci GPS terakhirnya), kerana pemotong rumput tidak mempunyai penderia cahaya siang. **Margin** menambah minit kegelapan pada
  setiap sisi: tetingkap dibuka sekian minit sebelum matahari terbenam dan ditutup sekian minit selepas
  matahari terbit (20–30 meliputi senja dan subuh). Panel menunjukkan waktu matahari terbenam, matahari terbit dan tetingkap yang dikira untuk hari ini.

Walau apa pun, lampu hanya menyala **semasa pemotong rumput benar-benar memotong atau memandu** di dalam
tetingkap itu — tidak pernah semasa ia menunggu, mengecas atau berada di dok. **Memandu kembali ke dok dikira sebagai
memandu**: pemotong rumput menyalakan lampunya sepanjang perjalanan pulang, kerana pada masa itulah ia perlu melihat
kod QR dok, dan lampu padam sebaik sahaja ia tiba.

Pemotong rumput menyimpan tetingkapnya mengikut jam UTC; Toolkit menukarnya daripada **zon waktu** Toolkit anda
(bahagian seterusnya) pada hari ia menulis, dan menulis semula apabila waktu jimat siang mengubahnya. Baris
**Disimpan pada pemotong rumput** di bawah jadual menunjukkan apa yang sebenarnya disimpan oleh pemotong rumput, dalam waktu anda, dan
memberitahu apabila sesuatu penulisan tidak disahkan. Mematikan jadual hanya mengosongkan tetingkap yang ditulis oleh Toolkit;
tetingkap yang anda tetapkan dalam aplikasi Lymow dibiarkan.

Tandakan **Sertakan LED penunjuk** supaya LED badan (di bawah) menyala pada waktu lampu malam yang sama
semasa pemotong rumput bekerja — Toolkit yang melakukannya, jadi ia mesti berjalan.

Ketikan **manual** pada suis lampu depan menukarnya serta-merta, pada kamera atau pada **[Ikhtisar](Overview-Tab-ms)**.

### 💡 LED penunjuk *(v2.7.3)*

**LED status badan** merah dan hijau pemotong rumput — yang dipanggil **LED Kenderaan** dalam aplikasi Lymow. Togol
itu **menghidupkan atau mematikannya**, dan sentiasa menunjukkan keadaan yang dilaporkan oleh pemotong rumput itu sendiri, jadi perubahan
di sini turut kelihatan dalam aplikasi rasmi. Mati memastikannya gelap; hidup menyalakannya. Gunakan **Sertakan LED
penunjuk** di bawah *Pandu pada waktu malam dengan lampu* (di atas) jika anda mahu ia menyala hanya pada waktu lampu malam anda. Dalam
**Mod Armada**, pilih pemotong rumput daripada pemilih bahagian itu — LED setiap pemotong rumput adalah miliknya sendiri.

## 🕐 Zon waktu 🧰

**Tetapkan ini awal-awal — kesannya jauh lebih besar daripada yang disangka.** Satu zon mengawal setiap masa
yang Toolkit *tunjukkan* kepada anda dan setiap masa ia *bertindak*:

- cap masa log dan peristiwa
- **[kalendar potongan](Calendar-and-Scheduling-ms)** — termasuk hari mana setiap potongan jatuh
- masa **jadual** anda dicetuskan
- tetingkap Dari/Hingga lampu malam di atas
- masa **[kemas kini](Updating-ms)** automatik dipasang

Tetapkannya kepada zon tempat **pemotong rumput** anda berada. Itu tidak semestinya zon telefon atau komputer
yang kebetulan anda gunakan untuk melihat Toolkit, dan ia bukan zon mesin yang menjalankannya —
NAS atau pelayan sangat kerap ditetapkan kepada UTC.

### Jam pemotong rumput *(v2.14.9)* ✅

Di bawah pemilih zon, **Jam pemotong rumput** menyenaraikan setiap pemotong rumput yang bersambung dengan perisian tegarnya dan zon waktu yang disimpannya untuk
jadual, lampu malam dan waktu Cas semula & Sambung miliknya sendiri. Ia ialah **satu tetapan yang dikongsi dengan aplikasi rasmi Lymow**:
pilih zon di sini (atau berikan Lokasi pemotong rumput itu zonnya sendiri) dan Toolkit menulisnya ke pemotong rumput, jadi aplikasi menunjukkannya;
tetapkan zon dalam aplikasi dan pemotong rumput menyimpannya, jadi Toolkit menunjukkan dan menggunakannya. **Tetapkan sekarang** menulis zon yang dipilih di sini
dengan serta-merta. Perisian tegar pemotong rumput **v2.1.51.2 dan lebih baharu** menyimpan zon mengikut nama dan melaraskan waktu jimat siang dengan sendirinya;
perisian tegar yang lebih lama menyimpan ofset tetap daripada UTC, yang dibetulkan oleh Toolkit pada setiap perubahan waktu jimat siang. Jadual yang dibuat
dalam aplikasi rasmi dipaparkan pada [Kalendar](Calendar-and-Scheduling-ms) pada masa pemotong rumput benar-benar menjalankannya.

**Laraskan untuk waktu jimat siang** — biarkan ini **hidup** dan jam bergerak mengikut musim
seperti di rantau anda, jadi 8:00 PM kekal 8:00 PM pada musim panas dan musim sejuk. Matikannya (**mati**) dan
Toolkit mengekalkan satu ofset tunggal daripada UTC sepanjang tahun: New York kekal pada UTC−05:00 walaupun pada bulan Julai.
Panel menunjukkan ofset yang sedang digunakan sekarang, dan memberi amaran apabila ofset tetap telah tersasar sejam
daripada jam di rantau anda.

## 🔋 Cas semula & Sambung ✅

Dua suis, kedua-duanya tetapan sebenar pemotong rumput — aplikasi rasmi juga melihat setiap perubahan. Pemotong rumput menggunakan waktu Jangan Ganggu
sama ada Auto Cas Semula & Sambung hidup atau mati (aplikasi rasmi melakukan perkara yang sama), jadi setiap suis adalah bebas
*(v2.12.1)*.

- **Auto Cas Semula & Sambung** (suis) — suis Cas semula & Sambung aplikasi rasmi. Hidup: pemotong rumput kembali ke dok untuk mengecas pada
  tahap kembali anda dan keluar semula untuk menyelesaikan potongan sebaik sahaja ia mencapai tahap sambung anda, dalam waktu Jangan Ganggu.
  Mati: ia memotong sehingga bateri lemah dan kekal di dok, dan Toolkit juga tidak pernah menghantarnya keluar semula.
- **Jangan Ganggu** (suis) — Jangan Ganggu aplikasi rasmi. Hidup: potongan hanya boleh bermula antara **Masa Mula** dan
  **Masa Tamat** (dalam waktu tempatan anda; aplikasi menunjukkan waktu yang sama secara terbalik) — tiada potongan dimulakan di luarnya,
  sama ada dari Toolkit, jadualnya atau aplikasi rasmi, dan pemotong rumput hanya keluar semula selepas pengecasan di dalamnya.
  Waktu itu boleh merentasi tengah malam (06:00 hingga 23:00 menjadikan 23:00–06:00 senyap). Mati: potongan boleh bermula pada bila-bila jam — Toolkit
  menulis Masa Mula dan Masa Tamat yang sama ke pemotong rumput, iaitu apa yang ditulis oleh aplikasi rasmi apabila Jangan Ganggu dimatikan.
- **Kembali ke dok pada** / **Sambung selepas mengecas hingga** — 5–95% dalam langkah 5%; tahap sambung sentiasa di atas tahap kembali.
- **Jam** *(v2.12.0)* — **Masa tetap** = Masa Mula dan Masa Tamat seperti yang anda tetapkan. **Matahari & embun (automatik)** =
  Toolkit mengira waktu itu setiap hari daripada kedudukan pemotong rumput dan menulisnya ke pemotong rumput, jadi ia kekal walaupun
  Toolkit ditutup. **Mula memotong**: bilangan **Minit selepas matahari terbit** yang ditetapkan, atau **Apabila embun telah kering (ramalan cuaca)**.
  **Henti memotong**: **Ketika matahari terbenam** (tolak **Minit sebelum matahari terbenam**), atau **Apabila embun mula turun (ramalan cuaca)**
  — yang boleh jauh selepas gelap pada petang yang kering. Pilihan ramalan terlebih dahulu meminta persetujuan anda untuk berkongsi
  **kawasan** pemotong rumput anda (kedudukannya dibundarkan kepada kira-kira 11 km, tidak pernah lokasi tepat) dengan perkhidmatan cuaca percuma
  Open-Meteo; ramalan hanya diminta selepas anda bersetuju, setiap 3 jam dan setiap hari, dan **Henti berkongsi** menamatkannya. Jika
  ramalan tidak dapat diperoleh pada hari itu, waktu mengikut matahari terbit + minit anda dan matahari terbenam, dan baris status memberitahunya.
  Baris status menunjukkan waktu hari ini, matahari terbit dan terbenam, bila embun kering dan mula turun, dan sama ada pemotong rumput
  telah mengesahkannya.

Panel menunjukkan apa yang dilaporkan oleh pemotong rumput itu sendiri. **Simpan** menunggu sehingga pemotong rumput melaporkan tetapan semasanya,
menghantar keseluruhan tetapan dan kemudian memberitahu sama ada pemotong rumput mengesahkannya. Toolkit mematuhi waktu yang sama apabila ia
menghantar pemotong rumput keluar semula selepas pengecasan. Jika masa itu kelihatan kelabu dalam aplikasi Lymow, tetapkannya sekali lagi.

## 🌐 Bahasa 🧰

**Tunjuk Toolkit dalam** salah satu daripada 24 bahasa: Inggeris (AS), Inggeris (UK), Belanda, Jerman, Perancis,
Sepanyol, Denmark, Finland, Sweden, Czech, Slovak, Hungary, Estonia, Latvia, Lithuania, Itali,
Portugis, Cina Ringkas, Poland, Croatia, Slovenia, Norway, Melayu dan Tamil. Setiap tab, bantuan hover, mesej dan pautan wiki mengikutinya, dan tarikh serta masa
ditulis mengikut cara bahasa anda menulisnya.

Pilihan itu **disimpan pada pelayan**, jadi ia menjadi piawai untuk keseluruhan pemasangan — setiap
pelayar, telefon dan panel Home Assistant yang membuka Toolkit menunjukkan bahasa yang sama. Anda juga boleh
memilihnya pada skrin log masuk sebelum anda log masuk. Mengubahnya akan memuat semula halaman.

Terjemahan disemak oleh pemilik dalam komuniti. Jika sesuatu frasa kedengaran salah, gunakan **Cadangkan susunan kata
yang lebih baik** dalam panel Bahasa — ia membuka laporan yang telah diisi dengan teks berkenaan.

## 📏 Unit ✅

**Imperial atau Metrik** untuk semua yang dipaparkan — ketepatan dalam ela berbanding meter, keluasan, ketinggian
potongan, dan sebagainya.

## ⚙️ Pilihan memotong ✅

Tetapan sebenar pemotong rumput, setiap satu menunjukkan **apa yang sedang ditetapkan pada pemotong rumput anda** supaya anda boleh
membandingkannya dengan aplikasi rasmi.

| Tetapan | Fungsinya |
|---|---|
| **Potong semasa hujan** | Sama ada pemotong rumput akan memotong semasa hujan. Apabila ia dimatikan dan hujan dikesan, pemotong rumput kembali ke dok dan anda menerima pemberitahuan — dan jadual yang dicetuskan semasa hujan tidak akan memulakan potongan. |
| **Brek Tangan Pengecasan** | Brek letak kereta untuk dok: **Hidup** mengunci roda pemotong rumput semasa ia mengecas supaya ia tidak boleh bergolek atau ditolak keluar dari sesentuh pengecasan. **Mati** membiarkannya bebas. *(Dipanggil “Kunci pengecasan” sebelum v1.48.1.)* |
| **Laluan kembali ke dok** | Laluan pulang. **Laluan Terus** memandu terus kembali merentasi rumput; **Ikut Perimeter** mengelilingi tepi zon sebagai ganti — lebih jauh, tetapi ia kekal di sempadan. *(Baharu dalam v1.48.1.)* |
| **Abaikan rumpai & anak pokok semasa bergerak** | Suis aplikasi rasmi *(v2.12.0)*: dengan Pengelakan halangan Pintar dihidupkan, **Hidup** membenarkan pemotong rumput memandu di atas rumpai dan anak pokok semasa ia bergerak dengan bilah dimatikan (ke zon lain atau kembali ke dok) dan bukan mengelilinginya; **Mati** mengelilinginya. Disimpan pada pemotong rumput; hanya boleh digunakan semasa pengelakan halangan ialah Pintar, dan pemotong rumput mesti melahu untuk menukarnya. |

Keempat-empatnya disimpan **pada pemotong rumput**, jadi ia terpakai untuk potongan berjadual dan potongan yang dimulakan daripada
aplikasi rasmi juga. Apabila anda mengubah salah satunya, Toolkit membacanya semula daripada pemotong rumput dan hanya melaporkannya
disimpan sebaik sahaja pemotong rumput mengesahkannya.

> **Dibaiki dalam v1.48.1:** mana-mana tetapan ini yang nilainya “sifar” — **Potong semasa hujan → Mati**,
> **Brek Tangan Pengecasan** dan **Ikut Perimeter** — tercicir dalam perjalanan ke pemotong rumput, yang
> kemudian mengekalkan apa sahaja yang sudah ada padanya. Memilihnya kelihatan berjaya tetapi tidak mengubah apa-apa. Kini ia
> digunakan dengan betul.

Senarai juntai bawah tidak lagi menunjukkan “Pilih…” — setiap satu bermula pada tetapan sebenar pemotong rumput anda. Sehingga pemotong rumput
melaporkannya, kawalan itu menunggu dan bukan menunjukkan nilai yang belum disahkannya.

## 📱 Akses Telefon & Pemberitahuan 🧰

Pautan selamat percuma untuk mencapai Toolkit dari mana-mana — **tiada akaun untuk dicipta, tiada persediaan
penghala, tiada pemajuan port** — serta **Kod QR** untuk menambahnya ke skrin utama telefon anda seperti
aplikasi.

Alamat itu **kekal**: ia kekal sama selepas pemotong rumput atau Toolkit dimulakan semula, dan
ia **disahkan benar-benar boleh bersambung sebelum QR ditunjukkan**, jadi anda tidak pernah mengimbas pautan yang mati.

👉 **[Akses Jauh dan Telefon Anda](Remote-Access-and-Phone-ms)** — termasuk maksudnya untuk
keselamatan, dan cara mematikannya.

**Pemberitahuan tolak** berada dalam bahagian yang sama: pemberitahuan skrin kunci tanpa aplikasi dan tanpa Home
Assistant, melalui pelayar telefon itu sendiri, percuma. Hidupkannya dari telefon: buka Toolkit daripada pautan luar
https-nya, tambahkannya ke skrin utama (satu ketikan pada Android; dua ketikan pada iPhone, ditunjukkan pada halaman),
dan tekan **Hidupkan untuk telefon ini**. Mesej yang sama dan senarai **Pemberitahuan yang mana** yang sama seperti saluran
Home Assistant; satu saluran pada satu masa. Halaman penuh: **[Pemberitahuan Tolak](Push-Notifications-ms)**.

**Pemberitahuan Lymow sendiri** *(v2.8.1)*: mesej yang diterima oleh aplikasi rasmi (potongan bermula, hujan, kerosakan
pengecasan) tiba melalui saluran yang sama, satu bagi setiap peristiwa. **Tahap pemberitahuan** yang ditunjukkan di situ ialah tetapan
aplikasi rasmi itu sendiri bagi setiap pemotong rumput; Toolkit mengekalkannya pada **Semua** dan ia dikunci, kerana Toolkit juga bangun
dan bertindak berdasarkan mesej itu. Apa yang sampai ke telefon anda masih dipilih dalam **Pemberitahuan yang mana**.

**Kekal bersambung sepanjang masa** *(v2.8.1, di bawah Ketersambungan)*: suis, mati secara lalai. Apabila pemotong rumput telah
berhenti selama seminit tanpa apa-apa untuk dirakam, Toolkit memutuskan sambungan daripada awan Lymow seperti yang dilakukan oleh aplikasi rasmi
apabila ia ditutup, dan bersambung semula sebaik sahaja Lymow memberitahu pemotong rumput bermula, menyambung semula atau berhenti kerana
ralat, apabila anda membuka halaman, menghantar arahan, sebelum jadual Toolkit, dan untuk kamera. Hidup = kekal bersambung
sepanjang masa, seperti sebelum ini. Lihat **[Data Lanjutan](Advanced-Data-Tab-ms)** → Trafik awan.

**Keutamaan rangkaian** *(v2.8.6, di bawah Ketersambungan)*: tetapan pemotong rumput itu sendiri, sama seperti
Tetapan → Rangkaian → Keutamaan Rangkaian dalam aplikasi rasmi, bagi setiap pemotong rumput. **Utamakan WiFi**: pemotong rumput menggunakan Wi-Fi apabila tersedia
dan bertukar ke 4G dengan sendirinya jika Wi-Fi terputus. **Utamakan 4G**: ia sentiasa menggunakan data selular apabila 4G tersedia —
caj data selular mungkin dikenakan. Toolkit bertanya sebelum menukar dan memberitahu apabila pemotong rumput telah mengesahkannya.


## 🌱 Ambang kesegaran 🧰

Berapa hari sebelum zon bertukar oren, dan berapa hari sebelum ia bertukar merah. Diterangkan dalam
**[Kalendar dan Penjadualan](Calendar-and-Scheduling-ms)**.

## 🛰 Had ketepatan RTK dan pautan 🧰

Betapa tepat kunci GPS mesti ada sebelum Toolkit menjeda pemotong rumput, dan apa yang berlaku apabila pautan radio
terputus — kedua-duanya boleh ditetapkan **bagi setiap zon atau saluran**, bukan hanya secara global, serta jarak “langkau berhampiran dok”
bagi setiap satu. Kawalan ini terletak dalam tetapan **Haba ketepatan (🛰)** dan **Haba pautan (📡)** pada peta,
tempat anda boleh melihat dan memilih zon.

👉 **[Peta Haba RTK dan Pautan](RTK-and-Link-Heat-Maps-ms)**

## 🔑 Kata laluan papan pemuka — bukan dalam Tetapan

Kata laluan yang melindungi halaman web itu sendiri — berasingan daripada akaun Lymow anda. Inilah yang
menghalang orang lain dalam rangkaian anda (atau di internet, jika anda telah menghidupkan pautan jauh) daripada
memandu pemotong rumput anda. Pilih kata laluan yang kuat.

Tiada kawalan kata laluan dalam Tetapan. Anda menetapkannya pada skrin pertama Toolkit (**Cipta kata laluan
aplikasi**, sekurang-kurangnya 4 aksara). Untuk menukarnya, gunakan **Lupa kata laluan?** pada skrin buka kunci: ia mengosongkan
kata laluan supaya anda boleh menetapkan yang baharu, dan demi keselamatan ia juga melog keluar Toolkit daripada akaun Lymow anda,
jadi anda perlu log masuk ke Lymow semula selepas itu — sehingga anda berbuat demikian, potongan berjadual dan pelindung keselamatan berhenti.
Peta, sandaran dan tetapan anda dikekalkan. Lihat **[Larian Pertama dan Log Masuk](First-Run-and-Sign-In-ms)**.

Kunci kedua untuk skrin yang sama, **Pengesahan Dua Faktor**, terdapat dalam bahagian **Keselamatan** —
lihat **[Pengesahan Dua Faktor](Two-Factor-Authentication-ms)**.

## 🔔 Kemas kini — tab tersendiri

Kemas kini bukan bahagian Tetapan: sejak **v2.7.1** ia ialah tab **Kemas kini** tersendiri, selepas Tetapan. Menyemak
kemas kini, pemasangan automatik, masa pemasangan dan **Versi Undur** semuanya ada di sana — lihat **[Mengemas Kini](Updating-ms)**.

## Tidak menjumpai sesuatu tetapan?

Sesetengah perkara terletak di tempat anda menggunakannya dan bukan dalam Tetapan:

| Mencari | Ia di sini |
|---|---|
| Ketinggian potongan, kelajuan, corak, sudut, jarak, susunan potongan | **Tetapan memotong** pada peta — **[Tetapan Potongan](Cutting-Settings-Explained-ms)** |
| Kelajuan bilah setiap zon, had RTK setiap zon | Tetapan tindanan peta — **[Peta Haba RTK](RTK-and-Link-Heat-Maps-ms)** |
| Warna cat kawasan dipotong dan kosongkan | Baris tindanan pada peta — **[Ikhtisar](Overview-Tab-ms)** |
| Pilihan Wi-Fi/4G kamera | **[Tab Kawalan jauh](Remote-Tab-ms)** |
| Tahap isyarat kamera — tahap sambung semula, 4G minimum, bila Auto meninggalkan dan kembali | Bahagian **Kamera** di atas |
| Jadual | **[Kalendar](Calendar-and-Scheduling-ms)** |
