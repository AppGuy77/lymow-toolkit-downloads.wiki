🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt) · [🇨🇳 简体中文](RTK-and-Link-Heat-Maps-zh) · [🇵🇱 Polski](RTK-and-Link-Heat-Maps-pl) · [🇭🇷 Hrvatski](RTK-and-Link-Heat-Maps-hr) · [🇸🇮 Slovenščina](RTK-and-Link-Heat-Maps-sl) · [🇳🇴 Norsk bokmål](RTK-and-Link-Heat-Maps-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](RTK-and-Link-Heat-Maps-ta)

# Peta Haba RTK dan Pautan

Dua lapisan haba yang berasingan pada peta, masing-masing dengan tetapan ⚙️ sendiri. Tunjukkan salah satu, kedua-duanya, atau tiada langsung. Ia 🧰 khusus Toolkit, dibina daripada **setiap potongan yang anda lakukan**, dan **tidak menambah penggunaan awan** — data itu memang sudah mengalir.

Kedua-duanya menjawab dua soalan yang berbeza, dan mengetahui yang mana satu menjimatkan banyak tekaan.

## 🛰 Berbilang pangkalan RTK *(v2.7.1)* 🧰

Jika anda menggunakan **lebih daripada satu stesen pangkalan RTK** — yang kedua untuk bahagian hartanah yang jauh, atau pangkalan yang anda alihkan antara beberapa tempat — setiap peta yang disimpan telah diukur berdasarkan **satu pangkalan tertentu**. Pemotong rumput tidak merekodkan pangkalan yang mana, jadi memulihkan peta boleh menyebabkan pemotong rumput terikat pada pangkalan yang salah: ia kemudian akan memotong dengan **ofset sejauh jarak antara kedua-dua pangkalan**, memaparkan ralat ketidakpadanan pangkalan, dan mewarnakan peta haba di tempat yang salah.

**Tetapan → Berbilang RTK** menyelesaikannya:

- Ia menyenaraikan **pangkalan** anda. Pangkalan yang dilaporkan oleh pemotong rumput sudah ada di situ — berikan ia **nama** yang anda kenali (medan nombor siri cukup lebar untuk dibaca). Tambah yang lain mengikut nombor siri dan nama.
- Ia membolehkan anda **menetapkan setiap peta yang disimpan kepada satu pangkalan**. Mana-mana peta yang anda **sandarkan daripada Toolkit** ditanda dengan pangkalan tempat ia dibuat, jadi ia terisi dengan sendirinya; peta lama anda tetapkan sekali secara manual.
- Semasa **pemulihan**, dan pada **setiap pertukaran dalam larian berbilang peta**, Toolkit **mengikat pangkalan peta itu sebelum pemotong rumput memotong**, supaya kedudukannya dan kedua-dua peta haba sejajar.
- Pangkalan hanya ditukar **semasa pemotong rumput berada di doknya** *(v2.8.0)*: pemulihan di luar dok ditolak dengan mesej, dan larian berbilang peta menghantar pemotong rumput pulang dahulu — menukar pangkalan di tengah laman boleh meletakkannya di luar petanya.
- **Imejan satelit setiap pangkalan** *(v2.8.0)*. Setiap pangkalan meletakkan peta anda pada foto satelit dengan sedikit berbeza, jadi setiap pangkalan mendapat **penjajaran imejan sendiri bagi setiap penyedia imejan**. Setiap baris pangkalan menyatakan sama ada ia sudah dijajarkan untuk penyedia yang dipaparkan, dan **Jajarkan imejan** menyandarkan peta semasa pemotong rumput, memuatkan salah satu peta pangkalan itu (pemotong rumput di doknya), dan membuka peta dalam keadaan tidak berkunci dengan sepanduk: seret foto ke tempatnya dan tekan **🔒 Kunci imejan**. Kemudian ia menawarkan pangkalan seterusnya, atau meletakkan semula peta biasa anda. Menukar pangkalan menukar penjajaran dengan sendirinya — dalam Mod Armada juga, di mana imejan mengikut pangkalan pemotong rumput yang dipilih dan garis luar setiap pemotong rumput lain dialihkan supaya sepadan. Pangkalan yang belum anda jajarkan menggunakan penjajaran lokasi; penjajaran yang anda ada sebelum v2.8.0 dikekalkan untuk pangkalan tempat pemotong rumput berada ketika itu.
- Halaman ini menunjukkan **nombor siri penuh** setiap pangkalan; log peristiwa hanya menunjukkan 4 aksara terakhirnya.
- Peta yang **tidak ditetapkan pangkalan** mengekalkan pangkalan yang digunakan pemotong rumput sekarang — tiada apa yang berubah untuk laman yang hanya ada satu pangkalan, di mana anda langsung tidak memerlukan halaman ini.

Ini hanya tentang pangkalan *mana* yang didengar oleh pemotong rumput. Di mana pangkalan itu *boleh dicapai* ialah peta **Haba pautan** di bawah.

## Pertama, dua perkara yang boleh menjadi masalah

Pemotong rumput anda menentukan kedudukannya dengan **RTK GPS**: ia menerima isyarat satelit *dan* aliran pembetulan daripada **stesen pangkalan RTK** anda, yang dihantar melalui **pautan radio LoRa**. Kedua-duanya mesti berfungsi.

| Lapisan | Soalan yang dijawabnya | Punca biasa kawasan yang teruk |
|---|---|---|
| 🛰 **Haba ketepatan** | *Bolehkah pemotong rumput melihat langit dengan cukup baik di sini?* | Pokok, bangunan, pagar, isyarat yang memantul dari dinding |
| 📡 **Haba pautan** | *Bolehkah pemotong rumput masih mendengar stesen pangkalan di sini?* | Jarak, rupa bumi, dinding atau cerun antara pangkalan dan pemotong rumput |

**Pemotong rumput yang merayau keluar sempadan biasanya masalah Pautan, bukan masalah Ketepatan.** Apabila pautan radio terputus, pembetulan berhenti tiba dan kedudukan pun hanyut.

## 🛰 Haba ketepatan

Grid berwarna yang menunjukkan sebaik mana **kunci kedudukan satelit (RTK)** di seluruh hartanah anda — tajam / merosot / lemah.

Gunakannya untuk:

- **Menentukan tempat pangkalan RTK anda.** Alihkan, potong, bandingkan. Inilah cara terpantas untuk mencari tempat yang benar-benar lebih baik daripada meneka.
- **Mencari sudut bermasalah** — batas di bawah pokok itu di mana ia sentiasa jadi tidak menentu.
- **Memutuskan di mana had perlu dilonggarkan atau diketatkan** (di bawah).

## 📡 Haba pautan

Sesihat mana **pautan radio pangkalan ↔ pemotong rumput** di setiap tempat. Inilah lapisan yang menemui **zon tanpa komunikasi** dan **had jarak serta rupa bumi** sebenar bagi persediaan anda.

Jika satu sudut yang jauh sentiasa merah di sini, tiada penalaan GPS yang dapat membantu — pemotong rumput tidak dapat mendengar pangkalannya di situ. Alihkan pangkalan lebih tinggi atau lebih ke tengah, atau terima bahawa sudut itu memerlukan pendekatan lain.

## Cara membacanya

**Simpan selama (hari)** *(v2.9.2, Peta ⚙️)*: peta Haba pautan dan Haba ketepatan masing-masing menyimpan 1–365 hari terakhirnya (30 kecuali anda mengubahnya); bacaan yang lebih lama dibuang setiap jam.

- Kedua-duanya memberi **pemberat lebih kepada laluan terkini**, jadi zon mati yang **berterusan** jelas kelihatan manakala gangguan sekali-sekala pudar. Itu memang disengajakan — ia menghalang satu petang yang buruk daripada mencemarkan peta secara kekal.
- **Letakkan tetikus di mana-mana** untuk membaca angka tepat bagi tempat itu.
- **Pilih warna anda sendiri** untuk setiap jalur daripada palet — tanpa perlu menaip kod hex.
- Ia hanya mewarnakan **tempat pemotong rumput benar-benar pernah lalu**. Kawasan kosong bermaksud belum ada data, bukan data yang baik.

## 📡 Log cicir automatik 🧰

Jika pemotong rumput anda **kehilangan pautan RTK secara rawak dan menjadi luar talian** — kemudian kembali beberapa minit kemudian, kadangkala selepas merayau keluar sempadan — fungsi ini menangkapnya untuk anda.

Toolkit merekodkan **setiap keciciran dan pemulihan dengan sendirinya**, bersama:

- **cap masa**
- **lokasi** ia berlaku
- **nilai pautan** pada ketika itu

Jadi keciciran rawak yang jarang berlaku dapat ditangkap **tanpa anda perlu duduk memerhati skrin diagnostik menunggunya**. Bacanya dalam **Haba pautan ⚙️**.

Inilah perkara paling berguna untuk dilampirkan semasa melaporkan masalah “pemotong rumput saya asyik luar talian”.

## 🛰 Had ketepatan RTK setiap zon 🧰

Anda boleh menetapkan **setepat mana kunci GPS mesti ada sebelum Toolkit menjeda pemotong rumput** — dan menetapkannya **secara berasingan untuk setiap zon atau saluran**.

Mengapa ia penting: satu ambang global memaksa pilihan yang mustahil jika hartanah anda bercampur. Cukup ketat untuk jalur di tepi jalan bermaksud pemotong rumput sentiasa berhenti di padang terbuka; cukup longgar untuk padang bermaksud tiada perlindungan sebenar di tempat yang penting.

Jadi:

- **Lebih longgar** di kawasan terbuka luas di mana hanyut seketika tidak membahayakan.
- **Lebih ketat** berhampiran jalan, tebing curam, kolam atau batas bunga.
- Di mana zon **bertindih**, had yang **paling ketat** terpakai.
- Terdapat **jejari di sekeliling dok di mana semakan dilangkau**, kerana kunci biasanya lemah betul-betul di dok — tanpa zon kelonggaran itu, pelindung akan menghalang pemotong rumput daripada pernah keluar.

**Cara menetapkannya:** pilih zon atau saluran pada peta **dahulu**, kemudian buka ⚙️, tetapkan nilai, dan tekan **Simpan had ke yang terpilih**. Entri yang disimpan menunjukkan lencana 📍 apabila anda meletakkan tetikus di atasnya pada peta. **Kosongkan pengatasan pada yang dipilih** mengembalikannya kepada had global. Jika tiada apa yang dipilih, nilai yang anda tetapkan *ialah* had global.

### Menetapkan angka

Had dan jejari dok menggunakan **butang ▼ ▲ dengan kotak yang boleh anda taip**, bukan peluncur. Tahan butang untuk bergerak dengan pantas; saiz langkah menjadi lebih halus apabila angka semakin kecil, jadi 0.05 m sama mudah dicapai seperti 87 m — sesuatu yang tidak mungkin dilakukan oleh peluncur yang merangkumi seluruh julat, terutamanya dengan ibu jari.

**Had boleh mencapai 100 m; jejari dok boleh mencapai 15 m.** Had 100 m kedengaran tidak masuk akal untuk laman rumput, dan untuk laman rumput memang begitu. Ia wujud untuk dok di dalam garaj, bangsal, atau tersorok di belakang rumah, di mana pemotong rumput boleh melaporkan ketidakpastian *berpuluh-puluh meter* sehingga ia berundur keluar ke kawasan terbuka. Menetapkan had setinggi itu secara praktikalnya bermaksud “jangan lindungi di sini” — yang memang tepat di tempat pemotong rumput menavigasi menggunakan kameranya.

> **Jika anda telah menetapkan had longgar di suatu tempat dan ia masih menjeda**, pastikan anda menggunakan v1.39 atau
> lebih baharu. Sebelum itu, bacaan yang sangat lemah menyebabkan Toolkit mengambil kira sebahagian besar hartanah anda sekali gus
> lalu menggunakan had paling ketat yang ditemuinya di mana-mana — jadi had longgar yang anda tetapkan untuk tempat itu
> tidak akan pernah berkuat kuasa. Had untuk tempat pemotong rumput sebenarnya berada sekarang yang menang.

## 📡 Jeda pautan (LoRa) setiap zon 🧰

Idea yang sama, digunakan pada **pautan radio** — dan bagi kebanyakan orang inilah yang lebih berguna.

Tempat mati LoRa mengikut **rupa bumi**, bukan laman rumput anda. Di belakang bangsal, di bawah cerun, di sebalik tembok batu: pautan terputus di situ setiap kali, dan di banyak tempat itu pemotong rumput masih menjejak dengan baik menggunakan kameranya. Menghentikan potongan di situ bukan keselamatan, ia hanya gangguan. Tetapi dua zon dari situ, di sebelah jalan, pautan yang terputus memang sebab sebenar untuk berhenti.

Jadi setiap zon dan saluran mengekalkan kelakuan global anda melainkan anda memberinya salah satu daripada dua pengatasan:

| Kelakuan | Apa yang berlaku di situ |
|---|---|
| *Tiada pengatasan* (lalai) | Menggunakan tetapan pelindung pautan global anda. **Kosongkan pengatasan pada yang dipilih** mengembalikan tempat ke sini |
| **Hanya apabila terputus sepenuhnya (abaikan lemah)** | Keciciran sebenar masih menjeda; pautan yang sekadar *lemah* diabaikan **di sini** |
| **Jangan jeda di sini** | Pelindung pautan dimatikan sepenuhnya untuk tempat itu |

- Pilih zon/saluran pada peta, buka **📡 Haba pautan ⚙️**, pilih **Tingkah laku untuk yang dipilih**, tekan **Simpan kelakuan ke yang terpilih**. Tempat yang disimpan menunjukkan lencana 📡 apabila tetikus diletakkan di atasnya.
- Di mana pemotong rumput mungkin berada dalam lebih daripada satu zon sekali gus, pilihan yang **paling ketat** terpakai — pengecualian tidak pernah mengatasi jiran yang lebih ketat.
- Tetapan setiap zon hanya boleh *lebih longgar* daripada tetapan global anda, tidak pernah lebih ketat.
- **Langkau berhampiran dok** berfungsi di sini juga, atas sebab yang sama seperti pelindung ketepatan: dok di dalam bangunan ialah tempat mati yang kekal, dan menjeda di situ menyebabkan pemotong rumput terkandas di satu-satunya tempat yang ia mesti boleh keluar.

> **Mulakan dengan sempit.** Kecualikan tempat mati khusus yang telah anda sahkan pada peta Haba pautan — bukan
> separuh daripada keseluruhan hartanah. Pelindung itu wujud kerana pemotong rumput yang kehilangan pembetulan boleh hanyut keluar
> sempadan, dan setiap pengecualian ialah tempat di mana perkara itu tidak akan dihalang.

Pelindung yang bertindak berdasarkan semua ini — menjeda dan menyambung potongan — terdapat di halaman **[Pelindung Keselamatan dan Pemulihan Automatik](Safety-Guards-and-Auto-Recovery-ms)**.

## Aliran kerja yang praktikal

1. **Potong seperti biasa selama seminggu dua.** Biarkan kedua-dua peta haba terisi.
2. **Lihat Haba pautan dahulu.** Mana-mana kawasan yang sentiasa teruk ialah masalah kedudukan pangkalan atau rupa bumi — betulkannya sebelum menala perkara lain.
3. **Kemudian lihat Haba ketepatan.** Kawasan lemah yang berterusan di bawah pokok atau di tepi rumah ialah hukum fizik; rancang dengan mengambil kiranya.
4. **Tetapkan had ketepatan setiap zon** — ketat di tempat kesilapan mahal, longgar di tempat yang tidak.
5. **Kecualikan tempat mati LoRa yang telah disahkan** — yang ditunjukkan merah oleh Haba pautan setiap kali, di mana anda tahu pemotong rumput terus berjalan dengan baik. Gunakan *Hanya apabila terputus sepenuhnya (abaikan lemah)* dahulu; gunakan *Jangan jeda di sini* hanya di tempat walaupun keciciran penuh tidak menimbulkan masalah.
6. **Hidupkan pelindung** dalam tetingkap ⚙️ setiap peta haba supaya pemotong rumput benar-benar menjeda dan bukannya memotong secara buta. Setiap pelindung berfungsi sendiri — tiada apa-apa dalam Tetapan perlu dihidupkan untuknya, dan tetingkap itu menunjukkan secara langsung apa yang dilihat dan akan dilakukan oleh pelindung.
7. **Semak log cicir** selepas sebarang kejadian “ia luar talian lagi”.

## Berkaitan

- Angka langsung dan perakam RTK: **[Data Lanjutan](Advanced-Data-Tab-ms)**
- Apa yang menjeda dan menyambung potongan: **[Pelindung Keselamatan](Safety-Guards-and-Auto-Recovery-ms)**


## 🛰 Kawasan Apung dan Tiada kunci *(v1.46)*

Dua warna tambahan di sebelah tiga warna ketepatan, dihidupkan bersama dengan **Tunjuk kawasan Apung / Tiada kunci**. Ia menjawab soalan yang berbeza daripada warna ketepatan: bukan *setepat mana kuncinya*, tetapi *adakah terdapat kunci yang boleh digunakan langsung*.

- **Kunci apung** — pemotong rumput hanya berjaya mendapat kunci separa di situ, kira-kira 40 cm dan bukannya sentimeter. Biasanya pokok, dinding atau bumbung yang mengurangkan pandangannya ke langit.
- **Tiada kunci** — tiada penyelesaian RTK: sama ada langsung tiada apa-apa daripada satelit, atau hanya GPS biasa, tepat setakat beberapa meter — sama tidak bergunanya untuk memotong hingga ke sempadan.

**Tempat Tiada kunci tidak pernah direkodkan sebelum v1.46.** Ia tiada bacaan ketepatan untuk disimpan, jadi peta hanya mengabaikannya — bermakna satu perkara yang paling patut dilihat ialah satu-satunya perkara yang tiada. Kini ia direkodkan, dan ia **tidak** menjejaskan angka ketepatan purata dan terburuk yang ditunjukkan dalam tetapan peta haba, kerana ia tidak pernah mengukur ketepatan.

Kedua-dua warna itu diwarnakan **di atas** warna ketepatan, jadi kawasan tiada kunci tidak pernah tersembunyi di bawahnya. Ia juga berfungsi sendiri: matikan haba ketepatan dan biarkan yang ini hidup, dan hanya kawasan Apung dan Tiada kunci yang dipaparkan.
