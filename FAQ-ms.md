🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt) · [🇨🇳 简体中文](FAQ-zh) · [🇵🇱 Polski](FAQ-pl) · [🇭🇷 Hrvatski](FAQ-hr) · [🇸🇮 Slovenščina](FAQ-sl) · [🇳🇴 Norsk bokmål](FAQ-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](FAQ-ta)

# Soalan Lazim

## Asas

**Apakah ini?**
Papan pemuka pendamping percuma untuk Lymow One. Anda menjalankannya pada komputer anda sendiri; ia log masuk
dengan akaun Lymow anda dan mengawal pemotong rumput sebenar anda — serta menambah penjadual, kalendar sejarah
potongan, peta kesegaran, peta haba RTK dan pautan radio, dan pelindung keselamatan automatik.

**Adakah ia dibuat oleh Lymow?**
Tidak. Ia projek komuniti bebas — **tidak bergabung dengan, tidak disokong secara rasmi oleh, dan tidak dibantu oleh
Lymow**. Jangan tanya sokongan Lymow tentangnya.

**Adakah ia dikenakan bayaran?**
Tidak. Ia percuma dan sumber terbuka (GNU AGPL v3).

**Adakah ia menggantikan aplikasi rasmi?**
Tidak — ia melengkapkannya. Sesetengah perkara, seperti kemas kini perisian tegar, masih dilakukan dalam aplikasi rasmi. Penyuntingan
peta berfungsi dalam kedua-duanya: mulai v2.11.0 **[tab Kawalan jauh](Remote-Tab-ms)** Toolkit menamakan semula, memadam, menggabungkan dan membahagi
zon dan, dengan **✏️ Sunting Peta**, mencipta zon, kawasan larangan dan saluran dengan memandu pemotong rumput.

**Adakah ia membatalkan waranti saya?**
Ia berkomunikasi dengan pemotong rumput anda dengan cara yang sama seperti aplikasi rasmi, menggunakan akaun anda sendiri. Tetapi anda
bertanggungjawab mematuhi terma waranti anda dan undang-undang tempatan. Lihat
**[Keselamatan dan Penafian](Safety-and-Disclaimer-ms)**.

---

### Bolehkah saya menggunakan Toolkit dalam bahasa saya sendiri?

Ya. Tetapan → **Bahasa** menawarkan 24 bahasa, dan skrin log masuk mempunyai pemilih yang sama.
Pilihan itu disimpan pada pelayan, jadi setiap peranti yang membuka Toolkit mengikutinya. Halaman wiki
yang wujud dalam bahasa anda dipautkan daripada butang 📚 dalam bahasa anda; halaman yang belum diterjemahkan
dibuka dalam bahasa Inggeris. Lihat [Tetapan](Settings-Tab-ms#-bahasa-).

## Menjalankannya

**Adakah komputer saya perlu sentiasa hidup?**
**Ya, untuk apa-apa yang automatik.** Penjadualan, pelindung keselamatan, peta haba dan rakaman sejarah
semuanya berjalan dari komputer anda. **Tab pelayar tidak perlu dibuka** — tetapi program itu
mesti sedang berjalan.

**Apakah mesin terbaik untuk menjalankannya?**
Sesuatu yang sentiasa hidup dan senyap: Raspberry Pi, NAS atau Home Assistant. PC desktop juga
boleh, asalkan anda tidak menidurkannya.

**Adakah ia perlu berada pada rangkaian yang sama dengan pemotong rumput?**
**Tidak** — semuanya berjalan melalui awan. **Satu-satunya** pengecualian ialah laluan kamera Wi-Fi
percuma. Pasang di tempat lain dan kamera sentiasa menggunakan **data 4G/selular**. Lihat
**[Tab Kawalan jauh](Remote-Tab-ms)**.

**Bolehkah saya menjalankannya pada dua komputer serentak?**
Tidak sebenarnya — awan Lymow hanya membenarkan **satu sambungan bagi setiap akaun**, jadi dua salinan (atau satu
salinan serta aplikasi rasmi) akan bergilir-gilir menendang satu sama lain ke luar talian. Pilih satu.

**Adakah ia berfungsi dengan berbilang pemotong rumput?**
Ya. Pilih pemotong rumput dalam pengepala. Peta setiap pemotong rumput diasingkan dengan ketat supaya sesuatu arahan
tidak akan sekali-kali terkena pemotong rumput yang salah.

**Rantau manakah yang disokong?**
AS Timur (Ohio) — Amerika, Eropah (Ireland), Asia Pasifik (Sydney), Asia Pasifik (Hong Kong) dan Asia Pasifik (Singapura) — pilih rantau tempat akaun Lymow anda didaftarkan.

---

## Keselamatan dan kawalan

**Bolehkah ia memotong semasa saya tiada di rumah?**
Ya — itulah tujuan penjadualan. Tetapi sila baca
**[Keselamatan dan Penafian](Safety-and-Disclaimer-ms)**: robot dengan bilah berputar tanpa pengawasan ialah
keputusan dan tanggungjawab anda.

**Apakah yang berlaku jika internet saya terputus semasa memotong?**
Pemotong rumput terus memotong — ia autonomi. Yang terhenti ialah *pengawasan* Toolkit: pelindung
tidak dapat menjedanya dan anda tidak dapat melihatnya. Apabila sambungan kembali, Toolkit bersambung semula dan
mengambil semula sejarahnya.

**Adakah bilah akan berputar jika kamera terputus semasa kawalan jauh?**
Tidak. Putaran bilah manual dalam tab Kawalan jauh hanya dibenarkan **semasa gambar kamera langsung sedang
tiba**, dan ini dikuatkuasakan oleh Toolkit sendiri. Jika video hilang, bilah berhenti. Pemotongan
autonomi biasa tidak terjejas.

**Bolehkah ia menghentikan pemotong rumput jika GPS menjadi teruk?**
Ya — itulah **pelindung ketepatan RTK**, dengan **pelindung pautan** yang berasingan untuk apabila sambungan radio
ke stesen pangkalan terputus. Lihat
**[Pelindung Keselamatan](Safety-Guards-and-Auto-Recovery-ms)**.

---

## Ciri-ciri

**Mengapa kelajuan bilah ditunjukkan sebagai Eco/Standard/Kuasa/Turbo dan bukan RPM?**
Kerana itulah yang sebenarnya diterima oleh pemotong rumput — empat tahap. Versi terdahulu menawarkan nombor RPM
yang dihadkan oleh pemotong rumput kepada maksimum, bermakna bilah berputar pada **Turbo sepanjang masa**.
Menunjukkan nama adalah jujur. RPM yang *diukur* terdapat dalam diagnostik
**[Data Lanjutan](Advanced-Data-Tab-ms)**.

**Bolehkah saya menukar kelajuan memotong semasa potongan?**
Ya, mulai v2.13: semasa potongan sedang berjalan, **Tetapan pemotong rumput** menunjukkan panel **Potongan ini sahaja** — ketinggian potongan,
kelajuan memotong dan kelajuan bilah untuk potongan semasa, tanpa menyentuh tetapan zon anda yang tersimpan. Gunakan semasa
pemotong rumput sedang memotong dan ia akan berjeda, membuat perubahan dan menyambung semula; panel itu menyatakan sama ada pemotong rumput menerimanya.

**Mengapa ia menyebut “ketepatan” (precision) dan bukan “kejituan” (accuracy)?**
Kerana kedua-duanya perkara berbeza, dan nombor yang dilaporkan oleh pemotong rumput ialah yang pertama. **Ketepatan**
ialah sejauh mana pemotong rumput yakin ia mengetahui kedudukannya — angka ±0.02 m itu. **Kejituan** ialah sejauh mana
kedudukan itu sebenarnya hampir dengan tempat mesin itu berada. Anda boleh sangat tepat tetapi
sama sekali salah: kunci yakin yang meleset tiga kaki (kira-kira 0.9 m) adalah tepat tetapi tidak jitu. Toolkit hanya
pernah melihat anggaran ketepatan pemotong rumput itu sendiri, jadi itulah nama yang digunakannya.

**Bolehkah saya menetapkan pelindung secara berbeza di bahagian halaman yang berlainan?**
Ya — kedua-duanya, bagi setiap zon dan setiap saluran. Had ketepatan boleh lebih longgar di kawasan lapang dan
lebih ketat berhampiran jalan raya; pelindung pautan boleh disuruh mengabaikan pautan lemah, atau tidak menjeda langsung, di
tempat mati LoRa yang disahkan di mana pemotong rumput menjejak dengan baik menggunakan kameranya. Di mana zon bertindih,
tetapan yang paling ketat diguna pakai. Lihat **[Peta Haba RTK dan Pautan](RTK-and-Link-Heat-Maps-ms)**.

**Dok saya di dalam garaj dan pemotong rumput tidak mahu keluar. Apakah yang perlu saya tetapkan?**
Sejak v2.14.11 pelindung ketepatan sudah membiarkannya pada saluran dok dan semasa pemanduan keluar dari dok
sehingga kunci baik yang pertama. Jika ia masih berhenti, naikkan **Langkau berhampiran dok** — tersedia untuk pelindung ketepatan
dan pelindung pautan, sehingga 15 m. Dalam jejari itu pelindung kekal senyap, dan itu betul: proses masuk dan
keluar dok Lymow sendiri menggunakan kamera, bukan kunci satelit.

**Saya membuka tetingkap tetapan hanya untuk melihat dan kini tetapan saya berubah.**
Gunakan **Batal** dan bukan Selesai — setiap tetingkap tetapan mempunyainya, dan ia mengembalikan segala-galanya tepat
seperti yang anda temui, termasuk warna peta dan suis lapisan. (Tetingkap ini menggunakan perubahan secara langsung supaya
pratonton peta dikemas kini semasa anda menyeret, sebab itulah Batal wujud.)

**Mengapa zon kekal merah dalam Kesegaran walaupun saya sudah memotongnya?**
Kesegaran hanya mengira zon yang benar-benar dilaporkan dipotong oleh potongan yang **selesai**. Ia tidak pernah
meneka. Potongan yang terganggu tidak dikira.

**Mengapa foto satelit teranjak daripada zon saya?**
Imejan satelit biasanya meleset beberapa kaki (kira-kira 1 m atau lebih). Gunakan **🔓 Buka kunci imejan** untuk menyeret
*foto* ke tempatnya — **zon anda tidak pernah bergerak**. Penjajaran ialah satu tetapan bagi setiap lokasi dan penyedia
imejan, dikongsi oleh setiap pemotong rumput di situ, setiap pelayar dan peta mini kamera. Dengan dua atau lebih pangkalan
RTK, setiap pangkalan mendapat penjajarannya sendiri: **Tetapan → Berbilang RTK → Jajarkan imejan** *(v2.8.0)*.

**Bolehkah saya memotong zon daripada dua peta berbeza dalam satu larian?**
Ya — **Guna Berbilang Peta**. Kedua-dua peta mesti berkongsi dok dan pangkalan RTK yang sama. Aplikasi rasmi
langsung tidak boleh melakukan ini.

**Bolehkah saya menamakan semula zon tanpa Bluetooth?**
Ya, melalui awan, dan Toolkit membaca semula peta untuk mengesahkan perubahan telah digunakan. Nama baharu itu
juga muncul dalam aplikasi rasmi. Mulai v2.11.0 **[tab Kawalan jauh](Remote-Tab-ms)** juga memadam, menggabungkan dan membahagi
zon, dan **✏️ Sunting Peta** mencipta zon baharu, kawasan larangan dan saluran serta melukis semula sempadan dengan memandu
pemotong rumput menggunakan gambar langsung — semuanya tanpa Bluetooth.

**Adakah ia menyokong pemotongan Perimeter sahaja atau Dalam sahaja?**
Urutan potongan menawarkan **Dalam dahulu**, **Perimeter dahulu** dan **Dalam sahaja**. Lihat
**[Tetapan Pemotongan](Cutting-Settings-Explained-ms)**.

**Bolehkah saya mengeksport data saya?**
Ya — log RTK dieksport ke CSV/TXT, Log peristiwa mempunyai **📋 Salin** dan **⬇️ Muat turun (.txt)**, dan **Tetapan → Sandar
& pulihkan → Muat turun tetapan** menyimpan setiap tetapan serta cat potongan, rekod kesegaran dan peta haba dalam satu
fail. Sandaran peta ialah titik pemulihan yang disimpan dalam akaun Lymow anda (**Tetapan → Peta**).

---

### Mengapa kamera Wi-Fi saya sentiasa beralih ke 4G?

Hampir selalu disebabkan oleh **tetapan multicast penghala anda**. Gambar Wi-Fi bergerak terus dari
telefon/PC anda ke pemotong rumput, dan kedua-duanya mencari satu sama lain menggunakan multicast — jadi jika penghala menyekatnya,
mereka tidak pernah bertemu dan kamera beralih kepada 4G (yang melalui awan pula).

HIDUPKAN **kedua-dua** ini: **penghalaan multicast** (biasanya LAN → IPTV) dan **IGMP Snooping**
(biasanya Wireless → Professional). Mematikan IGMP Snooping akan merosakkan kamera Wi-Fi.

Anda boleh tahu inilah puncanya apabila **kamera Wi-Fi aplikasi Lymow rasmi juga gagal** — ia
memerlukan perkara yang sama. Butiran dan contoh yang diketahui berfungsi: **[Penyelesaian Masalah](Troubleshooting-ms)**.

Sejak v2.1.8, Toolkit mencuba geganti sendiri dahulu (“WiFi melalui Toolkit”: Toolkit mengambil kamera
melalui rangkaian rumah anda dan menghantarnya kepada anda), jadi penghala yang menyekat multicast biasanya masih mendapat
gambar WiFi — 4G hanyalah pilihan terakhir.

## Privasi dan keselamatan

**Ke manakah butiran log masuk saya pergi?**
Ke awan Lymow, sama seperti aplikasi rasmi. Ia disimpan pada mesin **anda**. Tiada orang
lain yang menerimanya.

**Adakah data saya dihantar ke mana-mana?**
Tiada analitik pihak ketiga, tiada telemetri kepada projek. Peta, sejarah dan tetapan anda kekal dalam
folder data Toolkit pada komputer anda.

**Adakah pautan jauh selamat?**
Ia mendedahkan papan pemuka anda kepada internet, dilindungi oleh kata laluan papan pemuka anda. Gunakan kata laluan yang kuat
dan unik, atau kekal dengan akses LAN/VPN. Ia hidup secara lalai; matikan **Akses luar** (dalam bar di bahagian atas
papan pemuka) dan pautan itu ditutup, bukan sekadar disembunyikan. Lihat
**[Akses Jauh](Remote-Access-and-Phone-ms)**.

**Mengapa Windows Defender menandakan fail .exe?**
Positif palsu untuk pemasang yang tidak ditandatangani. `.exe` tidak lagi diterbitkan — **`.msi`** ialah pemasang Windows,
dan Defender tidak mengganggunya. Butiran dalam **[Pasang pada Windows](Install-Windows-ms)**.

---

## Kemas kini dan sokongan

**Bagaimanakah saya mengemas kini?**
Muat turun semula daripada [keluaran terkini](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)
dan pasang di atas versi sedia ada. Data anda dikekalkan. Lihat **[Mengemas Kini](Updating-ms)**.

**Bagaimanakah saya tahu apa yang berubah?**
**[Sejarah Keluaran](Release-History)** — ditulis dalam bahasa yang mudah.

**Di manakah saya boleh mendapatkan bantuan?**
[Kumpulan Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) untuk soalan,
[isu](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose) untuk pepijat, dan
[nasihat keselamatan peribadi](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)
untuk masalah keselamatan. Lihat **[Melaporkan Pepijat](Reporting-Bugs-and-Security-ms)**.

**Bolehkah saya menyumbang atau meminta ciri?**
Ya — buka
[permintaan ciri](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
Maklum balas dunia sebenar tentang **pemulihan kerosakan** amat berharga: kod ralat yang mana, dan apa
yang berlaku.
