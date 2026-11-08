🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Pemotong Rumput Anda dalam Home Assistant

Dua perkara berbeza berkongsi nama “Home Assistant” di sini, dan elok diketahui yang mana satu anda mahukan:

| | Apakah ia |
|---|---|
| **[Aplikasi (tambahan)](Install-Home-Assistant-ms)** | Seluruh papan pemuka Toolkit, berjalan pada mesin Home Assistant anda. |
| **Halaman ini** | Menerbitkan pemotong rumput anda **ke dalam** Home Assistant sebagai peranti dengan entiti yang boleh anda gunakan dalam automasi. |

Kedua-duanya berfungsi bersama, dan anda boleh menjalankan salah satu secara sendiri. Halaman ini adalah tentang yang kedua.

---

> **Tiada Home Assistant?** Pemberitahuan yang sama sampai ke telefon anda tanpa aplikasi dan tanpa Home Assistant:
> **[Pemberitahuan Tolak](Push-Notifications-ms)**. Satu saluran pada satu masa — menghidupkan satu akan mematikan yang lain.

## Apa yang anda dapat

Satu peranti dengan kira-kira **70 entiti**: bateri, status dan ralat, kunci RTK, ketepatan, satelit dan usia pembetulan, WiFi atau 4G dengan kekuatan isyarat, ketinggian potongan, kelajuan bilah dan kelajuan bergerak, keluasan, masa dan kemajuan sesi, jumlah sepanjang hayat, inventori peta, perisian tegar dan nombor siri.

**Kunci RTK** ialah keputusan Toolkit, bukan bendera mentah: bendera kedudukan pemotong rumput, dinaikkan oleh bacaan segar penerima RTK sendiri apabila ia menyatakan Terkunci atau Apung — nilai yang sama yang digunakan oleh pelindung ketepatan untuk menilai (v2.2.2). Bendera mentah masih ada sebagai **Kualiti kedudukan**.

Dua yang paling berguna ialah **Zon semasa** dan **Saluran semasa**. Pemotong rumput tidak melaporkan kedua-duanya — Toolkit mengiranya daripada kedudukannya berbanding peta anda. Di mana zon bertindih, Zon semasa ialah zon yang sedang dipotong — zon yang dipilih oleh potongan yang sedang berjalan dan belum selesai — bukan mana-mana poligon yang kebetulan mengandungi pemotong rumput. **Dalam saluran dok** yang bertukar hidup ialah pencetus pintu garaj yang kemas, jauh lebih baik daripada meneka berdasarkan status sahaja.

Menghidupkan **Benarkan Home Assistant mengawal pemotong rumput** menambah entiti pemotong rumput (mula, jeda, dok), Dok (kekalkan tugas), Dok & batalkan tugas, Batalkan tugas, Hapus ralat, Semakan kendiri dan suis Lampu, supaya automasi anda dan butang pemberitahuan boleh bertindak pada pemotong rumput. Menghidupkannya akan bertanya sama ada pemotong rumput patut kekal bersambung ke awan atau hanya bertindak balas kepada arahan *(v2.8.6)* — lihat **Kekal bersambung sepanjang masa** dalam **[Tetapan](Settings-Tab-ms)**. Pemanduan jauh bukan entiti Home Assistant: ia ialah paparan kawalan jauh Toolkit sendiri pada papan pemuka. **Set semula kilang tidak pernah didedahkan.**

> Sejak v1.50.2 tiada lagi entiti kamera atau suis Kamera yang berasingan — kamera langsung berada dalam
> kad kawalan jauh papan pemuka (tab Kawalan jauh Toolkit sendiri, dibenamkan di bawah). Jika anda mempunyai
> entiti kamera yang lama, kemas kini akan membuangnya untuk anda.

---

## Nama entiti

Entiti pemotong rumput dinamakan sempena pemotong rumput itu: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`, `lawn_mower.johnny_5_mower` (ruang menjadi garis bawah). Entiti baharu mendapat nama ini dengan sendirinya. Entiti yang sudah anda ada mengekalkan nama lamanya (seperti `sensor.device_3ee0c0ecf1e4_battery`) sehingga anda menamakannya semula dalam **Tetapan → Home Assistant → Nama entiti**:

| | |
|---|---|
| **Pratonton** | Menunjukkan nama lama dan baharu setiap entiti, automasi, skrip, adegan dan papan pemuka yang akan dikemas kini, serta apa-apa yang mesti diubah secara manual. Tidak mengubah apa-apa. |
| **Namakan semula sekarang** | Menyimpan sandaran, menamakan semula entiti (sejarahnya ikut berpindah) dan mengemas kini automasi, skrip, adegan dan papan pemuka yang menggunakannya. Item yang disimpan dalam fail YAML disenaraikan bersama perubahan tepat yang perlu dibuat secara manual. |
| **Muat turun** | Menyimpan item tersebut **seperti sekarang** atau **dengan id nama pemotong rumput**, dengan senarai setiap nama lama dan baharu di bawahnya untuk cari dan ganti. |
| **Pulihkan / Kemas kini** | Memasukkan semula fail yang dimuat turun (atau diedit) ke dalam Home Assistant, selepas menyandarkan apa yang digantikannya. |

Mematikan **Dayakan Home Assistant & automasi** menyimpan sandaran yang sama dahulu; menghidupkannya menamakan entiti sempena pemotong rumput dan mengemas kini apa yang menggunakannya.

## Menghidupkannya

**Tetapan → Home Assistant** mempunyai dua bekas, masing-masing dengan suisnya sendiri. **Pemberitahuan telefon** berada di atas dan tidak memerlukan apa-apa lagi. **Home Assistant & automasi** berada di bawahnya: satu suis, **Dayakan Home Assistant & automasi**.

Home Assistant berkomunikasi dengan peranti seperti ini melalui MQTT, jadi ia memerlukan broker: tambahan **broker Mosquitto**.

- **Pada tambahan Home Assistant:** jika Mosquitto belum dipasang, butang **Pasang Mosquitto** berada di atas suis dan membuka halaman tambahan itu dalam tetingkap baharu; suis kekal kelabu sehingga Mosquitto berjalan, kemudian aktif dengan sendirinya tanpa perlu muat semula. Sebaik sahaja ia hidup, tambahan itu mengambil log masuk broker daripada Supervisor Home Assistant, dan menambah integrasi MQTT, kawasan Lawn dan papan pemuka dengan sendirinya. Tiada alamat, tiada kata laluan, tiada token akses. Jika Mosquitto berhenti kemudian, persediaan akan meminta anda memulakan (atau memasang) nya di Tetapan → Tambahan → Mosquitto broker — Home Assistant tidak membenarkan tambahan memulakan tambahan lain *(v2.8.1)*.
- **Pada Windows, Docker, Linux atau macOS:** buka **Alamat Home Assistant & token akses (diperlukan di luar tambahan)** di atas suis dan masukkan kedua-duanya dahulu (token diperoleh daripada profil Home Assistant anda → Keselamatan → Token akses jangka panjang). Suis itu kemudian menyediakan segala-galanya, memasang dan memulakan Mosquitto melalui token itu apabila Home Assistant anda mempunyai tambahan.

**Sebelum ia dihidupkan** Toolkit mencari apa-apa yang boleh bercanggah dan meminta anda mengesahkan: integrasi Lymow-HA (ia dan Toolkit berkongsi satu sambungan awan Lymow dan saling menendang keluar), automasi yang sudah merujuk Lymow, integrasi MQTT yang menghala ke broker lain — dan pemasangan Toolkit terdahulu, yang peranti pemotong rumput, papan pemuka dan kawasan Lawn-nya digunakan semula di tempatnya dan log masuk broker lamanya dibuang.

**Ia membaiki dirinya sendiri.** Pada setiap permulaan, sebaik sahaja pemotong rumput aktif, Toolkit menyemak bahawa Home Assistant menjawab, broker menerima log masuk yang disimpan dan entiti pemotong rumput wujud, dan menjalankan persediaan semula dengan sendirinya jika ada yang tidak kena. Satu perkara yang tidak dapat dibaikinya ialah token yang ditolak oleh Home Assistant: panel akan menyatakannya dan meminta token baharu. Anda tidak perlu mengosongkan data dan bermula semula.

## Papan pemuka yang dibinanya

Satu papan pemuka bagi setiap pemotong rumput, dinamakan sempena pemotong rumput itu: baris ringkasan dengan bateri, status dan ralat, dan di bawahnya **paparan kawalan jauh** Toolkit sendiri — kamera langsung dan kayu bedik — dibenamkan daripada Toolkit. Tiada yang lain: pemanduan jauh tidak dilakukan melalui entiti Home Assistant, dan tiada butang pemanduan, tiada kad “Di mana ia berada” dan tiada kad “Kawalan”. Setiap entiti masih ada pada halaman peranti pemotong rumput dan dalam Overview untuk automasi anda.

Pada Windows, Docker, Linux dan macOS, papan pemuka berada dalam bar sisi Home Assistant dengan ikon robot. Pada tambahan, entri bar sisi ialah Toolkit itu sendiri, jadi papan pemuka dicapai daripada Overview atau melalui alamatnya.

## Pemberitahuan telefon

**Tetapan → Home Assistant → Pemberitahuan telefon** — bekasnya sendiri dengan suisnya sendiri (v1.60.2). Ia **tidak** memerlukan Dayakan Home Assistant & automasi, broker atau sebarang persediaan: pemberitahuan dihantar melalui Home Assistant itu sendiri, ke setiap telefon yang mempunyai aplikasi Home Assistant Companion. Pada tambahan, tiada apa-apa langsung untuk disediakan; pada Windows, Docker atau Linux ia menggunakan alamat Home Assistant dan token akses daripada bekas Home Assistant & automasi di bawah.

Mesejnya sengaja dibuat pendek — telefon menunjukkan nama pemotong rumput sebagai tajuk, dan badan mesej menyatakan apa yang sedang dilakukannya:

| Memotong | Ke dok & mengecas | Masalah | Tindakan Toolkit |
|---|---|---|---|
| Pemotongan dimulakan: Depan, Laman Belakang | Kembali ke dok untuk mengecas — baki tugas | Ralat: Motor bilah terhenti | Jadual Hari bekerja gagal: … |
| Menyambung tugas: Laman Belakang | Kembali ke dok untuk mengecas — tugas selesai | HENTI KECEMASAN | Jadual Hari bekerja dilangkau: … |
| Zon selesai: Laman Belakang | Dicas penuh | Ralat dihapuskan | Toolkit dikemas kini kepada 1.60.2 |
| Tugas selesai: 3 zon, 412 m², 58 min (41%) | Berhenti di halaman | Tersangkut di Laman Belakang | Kemas kini Toolkit gagal |
| Tugas dibatalkan / Tugas tamat pada 41% — belum selesai | | Terangkat | Perlukan anda: sambung automatik menyerah |
| Dijeda di Laman Belakang / Dijeda: RTK rendah | | Luar talian / Kembali dalam talian | JEDA TIDAK DISAHKAN, masih Memotong |
| | | Kunci pagar geo | Pelindung keselamatan ketepatan RTK gagal |
| | | Kerosakan pengecasan | Henti keselamatan: … |
| | | Mesej pemotong rumput #15 | Pusingan 1 daripada 2 selesai / Berbilang pusingan dihentikan: … |
| | | | Log masuk ke Lymow semula |
| | | | Potongan dibatalkan: tidak dimulakan oleh Toolkit |

Sebab dan akibat ialah satu pemberitahuan: apabila Toolkit menjeda pemotong rumput kerana ketepatan RTK atau pautan pangkalan yang hilang, baris Dijeda membawa sebabnya dan Dijeda pemotong rumput sendiri sejurus kemudian tidak diulang; sambungan yang dibuat oleh Toolkit disertakan dalam baris Menyambung tugas (“Menyambung tugas: Laman Belakang, RTK kembali”). **Menyambung tugas** menamakan zon pertama dalam tugas yang belum diselesaikan oleh pemotong rumput — ke mana ia sedang menuju, walaupun ia bertolak dari dok. **Setiap perjalanan ke dok ialah satu
pemberitahuan** *(v2.8.5)*, dihantar sebaik sahaja hasilnya diketahui: “Kembali ke dok untuk mengecas — baki tugas” (atau “baki tugas,
tidak akan sambung dengan sendirinya” dengan Cas semula & Sambung dimatikan, serta “(hujan)” untuk kepulangan kerana hujan), “— tugas selesai”, “— tugas
dibatalkan” atau “— tugas tamat pada 41%”. Rehat mengecas semula ialah pemberitahuan itu dan kemudian “Menyambung tugas”; Dicas penuh tidak dihantar
untuknya. Perjalanan pulang kerana ralat diberitahu oleh pemberitahuan ralat itu sendiri. Ke dok, Di dok, Hujan dan ke dok kerana bateri lemah masih
mencetuskan peristiwa Home Assistant, tetapi tidak ditolak ke telefon. “Ralat” menunggu sepuluh saat untuk nama kerosakan.

**Setiap pemberitahuan mempunyai suisnya sendiri.** **Pilih pemberitahuan…** membuka senarai penuh 31 mesej — satu baris bagi setiap mesej, masing-masing dengan suis hidup/mati, teks tepat yang akan ditunjukkan telefon, dan butang **Uji** yang menghantar mesej itu ke telefon anda sekarang. Semua hidup / Semua mati bagi setiap kumpulan, Lalai, dan kotak carian; kiraan di sebelah butang menunjukkan berapa banyak yang hidup. Ia satu senarai untuk seluruh akaun, disimpan pada Toolkit, jadi setiap pelayar melihat yang sama. Mesej dihantar hanya apabila Pemberitahuan tolak ke aplikasi Home Assistant hidup, kumpulannya hidup dan suisnya sendiri hidup; entiti peristiwa tetap dicetuskan untuk setiap peristiwa. Mesej dan butangnya tiba dalam bahasa yang ditetapkan dalam Tetapan. Butang **Jeda, Sambung, Dok, Henti dan ke dok, Batalkan tugas dan Hapus ralat** disertakan pada pemberitahuan dan menggunakan laluan arahan yang sama seperti butang papan pemuka, jadi ia memerlukan **Benarkan Home Assistant mengawal pemotong rumput**. Setiap peristiwa juga mencetuskan **entiti peristiwa** Home Assistant bagi setiap pemotong rumput, untuk automasi anda sendiri dan pengumuman pembesar suara.

Pemberitahuan tidak bergantung pada log peristiwa: ia tetap dihantar walaupun Rekod peristiwa dimatikan.

---

## Mematikannya

Matikan **Dayakan Home Assistant & automasi**. Penerbitan berhenti dan satu senarai membolehkan anda memilih apa yang hendak dibuang: peranti pemotong rumput dan entitinya, serta papan pemuka dan kawasan Lawn (kedua-duanya ditanda secara lalai). Integrasi MQTT, log masuknya dan broker Mosquitto hanya ditawarkan apabila tiada apa-apa lagi dalam Home Assistant menggunakan MQTT, dan tidak ditanda secara lalai — jambatan Zigbee atau penderia milik pihak lain tidak akan sekali-kali ikut terbuang bersama Toolkit. Pada tambahan, Mosquitto itu sendiri dibuang dari Tetapan → Tambahan: Home Assistant tidak membenarkan tambahan membuang tambahan lain, jadi senarai itu menyatakannya *(v2.8.1)*. Tetapan dan token anda dikekalkan, jadi menghidupkannya semula hanya satu klik. Mati tetap mati, pada tambahan juga.

## Ada masalah?

**“Home Assistant sudah mempunyai integrasi MQTT…”** — Home Assistant hanya membenarkan satu integrasi MQTT, dan tiada satu pun entiti pemotong rumput anda tiba melalui integrasi yang sedia ada, jadi ia menghala ke broker yang lain. Buangnya di bawah **Tetapan → Peranti & Perkhidmatan → MQTT**, kemudian matikan **Dayakan Home Assistant & automasi** dan hidupkannya semula, dengan pilihan pembuangan tidak ditandakan. Jika anda baru sahaja menghidupkan suapan, tunggu beberapa saat dan cuba semula dahulu.

**Tiada apa-apa muncul dalam Home Assistant** — pastikan **Dayakan Home Assistant & automasi** hidup dan panel menyatakan **Hidup.** dengan bilangan entiti. Alamat broker, nama pengguna dan kata laluan ialah punca biasa.

**Butang dan suis tiada** — **Benarkan Home Assistant mengawal pemotong rumput** dimatikan. Apabila ia mati, butang dan suis itu langsung tidak diterbitkan, jadi tiada apa-apa dalam Home Assistant untuk ditemui.

**“Home Assistant menolak token”** — token boleh dibatalkan dan tidak kekal selepas sesetengah pemulihan. Cipta token baharu dan tampalkannya semula.

**“Toolkit ini tidak menerbitkan: broker tidak mengakui sambungan.”** — biasanya log masuk broker telah dipadam dalam Home Assistant. Matikan **Dayakan Home Assistant & automasi** dan hidupkannya semula, dengan pilihan pembuangan tidak ditandakan: ia menyedari log masuk itu tidak lagi berfungsi, mencipta yang baharu dan bersambung semula. Broker milik anda sendiri tidak pernah diusik.

Lagi dalam **[Penyelesaian Masalah](Troubleshooting-ms)**.
