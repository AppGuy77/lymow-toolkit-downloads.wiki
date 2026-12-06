🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Tab Data Lanjutan

Semua perkara lanjutan di satu tempat, dalam bahagian yang boleh dilipat. Tiada apa-apa di sini diperlukan untuk
pemotongan harian — tetapi di sinilah anda melihat apabila sesuatu tidak kena, dan inilah yang menjadikan
laporan pepijat yang baik.

## Sejarah potongan dan jumlah sepanjang hayat 🧰

Potongan anda yang telah selesai dan jumlah berjalan: keluasan dipotong, masa digunakan, potongan diselesaikan.

**Muat turunnya.** Bahagian Sejarah memotong mempunyai **Julat eksport** — Hari ini, Minggu ini, 30 hari terakhir,
Semua, atau julat dari/hingga tersuai — dengan **📋 Salin · ⬇ CSV · ⬇ TXT**. Fail disusun kepada tiga bahagian:
**jumlah sepanjang hayat** anda, **setiap potongan** dalam julat itu (tarikh, zon, keluasan, %, masa dan bateri yang digunakan), dan
**pecahan mengikut zon**. Tetapan setiap zon ialah tetapan peta **semasa** anda, kerana pemotong rumput
menyimpan zon mana yang dipotong oleh setiap potongan serta keluasan/masa/%nya, tetapi bukan tetapan yang digunakannya pada masa itu. Eksport
**Semua** yang besar membaca seluruh sejarah awan, jadi ia mungkin mengambil sedikit masa — butang menunjukkan ikon berputar dan
kekal dinyahdayakan sehingga fail sedia, jadi satu ketikan sudah memadai.

## Diagnostik langsung 🧰

- **Status motor & bilah** — masalah pemanduan dan bilah yang dilaporkan oleh pemotong rumput, dalam bahasa mudah:
  terlampau panas, tersekat/rintangan, arus lampau, tersangkut, terangkat/condong. Suhu motor dan arus yang ditarik
  juga ada di sini; arus yang tinggi bermaksud motor sedang melawan sesuatu.
- **Komputer Toolkit** — ruang kosong pada pemacu tempat data Toolkit disimpan, secara langsung. Bertukar merah
  di bawah 2 GB: pada Home Assistant, itulah tahap di mana kemas kini add-on berhenti ditawarkan dan
  pangkalan data boleh gagal. Panel ini masih terbuka walaupun halaman Storan Home Assistant sendiri tidak terbuka.
  Ia juga memberitahu apabila pemacu itu **baca sahaja** (Linux berbuat demikian selepas ralat cakera — pemacu itu mungkin
  sedang rosak): tiada apa-apa boleh disimpan ketika itu, dan arahan pemotong rumput masih dihantar tetapi melaporkan bahawa tiada sandaran disimpan.
- **RTK / GPS** — kualiti kunci (Tiada kunci / Apung / RTK terkunci) sebagai keputusan Toolkit berdasarkan bendera
  penentududukan pemotong rumput dan bacaan segar penerima RTK itu sendiri (satu nota menyatakan yang mana menentukan apabila kedua-duanya
  tidak sepadan), ketepatan mendatar dalam meter,
  satelit yang dijejak bagi setiap jalur, nisbah isyarat kepada hingar, dan umur data pembetulan daripada
  pangkalan (lebih rendah bermakna lebih segar dan lebih baik).
- **Rangkaian / selular** — pautan mana yang digunakan pemotong rumput, nama dan isyarat WiFi, isyarat LTE, status
  SIM.
- **Semua (semua medan yang dinyahkod)** — setiap nilai yang dihantar oleh pemotong rumput, mentah. Berguna apabila seseorang meminta anda menyemak
  sesuatu yang khusus.

Halakan tetikus pada **?** di sebelah mana-mana nilai untuk penerangan dalam bahasa mudah tentang maksudnya.

## 🔋 Bateri & pengecasan *(v1.46, dibina semula dalam v1.49)*

Bateri melakukan tiga perkara yang berbeza, dan sehingga v1.49 log ini hanya dapat melihat satu daripadanya. Ia tahu
sama ada pemotong rumput sedang mengecas, jadi **semua yang lain direkodkan sebagai berada di dok** — termasuk
potongan yang telah selesai. Larian yang menggunakan 63% bateri selama dua jam muncul sebagai *"Di dok, tidak
mengecas — 99% → 36%"*, dan ia turut menyeret angka susutan semasa diletakkan bersamanya.

Memotong, mengecas semula dan berada di dok kini merupakan tiga perkara yang berasingan.

**Memotong** — satu perjalanan keluar dari dok, dari saat meninggalkannya hingga kembali, termasuk perjalanan pulang
dan sebarang pemanduan kawalan jauh. Ia menunjukkan kos perjalanan itu: bateri yang digunakan sejam, dan **berapa banyak rumput
yang diperoleh dengannya**, dalam unit anda sendiri. Nombor terakhir itulah yang perlu diperhatikan sepanjang musim — rumput yang dipotong bagi setiap peratus
bateri yang menurun ialah cara bilah tumpul, pertumbuhan tebal atau bateri yang semakin usang kelihatan sebelum ia mengejutkan
anda.

**Cas semula** — satu pengisian semula, dari peratusan semasa pemotong rumput tiba di dok sehingga penuh, dalam satu baris. Lymow
yang berada di dok tidak mengecas hingga penuh lalu berhenti: ia menurun beberapa peratus, mengisi dirinya semula, dan
berulang, selalunya berpuluh-puluh kali sehari. Pengisian semula yang sebenar tersebar merentasi banyak kitaran itu, jadi kitaran tersebut
dicantumkan semula — termasuk jurangnya, kerana masa itu sebahagian daripada tempoh yang diambil. Tambahan kecil pada
bateri yang sudah penuh tidak dikira sebagai cas semula.

**Di dok** — susutan perlahan semasa diletakkan, diukur hanya daripada masa yang benar-benar dihabiskan di situ.

Di bawahnya, sejarah penuh sambung dan putus disimpan tepat seperti sebelum ini, kerana itulah yang
menjadikan kerosakan pengecasan mudah difahami: sebarang kerosakan yang dilaporkan oleh pemotong rumput pada saat itu ditunjukkan pada barisnya,
yang mengubah *"ralat 51 lagi"* menjadi *"ralat 51 selepas ia mengecas selama empat puluh minit"*.

Ia dibuka dengan ringkasan dalam bahasa mudah bagi hari terakhir, contohnya:

> Memotong menggunakan kira-kira 27% bateri sejam sepanjang 2 larian. Mengecas semula mengambil kira-kira 1.2 jam untuk
> mengembalikan 63%. Semasa diletakkan di dok ia kehilangan kira-kira 3% sejam. Satu kerosakan dilaporkan dua kali semasa mengecas:
> Pengecasan tidak dikesan.

Baris yang direkodkan **sebelum v1.49** dibiarkan seperti sedia ada dan tidak dikira dalam mana-mana angka — baris itu tidak dapat
menyatakan yang mana satu daripada kedua-duanya, dan meneka akan memasukkan semula pemotongan ke dalam angka dok. Mematikan
**Rekod pengecasan** dan menghidupkannya semula memulakan log yang bersih.

Satu baris bagi setiap **perubahan** keadaan pengecasan, tidak sekali-kali satu bagi setiap bacaan, jadi pemotong rumput yang diletakkan selama seminggu tidak
memenuhkan fail. Rakaman dihidupkan secara lalai: ia membaca data yang sudah dihantar oleh pemotong rumput, jadi ia tidak menambah
penggunaan awan. Terdapat suis untuk menghentikan baris baharu dan 🗑 untuk mengosongkan sejarah.

## ☁️ Trafik awan 🧰 *(v2.8.1)*

Berapa banyak Toolkit berkomunikasi dengan pemotong rumput ini melalui awan Lymow:

- **Mesej yang dihantar dalam sejam yang lalu.**
- **Mod** — apa yang sedang dilakukannya sekarang, dalam satu baris:
  - **Tidur** — terputus, tiada apa-apa dihantar, seperti aplikasi rasmi apabila ditutup; mesej Lymow seterusnya membangunkannya.
  - **Berhenti** — tiada apa-apa untuk dirakam, tiada apa-apa dihantar; tidur dalam masa seminit.
  - **Mengecas** — bateri dibaca setiap 5 minit untuk pemberitahuan *Dicas penuh* anda.
  - **Memotong** — satu mesej setiap 30 saat (pemotong rumput melaporkan kedudukan dan statusnya sendiri); dengan peta
    haba dihidupkan, setiap bacaan RTK yang dibuat oleh papan pemotong rumput; dengan hanya pelindung dihidupkan, satu setiap 15 saat.
  - **Halaman ini terbuka** — status setiap 3 saat, dan pengecatan kawasan yang dipotong setiap 3 saat semasa ia memotong.
  - **Tidak menjawab** — pemotong rumput tidak menjawab (dimatikan, tiada isyarat): satu mesej seminit, tidur selepas
    5 minit melainkan ada seseorang yang sedang melihat.
- **Jawapan terakhir daripada pemotong rumput** dan **Sambungan** — bersambung, atau tidur, dan sebab ia dikekalkan bersambung ("jadual
  Toolkit akan tiba", "pelindung sedang menunggu untuk menyambung potongan", …).

Apabila pemotong rumput berhenti tanpa apa-apa untuk dirakam, Toolkit memutuskan sambungan seminit kemudian dan bersambung semula
sebaik sahaja Lymow mengatakan pemotong rumput telah bermula, disambung atau berhenti kerana ralat, apabila anda membuka halaman atau menghantar arahan,
sebelum jadual Toolkit dan untuk kamera. **Kekal bersambung sepanjang masa** (Tetapan → Ketersambungan)
mengekalkannya bersambung, seperti sebelum ini. Tidur bukan "luar talian" bagi Home Assistant, yang menyimpan nilai terakhir.

## Log peristiwa 🧰

**Simpan selama (hari)** *(v2.9.2)*: Log peristiwa, Sejarah telemetri, Bateri & pengecasan dan log RTK masing-masing mempunyai
kotak **Simpan selama** di sebelah suisnya. Setiap satu menyimpan 1–365 hari terakhirnya (30 melainkan anda mengubahnya); entri yang lebih lama
dibuang setiap jam.

Sejarah bertarikh bagi semua perkara yang penting. Dalam Mod Armada, **Tunjuk** memilih **Pemotong rumput tab ini** atau **Semua pemotong rumput** — peristiwa setiap
pemotong rumput dalam satu senarai mengikut masa, setiap baris bermula dengan nama pemotong rumput *(v2.15.0)*; log yang dimuat turun dinamakan mengikut
pemotong rumput yang peristiwanya terkandung di dalamnya.

- Setiap **perubahan pada apa yang sedang dilakukan pemotong rumput** — bermula, disambung, dijeda, menuju pulang, di dok,
  mengecas, dicas penuh, menunggu, kawalan jauh, mengemas kini — dan **siapa yang menyebabkannya**: bahagian
  Toolkit yang menghantar arahan (butang, peraturan atau pelindung mana), atau **tidak diarahkan oleh Toolkit** apabila
  aplikasi rasmi, Toolkit lain pada akaun yang sama, atau pemotong rumput itu sendiri yang melakukannya. Permulaan yang dibuat oleh
  jadual pemotong rumput sendiri dinamakan sedemikian apabila pemotong rumput melaporkannya. *(v2.8.0)*
- Baris mula, sambung dan tamat **menamakan zon** — "2 daripada 5 zon", "kesemua 5 zon", atau "zon belum
  dilaporkan" diikuti dengan baris yang menamakannya sebaik sahaja pemotong rumput melaporkannya — dan penanda berwarna memudahkan baris itu dicari:
  🟢 bermula, 🟡 dijeda, 🟣 disambung.
- Setiap **jeda keselamatan, sambung automatik dan cubaan semula** — dengan lokasi dan bacaan yang
  mencetuskannya.
- Setiap **ralat dan amaran yang dilaporkan oleh pemotong rumput, diterjemahkan ke dalam bahasa mudah** — "Arus lampau
  bilah", "Pemotong rumput tersangkut", "Isyarat RTK lemah", dan sebagainya.
- **Peristiwa sambungan** — pautan terputus, sambung semula, dan perebutan akaun ("Aplikasi lain sedang
  menggunakan sambungan akaun Lymow ini").
- **Perubahan pangkalan RTK**, dengan 4 aksara terakhir setiap nombor siri dan siapa yang menukarnya.
- *(v2.8.1)* **📤 Dihantar ke pemotong rumput** — setiap arahan yang dihantar oleh Toolkit, dengan apa yang menghantarnya, supaya "tidak
  diarahkan oleh Toolkit" boleh disemak berbanding senarai itu. Setiap perubahan pada apa yang sedang dilakukan pemotong rumput kini
  direkodkan sebaik sahaja ia berlaku (bukan hanya yang ditangkap oleh semakan berkala), memandu pemotong rumput dari tab Kawalan jauh
  dikreditkan kepada Toolkit, potongan yang dimulakan oleh jadual pemotong rumput sendiri dinamakan setiap kali, dan permulaan yang diumumkan
  pemotong rumput sejurus kemudian mendapat baris susulan.
- *(v2.8.1)* **Mesej Lymow sendiri** (📲 "Pemotongan telah bermula…"), baris **Amaran & ralat disimpan** dan **Batalkan
  potongan yang tidak dimulakan oleh Toolkit: hidup/mati**, serta baris **😴 Terputus daripada awan sehingga diperlukan / ⏰ Disambung semula ke awan** beserta sebabnya.

Setiap baris membawa **tarikh** serta masanya.

**Ia disimpan pada cakera**, jadi ia kekal selepas mula semula, kemas kini, atau sekadar menutup pelayar — log
yang anda baca pada waktu pagi masih mengandungi malam tadi.

**Rekod peristiwa** menghidupkan atau mematikan kod ralat dan amaran pemotong rumput; **semua yang lain sentiasa
dilog** — permulaan, hentian, menuju dok, arahan Toolkit sendiri dan tindakan keselamatan. v2.8.0 menghidupkannya
sekali untuk semua orang.
Kod sementara yang berubah-ubah semasa permulaan (seperti "Permulaan perkhidmatan lokasi tamat masa") dilog
secara berjimat supaya ia tidak membanjiri senarai.

**📋 Salin** mengambil apa yang ada pada skrin; **⬇️ Muat turun (.txt)** menyimpan seluruh log yang direkodkan sebagai fail teks —
itulah perkara paling berguna untuk dilampirkan pada [laporan pepijat](Reporting-Bugs-and-Security-ms).

## Log RTK 🧰

Untuk menjejak masalah radio LoRa atau navigasi GPS.

- Bacaan langsung **bit sesaat** dan **ketepatan** di pengepala.
- **Perakam** pilihan yang merekod data GPS dan LoRa bersama-sama, **satu baris bagi setiap degupan**. Ia
  terus merakam **tanpa pelayar dibuka**.
- Sejak **v1.48.2**, semasa rakaman dihidupkan, Toolkit bertanya kepada pemotong rumput **kira-kira setiap 2 saat**
  dan bukannya 30 saat seperti biasa apabila tiada sesiapa melihat — sepantas yang pemotong rumput mampu menjawab. Itu penting:
  sebelum ini, log menunjukkan kekerapan *Toolkit* bertanya dan bukannya kekerapan *pemotong rumput anda*
  melapor, jadi pemotong rumput yang melapor dengan pantas kelihatan sama dengan yang melapor dengan perlahan. **Ia menggunakan
  data yang jauh lebih banyak semasa dihidupkan — matikannya apabila anda selesai merakam.**
- Isih, tapis mengikut GNSS atau LoRa, **📋 salin**, atau **eksport ke CSV atau TXT** — muat turun sepadan dengan
  tab yang sedang anda buka.
- Setiap baris bermula dengan **Pemotong rumput** — mesin mana yang menghasilkannya, supaya log daripada beberapa mesin kekal
  boleh dikenal pasti — diikuti dengan **Status**: apa yang sedang dilakukan pemotong rumput itu pada saat itu (Memotong, Dijeda,
  Menuju dok, Mengecas, Kawalan jauh dan sebagainya). Status ialah konteks yang diperlukan oleh baki baris itu. Kunci
  yang lemah semasa pemotong rumput berada di dok di bawah cucur atap adalah normal; nombor yang sama semasa
  **Memotong** ialah kerosakan yang anda cari. Kedua-dua lajur juga ada dalam muat turun CSV dan TXT, dengan
  status ditulis dalam perkataan.
- Kemudian masa sampel, dan bacaan: kualiti kunci sebagai bendera pemotong rumput sendiri (**Kualiti kunci**) dan
  keputusan Toolkit (**Kunci** — bendera yang dinaikkan oleh bacaan segar daripada penerima RTK, nilai yang
  digunakan oleh pelindung ketepatan untuk menilai) bersebelahan, ketepatan, umur pembetulan, daya pemprosesan LoRa
  bagi setiap saluran, status pangkalan dan kadar ralat, **jumlah satelit dan kiraan bagi setiap jalur (L1/L2/L5)**,
  **isyarat kepada hingar bagi setiap jalur**, **gangguan radio (CW)** dan **gandaan penerima (PAG)** bagi setiap saluran,
  dan kedudukan.
- Log yang anda rakam **sebelum v1.41.1** juga menunjukkan kedua-dua lajur — status sentiasa
  direkodkan, cuma ia tidak dipaparkan. Tiada apa-apa yang perlu dirakam semula.

> Tidak pasti maksud sesuatu lajur? **📖 Glosari** (di sebelah versi di pengepala) mentakrifkan setiap
> satu daripadanya, menghuraikan setiap singkatan, dan menerangkan kesemua 113 kod ralat dan amaran pemotong rumput.

Jika pemotong rumput anda kehilangan pautan RTK secara rawak dan merayau, hidupkan perakam dan biarkan ia berjalan —
kemudian eksport tempoh sekitar kejadian itu. Lihat juga **log cicir** automatik dalam
**[Peta Haba RTK dan Pautan](RTK-and-Link-Heat-Maps-ms)**, yang menangkap keciciran dengan sendirinya tanpa
anda perlu memerhati.

## Sejarah telemetri dan pengimbas medan 🧰

Sejarah bergulir data pemotong rumput, serta alat penyelidikan yang mengimbas data langsung untuk medan baharu atau
yang tidak diketahui — beginilah toolkit terus berkembang apabila perisian tegar pemotong rumput berubah.
**📋 Salin** mengambil keseluruhan output imbasan.

Ini ialah alat pemerhatian baca sahaja. Ia selamat dijalankan dan tidak mengubah apa-apa pada
pemotong rumput.

## Apa yang perlu dihantar bersama laporan pepijat

1. **Versi** anda (ditunjukkan di pengepala).
2. **Log peristiwa** — **⬇️ Muat turun (.txt)** — meliputi masa ia tidak kena.
3. Apa yang anda jangkakan berbanding apa yang berlaku, dan masa ia berlaku.
4. Jika ia berkaitan RTK/pautan: **eksport log RTK**.

> ⚠️ **Sebelum menampal di mana-mana tempat awam:** eksport ini boleh mengandungi **koordinat GPS** anda,
> iaitu lokasi kediaman anda. Jangan tampal data peta atau kedudukan mentah ke dalam isu
> awam. Lihat **[Melaporkan Pepijat dan Isu Keselamatan](Reporting-Bugs-and-Security-ms)**.
